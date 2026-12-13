### الIDOR — تعديل روابط حسابات مستخدمين آخرين عبر GraphQL

**الطلب الأول — تحديد المستخدم:**
```json
"username": "target_username"
```
**النتيجة:** إرجاع روابط المستخدم ومعرّف كل رابط (`id`).

**الطلب الثاني — تعديل الرابط:**
```json
{
  "outboundUrl": "[NEW_URL]",
  "title": "[NEW_TITLE]",
  "id": "[LINK_ID]"
}
```

**المشكلة:** غياب التحقق من ملكية الرابط قبل تعديله.

**النتيجة:** تغيير اسم ورابط Social Links الخاصة بمستخدم آخر.

**التصنيف:** IDOR / BOLA — Unauthorized Modification.

**الImpact:** التلاعب بروابط الحسابات والإضرار بسمعة أصحابها.

***[Report 08](https://hackerone.com/reports/1661113)***
