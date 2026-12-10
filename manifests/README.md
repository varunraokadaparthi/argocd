# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/varunraokadaparthi/argocd.git
# cd into the cloned directory
git checkout 31c952f9407b6413a6265c39e24257586512e2de
kustomize build ./apps/whoami/overlays/stage
```
