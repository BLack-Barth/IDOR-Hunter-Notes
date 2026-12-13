### ال IDOR / BOLA — تسريب تقارير خاصة عبر /bugs.json

**المعاملات المعدّلة:**

```text
organization_id=58579
text_query=1
```

ثم وسّع الباحث الاختبار:

```text
organization_id=13
text_query=
limit=1000
page=1
```

**إضافة حالة التقارير:**

```text
substates%5B%5D=editing
```

بعد فك URL Encoding:

```text
substates[]=editing
```

**النتيجة:** إمكانية عرض تقارير خاصة ومعلوماتها، بما فيها التقارير قيد التحرير.

**سبب الثغرة:** غياب التحقق الصحيح من صلاحية المستخدم للوصول إلى تقارير المنظمة المستهدفة.

**التصنيف:** IDOR / BOLA — Information Disclosure.

**الImpact:** كشف بيانات تقارير خاصة تابعة لمنظمات أخرى.

**الإصلاح:** فرض التحقق من صلاحيات الوصول على مستوى المنظمة والتقارير في السيرفر.

### [Report 04](https://hackerone.com/reports/2487889)
