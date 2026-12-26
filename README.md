# HashiCorp Vault + NestJS (Nx)

এই গাইডে আমরা Docker দিয়ে Vault চালাবো, UI থেকে একটি secret (`DATABASE_URL`) save করবো, তারপর NestJS app চালু হওয়ার সময় সেটি Vault থেকে পড়ে আনবো।

---

## ১. পুরো ব্যাপারটা এক নজরে

```text
১. তুমি ──UI──> Vault-এ DATABASE_URL save করো
২. NestJS চালু হয় ──token──> Vault থেকে secret চায়
৩. Vault ──secret──> NestJS memory-তে রেখে দেয়
৪. Browser ──GET /api/db-config──> NestJS value দেখায় (শুধু demo)
```

| শব্দ | সহজ অর্থ |
|---|---|
| **Vault** | Password, API key, database URL রাখার নিরাপদ সিন্দুক |
| **Secret** | যে গোপন তথ্য রাখা হয় |
| **Token** | Vault-এ ঢোকার চাবি |
| **KV engine** | key-value আকারে secret রাখার ব্যবস্থা |
| **Dev mode** | শেখার জন্য সহজ mode, production-এর জন্য নয় |

---

## ২. Docker দিয়ে Vault চালানো

```bash
docker run -d --name vault-dev \
  -p 127.0.0.1:8200:8200 \
  -e 'VAULT_DEV_ROOT_TOKEN_ID=my-super-secret-token' \
  -e 'VAULT_DEV_LISTEN_ADDRESS=0.0.0.0:8200' \
  hashicorp/vault
```

| অংশ | কাজ |
|---|---|
| `-d` | Background-এ চলে |
| `-p 127.0.0.1:8200:8200` | শুধু নিজের machine থেকে access করা যায় |
| `VAULT_DEV_ROOT_TOKEN_ID` | Login করার token |
| `VAULT_DEV_LISTEN_ADDRESS` | Container-এর ভেতরে Vault কোন address-এ শুনবে |

> ⚠️ Dev mode-এ সব data **memory-তে** থাকে। Container restart করলে secret মুছে যাবে, আবার create করতে হবে।

---

## ৩. Vault UI-তে login

Browser-এ যাও:

```text
http://localhost:8200/ui/vault/auth
```

<img width="793" height="848" alt="Vault login page" src="https://github.com/user-attachments/assets/3b49c0f4-ddba-49fd-b320-3ba502e621ba" />

**Token** field-এ `my-super-secret-token` দিয়ে sign in করো।

<img width="795" height="850" alt="Token দিয়ে sign in" src="https://github.com/user-attachments/assets/e72cfe91-0d2d-407a-b5c7-33e751532aac" />

---

## ৪. Secret তৈরি করা

**ধাপ ১:** `secret` engine-এ ঢুকে **Create secret** click করো।

<img width="1193" height="334" alt="Create secret" src="https://github.com/user-attachments/assets/a187c984-8404-454e-8c10-51ffc3c79aff" />

**ধাপ ২:** Path দাও:

```text
secret/data/config
```

<img width="1145" height="111" alt="Secret path" src="https://github.com/user-attachments/assets/6260e32c-41fa-457b-9f06-d473bf16cfa2" />

**ধাপ ৩:** Secret data-র প্রথম field-এ `DATABASE_URL`, দ্বিতীয় field-এ যেকোনো একটি demo URL দাও। তারপর **Add** ও **Save** click করো।

<img width="1138" height="295" alt="Secret data" src="https://github.com/user-attachments/assets/c09add0f-db32-4dfe-873d-840ddc5ab4bc" />

<img width="1265" height="742" alt="Save করা secret" src="https://github.com/user-attachments/assets/45f05e3f-1cd2-4264-a70d-44c6210db71d" />

### Path নিয়ে গুরুত্বপূর্ণ কথা

KV version 2-তে API দিয়ে পড়ার সময় Vault-এর path এভাবে তৈরি হয়:

```text
<engine নাম>/data/<UI-তে দেওয়া path>
   secret   /data/ secret/data/config
```

তাই code-এ `secret/data/secret/data/config` লেখা হয়েছে। UI-তে শুধু `config` দিলে code-এ হতো `secret/data/config`, যা বেশি পরিষ্কার।

---

## ৫. Nx Project তৈরি

```bash
npx create-nx-workspace@latest vault-demo-app
cd vault-demo-app
npm i -D @nx/nest
npx nx g @nx/nest:app api-app
npm i node-vault
code .
```

---

## ৬. Vault Service

**File:** `api-app/src/app/vault.service.ts`

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import Vault from 'node-vault';

@Injectable()
export class VaultService implements OnModuleInit {
  private readonly vault: any;
  private dbSecret = '';

  constructor() {
    this.vault = Vault({
      apiVersion: 'v1',
      endpoint: 'http://localhost:8200',
      token: 'my-super-secret-token', // শুধু demo-র জন্য
    });
  }

  async onModuleInit() {
    try {
      const response: any = await this.vault.read(
        'secret/data/secret/data/config',
      );

      if (response?.data?.data) {
        this.dbSecret = response.data.data.DATABASE_URL;
        console.log('Secrets fetched successfully!');
      } else {
        console.warn("Vault response structure didn't match");
      }
    } catch (error: any) {
      console.error('Failed to fetch secrets:', error.message);
    }
  }

  getDatabaseUrl(): string {
    return this.dbSecret;
  }
}
```

| অংশ | কাজ |
|---|---|
| `Vault({...})` | Vault-এর সাথে connection তৈরি করে |
| `onModuleInit()` | App চালু হওয়ার সময় একবার চলে |
| `this.vault.read(...)` | Secret পড়ে আনে |
| `response.data.data` | KV v2-তে আসল value দুই স্তর `data`-র ভেতরে থাকে |
| `getDatabaseUrl()` | Memory-তে রাখা value ফেরত দেয় |

---

## ৭. Module ও Controller

**File:** `api-app/src/app/app.module.ts`

```ts
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { VaultService } from './vault.service';

@Module({
  imports: [],
  controllers: [AppController],
  providers: [VaultService],
})
export class AppModule {}
```

**File:** `api-app/src/app/app.controller.ts`

```ts
import { Controller, Get } from '@nestjs/common';
import { VaultService } from './vault.service';

@Controller()
export class AppController {
  constructor(private readonly vaultService: VaultService) {}

  @Get('db-config')
  getData() {
    return {
      message: 'Reading dynamically from hashicorp vault at runtime',
      dbUrl: this.vaultService.getDatabaseUrl(),
    };
  }
}
```

> Generator-এর বানানো test file পুরোনো `AppService` ব্যবহার করলে fail করবে। সেগুলো update বা remove করো।

---

## ৮. Run ও Test

```bash
npx nx serve api-app
```

<img width="772" height="150" alt="Terminal output" src="https://github.com/user-attachments/assets/209cc5ec-a062-4216-8c95-ea2f62595153" />

Browser-এ যাও:

```text
http://localhost:3000/api/db-config
```

<img width="622" height="350" alt="API response" src="https://github.com/user-attachments/assets/29d13297-221d-4517-878c-f4fed24e510c" />

`dbUrl`-এ Vault-এ রাখা value দেখালে সব ঠিক আছে। ✅

> App চালুর পর Vault-এ value বদলালে app সেটি সাথে সাথে পাবে না। App restart করতে হবে।

---

## ৯. সমস্যা হলে

| সমস্যা | কী দেখবে |
|---|---|
| `Failed to fetch secrets` | Vault চালু আছে কিনা (`docker ps`), token ঠিক কিনা |
| Error-এ `404` | UI-র path আর code-এর path মিলছে কিনা |
| `permission denied` | Token ভুল |
| `dbUrl` খালি | Key-র নাম ঠিক `DATABASE_URL` কিনা |

বন্ধ করতে: `docker stop vault-dev`। আবার চালু করতে `docker start vault-dev`, তবে secret নতুন করে create করতে হবে।

---

## ১০. Production-এ যা অবশ্যই বদলাবে

- **Secret কখনো API response-এ পাঠাবে না।** `db-config` route শুধু শেখার জন্য।
- **Token code-এ লিখবে না।** Environment variable থেকে নাও:

```ts
this.vault = Vault({
  apiVersion: 'v1',
  endpoint: process.env.VAULT_ADDR,
  token: process.env.VAULT_TOKEN,
});
```

- **Root token ব্যবহার করবে না।** সীমিত policy-র token বা **AppRole** ব্যবহার করো।
- **Dev mode নয়।** Persistent storage, TLS ও unseal সহ Vault চালাও।
- **Secret না পেলে app বন্ধ হওয়া উচিত।** `catch` block-এ error আবার `throw` করো।
