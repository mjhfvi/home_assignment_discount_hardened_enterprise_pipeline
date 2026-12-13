# Sealed Secrets

[Source:](https://oneuptime.com/blog/post/2026-01-17-helm-sealed-secrets-management/view)
[Source:](https://github.com/bitnami/sealed-secrets#helm-chart)

## Install the kubeseal CLI

```bash
wget https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.24.4/kubeseal-0.24.4-linux-amd64.tar.gz
tar -xvzf kubeseal-0.24.4-linux-amd64.tar.gz
sudo install kubeseal /usr/local/bin/
```

## Apply Helm Chart

```bash
helmfile apply
```

## Set environment variables for 'kubeseal'

```bash
export SEALED_SECRETS_CONTROLLER_NAME=sealed-secrets-controller
export SEALED_SECRETS_CONTROLLER_NAMESPACE=sealed-secrets
```

## Sealed Secret Setup

### Seal it with Kubeseal

```bash
kubeseal --controller-namespace=sealed-secrets --controller-name=sealed-secrets-controller --format=yaml < example-credentials-original.yaml > example-credentials-sealed.yaml
```

### Apply the Secret file

```bash
kubectl --namespace=sealed-secrets apply -f example-credentials-sealed.yaml
```

### Check if Secret Available

```bash
kubectl --namespace=sealed-secrets get secrets
```

### Get Secret Information

```bash
kubectl --namespace=sealed-secrets get secret credentials -o yaml
kubectl --namespace=sealed-secrets get secret credentials -o json | jq ".data | map_values(@base64d)"

kubectl --namespace=sealed-secrets get secret credentials -o jsonpath='{.data.user-password}' | base64 -d
kubectl --namespace=sealed-secrets get secret credentials -o jsonpath='{.data.postgres-password}' | base64 -d
```

## Encrypt an Existing Secret File

```bash
kubeseal --cert pub-cert.pem --format yaml < example-credentials-original.yaml > example-credentials-encrypt.yaml
```

## Decrypt an Existing Secret

```bash
kubeseal --recovery-unseal --recovery-private-key example-unseal-master-key-backup.yaml < example-credentials-sealed.yaml --format=yaml > example-unsealed-secret.yaml
```

Use Base64 Decode to show the secret

## Disaster Recovery

### Retrieves the Public Encryption Certificate from the Sealed Secrets controller

```bash
kubeseal --fetch-cert --controller-namespace=sealed-secrets --controller-name=sealed-secrets-controller > pub-cert.pem
```

### Re-encrypting sealed-secret files when keys change (rotated)

```bash
kubeseal --controller-namespace=sealed-secrets --controller-name=sealed-secrets-controller --re-encrypt -o yaml < example-credentials-original.yaml > new-example-credentials-original.yaml
```

### Re-encryption (advanced)

```bash
kubeseal --re-encrypt <my_sealed_secret.json > re-encrypt.json && mv re-encrypt.json my_sealed_secret.json
```

### Backup the Controller’s Private Key to Support Recovery in Disaster Recovery

Save Master Key for Restoring the sealed-secrets-controller, and restart the controller

```bash
kubectl --namespace=sealed-secrets get secret -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > unseal-master-key-backup.yaml
kubectl --namespace=sealed-secrets rollout restart deployment sealed-secrets-controller -n kube-system
```

Apply Master key to new Controller

```bash
kubectl --namespace=sealed-secrets apply -f sealed-secrets-keys.yaml
```

Verify the new controller

```bash
kubectl --namespace=sealed-secrets get secret -l sealedsecrets.bitnami.com/sealed-secrets-key
```

## Annotations

```bash
sealedsecrets.bitnami.com/managed: "true" to make a kubernetes secret be managed by Bitnami SS controller
sealedsecrets.bitnami.com/namespace-wide: "true" to make the scope to namespace-wide
sealedsecrets.bitnami.com/cluster-wide: "true" to make the scope to cluster-wide
```
