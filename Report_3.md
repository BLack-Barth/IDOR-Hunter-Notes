### ال IDOR / BOLA — تسريب معلومات تقارير خاصة

**الجزء المستهدف:**
```http
POST /reports/[TEST_REPORT_ID]/reference.json
```

**الBody:**
```json
{}
```

**النتيجة:**
- HTTP 422: `You do not have the appropriate access`
- رغم الرفض، تسريب تفاصيل التقرير داخل `context.subject`.

**سبب الثغرة:** عدم منع الوصول غير المصرح به إلى بيانات الـ Report بشكل صحيح.

**التصنيف:** IDOR / BOLA — Information Disclosure.

**الImpact:** كشف معلومات تقارير خاصة تابعة لبرامج أخرى.

***[Report 03](https://hackerone.com/reports/3862641)***
