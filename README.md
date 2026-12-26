# HashiCorp Vault

####
```bash
docker run -d --name vault-dev \
  -p 8200:8200 \
  -e 'VAULT_DEV_ROOT_TOKEN_ID=my-super-secret-token' \
  -e 'VAULT_DEV_LISTEN_ADDRESS=0.0.0.0:8200' \
  hashicorp/vault
```
---

#### browser e nicher link paste kore click koro
```bash
http://localhost:8200/ui/vault/auth
```
---
