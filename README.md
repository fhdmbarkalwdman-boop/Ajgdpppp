# موقع عبدالله مبارك — الإصدار 1.0

موقع شخصي عربي (RTL) مبني بـ HTML وCSS وJavaScript، ويُنشر على Netlify. يحمل نفس مزايا موقع فهد مبارك (2.03) ونفس بنية قاعدة البيانات، لكنه **مستقل تمامًا** عنه: حساباته وتعليقاته ومحتواه في قاعدة بيانات خاصة به.

- الموقع: **https://abdullah-mubarak.netlify.app**
- لوحة التحكم: **/admin** (لا يظهر رابطها للزوار)
- مالك الموقع: `b7563230@gmail.com` (المتغير `ADMIN_EMAIL`)
- المحتوى يبدأ **فارغًا**؛ يُملأ من لوحة التحكم ثم «نشر الآن».

## الهوية
«إشارة منتصف الليل»: الوضع الداكن افتراضيًا، أحمر قرمزي `#ff4d2e` مع سماوي كهربائي، زوايا حادة وشبكة خطوط،
خط **Noto Kufi Arabic** للعناوين و**Almarai** للنصوص، وشعار حرف «ع».
الترتيب مختلف عن موقع فهد: شريط علوي أفقي بقوائم منسدلة بدل القائمة الجانبية، لوحة صفحات تنزلق من اليسار على الجوال
بدل شريط التبويب السفلي، واجهة رئيسية باسم ضخم وبطاقة هوية، وتذييل بأعمدة. لون الهوية وشكل الزوايا يمكن تغييرهما من الإعدادات.

## قاعدة البيانات (Netlify Blobs) — نفس ترتيب موقع فهد
| المجموعة | المحتوى |
|---|---|
| `accounts` | الحسابات والأدوار |
| `community` | التعليقات والردود والإعجابات والمقالات المقترحة |
| `meta` | مفتاح الجلسات والإعدادات وعدّادات الحماية وسجل النشاط |
| `play` | المسابقات وسؤال اليوم والفائزون |
| `shop` | طلبات الخدمات |
| `content` | المحتوى المنشور من لوحة التحكم ونسخه السابقة |
| `media` | الصور والملفات المرفوعة |

## متغيرات Netlify
| المتغير | القيمة |
|---|---|
| `ADMIN_EMAIL` | `b7563230@gmail.com` |
| `ADMIN_NAME` | `عبدالله مبارك` |
| `ADMIN_PASSWORD_HASH` | بصمة كلمة المرور المؤقتة (غيّرها بعد أول دخول من **لوحة التحكم ← الأمان والدخول**). لتوليد بصمة جديدة: `node netlify/tools/hash-password.mjs` |

## تفعيل Google وGitHub (مرة واحدة، من لوحة Netlify)
1. Netlify ← مشروع **abdullah-mubarak** ← **Project configuration ← Identity ← Enable Identity**.
2. **Registration preferences**: اجعلها **Open**.
3. **External providers ← Add provider**: أضف **Google** ثم **GitHub** واختر *Use default configuration*.
بعدها تظهر الأزرار في صفحة الدخول ولوحة التحكم خلال دقائق. الدخول بـ Google بالبريد `b7563230@gmail.com` يفتح حساب المالك نفسه.

## النشر
من داخل المجلد: `npx netlify-cli deploy --build --prod --site abdullah-mubarak`، أو اربط المجلد بمستودع GitHub من
**Site configuration ← Build & deploy ← Link repository**.

## بنية الملفات
```
index.html, 404.html, */index.html   صفحات مولّدة لكل رابط
data/site.json                        المحتوى المنشور (فارغ في البداية)
css/  js/core/  js/pages/  js/admin/  التنسيقات والبرمجة
fonts/  media/                        الخطوط (Noto Kufi Arabic وAlmarai، رخصة OFL) والصور
netlify/functions/                    auth، community، play، shop، content، inbox، publish
netlify/lib/                          الجلسات وكلمات المرور وقاعدة البيانات
netlify/build/prerender.mjs           يولّد الصفحات من data/site.json عند النشر
```
