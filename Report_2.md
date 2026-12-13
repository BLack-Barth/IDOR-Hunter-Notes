### الBOLA / IDOR — حذف حملات برامج أخرى عبر GraphQL

**الفكرة:** إمكانية حذف Campaign تابعة لبرنامج آخر من خلال التلاعب بمعرّف `campaign_id`.

**سبب الثغرة:** غياب التحقق الصحيح من العلاقة بين Campaign و Team.

**كيف اكتُشفت؟**
- اعتراض GraphQL Mutation.
- ملاحظة أن `campaign_id` عبارة عن Global ID مرمّز بـ Base64.
- التوضيح : 

**الجزء المعدّل:**

```json
"campaign_id": "Z2lkOi8vaGFja2Vyb25lL0NhbXBhaWduLzI0NA=="
```

**فك ترميز Base64:**

```text
gid://hackerone/Campaign/244
```

- المعرّف الأصلي: `Campaign/244`
- الباحث استهدف Campaign أخرى بتغيير المعرّف.

**سبب الثغرة:** غياب التحقق من علاقة Campaign بالـ Team.

**التصنيف:** BOLA / IDOR.

**الImpact:** إمكانية حذف حملات برامج أخرى.

**الإصلاح:** التحقق من ملكية Campaign للفريق قبل تنفيذ العملية.

**دليل الإصلاح (Retest):**

```text
The Campaign does not belong to the team
```


- اكتشاف إمكانية استهداف Campaign تابعة لفريق آخر.

**التصنيف:** Broken Access Control → BOLA / IDOR.

**التأثير (Impact):** حذف حملات برامج أخرى دون إذن.

**الإصلاح:** التحقق من أن Campaign تنتمي فعلاً إلى Team قبل تنفيذ العملية.

**الدرس المستفاد:** لا يكفي التحقق من صلاحية المستخدم؛ يجب التحقق أيضاً من ملكية الـ Object والعلاقة بينه وبين الـ Parent Object.


***[Report 02](https://hackerone.com/reports/1969141)***
