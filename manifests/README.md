# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/varunraokadaparthi/argocd.git
# cd into the cloned directory
git checkout d64903729eec22e003c5508286597cf5be7bfb00
kustomize build ./apps/whoami/overlays/int
```
