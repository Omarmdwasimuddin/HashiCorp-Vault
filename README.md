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
<img width="793" height="848" alt="image" src="https://github.com/user-attachments/assets/3b49c0f4-ddba-49fd-b320-3ba502e621ba" />

---

