### IDOR / BOLA — تسريب معلومات تقارير خاصة

**الجزء المستهدف:**
```http
POST /reports/[TEST_REPORT_ID]/reference.json
```

**Body:**
```json
{}
```

**النتيجة:**
- HTTP 422: `You do not have the appropriate access`
- رغم الرفض، تسريب تفاصيل التقرير داخل `context.subject`.

**سبب الثغرة:** عدم منع الوصول غير المصرح به إلى بيانات الـ Report بشكل صحيح.

**التصنيف:** IDOR / BOLA — Information Disclosure.

**Impact:** كشف معلومات تقارير خاصة تابعة لبرامج أخرى.
