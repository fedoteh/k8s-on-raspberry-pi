Hi!

I want to certify CKA so this is my logbook for everything I've done so far. Some milestones I wanted to achieve:

- Three Raspberry Pi 5: 1 would be the master node, 2 workers
- Use Raspberry Pi OS as-is. Modify whatever is necessary at the kernel level or installed packages so kubeadm works
- Use non-deprecated (or soon to be deprecated) CNIs, e.g., Cilium
- Use Kubernetes v1.35 (currently just released)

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

**Existing cluster:** follow the [one-time handover](docs/app-of-apps.md)
after merging. Run `kubectl kustomize argocd` to see the effective versions.
Temporary patches hold Longhorn, Cilium and Pi-hole at the installed releases
until each [upgrade step](docs/chart-upgrades.md) is merged. Applying files
directly from `argocd/apps/` bypasses those patches.

Once the root is active, merge reviewed changes to `main` to deploy them.
Register new child manifests in the resource list. The root itself is outside
that list, so changes to `argocd/root.yaml` need a separate apply.
