# دليل تفعيل الموقع (خطوة واحدة، ١٠ دقائق)

هذا الموقع (`index.html`) يحتوي كل الوظائف: الاستبانة الإلكترونية، رفع وتحليل Excel/PDF، المؤشرات والمقارنات، خطط التحسين، والتقارير القابلة للطباعة. لتفعيله فعليًا يحتاج قاعدة بيانات مجانية. اتبعي الخطوات بالترتيب.

---

## الخطوة ١: إنشاء حساب ومشروع مجاني في Supabase

1. اذهبي إلى https://supabase.com واضغطي **Start your project**.
2. سجّلي دخول (بحساب Google مثلًا) — مجاني تمامًا، بدون بطاقة ائتمان.
3. اضغطي **New project**، اختاري اسمًا مثل `khobar-school-survey`، وكلمة مرور لقاعدة البيانات (احفظيها)، والمنطقة الأقرب.
4. انتظري دقيقة حتى يجهز المشروع.

---

## الخطوة ٢: إنشاء الجداول

من القائمة الجانبية: **SQL Editor** → **New query**، الصقي هذا الكود بالكامل واضغطي **Run**:

```sql
-- الاستبانات والإجابات
create table surveys (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  anonymous boolean default true,
  status text default 'draft',
  sections jsonb not null default '[]',
  created_at timestamptz default now()
);

create table responses (
  id uuid primary key default gen_random_uuid(),
  survey_id uuid references surveys(id) on delete cascade,
  answers jsonb not null,
  submitted_at timestamptz default now()
);

-- تحليلات الملفات المرفوعة (Excel / CSV / PDF)، بعد مراجعة البيانات واعتمادها
create table analyses (
  id uuid primary key default gen_random_uuid(),
  source_type text not null default 'file',
  title text not null,
  file_name text,
  participants integer,
  sections jsonb not null default '[]',
  summary text,
  created_at timestamptz default now()
);

-- خطط التحسين
create table improvement_plans (
  id uuid primary key default gen_random_uuid(),
  source_ref text,                 -- 'survey:<id>' أو 'analysis:<id>' — يربط الخطة بمصدرها لأغراض التقرير
  section_title text not null,
  current_pct numeric,
  target_pct numeric default 85,
  problem_desc text,
  root_cause text,
  action text,
  owner text,
  target_group text,
  duration text,
  success_metric text,
  status text default 'not_started',   -- not_started | in_progress | completed | delayed
  progress_pct integer default 0,
  notes text,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- تفعيل الحماية على مستوى الصفوف
alter table surveys enable row level security;
alter table responses enable row level security;
alter table analyses enable row level security;
alter table improvement_plans enable row level security;

-- الطالبات (بدون تسجيل دخول): رؤية الاستبانات المنشورة فقط + إرسال إجابة عليها
create policy "public read published surveys" on surveys for select to anon using (status = 'published');
create policy "public insert responses" on responses for insert to anon
  with check (exists (select 1 from surveys where surveys.id = responses.survey_id and surveys.status = 'published'));

-- المسؤولة (بعد تسجيل الدخول): وصول كامل لكل شيء. الملفات والخطط للمسؤولة فقط، بلا وصول عام إطلاقًا.
create policy "admin full access surveys" on surveys for all to authenticated using (true) with check (true);
create policy "admin read responses" on responses for select to authenticated using (true);
create policy "admin delete responses" on responses for delete to authenticated using (true);
create policy "admin full access analyses" on analyses for all to authenticated using (true) with check (true);
create policy "admin full access plans" on improvement_plans for all to authenticated using (true) with check (true);
```

---

## الخطوة ٣: إنشاء حساب دخول للمسؤولة

1. **Authentication** → **Users** → **Add user**.
2. أدخلي البريد الإلكتروني وكلمة مرور (مثال: `noura@school.sa`).
3. فعّلي **Auto Confirm User** حتى يعمل الدخول فورًا.

كرري لكل من يحتاج دخولًا (المديرة، الوكيلة، المساعد الإداري) — جميعهم حاليًا بنفس صلاحية الوصول الكامل.

---

## الخطوة ٤: نسخ مفاتيح الاتصال

**Project Settings** (⚙️) → **API** → انسخي:
- **Project URL**
- **anon public key**

---

## الخطوة ٥: ربط الموقع

1. افتحي `index.html` بأي محرر نصوص.
2. استبدلي:
```js
const SUPABASE_URL = "PUT_YOUR_SUPABASE_URL_HERE";
const SUPABASE_ANON_KEY = "PUT_YOUR_SUPABASE_ANON_KEY_HERE";
```
بالقيمتين من الخطوة ٤. احفظي الملف.

---

## الخطوة ٦: النشر

- **الأسهل:** اسحبي الملف إلى https://app.netlify.com/drop → رابط فوري بدون حساب.
- أو ارفعيه لاستضافة المدرسة الحالية.

رابط كل استبانة يظهر تلقائيًا داخل الموقع (زر "🔗 الرابط" في صفحة الاستبانات): `https://your-site.com/?s=SURVEY_ID`

---

## ما يعمل فعليًا في هذا الموقع الآن

| الميزة | الحالة |
|---|---|
| استبانة إلكترونية + رابط لكل طالبة + سرية كاملة | ✅ تعمل بالكامل |
| لوحة نتائج بمؤشرات ورسوم بيانية وملخص تنفيذي تلقائي | ✅ تعمل بالكامل |
| رفع Excel/CSV + اكتشاف الأعمدة + شاشة مراجعة قبل الاعتماد | ✅ تعمل بالكامل (المعالجة تتم داخل المتصفح مباشرة، لا حاجة لخادم إضافي) |
| رفع PDF + استخراج النص والنسب تلقائيًا | ✅ يعمل للملفات النصية. الملفات الممسوحة ضوئيًا (صور) لا تحتوي نصًا قابلًا للاستخراج — تحتاج إدخال البيانات يدويًا في شاشة المراجعة نفسها (لا يوجد OCR عربي في هذا الإصدار) |
| المقارنات (بين أي استبانة أو ملف محفوظ وآخر) | ✅ تعمل بالكامل، بمطابقة أسماء المحاور |
| خطط التحسين وتتبع الحالة والتقدم | ✅ تعمل بالكامل، ويمكن إنشاؤها مباشرة من أي محور منخفض في لوحة النتائج |
| التقرير الرسمي القابل للطباعة/PDF | ✅ يعمل عبر زر "🖨 طباعة / تصدير PDF" (خيار "حفظ كـ PDF" في نافذة الطباعة بالمتصفح) — يتضمن الملخص، المحاور، الفجوات، خطط التحسين، وصفحة اعتماد بالتوقيعات |
| تسجيل الدخول | ✅ دخول حقيقي بالبريد وكلمة المرور عبر Supabase Auth |
| صلاحيات متفاوتة بين مديرة/وكيلة/مساعد إداري | ⚠️ غير مُفعّلة بعد — كل من يملك حساب دخول له صلاحية كاملة حاليًا. يمكن إضافتها لاحقًا كتطوير منفصل |
| رفع أدلة وملفات مرفقة لكل خطة تحسين | ⚠️ غير مُفعّلة بعد — الحقل "ملاحظات" في كل خطة يقبل نصًا أو روابط فقط حاليًا، وليس رفع ملفات مباشر |

---

## ملخص الأمان

- الطالبة ترى فقط استبانة **منشورة** وتجيب عليها — لا نتائج، لا إجابات غيرها.
- كل بيانات النتائج والملفات وخطط التحسين لا تظهر إلا بعد تسجيل دخول حقيقي عبر Supabase.
- كلمات المرور يديرها Supabase بأمان (Hashing تلقائي) ولا تُخزَّن داخل كود الموقع أبدًا.
