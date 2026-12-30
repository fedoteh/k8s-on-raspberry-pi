Hi!

I want to certify CKA so this is my logbook for everything I've done so far. Some milestones I wanted to achieve:

- Three Raspberry Pi 5: 1 would be the master node, 2 workers
- Use Raspberry Pi OS as-is. Modify whatever is necessary at the kernel level or installed packages so kubeadm works
- Use non-deprecated (or soon to be deprecated) CNIs, e.g., Cilium
- Use Kubernetes v1.35 (currently just released)

## Helm and Argo CD

Follow the [installation guide](docs/instructions-manually.md) to bootstrap Cilium
and Argo CD with Helm. Argo CD then renders the charts pinned by `targetRevision`
in [argocd/apps](argocd/apps). Pi-hole and Longhorn read their values from
`main` on GitHub. Sealed Secrets uses the Bitnami chart defaults.

**Existing clusters:** follow the [staged chart upgrades](docs/chart-upgrades.md)
before applying these standalone Applications. Applying the final Longhorn
manifest directly to 1.10.1 would skip required releases. Argo CD picks up
changes to referenced values files on `main` automatically.

### Existing Helm releases

Before handing over Pi-hole and Sealed Secrets, back up Pi-hole data and the
controller's sealing keys. Keep both Helm releases installed. Running
`helm uninstall` would delete resources that Argo CD needs.

Register the public OCI repository, then create each new Application at its
installed chart version with automatic sync temporarily removed. Run from
the repository root after confirming the installed versions with `helm list -A`.

```bash
kubectl apply -f argocd/repositories/bitnamicharts.yaml
kubectl patch --local -f argocd/apps/sealed-secrets.yaml --type=merge \
  -p '{"spec":{"syncPolicy":{"automated":null}}}' -o yaml | kubectl create -f -
kubectl patch --local -f argocd/apps/pihole.yaml --type=json \
  -p '[{"op":"remove","path":"/spec/syncPolicy/automated"},{"op":"replace","path":"/spec/sources/0/targetRevision","value":"2.35.0"}]' \
  -o yaml | kubectl create -f -
```

Review each diff in Argo CD. Check the Pi-hole PVC, service addresses, and
Sealed Secrets controller and CRD. Resolve unexpected replacements before
syncing. Sync each app manually and verify DNS and secret decryption. Once
healthy, enable automatic sync for Sealed Secrets. Keep Pi-hole on 2.35.0
until the [Pi-hole upgrade](docs/chart-upgrades.md#pi-hole).

```bash
kubectl apply -f argocd/apps/sealed-secrets.yaml
```

Manage these resources through Argo CD from then on. Helm release history
remains in the cluster and will no longer reflect subsequent changes.
