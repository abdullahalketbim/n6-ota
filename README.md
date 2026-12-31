# Nissan N6 — مركز التحديثات الهوائية الدائمة (OTA Hub)

هذا المستودع هو خادم التحديثات الهوائية الدائم لتطبيق **N6 WallLauncher** وخلفيات شاشة نيسان N6 (`2560×1440`) وتطبيق المترجم **ABD N6**.

## رابط التحديث الهوائي الدائم (OTA URL)

```text
https://raw.githubusercontent.com/abdullahalketbim/n6-ota/main/n6_ota.json
```

هذا الرابط مُعد تلقائياً كرابط افتراضي داخل **`N6 WallLauncher v1.2`** وما بعدها.

---

## كيف تضيف خلفية صورة أو فيديو `MP4` جديدة من جوالك أو الماك؟

1. ادخل مجلد **`wallpapers/`** ← اضغط **Add file** ← **Upload files** وارفع الصورة (`.jpg`/`.png`) أو الفيديو (`.mp4`) باسم إنجليزي بدون مسافات (مثلاً `desert_night.jpg` أو `aurora_loop.mp4`).
2. افتح ملف **`n6_ota.json`** ← اضغط أيقونة القلم (Edit) وأضف عنصراً جديداً داخل قائمة `"wallpapers"`:
   ```json
   {
     "id": "ota_my_new_wp_1",
     "titleAr": "اسم الخلفية بالعربي",
     "titleEn": "Wallpaper Name",
     "type": "image",
     "url": "https://raw.githubusercontent.com/abdullahalketbim/n6-ota/main/wallpapers/desert_night.jpg"
   }
   ```
   *(ولفيديو `MP4` اجعل `"type": "video"` ورابط الملف `.mp4`.)*
3. احفظ التعديل (`Commit changes`)، ثم في السيارة اضغط **الخلفيات ← تحديث هوائي OTA** وستنزل الخلفية الجديدة تلقائياً!

---

## كيف تنشر تحديثاً جديداً لتطبيق `N6 WallLauncher`؟

1. من تبويب **Releases** أنشئ إصداراً جديداً (مثلاً `v1.3`) وارفع فيه ملف `N6-WallLauncher-v1.3.apk`.
2. عدّل في ملف **`n6_ota.json`** القيم الثلاث:
   - `"latestVersionCode": 4`
   - `"latestVersionName": "1.3"`
   - `"apkUrl": "https://github.com/abdullahalketbim/n6-ota/releases/download/v1.3/N6-WallLauncher-v1.3.apk"`
3. في السيارة، افتح **الإعدادات ← فحص وتحديث هوائي الآن** ← اضغط **تثبيت التحديث**.
