# Custom Github Runner

## Create 'token' with permissions

under your account profile, 'Developer Settings' create 'fine-grained tokens' with permissions:

```env
Repository permissions
 Read access to actions and metadata
 Read and Write access to administration
```

## Run Helm

```bash
helm install arc --namespace git --create-namespace oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller

helm upgrade --install arc-runner-set oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set --namespace git -f values.yaml
```

## Helmfile

install manually, first install 'gha-runner-scale-set-controller' and then install 'gha-runner-scale-set'
