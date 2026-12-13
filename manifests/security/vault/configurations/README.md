# Vault

[Source:](https://oneuptime.com/blog/post/2026-02-20-vault-secrets-kubernetes/view)

<details>
<summary> Install Vault CLI</summary>
```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vault
```

</details>

## Install Vault Helm

```bash
helm repo add hashicorp https://helm.releases.hashicorp.com
helm install vault hashicorp/vault --version 0.4.0
```

## Vault Configuration

**`Guide Build for 'default' Namespace, See More Options at the End of the Doc`**

### Initialization Vault

Initialization and Get Unseal/Token Values: *`unseal_keys_b64`*, *`unseal_keys_hex`*, *`root_token`*

```bash
kubectl --namespace security exec -it vault-0 -- vault operator init \
  -key-shares=1 \
  -key-threshold=1 \
  -format=json > vault-keys.json
```

#### Unseal Vault

```bash
kubectl --namespace security exec -it vault-0 -- vault operator unseal ${unseal_keys_hex}
```

#### login to Vault

```bash
kubectl --namespace security exec -it vault-0 -- vault login ${root_token}
```

### Enable Engines

Enable Auth Engine 'Kubernetes', customize and replace the path and description to keep it more organize

```bash
kubectl --namespace security exec -it vault-0 -- vault auth enable -description="Custom Kubernetes Authorization Engine" -path=kubernetes kubernetes
```

Enable Secret Engine 'Key/Value', customize and replace the path and description to keep it more organize

```bash
kubectl --namespace security exec -it vault-0 -- vault secrets enable -description="Custom K/V Secrets Engine for Kubernetes" -path=secret kv-v2
```

Add Secrets to kv Engine

```bash
kubectl --namespace security exec -it vault-0 -- vault kv put secret/app/database username="app_user" password="s3cur3-p@ssw0rd" host="postgres.production.svc" port="5432"
```

Validation:

```bash
kubectl --namespace security exec -it vault-0 -- vault auth list
kubectl --namespace security exec -it vault-0 -- vault secrets list
kubectl --namespace security exec -it vault-0 -- vault read secret/data/app/database
```

### Create Read Only Role for Application Access

```bash
kubectl --namespace security exec -it vault-0 -- sh -c 'vault policy write database-read-policy - <<EOF
# Grants read-only access to the application database secret path.
path "secret/data/app/database" {
   capabilities = ["read", "list"]
}
EOF'
```

### Create Role for Application

```bash
kubectl --namespace security exec -it vault-0 -- vault write auth/kubernetes/role/database-role \
  bound_service_account_names=vault-serviceaccount-database \
  bound_service_account_namespaces='security' \
  policies=database-read-policy  \
  ttl=24h
```

#### Multiple Namespaces

add namespace value for 'bound_service_account_namespaces' role
use '*' for access from all namespaces
or selective '<namespace-1>, <namespace-2>'

<details>
<summary>Example for Multiple Service Accounts and Namespaces</summary>

```bash
kubectl --namespace security exec -it vault-0 -- vault write auth/kubernetes/role/<role-name> \
   bound_service_account_names=<service-name-1>, <service-name-2> \
   bound_service_account_namespaces='<namespace-1>, <namespace-2>' OR "*"\
   policies=<policy-name> \
   ttl=1h
```

</details>

Validation:

```bash
kubectl --namespace security exec -it vault-0 -- vault policy list
kubectl --namespace security exec -it vault-0 -- vault policy read database-read-policy
```

### Configure Kubernetes Auth

```bash
kubectl --namespace security exec -it vault-0 -- vault write auth/kubernetes/config kubernetes_host="https://kubernetes.default.svc:443"
```

Validation:

```bash
kubectl --namespace security exec -it vault-0 -- vault read auth/kubernetes/config
```

#### Logout from Vault

```bash
kubectl exec -it vault-0 -- vault logout
```

## Kubernetes Configuration

### Create ServiceAccount

```bash
kubectl --namespace security create serviceaccount vault-serviceaccount-database && kubectl --namespace security label serviceaccount vault-serviceaccount-database app=read-vault-secret env=testing
```

OR Add 'ServiceAccount' with File

```bash
kubectl --namespace security --filename vault-service-account.yaml apply
```

Validation:

```bash
kubectl --namespace security describe serviceaccounts vault-serviceaccount-database
```

#### Multiple Namespaces ServiceAccount

change '--namespace' command flag, "kubectl --namespace 'CHANGE_ME' create serviceaccount vault-serviceaccount-database"

### Create ClusterRoleBinding for Vault Access

```bash
kubectl --namespace security create clusterrolebinding vault-tokenreview-binding --clusterrole=system:auth-delegator --serviceaccount=vault:vault
```

OR Add Application with File

```bash
kubectl --namespace security --filename vault-inject-secrets-rbac.yaml apply
```

Validation:

```bash
kubectl --namespace security get clusterrolebindings.rbac.authorization.k8s.io vault-tokenreview-binding
```

#### Multiple Namespaces ClusterRoleBinding

change '--namespace' command flag, "kubectl --namespace 'CHANGE_ME' create clusterrolebinding vault-tokenreview-binding --clusterrole=system:auth-delegator --serviceaccount=vault:vault"

### Add Annotations for Vault Secrets

Using Secrets with Annotations in a ConfigMap Example [Source](https://developer.hashicorp.com/vault/docs/deploy/kubernetes/injector)

```bash
    metadata:
      annotations:
        vault.hashicorp.com/agent-inject: "true"
        vault.hashicorp.com/agent-inject-status: "update"
        vault.hashicorp.com/template-static-secret-render-interval: "5m"
        vault.hashicorp.com/role: "database-role"
        vault.hashicorp.com/agent-inject-secret-database-config.txt: "secret/data/app/database"
        vault.hashicorp.com/agent-inject-template-database-config.txt: |
          {{- with secret "secret/data/app/database" -}}
          postgresql://{{ .Data.data.username }}:{{ .Data.data.password }}@postgres:5432/wizard
          {{- end -}}
    spec:
      serviceAccountName: vault-serviceaccount-database
```

<details>
<summary> Annotations Value Mapping to Manifests </summary>

```txt
value: spec.serviceAccountName => "kubectl create serviceaccount vault-serviceaccount-database"
value: metadata.annotations.vault.hashicorp.com/role => "database-role" (only role name from 'vault write auth/kubernetes/role/database-role')
value: metadata.annotations.vault.hashicorp.com/agent-inject-secret-<custom-name> => "secret/data/app/database" ('path' value from 'vault policy write database-read-policy')

value: bound_service_account_namespaces => "namespace the 'vault agent-inject' pod is working in"
value: bound_service_account_names => "kubectl create serviceaccount vault-serviceaccount-database"

value: policies => "policy name from 'vault policy write policy-read-database'"
```

</details>

<details>
<summary> Add Example Application </summary>

```bash
kubectl --namespace security --filename example-application-inject-secrets.yaml apply
```

Application Values Validation:

```bash
kubectl --namespace security exec $(kubectl --namespace security get pod -l app=example-application-inject-secrets -o jsonpath="{.items[0].metadata.name}") --container orgchart -- ls /vault/secrets
kubectl --namespace security exec $(kubectl --namespace security get pod -l app=example-application-inject-secrets -o jsonpath="{.items[0].metadata.name}") --container orgchart -- cat /vault/secrets/database-config.txt
```

Cleanup

```bash
kubectl --namespace security --filename example-application-inject-secrets.yaml delete
```

</details>

## Uninstall Vault

### Remove Auths in Vault

Make Sure to Include the '/' at the end of path

```bash
kubectl --namespace security exec -it vault-0 -- vault auth list
kubectl --namespace security exec -it vault-0 -- vault auth disable <auth_path/>
```

### Remove Secrets in Vault

```bash
kubectl --namespace security exec -it vault-0 -- vault secrets list
kubectl --namespace security exec -it vault-0 -- vault secrets disable <secrets_path/>
```

### Remove Policy in Vault

```bash
kubectl --namespace security exec -it vault-0 -- vault policy list
kubectl --namespace security exec -it vault-0 -- vault policy read <policy_name>
kubectl --namespace security exec -it vault-0 -- vault policy delete <policy_name>
```

### Remove K/V from Auth in Vault

```bash
kubectl --namespace security exec -it vault-0 -- vault auth list
kubectl --namespace security exec -it vault-0 -- vault policy list

kubectl --namespace security exec -it vault-0 -- vault list <auth_path>/role
kubectl --namespace security exec -it vault-0 -- vault kv list <auth_path>/role/
kubectl --namespace security exec -it vault-0 -- vault kv get <auth_path>/role/<policy_name>
kubectl --namespace security exec -it vault-0 -- vault kv delete <auth_path>/role/<policy_name>
```

### Remove Role in Vault

```bash
kubectl --namespace security exec -it vault-0 -- vault delete <path>
```

### Remove ClusterRoleBindings in Kubernetes

```bash
kubectl --namespace security delete clusterrolebindings.rbac.authorization.k8s.io vault-tokenreview-binding
```

### Remove ServiceAccount in Kubernetes

```bash
kubectl --namespace security delete serviceaccount vault-serviceaccount-database
```

### Remove Application in Kubernetes

```bash
kubectl --namespace security --filename example-application-inject-secrets.yaml delete
kubectl --namespace security --namespace security delete pvc data-vault-0
```

## Troubleshooting

### Get Environment Variables from the Pod Examples

```bash
kubectl --namespace security exec -it vault-0 -- sh -c 'echo $KUBERNETES_PORT_443_TCP_ADDR'
kubectl --namespace security get deployment vault-0 -o yaml | grep -A 2 KUBERNETES_PORT_443_TCP_ADDR
kubectl --namespace security get deployment -l app.kubernetes.io/instance=vault -o yaml | grep -A 2 KUBERNETES_PORT_443_TCP_ADDR
```

### Read Role (Use Full Path of Secret Engine, Show Values Under a Secret Engine)

```bash
kubectl --namespace security exec -it vault-0 -- vault read auth/database/role/role-database
```

### Get kubernetes url to Variable

```bash
kubectl --namespace security get svc kubernetes --namespace default -o jsonpath='{.spec.clusterIP}'

```

### Get 'ca.crt' information

```bash
kubectl --namespace security get configmap kube-root-ca.crt -o jsonpath='{.data.ca\.crt}'
```

**error**: '* namespace not authorized' \
**fix**: check namespace value in bound_service_account_namespaces

---

<!--
https://cloudthrill.ca/hashicorp-vault-for-dummies-k8s-auth-setup-in-an-external-vault
[serviceaccount-jwt](https://psaggu.com/2025/12/19/k8s-serviceaccount-jwt.html)

kubectl get deployment --namespace security -l app.kubernetes.io/instance=vault -o yaml | grep -A 2 AGENT_INJECT_VAULT_ADDR

kubectl exec --namespace security vault-0 -- cat /var/run/secrets/kubernetes.io/serviceaccount/token

kubectl exec --namespace security vault-0 -- vault read -format=json kubernetes/config | jq '.data'
vault list -format=json kubernetes/roles

First, export the values as environment variables.

```bash
export SA_TOKEN=$(kubectl get secret vault-sa-secret -n vault-auth -o jsonpath="{.data.token}" | base64 --decode)
export KUBERNETES_CA=$(kubectl get secret vault-sa-secret -n vault-auth -o jsonpath="{.data['ca\.crt']}" | base64 --decode)
export KUBERNETES_URL=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
```

Then, configure the Kubernetes authentication method.

``` bash
vault write -namespace="admin/tenant-1" auth/kubernetes/config \
  use_annotations_as_alias_metadata=true \
  token_reviewer_jwt="${SA_TOKEN}" \
  kubernetes_host="${KUBERNETES_URL}" \
  kubernetes_ca_cert="${KUBERNETES_CA}"

Create Kubernetes Authentication in Vault

```bash
kubectl exec --namespace security vault-0 -- vault write auth/kubernetes-auth/config \
   token_reviewer_jwt="$KUBERNETES_TOKEN_JWT" \
   kubernetes_host=https://${KUBERNETES_PORT_443_TCP_ADDR}:443 \
   kubernetes_ca_cert=KUBERNETES_CA_CRT
```

## Configure Kubernetes in Vault

```bash
kubectl create token vault-serviceaccount --namespace tools --duration=1h
```

testing token generating a token via kubectl:

```bash
kubectl create token vault-serviceaccount --namespace security | cut -d '.' -f2 | base64 -d | jq .
```

```bash
kubectl exec --namespace security vault-0 -- cat /var/run/secrets/kubernetes.io/serviceaccount/token | cut -d '.' -f2 | base64 -d | jq . 2>/dev/null; echo
``` -->
