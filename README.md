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

> Token e `my-super-secret-token` diye sign in koro.
<img width="795" height="850" alt="image" src="https://github.com/user-attachments/assets/e72cfe91-0d2d-407a-b5c7-33e751532aac" />

---
> click koro---> secret ---> Create secret
<img width="1193" height="334" alt="image" src="https://github.com/user-attachments/assets/a187c984-8404-454e-8c10-51ffc3c79aff" />

> path daw--->
<img width="1145" height="111" alt="image" src="https://github.com/user-attachments/assets/6260e32c-41fa-457b-9f06-d473bf16cfa2" />

> Secret data er 1st field e daw---> DATABASE_URL ---> 2nd field e eccha moto password daw--->click koro: Add and Save button 
<img width="1138" height="295" alt="image" src="https://github.com/user-attachments/assets/c09add0f-db32-4dfe-873d-840ddc5ab4bc" />

<img width="1265" height="742" alt="image" src="https://github.com/user-attachments/assets/45f05e3f-1cd2-4264-a70d-44c6210db71d" />

---

####
```bash
npx create-nx-workspace@latest vault-demo-app
```
```bash
npm i -D @nx/nest
```
```bash
npx nx g @nx/nest:app api-app
```
```bash
npm i node-vault
```
```bash
code .
```
---


#### file banaw `api-app/src/app/vault.service.ts`
```ts
import { Injectable, OnModuleInit } from "@nestjs/common";
import Vault from 'node-vault';

@Injectable()
export class VaultService implements OnModuleInit{
    private readonly vault: any;
    private dbSecret: string = '';

    constructor(){
        this.vault = Vault({
            apiVersion: 'v1',
            endpoint: 'http://localhost:8200/',
            token: 'my-super-secret-token'
        })
    }
    async onModuleInit(){
        try {
            const response: any = await this.vault.read('secret/data/secret/data/config')

            if(response?.data?.data){
                this.dbSecret = response.data.data.DATABASE_URL;
                console.log('Secrets fetched Successfully!!!')
            }else{
                console.warn('Vault resposnse structure didt not match')
            }
        } catch (error: any) {
            console.error('Failed to fetched secrets')
        }
    }
    getDatabaseUrl(): string{
        return this.dbSecret
    }
}
```
---

#### `app.module.ts`
```ts
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
// import { AppService } from './app.service';
import { VaultService } from './vault.service';

@Module({
  imports: [],
  controllers: [AppController],
  providers: [VaultService],
})
export class AppModule {}
```
---


#### `app.controller.ts`
```ts
import { Controller, Get } from '@nestjs/common';
// import { AppService } from './app.service';
import { VaultService } from './vault.service';

@Controller()
export class AppController {
  constructor(private readonly vaultService: VaultService) {}

  @Get('db-config')
  getData() {
    return {
      message: 'Reading dynamically from hashicorp vault at runtime',
      dbUrl: this.vaultService.getDatabaseUrl()
    };
  }
}
```
---

####
```bash
npx nx serve api-app
```
<img width="772" height="150" alt="image" src="https://github.com/user-attachments/assets/209cc5ec-a062-4216-8c95-ea2f62595153" />

```bash
http://localhost:3000/api/db-config
```
<img width="622" height="350" alt="image" src="https://github.com/user-attachments/assets/29d13297-221d-4517-878c-f4fed24e510c" />

---
