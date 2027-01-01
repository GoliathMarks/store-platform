# store-platform

The clusters and shared tooling that services run on.

- `clusters/`: one file per environment. Only dev exists so far.
- `argocd/install/`: Argo CD, pinned to an exact release.
- `argocd/apps/<environment>/`: which folders of `store-deploy` Argo CD watches.

## Set up dev

    kind create cluster --config clusters/dev.yaml
    kubectl config use-context kind-store-dev
    kubectl apply --server-side --force-conflicts -k argocd/install
    kubectl -n argocd wait --for=condition=Available deployment --all --timeout=300s
    kubectl -n argocd rollout status statefulset/argocd-application-controller --timeout=300s
    kubectl apply -f argocd/apps/dev
