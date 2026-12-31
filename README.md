Hi!

I want to certify CKA so this is my logbook for everything I've done so far. Some milestones I wanted to achieve:

- Three Raspberry Pi 5: 1 would be the master node, 2 workers
- Use Raspberry Pi OS as-is. Modify whatever is necessary at the kernel level or installed packages so kubeadm works
- Use non-deprecated (or soon to be deprecated) CNIs, e.g., Cilium
- Run Kubernetes v1.36.8 with kubeadm on Raspberry Pi OS

## App of Apps

On a [new cluster](docs/instructions-manually.md), Helm starts Cilium so pods
can reach the network, then starts Argo CD so it can read Git. After this
one-time bootstrap, Argo CD manages both charts alongside the other apps.

[`cluster-root`](argocd/root.yaml) watches [argocd/kustomization.yaml](argocd/kustomization.yaml)
on `main`. It manages the Bitnami repository registration and seven Applications.

| Children | Source |
| --- | --- |
| Cilium, Argo CD, Longhorn, Pi-hole | Helm charts and values from `apps/` |
| Sealed Secrets | Bitnami OCI chart |
| OLED agent, Telegram bot | Production Kustomize overlays |

This cluster has completed the [one-time handover](docs/app-of-apps.md).
Run `kubectl kustomize argocd` to see the effective versions. Longhorn and
Pi-hole use their child chart versions. **Cilium stays at 1.18.18** until
every Pi meets the [kernel requirements](docs/chart-upgrades.md#cilium).
Applying `argocd/apps/cilium.yaml` directly bypasses the pin and skips a minor release.

Once the root is active, merge reviewed changes to `main` to deploy them.
Register new child manifests in the resource list. The root itself is outside
that list, so changes to `argocd/root.yaml` need a separate apply.
