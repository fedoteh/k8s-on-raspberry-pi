# Upgrading the Raspberry Pi cluster

Complete the [handover](app-of-apps.md) first. Use a maintenance window and
keep direct API and SSH access available. Finish and verify one component
before starting another. Check `kubectl config current-context` and
`kubectl -n argocd get applications`. Helm history is now stale.

| Component | Upgrade order |
| --- | --- |
| Longhorn | 1.10.1 → 1.10.5 → 1.11.3 → 1.12.2 → 1.13.1 |
| Cilium | 1.18.5 → 1.18.18 → 1.19.12 → 1.20.6 |
| Pi-hole | 2.35.0 → 2.39.0 |

## One step per merge

The root renders [argocd/kustomization.yaml](../argocd/kustomization.yaml).
The child files hold the final chart versions. Temporary patches select
the versions currently allowed to deploy.

1. Change only the selected patch's `targetRevision` replacement value to
   the next intermediate version. For the final step remove that app's
   whole patch instead. Remove the `patches:` key when the list is empty.
2. Run `kubectl kustomize argocd`. Confirm only the intended chart advances.
   Merge into `main` and wait for the root and child to sync.
3. Check the child's synced revision and complete the checks below before
   merging another step. Multiple commits in one push can skip intermediate
   revisions. Never rely on Git history as an execution queue.

After the temporary patches are gone, change chart versions directly in
`argocd/apps/`. Keep Git references at `main`. Live patches and `helm upgrade`
can conflict with self-healing.

## Longhorn

**Do not apply the child manifest directly.** The Helm pre-upgrade job is
disabled for Argo CD. [Longhorn requires consecutive minor upgrades](https://longhorn.io/docs/1.13.1/deploy/upgrade/)
and does not support downgrading. Start with verified off-cluster backups
of all volumes. Confirm Kubernetes 1.34+ and healthy V1 volumes. If using V2,
review the [V2 prerequisites](https://longhorn.io/docs/1.13.1/deploy/upgrade/v2-instance-upgrade/) first.

Advance the Longhorn patch to **1.10.5**, then **1.11.3**, then **1.12.2**.
Remove it for **1.13.1** only after the 1.12.2 engines are healthy.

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

## Cilium

Follow [Cilium's upgrade guide](https://docs.cilium.io/en/stable/operations/upgrade/).
Confirm the API address, interfaces and pod CIDR in `apps/cilium/values.yaml`.
Advance the Cilium patch to **1.18.18**, then **1.19.12** in separate merges.
The Application preserves the original 1.18 compatibility setting. Check
all three nodes, DNS, Gateway routes and both LAN VIPs after each rollout.
Stop on any failure.

```bash
kubectl -n argocd get applications.argoproj.io cilium \
  -o 'custom-columns=CHART:.status.sync.revisions[0],SYNC:.status.sync.status,HEALTH:.status.health.status'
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

Verify the v1 TLSRoute and ReferenceGrant APIs are available. Remove the
Cilium patch for **1.20.6** and repeat the rollout and routing checks.

## Pi-hole

Back up the Pi-hole configuration and persistent data. Verify the
existing PVC and admin Secret, and confirm DNS works over UDP and TCP.
The rendered 2.39.0 chart keeps the same claim and services, and changes
the image from 2025.11.1 to 2026.11.0. Expect a DNS interruption during restart.

Remove the Pi-hole patch. After Argo CD has synced **2.39.0**, verify the rollout, PVC, blocklists,
local records and actual DNS answers from a LAN client.

```bash
kubectl -n argocd get applications.argoproj.io pihole \
  -o 'custom-columns=CHART:.status.sync.revisions[0],SYNC:.status.sync.status,HEALTH:.status.health.status'
kubectl -n apps rollout status deployment/pihole
kubectl -n apps get pvc pihole
dig @192.168.86.11 example.org
dig +tcp @192.168.86.11 example.org
```
