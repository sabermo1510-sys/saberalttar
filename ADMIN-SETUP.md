# إعداد لوحة تحكم صابر العطار

1. أنشئي Cloudflare KV namespace باسم SABER_PRODUCTS.
2. أنشئي Worker باسم saber-attar-api والصقي worker.js في محرر الكود.
3. أضيفي KV binding باسم PRODUCTS إلى namespace SABER_PRODUCTS.
4. أضيفي Secret باسم ADMIN_PASSWORD واختاري كلمة مرور قوية لا تشاركيها في المحادثة.
5. انشري Worker واختبري /api/health. بعد ذلك اختبري لوحة admin.html.
لا تضعي كلمة المرور في GitHub. اتركي main كما هو حتى يكتمل الاختبار.
