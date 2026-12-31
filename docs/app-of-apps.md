# Handing the existing cluster to Argo CD

This handover is complete on the home cluster. Once `cluster-root` is
active, use the [upgrade guide](chart-upgrades.md) and leave the adoption
overlay alone. For a new cluster, start with the
[installation guide](instructions-manually.md).

For another existing cluster, run once from a checkout of the merged
`main` branch. The root and all Git values sources read GitHub, so an
unpublished branch cannot supply the configuration.

## Before the handover

Restrict writes to `main` to trusted administrators and review changes to
Application projects, destinations, chart sources and values. The root can
change the controller that enforces its permissions. Keep independent
kubeconfig and SSH access in case the network or controller needs recovery.

Back up Longhorn volumes, Pi-hole data, sealing keys and the Argo CD and
Cilium credentials outside Git. Verify that the expected Secrets exist.

```bash
kubectl config current-context
helm list -A
kubectl -n argocd get applications
kubectl -n argocd get secret argocd-secret argocd-redis
kubectl -n kube-system get secret cilium-ca hubble-server-certs
kubectl -n apps get secret pihole-admin
kubectl kustomize argocd
```

Compare the rendered chart revisions with the live releases and Longhorn's
synced revision. Stop if they differ. The original handover used Cilium
1.18.5, Argo CD 9.2.3, Sealed Secrets 2.5.19, Pi-hole 2.35.0 and Longhorn
1.10.1. Several chart versions have since advanced.
Confirm that the existing three Applications match the rendered specs.

## Review the four Helm releases

The [adoption overlay](../bootstrap/adopt/kustomization.yaml) registers the
OCI repository and leaves automatic sync off for the four incoming releases.
Longhorn, OLED agent and Telegram bot keep their existing policies.

```bash
kubectl diff -k bootstrap/adopt
# After reviewing the diff (exit code 1 means differences):
kubectl apply -k bootstrap/adopt
kubectl -n argocd get applications
```

Check the **resource diff** for each incoming app in Argo CD. The kubectl
diff above covers only the Application definitions and repository Secret.
Resolve unexpected replacements, then sync one app at a time without prune
or force. Wait for Synced and Healthy before proceeding.

1. **Sealed Secrets** — confirm existing encrypted secrets still decrypt.
2. **Pi-hole** — check the existing PVC, DNS VIP and TCP/UDP queries.
3. **Cilium** — verify the agent and operator rollouts, node connectivity
   and Gateway routes. Cilium's `hubble-generate-certs` job renews the server
   certificate with the bootstrap `cilium-ca` on sync and every four months.
   Monitor the CA separately and plan its rotation before expiry.
4. **Argo CD** — expect a possible controller or server restart. Check the
   UI through the Gateway, Git access and reconciliation. The chart reuses
   the bootstrap credentials and leaves TLS termination to the Gateway.

Do not uninstall the Helm releases. Uninstalling can delete live resources.
Helm history stops tracking deployments after the handover.

## Enable the root

Apply the root only once the handover checks pass. It enables automatic
sync on the four reviewed children.

```bash
kubectl apply -f argocd/root.yaml
kubectl -n argocd get applications -w
```

Verify `cluster-root` and each of the seven children individually. The
root syncing confirms that the child definitions were applied. Workload
rollouts can still be in progress. Retire the adoption overlay from your
workflow once the root is active.

Use [Git for subsequent upgrades](chart-upgrades.md). The root, Cilium and
Argo CD have automatic pruning disabled. Review obsolete resources manually.
The other children retain their own pruning policies. For recovery, restore
network connectivity first, then the controller, using the last healthy
chart versions and preserved credentials before resuming reconciliation.
