# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/varunraokadaparthi/argocd.git
# cd into the cloned directory
git checkout 5b7aadf772ad09ac0e36a42d80af29f18bf79248
kustomize build ./apps/whoami/overlays/stage
```
