# ملامح — طريقة البناء والتحديث

الموقع: https://nasryehiaahmed-lab.github.io/malameh/
الريبو: https://github.com/nasryehiaahmed-lab/malameh
الباكدج: `com.malameh.app`

## الملفات
- `index.html` — التطبيق كله (HTML + CSS + JS + بيانات التمارين + رسومات SVG) في ملف واحد. أي تعديل في المحتوى أو التصميم بيتم هنا.
- `sw.js` + `manifest.json` + `icon-192.png` / `icon-512.png` — الأوفلاين والتسطيب كـPWA.
- `malameh-vN.apk` — نسخ الأندرويد (كل نسخة باسم رقمها).

## مفتاح التوقيع (مهم — من غيره كل تحديث هيحتاج مسح وتسطيب من الأول)
- الملف: `malameh-keystore.jks` على جوجل درايف (حساب nasryehiaahmed@gmail.com)، File ID: `1X444npbn0TrWaWAMQ1Ic3kscYSZg__UW`
- الباسورد: في الـvault باسم **«Malameh APK signing key»** (username: `malameh`).
- alias: `malameh`
- بصمة الشهادة SHA-256: `38b1e7e4ba5f481bd05dbc1d461f3adf9612961c1d4a1803e09bb9114737fbf4`

## بناء APK (بدون Android Studio)
الأدوات (بتتحمّل مرة واحدة):
```
curl -O https://dl.google.com/android/repository/build-tools_r34-linux.zip   # aapt2, zipalign, lib/d8.jar, lib/apksigner.jar
curl -O https://dl.google.com/android/repository/platform-35_r02.zip          # android-35/android.jar
curl -O https://repo1.maven.org/maven2/org/eclipse/jdt/ecj/3.33.0/ecj-3.33.0.jar  # بديل javac (بيئة فيها JRE بس)
```
الخطوات (المشروع في `android/`: AndroidManifest.xml + res/ + java/ + assets/index.html):
```
aapt2 compile --dir res -o compiled.flata
aapt2 link -o unsigned.apk -I android.jar --manifest AndroidManifest.xml -R compiled.flata \
  --java gen --min-sdk-version 24 --target-sdk-version 35 --auto-add-overlay -A assets
java -jar ecj.jar -source 1.8 -target 1.8 -bootclasspath android.jar -classpath android.jar \
  -d classes java/com/malameh/app/MainActivity.java gen/com/malameh/app/R.java
java -cp lib/d8.jar com.android.tools.r8.D8 --lib android.jar --min-api 24 --output dex classes/com/malameh/app/*.class
(cd dex && zip -X ../unsigned.apk classes.dex)
zipalign -p -f 4 unsigned.apk aligned.apk
apksigner sign --ks malameh-keystore.jks --ks-key-alias malameh \
  --ks-pass file:ks1.txt --key-pass file:ks2.txt --out malameh-vN.apk aligned.apk   # كل ملف فيه الباسورد في سطر
apksigner verify --print-certs malameh-vN.apk
```
ملاحظة: `apksigner` بيقرأ الباسورد من ملف سطر واحد لكل `--ks-pass` و`--key-pass` — استخدم ملفين منفصلين.

## النشر
1. ارفع الملفات من صفحة `/<repo>/upload/main` (GitHub web).
2. الـPages مبني على branch `main` / root، بيحدّث لوحده بعد ~30–60 ثانية.
3. بعد كل نشر: اتأكد إن `https://nasryehiaahmed-lab.github.io/malameh/` بيفتح، وإن لينك الـAPK الجديد بيرجع 200.

## قبل ما ترفع نسخة جديدة
- غيّر رقم النسخة في `AndroidManifest.xml` (`versionCode` / `versionName`) واسم الملف `malameh-vN.apk`.
- سيب النسخ القديمة موجودة لو المستخدم محتاجها.
