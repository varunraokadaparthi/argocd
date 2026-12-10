# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/varunraokadaparthi/argocd.git
# cd into the cloned directory
git checkout e8093e9a9914a79a27d275f6f77c76df6faae2ab
kustomize build ./apps/whoami/overlays/stage
```
