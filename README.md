# موقع المهندس للخدمات الرقمية

موقع صفحة واحدة (عربي، RTL، موبايل أولًا) لشركة **المهندس أحمد عبدالمريد للخدمات الرقمية**.
HTML/CSS/JS بس، من غير أي مكتبات خارجية، وجاهز للنشر على GitHub Pages أو أي هوستنج ثابت.

- **اللينك:** https://elmohandes-insulation.github.io/mohandes-digital-site/
- **المستودع:** https://github.com/elmohandes-insulation/mohandes-digital-site

## الملفات

| الملف | إيه اللي فيه |
|---|---|
| `index.html` | كل المحتوى: النصوص، الأقسام، الأرقام، روابط واتساب |
| `styles.css` | كل التنسيق + ألوان الموقع في `:root` |
| `script.js` | قائمة الموبايل + سنة الفوتر + ظهور العناصر |
| `assets/img/` | صور التصميمات في قسم «أعمالنا» + صورة المشاركة `og-image.jpg` |
| `assets/video/` | فيديوهات قسم «أعمالنا» (mp4 مضغوط) |
| `assets/fonts/` | خط Cairo مستضاف مع الموقع (مش محتاج إنترنت) |
| `sitemap.xml` / `robots.txt` | خرايط السيرش |

## إزاي تحطه لنشاط تاني (استخدامه كقالب)

1. **الاسم والأرقام:** افتح `index.html` وابحث عن `01099858642` و`01017174213` و`المهندس للخدمات الرقمية` وبدّلهم. غيّر كمان `<title>` و`description` ووسوم `og:` و`twitter:` و`canonical`.
2. **اللينك:** بدّل `https://elmohandes-insulation.github.io/mohandes-digital-site/` في `index.html` و`sitemap.xml` و`robots.txt` بلينك الموقع الجديد.
3. **الألوان:** من `styles.css` أول الملف تحت `:root` — `--navy-800` و`--gold` وغيره.
4. **الصور:** حط صورك في `assets/img/` بنفس الأسماء (`design-1..13.jpg` مقاس 4:5 و`design-14..17.jpg` مقاس 16:9) أو غيّر الأسماء في `index.html`. واعمل `og-image.jpg` جديدة بمقاس 1200×630.
5. **الخدمات:** كل خدمة `<article class="card">` — انسخ واحدة أو امسح واحدة.
6. **JSON-LD:** تحت `<script type="application/ld+json">` — عدّل `name` و`telephone` و`areaServed` لو النشاط مختلف.

## النشر على GitHub Pages

1. اعمل مستودع public جديد وارفع الملفات كلها في الـ root.
2. Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `/ (root)` → Save.
3. استنى دقيقة، والموقع بيبقى على `https://<user>.github.io/<repo>/`.

## ملاحظات

- مفيش أي أسعار أو وعود على الموقع، ومفيش عنوان أو مقر — النشاط بيشتغل أونلاين.
- صور التصميمات هي شغل حقيقي معمول لعملاء، ومتركّبة على خلفية فاتحة من غير أي تعديل في التصميم نفسه.
- كل الصور `loading="lazy"` و`alt` مكتوب، والخط مستضاف محليًا عشان السرعة.
- الفيديوهات (5) في قسم «فيديوهات عملناها»: كل واحد `preload="none"` + poster + `muted playsinline`، ومضغوطة 720 بكسل وكل واحد أقل من 2 ميجا، فمش بتتحمّل غير لما حد يدوس تشغيل.
