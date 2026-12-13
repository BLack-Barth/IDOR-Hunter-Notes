### الBroken Access Control — Unauthorized Account Deletion

**الEndpoint:**
```http
POST /v1/account/destroy
```

**الجزء المهم من JSON:**
```json
{
  "email": "[victim email]",
  "authPW": "[victim authPW]"
}
```

**المشكلة:** السيرفر لم يتحقق من تطابق الحساب المستهدف مع المستخدم المرتبط بالـ Session.

**النتيجة:** حذف حساب الضحية باستعمال Session المهاجم.

**التصنيف:** Broken Access Control → Improper Authorization.

**الImpact:** حذف حسابات مستخدمين آخرين دون إذن.

**الدرس المستفاد:** يجب على السيرفر التحقق من أن المستخدم المصادق عليه يملك صلاحية تنفيذ العملية على الحساب المستهدف.

***[Report 05](https://hackerone.com/reports/3154983)***
