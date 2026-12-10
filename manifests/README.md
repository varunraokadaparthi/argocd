# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/varunraokadaparthi/argocd.git
# cd into the cloned directory
git checkout 62aba0b4b61ebcf977851b6336219a12075002d6
kustomize build ./apps/whoami/overlays/stage
```
