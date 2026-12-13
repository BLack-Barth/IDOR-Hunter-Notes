### الIDOR — حذف محادثات مستخدمين آخرين عبر GraphQL

**الMutation:**
```graphql
DestroyLlmConversation
```

**المعامل المعدّل:**
```json
"llmConversationId": "#"
```

**فك ترميز ID:** Base64 → رقم تسلسلي قابل للتوقع (Integer).

**المشكلة:** عدم التحقق من ملكية المحادثة قبل حذفها.

**النتيجة:** حذف محادثات مستخدمين آخرين.

**التصنيف:** IDOR / BOLA — Unauthorized Deletion.

**الImpact:** فقدان محادثات Copilot الخاصة.

**الإصلاح:** التحقق من صلاحية المستخدم على المحادثة قبل تنفيذ الحذف.

***[Report 07](https://hackerone.com/reports/2218334)***
