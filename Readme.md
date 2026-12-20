# 2143-k8s

FluxCD-managed Kubernetes cluster running on DigitalOcean. All infrastructure
is defined as code — Git is the source of truth, FluxCD handles reconciliation.

## What's deployed

| Service | Description |
|---|---|
| **john2143.com** | Image host (ghcr.io/john2143/john2143.com) |
| **Tor middle relay** | `2143Me` — non-exit relay on port 30901 |
| **OpenFrontPro** | API + Discord bot |
| **labs.2143.me** | Static site — image built by [2143-Labs/site](https://github.com/2143-Labs/site) |
| **home-tunnel-proxy** | haproxy pinned to the WireGuard node: home Temporal :7233 and Seaweed S3 :8333 |
| **alloy** | DOKS metrics and pod/ingress logs to home Mimir and Loki over WireGuard (Tor excluded) |
| **node-exporter** | DOKS host metrics on :9101 (replaces the helm-owned one) |
| **Cilium MTU** | Cluster CNI MTU pinned to `1420` in `cilium-config` — DO-managed and applied by hand, see [CNI MTU](#cni-mtu-cilium) |

## Directory structure

```
.
├── base/                   # Shared Kustomize base layer
│   ├── deployments.yaml    # john2143-com
│   ├── deployment-tor.yaml
│   ├── deployments-openfrontpro.yaml
│   ├── deployments-openfront-discordbot.yaml
│   ├── gateway.yaml        # nginx-gateway-fabric Gateway
│   ├── httproute.yaml
│   ├── wireguard-doks.yaml # WireGuard client into the home network
│   ├── home-tunnel-proxy.yaml  # haproxy on the WireGuard node: home Temporal + Seaweed S3
│   ├── service-mongo-tunnel.yaml  # MongoDB for home, tunnel-only (externalIP 10.99.0.2)
│   ├── node-exporter.yaml  # host metrics on :9101, scraped by alloy
│   ├── alloy.yaml          # all DOKS metrics + logs -> home Mimir/Loki over WireGuard
│   ├── deployment-labs-site.yaml  # labs.2143.me static site
│   └── kustomization.yaml
├── overlays/
│   └── prod/               # Production overlay (patches, certs, PVCs)
├── clusters/prod/flux-system/  # FluxCD bootstrap + resources
│   ├── gotk-components.yaml    # Flux controllers (source, kustomize, notification)
│   ├── gitrepository.yaml      # Git source definition
│   ├── kustomization-prod.yaml # Syncs overlays/prod every 1m
│   ├── notification-provider.yaml  # GitHub commit status provider
│   └── notification-alert.yaml     # Alerts on prod Kustomization events
├── Dockerfile.tor          # Tor relay image
├── Dockerfile.derper       # DERP relay image
└── .github/workflows/      # CI: image builds, deploy status
```

## Static site — labs.2143.me

The page is built and published by
[**2143-Labs/site**](https://github.com/2143-Labs/site); this repo only runs it.

| Piece | Where |
|---|---|
| Content and image build | `2143-Labs/site` → `ghcr.io/2143-labs/site` |
| Workload | `base/deployment-labs-site.yaml` — `labs-site` Deployment + Service (80 → 8080) |
| Routing | `base/httproute.yaml` — `labs-site` HTTPRoute, hostname `labs.2143.me` |
| Image pin | `overlays/prod/kustomization.yaml` |
| TLS | the existing `*.2143.me` wildcard listener and certificate — nothing to add |

Push to `site/main`: its workflow smoke-tests and publishes
`ghcr.io/2143-labs/site:<run_number>` and `:latest`, then promotes the run-number
tag by changing only the production site `newTag` here. Flux reconciles that
commit; a failed build or promotion leaves the current pin unchanged. Manual
`workflow_dispatch` builds and publishes without promoting. New pages need no
change here — the image carries the whole tree, so `store/index.html` in that
repo is served at `/store/`.

The site used to be a `configMapGenerator` here. That held until nested paths
were wanted: a ConfigMap key cannot contain `/` (the API server rejects
`store/index.html`), and a page with its own build belongs in its own repo.

It runs unprivileged — uid 101, port 8080, read-only root with `/tmp` on an
emptyDir — so the image must keep `nginx-unprivileged` as its base.

To preview locally:

```bash
git clone https://github.com/2143-Labs/site && cd site
docker build -t site . && docker run --rm -p 8080:8080 site
```

**Pointing `2143.me` here later:** move `2143.me` from `john2143-com-normal` to
the `labs-site` hostnames in `base/httproute.yaml`; the image host keeps every
other hostname it serves. The wildcard certificate already covers the apex, so
no Gateway or Certificate change is needed either way.

## GitOps flow

```
Push to main  →  FluxCD sources the repo (1m interval)
              →  Kustomize builds overlays/prod
              →  Applies to cluster
              →  Health checks: john2143-com, tor-middle, labs-site
```

Every commit to `main` gets a `Flux/prod` status on GitHub — pending during
reconciliation, then success or failure with the reconciliation message.

## Making changes

PR and merge to `main`. Flux picks it up within 60 seconds. No `kubectl apply`
needed — the cluster converges to match the repo.

To apply manually (rare):
```bash
kubectl apply -k overlays/prod/
```

## CNI MTU (Cilium)

`cilium-config` carries an explicit `mtu: "1420"`. DOKS auto-detection gave the
two nodes different answers, and every pod an MSS wider than the device its
traffic had to cross:

| Where | Value |
|---|---|
| Node NICs (`eth0`/`eth1`) | 1500 |
| `cilium_host` on a fresh node pool, before the fix | **1280** on `pool-medium`, **1420** on `pool-small` |
| Pod `eth0`, and the MSS TCP derived from it | 1500 → 1460 |
| `wg0`, the tunnel hop every home-bound packet crosses | 1420 — a 1460-MSS packet is dropped there |
| Pod-to-pod, after the pin | full-size 1500 frames get through; a pod still on a 1500 veth pushes 64 KB cross-node |

The failure is silent and looks like a server hang, not a network error. Two
places dropped full-size packets: `pool-medium` capped its own cross-node
traffic at the auto-detected `cilium_host` of 1280, and any home-bound sender
handed 1460-MSS packets to a 1420 `wg0`. Nothing reports the drop — the far end
keeps waiting, its own idle timeout fires, and the caller logs `socket hang up`
two minutes later. Same-node traffic and single-packet requests are unaffected,
so every health check stays green. The image host hit it on every upload with a
body larger than a single full-size packet: the empty-body probe answered in
71 ms while a 30 KB PUT hung for the full 120 s — `john2143-com` on one node →
`home-tunnel-proxy` on the other → home Seaweed S3, with the tunnel, the filer
and the home router all innocent.

1420 is `1500 − 80`, exactly the overhead Cilium WireGuard reserves, so enabling
WireGuard encryption later needs no second MTU change and no pod migration. It
is also below every MSS in the table above, which is what makes the drop
impossible rather than intermittent.

`cilium-config` is **DigitalOcean-managed** (`doks.digitalocean.com/managed`), so
this key is set by hand and a cluster upgrade or node-pool change can drop it.
Re-apply it then:

```bash
kubectl -n kube-system patch cm cilium-config --type merge -p '{"data":{"mtu":"1420"}}'
kubectl -n kube-system rollout restart ds/cilium
kubectl -n kube-system rollout status ds/cilium
```

Restarting the agents moves `cilium_host` immediately. It does not resize an
existing pod's veth: those keep the MTU they were created with (1500) and their
routes carry no MTU clamp, so their MSS stays 1460. That is harmless on the
paths verified here, but recreate the workloads at a quiet moment so 1420 is
uniform. Verify on **every** node — they must agree:

```bash
for p in $(kubectl -n kube-system get pods -l k8s-app=cilium -o name); do
  kubectl -n kube-system exec ${p#pod/} -c cilium-agent -- \
    sh -c 'echo "mtu=$(cilium-dbg config get mtu) host=$(cat /sys/class/net/cilium_host/mtu)"'
done
# expect: mtu=1420 host=1420   on all of them
```

Then prove the path rather than trusting the config: a body over one full-size
packet must come back instead of hanging.

```bash
# tunnel hop: from the proxy pod to the filer at home
{ printf 'PUT /imagehost-files/_netprobe HTTP/1.1\r\nHost: x\r\nContent-Length: 64000\r\n\r\n'
  head -c 64000 /dev/zero | tr '\0' x; } |
  kubectl exec -i -n default deploy/home-tunnel-proxy -- nc 192.168.6.31 8333 | head -1
# expect: HTTP/1.1 403 Forbidden  (the probe is unsigned — it must answer, not hang)

# cross-node: repeat from a pod on a DIFFERENT node than home-tunnel-proxy
#   kubectl get pods -o wide        # pick one whose NODE differs from home-tunnel-proxy's
#   kubectl exec -i -n default <pod> -- nc home-tunnel-proxy.default.svc.cluster.local 8333
# before the pin, any body above one full-size packet got no reply at all (a
# 30 KB PUT was enough), and the caller sat until the filer's 120 s idle timeout
# closed the connection
```

Verified 2026-11-16 on both nodes: `mtu=1420 host=1420`, and bodies of 1420 B,
64 KB, 1 MB and 4 MB all answered from the opposite node (77–590 ms). Ingest
from the DOKS web pod resumed with no `socket hang up` in its log, and every
upload stranded during the incident reached the filer.

## Home network tunnel (WireGuard)

`base/wireguard-doks.yaml` runs one privileged `hostNetwork` pod that brings up
`wg0` and keeps a persistent tunnel to the home router (`wg-remote`,
`john2143.com:51820`). It exists so the cluster can reach hosts in the home
network without any of them being exposed to the internet:

| Property | Value |
|---|---|
| Tunnel addresses | node side `10.99.0.2/24`, router side `10.99.0.1/24` |
| Routed through it | `192.168.5.0/24`, `192.168.6.0/24`, `10.99.0.0/24` |
| Direction | the cluster dials the router; the DO cloud firewall allows no inbound UDP 51820, so the home side can never dial in |
| Private key | hand-applied Secret `wireguard-doks-key` (never in git — this repo is public) |
| Router public key | `26mSa5AF67ZCYagY8TBwlMLSo1YkQLUKAUjJajBwEgQ=` — pinned in `base/wireguard-doks.yaml`; rotated 2026-09-24. Rotating the router key means changing it there in the same minute, or the tunnel stays down |
| Liveness | `persistent-keepalive 25`; the router peer is `2143-k8s cluster: postgres client + tunnel` |
| Placement | pinned to `pool-medium`. `home-tunnel-proxy` and `alloy` follow it through `podAffinity`, and `pool-small` has no CPU left for them. Moving it needs no router change, since the cluster dials out |

Deliberately absent: any default route. `allowed-ips` lists home prefixes only,
so a broken tunnel cannot blackhole the node's own egress. The keepalive is
load-bearing, not cosmetic — the DO firewall is stateful, and the tunnel lives
only as long as the cluster keeps re-initiating it.

What uses it:

| Direction | Endpoint | Used by |
|---|---|---|
| DO → home | `192.168.6.20:7233` — Temporal frontend (plaintext gRPC) | home-tunnel-proxy (Service home-tunnel-proxy:7233) |
| DO → home | `192.168.6.31:8333` — Seaweed S3 (plain HTTP, SigV4) | home-tunnel-proxy (Service home-tunnel-proxy:8333) |
| DO → home | `192.168.6.34:8108` — Typesense (plain HTTP, API key) | home-tunnel-proxy (Service home-tunnel-proxy:8108) |
| DO → home | `192.168.5.36:5432` — closet PostgreSQL | nothing right now (the `openfront-pro*` deployments are scaled to 0) |
| home → DO | `10.99.0.2:32040` — MongoDB via Service `mongo-tunnel` | the home cluster's Temporal worker (`worker-uri`) and the home `john2143-com` web pod; see [MongoDB access](#mongodb-access) |

The router-side forward ACL permits only the DO → home destinations above and
drops and logs everything else arriving from the tunnel, so a new DO → home use
needs a router rule as well as a change here. `wg0` is masqueraded, so every
pod here reaches home as `10.99.0.2`.

home → DO works only while no home node has its own connected route for `10.99.0.0/24`. A
host-local link on that subnet (the MacBook cable used it until 2026-11-30) sends `10.99.0.2` out
of that port instead of to the router, and pods on that node fail to reach `10.99.0.2:32040`
(`ECONNREFUSED` / `No route to host`). On the node, `ip route get 10.99.0.2` must say
`via 192.168.5.1`.

Verify:

```bash
kubectl -n default exec deploy/wireguard-doks -- wg show
kubectl -n default logs deploy/wireguard-doks --tail=5
```

## MongoDB access

MongoDB is **not** reachable from the internet. Its only non-cluster path is
`base/service-mongo-tunnel.yaml`: Service `mongo-tunnel`, `type: ClusterIP`
with `externalIPs: [10.99.0.2]`, port `32040` → `27017`. `10.99.0.2` is the
`wg0` address `wireguard-doks` puts on the node and is not routable from the
internet, so outside the cluster only the tunnel above reaches it.

| From | Address |
|---|---|
| Home LAN / home cluster | `10.99.0.2:32040` (over the tunnel) |
| In-cluster | `mongo:27017` (`server-uri`) |

**Do not add a NodePort for Mongo.** DOKS opens every `type: NodePort`
Service's nodePort to `0.0.0.0/0` in its managed cloud firewall. The previous
`mongo-nodeport` Service did exactly that: until 2026-09-24 MongoDB answered on
`161.35.58.72:32040` from the internet. With the NodePort gone, DOKS removed
the 32040 rule by itself and the port times out from outside. The
`mongo.john2143.com` record and its DDNS CronJob are gone too.

The `worker-uri` key that home workloads consume is composed in
`workloads/secrets/default-mongo-creds.yaml` in the `argo` repo, pointing at the
tunnel address; the credentials still come from OpenBao.

## CI/CD

### Tor relay — weekly rebuilds

[`.github/workflows/tor.yml`](.github/workflows/tor.yml) runs every Monday at 6am UTC
and on pushes to `Dockerfile.tor`:

1. Builds a fresh Tor image from `debian:stable-slim` + the Tor Project APT repo
   (builds with `--no-cache`, so `apt` always re-queries the Tor repo — cached
   layers are never reused)
2. Pushes to `ghcr.io/2143-labs/tor` with a run-number tag + `:latest`
3. Updates the pin in `overlays/prod/kustomization.yaml` (the root kustomization —
   `images:` declared in `base/` are ignored at render time) and commits
4. Waits up to 10 minutes for the `Flux/prod` commit status on that bump commit
   to report success

The workflow fails if the new tag doesn't land, the rendered output isn't
pinned to it, or prod never converges. Flux sees the commit, syncs, and the
`Recreate` strategy rolls out a new pod.

Step 4 exists because steps 1–3 stay green even when the rollout cannot happen.
On 2026-11-18 a node restart left `tor-middle` with no node it fit on (the
single `pool-medium` node was already ~1.5 of 1.9 CPU requested), so it sat
`Pending` while four weekly runs reported success. `tor.yml` cannot see the
cluster; it reads the `Flux/prod` status that Flux publishes from its own health
checks, which include `tor-middle`.

### Labs site — automatic promotion

The `site` push-to-`main` workflow promotes its smoke-tested GHCR run-number
tag to the site `newTag` in `overlays/prod/kustomization.yaml` after publishing.
The root overlay pin is deliberate: `:latest` alone does not deploy, and Flux
image automation controllers are not installed. Promotion rejects older runs
and verifies the rendered image before committing; Flux then reconciles the
commit. A failed promotion leaves the current pin unchanged, while a manual
`workflow_dispatch` publishes an image without promoting it.

Promotion requires `DEPLOY_KEY_2143_K8S` in the `site` Actions secrets: its
private half must match a public deploy key registered with write access on
`2143-k8s`. No key material lives in either repo; without the secret the
promotion job fails.

### DERP relay (image only, nothing deploys it)

[`.github/workflows/derper.yml`](.github/workflows/derper.yml) builds on pushes to
`Dockerfile.derper` and pushes `ghcr.io/2143-labs/derper:latest`. The workload that
consumed it was removed on 2026-12-07: DERP region 900 was retired and the tailnet's
relays now run as host services on the platform edges (901 `s1`, 902 `plat-nyc`,
903 `plat-bos`). The image and workflow are kept; no manifest references them.

## Tor middle relay

| Setting | Value |
|---|---|
| Nickname | `2143Me` |
| Contact | `tor@2143.me` |
| ORPort | `30901` (hostNetwork NodePort) |
| Bandwidth | 16 MBit rate / 32 MBit burst (2 MiB/s) |
| Exit policy | `reject *:*` (middle relay only) |

Config: `base/deployment-tor.yaml` + `base/kustomization.yaml`

CPU request is `250m` on purpose. The pod is pinned to `pool-medium`, a single
`s-2vcpu-4gb` node with ~1.9 CPU allocatable, and the rest of the cluster claims
~1.5 CPU there. A larger request leaves tor `Pending` forever — the limit
(`1500m`) is unchanged, so a running relay is unaffected.

Image: `ghcr.io/2143-labs/tor` — built from `Dockerfile.tor`

Relay status: https://metrics.torproject.org/rs.html#details/6E00E3C03DBDF4FE99F0324337954D458F13DB9A

### Verify

```bash
kubectl get pods -l app=tor-middle
kubectl logs -l app=tor-middle --tail=5
```

### Restarting without dropping circuits

Tor treats `SIGTERM` (what Kubernetes sends) as an immediate exit, but
`SIGINT` as a controlled shutdown: listeners close, existing circuits keep
running for `ShutdownWaitLength` seconds (30), then the process exits. The
deployment runs `kill -INT 1; sleep 35` in a `preStop` hook; tor exiting ends
the container, so the drain lasts ~30s and `terminationGracePeriodSeconds`
stays above 35.

ConfigMap edits do not restart tor, and `kubectl rollout restart` does not
stick on a Flux-managed Deployment — Flux reverts the `restartedAt` annotation
and rolls a second time. After editing `torrc`, delete the pod instead:

```bash
kubectl -n default delete pod -l app=tor-middle
```

For live tuning without any restart, enable `ControlPort 127.0.0.1:9051` with
cookie auth and use `SETCONF RelayBandwidthRate="16 MBits"`; bandwidth options
apply immediately without dropping circuits.

## Bootstrap

To bootstrap FluxCD onto a cluster:
```bash
flux install --components=source-controller,kustomize-controller,notification-controller
kubectl apply -k clusters/prod/flux-system/
```

The cluster must first have nginx-gateway-fabric and cert-manager installed.

`clusters/prod/flux-system/` is applied **only** by that second command - no
Kustomization in this repo points at it, so Flux never reconciles it. Adding or
changing a Kustomization there (or `gotk-components.yaml`) has no effect until
the command is re-run. Everything under `overlays/prod` is reconciled normally.

Add `helm-controller` to `--components` before the first `HelmRelease` lands:
the three default controllers do not ship the `HelmRelease`/`HelmRepository`
CRDs, so those manifests apply but nothing ever reconciles them.

## Upgrading the cluster

The DOKS pre-upgrade check **blocks** the upgrade when any admission webhook has
a `timeoutSeconds` outside 1-29. It also lists hostPath mounts, containers
without resource requests, and block volumes on non-StatefulSet pods - those are
advisories, not blockers.

cert-manager ships `webhook.timeoutSeconds: 30` deliberately (it surfaces the
underlying timeout instead of a generic error) and still does in v1.21.3, so
waiting for an upstream change will not clear the finding. `cert-manager-guard/`
pins both `cert-manager-webhook` configurations to 10s through a Flux
Kustomization with `force: true` (`cmctl` owns the field) and `prune: false`
(pruning would delete the webhook configurations outright, and with
`failurePolicy: Fail` that blocks every Certificate write).

- After a cert-manager upgrade, regenerate `cert-manager-guard/cert-manager-webhooks.yaml`
  from the release manifest and re-apply the 10s override - the rules in it track
  v1.15.3, and a stale copy silently stops covering new or changed rules.
- Keep `caBundle` out of that file; cert-manager-cainjector owns it via the
  `cert-manager.io/inject-ca-from-secret` annotation.
