# Upgrading the Raspberry Pi cluster

The [handover](app-of-apps.md) is complete. Use a maintenance window and
keep direct API and SSH access available. Finish and verify one component
before starting another. Check `kubectl config current-context` and
`kubectl -n argocd get applications`. Helm history is now stale.

| Component | Verified upgrades | Status |
| --- | --- | --- |
| Longhorn | 1.10.1 → 1.10.5 → 1.11.3 → 1.12.2 → 1.13.1 | Manager and volume engine match |
| Cilium | 1.18.5 → 1.18.18 | Waiting for kernel BTF before 1.19.12 and 1.20.6 |
| Pi-hole | 2.35.0 → 2.39.0 | DNS and persistent data verified |

## One step per merge

The root renders [argocd/kustomization.yaml](../argocd/kustomization.yaml).
The child files hold the chart targets. Only Cilium still has a patch.

1. Change one chart revision in `argocd/apps/`. For Cilium follow the
   [kernel checks and patch sequence](#cilium) below first.
2. Run `kubectl kustomize argocd`. Confirm only the intended chart advances.
   Merge into `main` and wait for the root and child to sync.
3. Check the child's synced revision and complete the checks below before
   merging another step. Multiple commits in one push can skip intermediate
   revisions. Never rely on Git history as an execution queue.

Keep Git references at `main`. Live patches and `helm upgrade`
can conflict with self-healing.

## Longhorn

**Do not apply the child manifest directly.** The Helm pre-upgrade job is
disabled for Argo CD. [Longhorn requires consecutive minor upgrades](https://longhorn.io/docs/1.13.1/deploy/upgrade/)
and does not support downgrading. Start with verified off-cluster backups
of all volumes. Confirm Kubernetes 1.34+ and healthy V1 volumes. If using V2,
review the [V2 prerequisites](https://longhorn.io/docs/1.13.1/deploy/upgrade/v2-instance-upgrade/) first.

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

**Keep the 1.18.18 patch in place.** On the Pi 5 kernel
`6.12.62+rpt-rpi-2712`, the 1.19.12 preflight passed and agents became
Ready, but the datapath failed with `no BTF found`. New pods timed out
during CNI setup. [PR #12](https://github.com/fedoteh/k8s-on-raspberry-pi/pull/12)
restored 1.18.18. The existing Gateway API bundle is unchanged.

Check [Cilium's kernel requirements](https://docs.cilium.io/en/stable/operations/system_requirements/)
on **every node** before retrying. The Raspberry Pi OS 6.18.65 packages for
`rpi-2712`, `rpi-v8` and `rpi-v8-rt` also use `CONFIG_DEBUG_INFO_NONE=y`.
Debian backports 7.3.8 has BTF and Pi 5 drivers, but the Raspberry Pi OS
firmware hooks skip generic ARM64 kernels and their initramfs.

```bash
uname -r
grep -x 'CONFIG_DEBUG_INFO_BTF=y' "/boot/config-$(uname -r)"
test -s /sys/kernel/btf/vmlinux && echo "Running kernel exposes BTF"
```

Before migrating kernels, verify a supported boot path and test recovery
to the previous kernel. Keep off-node backups of etcd, workloads and boot
files. Test one worker at a time, then the single control plane. Verify
NVMe, Ethernet, Wi-Fi, iSCSI, both storage replicas and pod networking
after each reboot. An OS watchdog alone cannot guarantee remote recovery.

Once every node passes, follow [Cilium's upgrade guide](https://docs.cilium.io/en/stable/operations/upgrade/).
Recheck supported patch versions, API address, interfaces and pod CIDR.
Keep `upgradeCompatibility` at the original 1.18. Run the preflight and
change only the Cilium patch value to **1.19.12** for the first merge.
After each rollout run the checks below and start a fresh pod on every
node to verify DNS and TCP connections to cluster Services. Verify both
LAN VIPs and Gateway routes before continuing.

```bash
kubectl -n argocd get applications.argoproj.io cilium \
  -o 'custom-columns=CHART:.status.sync.revisions[0],SYNC:.status.sync.status,HEALTH:.status.health.status'
kubectl -n kube-system rollout status ds/cilium
kubectl -n kube-system rollout status ds/cilium-envoy
kubectl -n kube-system rollout status deployment/cilium-operator
for pod in $(kubectl -n kube-system get pods -l k8s-app=cilium -o name); do
  kubectl -n kube-system exec "$pod" -c cilium-agent -- cilium-dbg status
  kubectl -n kube-system exec "$pod" -c cilium-agent -- cilium-health status --succinct
done
kubectl get nodes
kubectl -n gateway get gateway,httproute
kubectl get svc -A
```

Only after **1.19.12** passes, prepare the [Gateway API CRDs for Cilium 1.20](https://docs.cilium.io/en/stable/network/servicemesh/gateway-api/gateway-api/).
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
entire Cilium patch, including the empty `patches:` key, in a separate
merge for **1.20.6**. Repeat the rollout, fresh pod and routing checks.

## Pi-hole

Back up the Pi-hole configuration and persistent data. Verify the
existing PVC and admin Secret, and confirm DNS works over UDP and TCP.
The rendered 2.39.0 chart keeps the same claim and services, and changes
the image from 2025.11.1 to 2026.11.0. Expect a DNS interruption during restart.

After Argo CD syncs the selected version, verify the rollout, PVC, blocklists,
local records and actual DNS answers from a LAN client.

```bash
kubectl -n argocd get applications.argoproj.io pihole \
  -o 'custom-columns=CHART:.status.sync.revisions[0],SYNC:.status.sync.status,HEALTH:.status.health.status'
kubectl -n apps rollout status deployment/pihole
kubectl -n apps get pvc pihole
dig @192.168.86.11 example.org
dig +tcp @192.168.86.11 example.org
```
