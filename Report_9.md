### الIDOR — Account Takeover عبر إدارة المستخدمين

**الجزء المستهدف:**

```http
GET /users/invite-user.php?id=[USER_ID]&popup=1
```

**المعامل المعدّل:**
```text
id=[USER_ID]
```

**النتيجة:**
- كشف البريد الإلكتروني لمستخدم آخر.
- إمكانية الاستيلاء على حسابه عبر Update Permissions حسب التقرير.

**سبب الثغرة:** عدم التحقق من أن المستخدم المستهدف ينتمي إلى الـ Team الحالي.

**التصنيف:** IDOR / BOLA → Account Takeover.

**الإصلاح:** التحقق من انتماء User ID إلى الـ Team قبل السماح بالوصول أو تعديل الصلاحيات.

***[Report 09](https://hackerone.com/reports/915114)***
