# Upgrading the Raspberry Pi cluster

Run from the repository root in a maintenance window. Use direct API access
and keep SSH available while DNS or Gateway traffic is interrupted. Check
`kubectl config current-context`, `helm list -A` and `kubectl -n argocd get applications`.
Finish and verify one component before starting another.

| Component | Upgrade order |
| --- | --- |
| Longhorn | 1.10.1 → 1.10.5 → 1.11.3 → 1.12.2 → 1.13.1 |
| Cilium | 1.18.5 → 1.18.18 → 1.19.12 → 1.20.6 |
| Pi-hole | 2.35.0 → 2.39.0 |

## Longhorn

**Do not apply the final Application or the entire apps directory yet.**
The live Application syncs automatically and the Helm pre-upgrade job is
disabled for Argo CD. [Longhorn requires consecutive minor upgrades](https://longhorn.io/docs/1.13.1/deploy/upgrade/)
and does not support downgrading. Start with verified off-cluster backups
of all volumes. Confirm Kubernetes 1.34+ and healthy V1 volumes. If using V2,
review the [V2 prerequisites](https://longhorn.io/docs/1.13.1/deploy/upgrade/v2-instance-upgrade/) first.

The Application is standalone. Change only the chart source in the live
Application for each sync. Leave the Git values source on
`main`. Run this example once, then repeat with the next pair from the table.
The JSON tests reject an unexpected source or starting revision.

| From | To |
| --- | --- |
| 1.10.1 | 1.10.5 |
| 1.10.5 | 1.11.3 |
| 1.11.3 | 1.12.2 |
| 1.12.2 | 1.13.1 |

```bash
from=1.10.1
to=1.10.5
kubectl -n argocd patch applications.argoproj.io longhorn --type=json -p="[
  {\"op\":\"test\",\"path\":\"/spec/sources/0/chart\",\"value\":\"longhorn\"},
  {\"op\":\"test\",\"path\":\"/spec/sources/0/targetRevision\",\"value\":\"$from\"},
  {\"op\":\"replace\",\"path\":\"/spec/sources/0/targetRevision\",\"value\":\"$to\"}
]"
```

**After each step**, wait for the first synced revision to equal the target,
with Argo CD reporting Synced and Healthy. Verify the manager rollout and
Longhorn UI. In the UI upgrade the volume engines to the matching release.
Wait for healthy replicas, no rebuilds, and successful workload reads and
writes before continuing. Stop on any failure.

```bash
kubectl -n argocd get applications.argoproj.io longhorn \
  -o 'custom-columns=CHART:.status.sync.revisions[0],SYNC:.status.sync.status,HEALTH:.status.health.status'
kubectl -n longhorn-system rollout status ds/longhorn-manager
kubectl -n longhorn-system get volumes.longhorn.io \
  -o 'custom-columns=NAME:.metadata.name,STATE:.status.state,HEALTH:.status.robustness,ENGINE:.status.currentImage'
```

After verifying **1.13.1** and its engines, compare the live Application
with Git. The chart revision should already match.

```bash
kubectl diff -f argocd/apps/longhorn.yaml
```

## Cilium

Follow [Cilium's upgrade guide](https://docs.cilium.io/en/stable/operations/upgrade/).
Confirm the API address, interfaces and pod CIDR in `apps/cilium/values.yaml`
against `helm get values cilium -n kube-system`. Update the Helm index with
`helm repo add cilium https://helm.cilium.io/` and `helm repo update cilium`.

Run the block separately for **1.18.18**, then **1.19.12**. Preserve the original
1.18 compatibility setting across upgrades. Check all three nodes, DNS,
Gateway routes and the two LAN VIPs after each rollout. Stop on any failure.

```bash
target=1.18.18
helm upgrade cilium cilium/cilium -n kube-system --version "$target" \
  --values apps/cilium/values.yaml --set-string upgradeCompatibility=1.18 \
  --wait --timeout 10m
kubectl -n kube-system rollout status ds/cilium
kubectl -n kube-system rollout status deployment/cilium-operator
kubectl get nodes
kubectl -n gateway get gateway,httproute
kubectl get svc -A
```

After **1.19.12**, prepare the [Gateway API CRDs for Cilium 1.20](https://docs.cilium.io/en/stable/network/servicemesh/gateway-api/gateway-api/).
Keep the experimental channel used by the existing monthly bundle. Save the
current CRDs and custom resources first. Check for conversion or ownership
errors at each server dry run. Resolve conflicts before proceeding.

```bash
kubectl apply -f internal/network/lb-ip-pool/home-vips.yaml
bundle=https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.3/experimental-install.yaml
kubectl apply --server-side --dry-run=server -f "$bundle" &&
  kubectl apply --server-side -f "$bundle"
kubectl api-resources --api-group=gateway.networking.k8s.io
```

Verify the v1 TLSRoute and ReferenceGrant APIs are available. Repeat the
Helm block with **target=1.20.6** and verify Gateway routing again.

## Pi-hole

Back up the Pi-hole configuration and persistent data. Complete the
[handover at 2.35.0](../README.md#existing-helm-releases) first. Verify the
existing PVC and admin Secret, and confirm DNS works over UDP and TCP.
The rendered 2.39.0 chart keeps the same claim and services, and changes
the image from 2025.11.1 to 2026.11.0. Expect a DNS interruption during restart.

```bash
kubectl apply -f argocd/apps/pihole.yaml
kubectl -n argocd get applications.argoproj.io pihole
```

After Argo CD has synced **2.39.0**, verify the rollout, PVC, blocklists,
local records and actual DNS answers from a LAN client.

```bash
kubectl -n apps rollout status deployment/pihole
kubectl -n apps get pvc pihole
dig @192.168.86.11 example.org
dig +tcp @192.168.86.11 example.org
```
