# Digital Hodhod - حالة المشروع (اقرأه كاملاً قبل أي تعديل)
آخر تحديث: 2026-11-16. الفرع: cleanup.

## الفكرة
منصة تجمع منتجات (دورات، ملفات رقمية، خدمات، ذكاء اصطناعي) في بطاقات. لكل منتج بطاقة (صورة، نجوم، تقييم، عدد مشترين، سعر) تفتح صفحة تفاصيل (معرض صور، فيديو، مقال، أزرار شراء وزيارة الموقع وابدأ الترويج). أي شخص يسجّل شريكاً ويختار منتجاته وينسخ رابطه الخاص لكل منتج. المنتج الأول: أكاديمية هدهد، ودوراتها تُباع عبر Whop.

## القرار المعماري (نهائي، لا تغيّره بدون سؤال المالك)
- Whop للدفع والأفلييت فقط: الروابط والعمولات والأرباح عنده.
- Supabase لكل الباقي: المنتجات والحسابات والمحتوى واشتراكات الشريك.
- كل منتج صف في جدول products وتعرضه صفحة واحدة مشتركة /product/[slug]. لا نكتب ملف كود لكل منتج.
- لا ميزات ذكاء اصطناعي داخل الموقع. أدوات الذكاء الاصطناعي للبناء فقط.
- ليس هذا وقت النشر: لا تنفّذ deploy ولا تعدّل إعدادات Cloudflare أو Vercel قبل موافقة المالك.

## التقنيات
Next.js 16 + supabase-js (لا يوجد @supabase/ssr) + @whop/sdk ^2.8.1. ويندوز و PowerShell و VS Code.
الفحص: npx tsc --noEmit. التشغيل: npm run dev في طرفية مستقلة.

## ما أُنجز ويعمل
- جدول affiliate_enrollments: id, affiliate_id, product_id, status, created_at, whop_affiliate_id, whop_override_id, product_link, affiliate_link. وجدول conversions غير مستخدم الآن.
- جدول products: affiliate_enabled, commission_type (القيم المسموحة percentage أو fixed فقط), commission_value, cookie_days, whop_product_id, whop_plan_id. وجدول profiles: affiliate_code, whop_username.
- دالة SQL اسمها get_checkout_link(p_ref, p_slug) تعيد رابط دفع الشريك (security definer، مسموحة لـ anon و authenticated).
- track-click.tsx يسجّل النقرات عند وجود ?ref= (لا تعدّله). promote-button.tsx (نحو 70 سطراً) يسجّل اشتراك الشريك وهو مربوط في صفحة المنتج. لوحة الشريك dashboard/page.tsx تعرض منتجاته ونقراته فقط.
- المسار src/app/api/whop/enroll/route.ts: يتحقق من توكن الشريك، ويقرأ whop_username من profiles وwhop_plan_id من products، وينشئ الأفلييت والعمولة عند Whop، ويحفظ الرابطين. لم يُختبر بعد ولا يستدعيه أي زر.
- حزمة Whop المثبتة تستعمل account_id وليس company_id (في affiliates.create و plans.list). و plans.list تعيد صفحة بعد await، فلا تُستعمل مع for await مباشرة. نتيجة plans.list لم تُتحقق بعد.
- المنتج التجريبي: slug = test-product، أفلييته مفعّل بعمولة 50% percentage، وليس له whop_plan_id بعد.
- نقاط حفظ في git: 10d2e25, e39c0c3, 75a8a2e, 9b63c02, c02e1a6, 6a69133.
- src/types/database.ts مُولّد قبل إضافة الأعمدة والدالة الأخيرة. عند إعادة توليده يمحو سطري Product و Category في آخره، فأعدهما: export type Product = Tables<'products'> و export type Category = Tables<'categories'>.

## البيئة
- .env.local يحوي فقط: NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY, NEXT_PUBLIC_BASE_URL, WHOP_API_KEY, WHOP_COMPANY_ID. مفتاح Qwen في ~/.qwen/.env خارج المشروع.
- لا تطبع قيم .env.local ولا تعرضها. للتحقق اطبع الأسماء أو الأطوال فقط.
- مفتاح Whop الحالي ظهر في محادثات ولقطات، فهو مكشوف: يُستعمل للتجربة فقط، ثم ينشئ المالك مفتاحاً جديداً ويحذف القديم.

## ما بقي (بالترتيب)
1. معرّف خطة المنتج التجريبي plan_... واسم المالك في Whop، ثم تحديث products.whop_plan_id و profiles.whop_username.
2. ربط زر ابدأ الترويج بمسار /api/whop/enroll (يرسل access_token في Authorization: Bearer)، وطلب whop_username إن رجع الخطأ 409.
3. عرض affiliate_link في لوحة الشريك بدل رابط ?ref=، وجعل زر الشراء يستدعي get_checkout_link عند وجود ?ref= (وإلا يستعمل purchase_url).
4. صفحة أرباح الشريك (استعلام دوري عن total_referral_earnings_usd لكل override، فلا يوجد webhook للأفلييت).
5. إعادة توليد الأنواع. 6. لوحة إدارة المنتجات مع إنشاء خطة Whop تلقائياً. 7. صفحتا الدخول والخروج، والترجمة، والصفحة الرئيسية.
8. قبل النشر: مفتاح Whop جديد، وتفعيل Confirm email، ومراجعة RLS، وحذف الجداول القديمة affiliate_links و commissions بموافقة المالك.

## ملفات من جلسات أخرى لم تُراجع (لا تعتمد عليها ولا تدمجها)
src/app/api/create-product/route.ts و src/app/(store)/[slug] و ai-router.ts و open-next.config.ts و wrangler.jsonc وحزمة wrangler في package.json. وأي صفحة store تعرض منتجات Whop مباشرة تخالف القرار المعماري.

## قواعد حماية المكتسبات
1. لا تستبدل ملفاً كاملاً بنسخة جديدة، بل عدّل أسطراً محددة. (حدث أن كتبت أداة نسخة من 19 سطراً فوق promote-button.tsx وتمت الاستعادة بـ git checkout e39c0c3 -- المسار.)
2. لا تعيد كتابة .env.local كاملاً. أضف أو عدّل سطراً، وكل متغير في سطر منفصل.
3. لا مفاتيح سرية في ملفات git ولا في متغيرات NEXT_PUBLIC_.
4. قبل الحفظ: git status. احفظ الملفات بأسمائها (git add مسار ثم git commit -m "..." -- المسار)، ولا تستخدم git add -A.
5. الأقواس في أسماء المجلدات: -LiteralPath في PowerShell و :(literal) في git.
6. بعد كل تعديل: npx tsc --noEmit. ولا تنتقل قبل نجاحه.
7. قبل أي تعديل خطير: انسخ الملف إلى $env:TEMP وأعطِ المالك أمر التراجع.
8. عند إنشاء ملف بأوامر PowerShell استعمل @'...'@ (علامات اقتباس مفردة) وليس @"..."@.

## أسلوب العمل مع المالك
المالك غير تقني ويعمل من الطرفية. خطوة واحدة في كل رسالة، بأمر جاهز للصق، مع النتيجة المتوقعة، ويفضّل نص النتيجة على لقطات الشاشة. العربية دائماً بكلام بسيط. لا تخمّن أسماء ملفات أو أعمدة: اقرأها أولاً. سؤال واحد فقط عند الحاجة.