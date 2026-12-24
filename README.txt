الذهب والدولار — باكدج جاهز للرفع على GitHub Pages
=====================================================

الملفات (كلها في جذر الريبو، مفيش فولدرات):
  index.html                الصفحة
  manifest.webmanifest      بيانات التطبيق (الاسم والأيقونات واللون)
  service-worker.js         بيخلي الصفحة تفتح من غير نت
  icon-192.png              أيقونة
  icon-512.png              أيقونة
  icon-maskable-192.png     أيقونة (الشكل الدائري على أندرويد)
  icon-maskable-512.png     أيقونة (الشكل الدائري على أندرويد)

خطوات الرفع من الموبايل:
  1. افتح github.com واعمل حساب (لو مفيش) وفعّل الإيميل.
  2. من الرئيسية: علامة + فوق → New repository.
  3. الاسم: gold-eg (حروف إنجليزي من غير مسافات). اختار Public. Create repository.
  4. في الصفحة الجديدة اضغط "uploading an existing file".
  5. فك ضغط الـ zip على التليفون، واختار الملفات السبعة كلها وارفعها.
  6. اضغط Commit changes.
  7. Settings → Pages → Source: Deploy from a branch، Branch: main، Folder: / (root) → Save.
  8. استنى دقيقتين، واللينك هيظهر: https://اسم-حسابك.github.io/gold-eg/
  9. افتح اللينك في كروم → ⋮ → إضافة إلى الشاشة الرئيسية.

ملاحظات:
  - الريبو لازم يكون Public.
  - أول نشر بياخد دقيقة أو دقيقتين. لو ظهر 404 استنى واعمل Refresh.
  - لو عدّلت index.html بعدين: Add file → Upload files بنفس الاسم → Commit. اللينك بيفضل زي ما هو.
  - لو غيّرت الصفحة بشكل كبير، غيّر رقم CACHE في أول service-worker.js من gold-v1 لـ gold-v2 عشان المتصفحات تسيب النسخة القديمة.
