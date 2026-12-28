<div dir="rtl" style="text-align: right;">

# Employees Admin Panel — قواعد الأداة

![version](https://img.shields.io/badge/version-v2.4.0-blue)

أداة **قطعتين**: Worker على Cloudflare + واجهة HTML على GitHub Pages.

| العنصر | القيمة |
|---|---|
| اسم الـ Worker | `employees-admin-panel-worker` |
| رابط الـ Worker | `https://employees-admin-panel-worker.ecommoda-dev.workers.dev` |
| رابط الواجهة | `https://ecommoda-dev.github.io/Employees-Admin-Panel/` |
| `tool` في D1 | `employees_admin` |
| نسخة الـ Worker | v2.3.0 |
| نسخة الـ HTML | v2.4.0 |

> ℹ️ **نسخة الـ Worker ≠ نسخة الـ HTML معماريًا** — قطعتين منفصلتين، والاختلاف
> بينهم طبيعي. **من HTML v2.4.0 الحارس بقى حد أدنى** (`html-builder` Standards #29):
> `checkWorkerVersion()` بتطلّع «⚠️ الـ Worker نسخة قديمة» بس لو `get_config` رجّع
> نسخة أقل من `MIN_WORKER_VERSION` (حاليًا `2.3.0`) — مش لما الرقمين يختلفوا.
> الرقمين مابقوش لازم يتحرّكوا مع بعض. لو الواجهة بقت بتعتمد على حقل/`action`
> جديد في الـ Worker، **ارفع `MIN_WORKER_VERSION`** لنسخة الـ Worker دي في نفس التسليم.

---

## 1. المتغيّرات — التصنيف الثلاثي (`ecommoda-tool-migration-playbook` §4-أ-٢)

| المتغيّر | النوع | مكانه |
|---|---|---|
| `WORKER_SECRET` | 🔑 **سر** | الداشبورد → Settings → Variables and Secrets |
| `DB` | binding | `wrangler.toml` → `[[d1_databases]]` |

✅ **الصف الثالث (var ليه fallback) فاضي تمامًا في الأداة دي.**
الكود بيستخدم `env.` مرتين بس — `env.DB` و `env.WORKER_SECRET`. مفيش
`[vars]` خالص، ومفيش أي `env.X || 'default'`. يعني **فخ "أرقام غلط بصمت"
(§7 الفخ السادس) مش وارد هنا معماريًا** — أي متغيّر ناقص بيدّي 401 صريح
(للسر) أو رسالة `assertEnv` باسم المتغيّر (للـ binding).

⚠️ **متضيفش `SHOP_DOMAIN` ولا `LOCATION_ID`** — الأداة دي مالهاش أي تعامل
مع Shopify. وجودهم في `wrangler.toml` هيبقى ضوضاء مضللة.

✅ **من v2.2.0 فيه `?action=diag`** بيرجّع أسماء مفاتيح `env` وأطوال قيمها
(**بدون أي قيمة**) — بيكشف السر الناقص والمسافة المخفية في آخره من غير ما
يعرّض أي سر. الواجهة بتناديه من زرار 🩺 في مودال الإعدادات.

---

## 2. قيم D1 المسجّلة

مسجّلة في `ecommoda-constants` §7.

| `type` | متى |
|---|---|
| `login` / `logout` | دخول/خروج الأداة |
| `add_employee` · `update_display_name` | إضافة/تعديل موظف |
| `disable_employee` · `enable_employee` | إيقاف/تفعيل |
| `reset_pin` · `delete_employee` | مسح PIN / حذف نهائي |
| `grant_admin` · `revoke_admin` | منح/سحب صلاحية إدارة |

✅ **بند ٣ اتقفل — 01-09-2026.** `ecommoda-constants` وصل v1.4.1 والجدول في §7
بقى فيه **العشرة كاملين** للأداة دي. الخمسة اللي كانوا ناقصين (`logout` ·
`add_employee` · `update_display_name` · `delete_employee` · `revoke_admin`)
اتضافوا من قراءة الكود في الريبو مباشرة — لسه ما ظهروش في D1 لأن الإجراءات
دي ما اتنفّذتش لسه، مش لأن القيم غلط.

> المصدر: `ADMIN_ACTIONS` فيه **٨** إجراءات، زائد `login` و`logout` = ١٠.
> اتأكد بالعدّ من الكود مرة تانية 01-09-2026 بعد تعديل v2.2.0 — **العدد ما
> اتغيّرش**، التعديل ما ضافش ولا شال أي قيمة `type`.

---

## 3. خط الأساس — مستنبط من D1 (مش من تشغيل الأداة)

الأداة كانت شغّالة قبل النقل، وخط الأساس **ما اتسجّلش بتشغيل يدوي**.
البديل المستنبط (`ecommoda-tool-migration-playbook` §0-ب) — حالة `logs`
لحظة النقل **31-08-2026**:

| `type` | العدد | آخر صف |
|---|---|---|
| `login` | 11 | 2026-08-31T17:49:52Z |
| `enable_employee` | 2 | 2026-08-16T08:09:58Z |
| `disable_employee` | 2 | 2026-08-13T06:36:10Z |
| `reset_pin` | 1 | 2026-08-17T09:44:53Z |
| `grant_admin` | 1 | 2026-08-09T19:42:42Z |

**الاستعلام للمقارنة بعد النقل** (one-liner للـ D1 Console — §8 في `ecommoda-constants`):

```sql
SELECT type, COUNT(*) AS n, MAX(timestamp) AS latest FROM logs WHERE tool = 'employees_admin' GROUP BY type ORDER BY n DESC;
```

✅ **بند ١٠ اتقفل — 01-09-2026.** بعد الدمج والتشغيل، نفس الاستعلام رجّع:

| `type` | قبل النقل | 04:22 | 04:26 |
|---|---|---|---|
| `login` | 11 | **13** | 13 |
| `enable_employee` | 2 | 2 | **3** |
| `disable_employee` | 2 | 2 | 2 |
| `reset_pin` | 1 | 1 | 1 |
| `grant_admin` | 1 | 1 | 1 |

**مفيش صف اتغيّر إلا اللي اتعمل فعلاً.** الأول `login` بس (تسجيل الدخول
للتحقق)، وبعدين `enable_employee` لما اتعمل تفعيل حقيقي لـ `Mohammed_Tarek`
الساعة 04:26:31. البيانات التاريخية ما اتلمستش.

✅ **صف `enable_employee` ده (`id = 171892`) هو أقوى دليل في التحقق كله** —
لأنه **أول صف تدقيق مش `login`** بيتكتب من نسخة الـ Worker المنشورة من git.
يعني المسار الكامل متحقَّق مش نصّه:

```
الواجهة من Pages → CORS → بوابة WORKER_SECRET → UPDATE على employees
→ writeLog في D1 → الفاعل (Ahmed_Ibraheem) والهدف (Mohammed_Tarek) اتسجّلوا صح
```

⚠️ **الأرقام دي لقطة زمنية، مش قيم ثابتة.** أي استخدام عادي للأداة بيزوّدها —
وده المتوقع. أي حد بيقارن بعدين: **قارن الشكل** (نوع اتغيّر = إجراء اتعمل)
مش الأرقام نفسها. الحاجة اللي تستدعي القلق هي صف **من غير إجراء يقابله**،
أو نوع بيزيد و`employee` فيه `NULL`.

⚠️ **الصفوف اللي اتكتبت قبل v2.2.0 مالهاش `extra.result`.** عمود "النتيجة"
في تاب السجل بيعرضها **"—" مش "✓"** — ده **مقصود**: إحنا فعليًا مش عارفين
إن كان الفعل اتأكد وقتها. أي صف من v2.2.0 وطالع بياخد `result` صريح.

---

## 4. النسخ القديمة — الاسترجاع

ملفات النسخ المرقّمة اتمسحت من `main` (`ecommoda-tool-migration-playbook` §5.3).
git بيحفظها — **مش محتاجة tags** (§8 · §10).

| الملف | آخر commit موجود فيه |
|---|---|
| `1.1.0.html` | `d3a4c66` |
| `Index.html` (النسخة الكاملة، قبل ما تبقى صفحة تحويل) | `d3a4c66` |
| `index.html` v2.1.2 (قبل ترقية v2.2.0) | `3256abd` |

```bash
git show d3a4c66:1.1.0.html > /tmp/1.1.0.html
git show 3256abd:index.html > /tmp/index-2.1.2.html
```

> ✅ **إثبات نظافة الترحيل (تاريخي — يخص نقل 31-08-2026 بس):** `Index.html`
> القديم و `index.html` وقت النقل كان ليهم **نفس الـ blob SHA** —
> `40d1754fb25c9d33109d530ee90072ce07d023b8`. دليل رياضي إن مفيش بايت واحد
> اتغيّر في الواجهة **وقت النقل**. الـ SHA ده اتخطّى طبيعيًا مع تعديل v2.2.0،
> وده متوقّع — هو دليل على النقل، مش قيمة ثابتة للأبد.
>
> ✅ **ونفس الشيء للـ Worker:** `index.js` اتكتب من `workers_get_worker_code`
> بالظبط زي ما رجع، والـ 18 `action` كلهم موجودين بنفس الترتيب. البصمة اتضافت
> في **commit منفصل بعده** عشان الكوميت الأول يفضل دليل مطابقة بايت ببايت
> للنسخة المنشورة.

---

## 5. ملاحظات معمارية

- **CORS صارم (Option B)** — `ALLOWED_ORIGINS = ['https://ecommoda-dev.github.io']`
  فقط. أداة كتابة على بيانات حساسة، مفيش wildcard.
  ✅ نضيفة من `ecommoda24.github.io` المهجور (`ecommoda-constants` §5).
- **`WORKER_SECRET` مطلوب على كل الـ endpoints بلا استثناء** — حتى
  `get_employees` و`diag` و`get_config`. الاستثناء الوحيد هو الـ OPTIONS preflight.
- **الدخول مقصور على `is_admin = 1`** — التحقق مرتين: `check_employee`
  (تحذير مبكر قبل الـ PIN) و `verify_employee` (403 نهائي).
- **موظف مايقدرش يسحب صلاحية الإدارة من نفسه** — حماية من قفل النفس بره الأداة.
- **`get_access_log` بيقرا كل الـ tools** مش الأداة دي بس — ده سجل الدخول
  المركزي للستاك كله. أي تغيير فيه بيأثر على رؤية كل الأدوات.
- **فشل D1 بعد فعل نجح بيرجع `logged:false` مش 500** (`worker-builder` Step 5A ⑦).
  الواجهة بتعرض تحذير أصفر "تم — لكن ما اتسجّلش" بدل خطأ عام على عملية حصلت فعلاً.
- **رابط الـ Worker constant في `§CONFIG` بتاع الواجهة** مش حقل إعدادات
  (`ecommoda-html-builder` Standards Changelog #28). `WORKER SECRET` وحده هو
  اللي فضل في `localStorage` — هو السر الفعلي والريبو Public.

### نموذج الفلترة في التلات تابات — مقصود ومختلف

| التاب | التحميل | الفلترة والعدّ |
|---|---|---|
| الموظفون | `list_employees` (كل الصفوف) | كلها في الواجهة — `EcoTable` client |
| سجل الدخول والخروج | `get_access_log` بنطاق التاريخ + سقف **1000** | التاريخ على السيرفر، الباقي في الواجهة — `EcoTable` server بـ `fetch` محلي (صفحات ١٠٠) |
| سجل الإجراءات | `get_logs_export` (سقف **2000** — `cap/truncated` من الـ Worker) | كلها في الواجهة — `EcoTable` client |

محرّك الجدول: **EcoTable v1.0.0** (من `ecommoda-html-builder` v10.7.0، منسوخ بـ `sync.mjs` — ممنوع التعديل في الصفحة).

⚠️ **تاب سجل الدخول هجين عن قصد** — السجل مركزي لكل الستاك وممكن يكبر، فنطاق
التاريخ بيتبعت للسيرفر. لو الرد رجّع `total` أكبر من المعروض، الواجهة بتطلّع
بانر أصفر (جوّه الجدول) بيطلب تضييق الفترة — **مش بتخفي إن فيه صفوف مش ظاهرة**.
من v2.4.0 الجدول `mode:'server'` و`fetch` بتاعه هو «السيرفر»: بيطلب `get_access_log`
بس لما نطاق التاريخ يتغيّر (أو زرار التحديث)، وبيفلتر الموظف/الأداة/النوع/البحث
ويرتّب ويقطّع صفحات على المحمّل. الـ Worker بيقبل قيمة واحدة لكل فلتر، فالقوايم
المتعددة **لازم تفضل محلية** — متبعتهاش للـ Worker كـ CSV. التصدير من نفس
`params()`/`sortParams()` على كل المحمّل (مش الصفحة).

⚠️ **تاب الإجراءات بيحمّل كامل ومفيش pagination** — حجم السجل هنا صغير جدًا
(إجراءات إدارية نادرة: ٦ صفوف في ٤ شهور)، والتقسيم لصفحات كان بيخلّي "النتائج"
والفلاتر تشتغل على صفحة واحدة بس، وده مخالف لـ `data-table-standard.md` §7.
`get_logs` و`get_logs_count` **لسه موجودين في الـ Worker** (جزء من المجموعة
القياسية) — الواجهة بس هي اللي مش بتستخدمهم. لو السجل كبر لحد السقف، البانر
الأصفر بيبان ولازم وقتها يترجع نموذج الصفحات.

---

## 6. مسائل مفتوحة

1. ✅ **عمود `employees.is_admin` — اتوثّق 01-09-2026 (كان بند 🔴).**
   المرجع اللي كان في الكود (`SETUP.txt`) **مالوش وجود في الريبو ولا في أي
   حتة**، فالأمر اتقرا من مخطط D1 الفعلي (`sqlite_master`) واتوثّق هنا.
   ✅ **والإشارة لـ `SETUP.txt` اتشالت من `index.js` و`index.html` في v2.2.0**
   — بقت بتشاور على البند ده مباشرة.

   ⛔ **متشغّلوش دلوقتي — العمود موجود بالفعل**، والتنفيذ هيرمي
   `duplicate column name: is_admin`. ده **مرجع لإعادة البناء بس**.

   ```sql
   ALTER TABLE employees ADD COLUMN is_admin INTEGER NOT NULL DEFAULT 0;
   ```

   ⚠️ **`NOT NULL` جزء من التعريف الفعلي** — المخطط الحقيقي في D1 هو
   `is_admin INTEGER NOT NULL DEFAULT 0`. أمر من غير `NOT NULL` بيدّي عمود
   nullable مختلف عن الإنتاج. (الكود بيستخدم `COALESCE(is_admin, 0)` في
   `list_employees`، فهو بيتحمّل الاتنين — يعني الفرق **مش هيبان كخطأ**،
   وده بالظبط اللي بيخلي التوثيق الدقيق مهم هنا.)

   المخطط الكامل للجدول وقت التوثيق:
   ```sql
   CREATE TABLE employees (username TEXT PRIMARY KEY, display_name TEXT NOT NULL, pin TEXT, is_active INTEGER NOT NULL DEFAULT 1, created_at TEXT NOT NULL DEFAULT (datetime('now')), last_login TEXT, is_admin INTEGER NOT NULL DEFAULT 0);
   ```

2. ✅ **`WORKER URL` في `localStorage` — اتقفل 01-09-2026 (كان بند 🟡).**
   الرابط بقى constant في `§CONFIG` و`LS_URL` اتشال نهائيًا، تطبيقًا لـ
   `ecommoda-html-builder` v2.2.0 (Standards Changelog #28).
   🟡 **الباقي المقصود:** `WORKER_SECRET` لسه في `localStorage` (مفتاح
   `employees_admin_worker_secret`) عبر مودال الإعدادات — **وده الصح**، مش
   بند متأخر: هو السر الفعلي الوحيد، والريبو Public (قرار #4) بيمنع كتابته
   في الكود المصدري.

3. ✅ **`ecommoda-constants` §7 — اتقفل 01-09-2026.** الجدول بقى فيه العشرة
   قيم كاملين (constants v1.4.1). تفصيل في §2 فوق.

4. ⚪ **`Build watch paths` لسه ما اتضيّقتش** — الافتراضي `*`، يعني أي تعديل
   HTML بينشر الـ Worker تاني بلا داعي (`ecommoda-tool-migration-playbook` §13-ب).
   لو اتضيّقت لـ `index.js` + `wrangler.toml`، **لازم الاختبارين الاتنين**
   (سلبي وإيجابي) — واحد مش كفاية.
   ⚠️ ولو الأداة كبرت وضافت ملف بيعتمد عليه الـ Worker، **لازم يتضاف للـ paths**.

5. ⚪ **`.container` بقى Tier L (`1400px`)** — كان `960px` برقم حرفي مش
   `var(--container-max)`. التصنيف اتحدد بأوسع تاب (الموظفون: ٨ أعمدة +
   عمود إجراءات فيه ٥ أزرار). لو اتشال عمود من الجدول ده مستقبلاً، راجع
   التصنيف تاني (`design-system.md` § Container Width Tiers) — مش قيمة أبدية.

🔴 **معلّقة:** — لا شيء

---

## بصمة المهارات

| المهارة | الإصدار وقت آخر تعديل |
|---|---|
| ecommoda-worker-builder | v4.6.1 |
| ecommoda-html-builder | v10.7.0 |
| ecommoda-constants | v3.1.0 |

آخر مطابقة: 28-12-2026 · `index.js` v2.3.0 · `index.html` v2.4.0

> **تعديل 28-12-2026 (HTML v2.4.0 — `html-builder` v2.2.0 → v10.7.0، واجهة بس):**
> الجداول التلاتة على `EcoTable` (S47/S51 — وسجل الدخول هجين زي §5) · حارس النسخة حد
> أدنى (`MIN_WORKER_VERSION = '2.3.0'` · `cmpVersion` · `verStaleBtn`) · نافذة الإعدادات
> (#54) + عرض الفحص الموحّد (#55 — النسخة و`envKeys` بيتضافوا كصفوف قبل الـ renderer) ·
> الخروج التلقائي ٦٠ د + خروج يدوي بلا `confirm` (#52) · شاشة الدخول على القالب (#58/#59:
> «اختيار سريع» بمفتاح `employees_admin_recent_users` المشتق من `LS_SECRET` — اسم مستخدم
> واسم معروض بس · «الرقم السري» · `setLoginBusy` حوالين كل النداءات · `visible`) · توقيت
> القاهرة بـ `cairoParts` (شيل `toCairo` و+3 الثابتة) · مهلة `apiRequest` ٩٠ ث · `esc()` ·
> نتيجة أربع حالات في الشاشة والتصدير · اسم ملف التصدير بـ `cairoDateStr` · Freeze on Scroll
> مقيس (`measureSticky`) · `:root` من القالب (شيل `#6b7280` والـ hex الحرفي و`--font/--mono`) ·
> شيل placeholder من مودال الإضافة. **ما اتغيّرش:** أي `action` أو body بيتبعت (الدخول
> والرقم السري والإجراءات الإدارية بنفس الحقول بالحرف) · `LS_SECRET` · قيم D1. صفر تعديل Worker.
> ⚪ نص «PIN» في جدول الموظفين وأزرار «مسح PIN» فضل زي ما هو (#58 بيخص شاشة الدخول).
> ⚪ `ecommoda-constants` ما اتراجعش كله (البصمة v3.1.0) — اتطبّق §13 (التوقيت) بس.

> **تعديل 28-12-2026 (v2.3.0):** مواءمة `index.js` مع `ecommoda-worker-builder`
> v4.6.1 — حارس `WORKER_SECRET` الغايب قبل فحص الـ Bearer · `get_logs` بترتيب
> server-side (`sortBy`/`sortDir` اختياريين، قائمة بيضاء + كاسر تعادل `id`) ·
> حراسة `parseInt` (`Number.isFinite` + clamp) في `get_logs` و`get_access_log` ·
> `get_logs_export` بيرجّع `cap`/`total`/`truncated` · `check-log-values.mjs` → v3.2.
> الواجهة: `TOOL_VERSION` اتحرّك بس عشان يفضل مطابق للـ Worker (`checkWorkerVersion()`
> بتقارن بالتساوي) — مفيش تعديل وظيفي، و`ecommoda-html-builder` ما اتراجعش.

> **تعديل 24-09-2026 (v2.2.1):** تطبيق الطبقة ٥ — الحارس الديناميكي لقيم
> اللوج (`ecommoda-worker-builder` Step 7-ج) — `LOG_REGISTRY` جوّه
> `writeLog` + `check-log-values.mjs` اتستبدل بالنسخة المصلَّحة اللي بتمسك
> `{ tool, type }` shorthand. `ecommoda-html-builder` ما اتلمستش (مفيش
> تعديل وظيفي على الواجهة) — `TOOL_VERSION` اتحرّك بس عشان يفضل مطابق
> لرقم الـ Worker (§ فوق).

> **الفرق عن البصمة السابقة (`v1.0.0` × ٣ — "ما قبل النظام"):** دي أول بصمة
> حقيقية للأداة. الأداة اتفتحت لسبب فعلي (مراجعة كاملة على المهارات)، فاتطبّقت
> بنود 🔴 و🟡 المتراكمة من `html-builder` v1.1.0 → v2.2.0 و`worker-builder`
> v1.0.0 → v1.1.0، والبصمة اترفعت للإصدارات الحالية.
>
> ⛔ **ممنوع** التحقق من بصمة الـ Worker عن طريق `workers_get_worker_code` —
> `esbuild` بيشيل التعليقات وقت البناء، فالبصمة **مش** في النسخة المنشورة.
> مصدر الحقيقة = الملف ده. (بصمة الـ HTML بتوصل للمنشور عادي — Pages بتخدم
> الملف خام.)

آخر تحديث: 28-12-2026 — HTML v2.4.0 (html-builder v10.7.0: EcoTable للتلات جداول · حارس النسخة حد أدنى · الإعدادات والفحص الموحّد · خروج تلقائي · شاشة الدخول #58/#59 · توقيت القاهرة)

آخر تحديث قبله: 28-12-2026 — v2.3.0 (worker-builder v4.6.1: حارس السر · ترتيب السجل server-side · حراسة parseInt · عقد التصدير cap/total/truncated · التشيك v3.2)

</div>
