### الIDOR — Unauthorized Payment Using Another User's Credit Card

**الEndpoint:**
```http
/checkout/transaction_platform
```

**المعرّف المهم:** `credit_card_id` (ذُكر في التقرير دون عرض الـ Request كاملاً).

**المشكلة:** عدم التحقق من ملكية البطاقة البنكية قبل استعمالها في عملية الدفع.

**النتيجة:** إمكانية دفع طلبات الطعام باستعمال بطاقة محفوظة في حساب مستخدم آخر.

**التصنيف:** IDOR / BOLA — Unauthorized Payment.

**الImpact:** استعمال بطاقات الآخرين دون إذن، دون كشف معلومات البطاقة البنكية.

***[Report 06](https://hackerone.com/reports/391092)***
