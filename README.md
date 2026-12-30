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

These are standalone Applications. After merging a chart version change, apply
the updated Application manifest to register the new revision. Argo CD picks
up changes to referenced values files on `main` automatically.

### Existing Helm releases

Before handing over Pi-hole and Sealed Secrets, back up Pi-hole data and the
controller's sealing keys. Keep both Helm releases installed. Running
`helm uninstall` would delete resources that Argo CD needs.

Register the public OCI repository, then create each new Application with
automatic sync temporarily removed. Run from the repository root.

```bash
kubectl apply -f argocd/repositories/bitnamicharts.yaml
for app in sealed-secrets pihole; do
  kubectl patch --local -f "argocd/apps/$app.yaml" --type=merge \
    -p '{"spec":{"syncPolicy":{"automated":null}}}' -o yaml | kubectl create -f -
done
```

Review each diff in Argo CD. Check the Pi-hole PVC, service addresses, and
Sealed Secrets controller and CRD. Resolve unexpected replacements before
syncing. Sync each app manually and verify DNS and secret decryption. Once
healthy, enable automatic sync by applying the original manifests.

```bash
kubectl apply -f argocd/apps/sealed-secrets.yaml
kubectl apply -f argocd/apps/pihole.yaml
```

Manage these resources through Argo CD from then on. Helm release history
remains in the cluster and will no longer reflect subsequent changes.
