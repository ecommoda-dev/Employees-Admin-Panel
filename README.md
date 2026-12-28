<div dir="rtl" style="text-align: right;">

# 👥 Employees Admin Panel — إدارة الموظفين

![version](https://img.shields.io/badge/version-v1.1.0-blue)

**Worker v2.3.0** · **HTML v2.4.0**

أداة داخلية لإدارة حسابات موظفي EcomModa — إضافة وتعديل وإيقاف وتفعيل وحذف،
مع إعادة ضبط الـ PIN، ومنح/سحب صلاحية الإدارة، وسجل تدقيق كامل لكل إجراء،
وسجل الدخول والخروج من **كل** أدوات الستاك.

## الروابط

| | |
|---|---|
| **الواجهة** | https://ecommoda-dev.github.io/Employees-Admin-Panel/ |
| **الـ API** | https://employees-admin-panel-worker.ecommoda-dev.workers.dev |

> ⚠️ الدخول مقصور على الحسابات اللي عندها `is_admin = 1`.

## التابات

| التاب | بيعمل إيه |
|---|---|
| 👤 الموظفون | عرض/إضافة/تعديل/إيقاف/تفعيل/مسح PIN/منح أو سحب صلاحية/حذف — بفلاتر وترتيب وتصدير XLSX |
| 📋 سجل الدخول والخروج | كل عمليات الدخول والخروج من **كل** أدوات الستاك (السجل المركزي في D1) |
| 📝 سجل الإجراءات الإدارية | سجل تدقيق: مين عمل إيه، على مين، ومتى، ونتيجة الإجراء |

## البنية

```
Employees-Admin-Panel/
├── index.js        ← كود الـ Worker (Cloudflare Workers + D1)
├── wrangler.toml   ← الاسم + binding الـ D1
├── index.html      ← الواجهة (GitHub Pages)
(اتشالت Index.html — 23-09-2026، قرار أحمد. الرابط الوحيد: https://ecommoda-dev.github.io/Employees-Admin-Panel/)
├── CLAUDE.md       ← قواعد الأداة والمسائل المفتوحة
├── README.md
└── .gitignore
```

## النشر

النشر **آلي** بالكامل من `main` — مفيش رفع يدوي:

| القطعة | المنصّة | الزمن |
|---|---|---|
| `index.js` + `wrangler.toml` | Cloudflare Workers Builds | ~٢٣ ثانية |
| `index.html` | GitHub Pages | دقيقة–اتنين |

> ⛔ **ممنوع نسخ/لصق كود في داشبورد Cloudflare بعد الربط** — أول push جاي
> بيمسحه. الريبو هو المصدر الوحيد.

## المتغيّرات

| المتغيّر | النوع | مكانه |
|---|---|---|
| `WORKER_SECRET` | 🔑 سر | داشبورد Cloudflare (+ **Promote** بعد أي تعديل) |
| `DB` | binding | `wrangler.toml` |

**مفيش `[vars]`** — الأداة مالهاش أي تعامل مع Shopify.

## لو حاجة مش شغّالة

1. افتح **⚙️ الإعدادات → 🩺 افحص الأداة والاتصالات** — بيفحص السر (اسمه وطوله
   بس، **من غير ما يعرض قيمته**) واتصال D1 وعدد الموظفين والأدمن والـ Origin،
   وبيعرض نسخة الـ Worker مقابل أقل نسخة الواجهة محتاجاها.
2. ظهر **⚠️ الـ Worker نسخة قديمة** في الهيدر؟ الـ Worker أقدم من `MIN_WORKER_VERSION`
   — غالبًا **Promote ناقص** في داشبورد Cloudflare أو rollback.
3. `Unauthorized` على كل نداء؟ الـ `WORKER_SECRET` غلط أو ناقص، أو اتضاف في
   الداشبورد من غير Promote.

## التوثيق

التفاصيل الكاملة — تصنيف المتغيّرات · قيم D1 · خط الأساس · نموذج الفلترة ·
استرجاع النسخ القديمة · المسائل المفتوحة → **[`CLAUDE.md`](./CLAUDE.md)**

آخر تحديث: 01-09-2026 — 08:18

</div>
