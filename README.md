# Load Balancing with Kong

[Build a Production-Ready API Gateway with Kong & Docker](https://github.com/Omarmdwasimuddin/-Build-a-Production-Ready-API-Gateway-with-Kong-Docker) ei project ei kaj korbo. 


## Controller লেখা

**File:** `user-service/src/app/app.controller.ts`

```ts
import { Controller, Get } from '@nestjs/common';

@Controller('users')
export class AppController {
  @Get()
  getUsers() {
    return {
      success: true,
      message: 'Users fetched successfully!',
      servedByPort: process.env.PORT || 3000,
    };
  }
}
```

`servedByPort` দেখে আমরা বুঝবো **কোন instance** response দিয়েছে। Load balancing পরীক্ষা করার জন্যই এটি রাখা।

> Generator যদি `app.controller.spec.ts` বা `getData()` ব্যবহার করা test বানিয়ে থাকে, সেটি এই পরিবর্তনের পর fail করবে। Test-টিও update করে নিতে হবে।

---
