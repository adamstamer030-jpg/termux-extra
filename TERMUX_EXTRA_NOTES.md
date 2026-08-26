# Termux Extra - سجل التعديلات والأخطاء

## ما هذا المشروع؟
نسخة معدلة من Termux الرسمي باسم **Termux Extra** بـ package name مختلف (`com.termux.extra`)
عشان يتثبت كتطبيق منفصل جنب Termux الأصلي على نفس الجهاز.

---

## التعديلات المطبقة

### 1. `app/build.gradle`
- **applicationId** → `"com.termux.extra"` (بدل `"com.termux"`)
- **TERMUX_PACKAGE_NAME** → `"com.termux.extra"`
- **TERMUX_APP_NAME** → `"Termux Extra"`

### 2. `termux-shared/src/main/java/com/termux/shared/termux/TermuxConstants.java`
- **TERMUX_PACKAGE_NAME** → `"com.termux.extra"`

### 3. `app/src/main/res/xml/shortcuts.xml`
- كل **targetPackage** → `"com.termux.extra"`
- (كان بيوجه New Session للتطبيق الأصلي بدل Termux Extra)

### 4. الأيقونة - تغيير اللون للأخضر `#22C55E`
- `app/src/main/res/mipmap-*/ic_launcher.png` (كل الأحجام)
- `app/src/main/res/mipmap-*/ic_launcher_round.png` (كل الأحجام)
- `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml` → خلفية من `colors.xml`
- `app/src/main/res/mipmap-anydpi-v26/ic_launcher_round.xml` → خلفية من `colors.xml`
- `app/src/main/res/values/colors.xml` → أضيف `ic_launcher_background = #22C55E`
- `fastlane/metadata/android/en-US/images/icon.png`
- `art/ic_launcher2.png` و `art/ic_launcher2_round.png`

### 5. `app/src/main/res/values/strings.xml`
- **TERMUX_APP_NAME** → `"Termux Extra"`

### 6. `.github/workflows/debug_build.yml`
- أضيف خطوة `chmod +x ./gradlew` قبل Build APKs
- (بدونها البناء يفشل بـ Permission denied)

---

## الأخطاء اللي حصلت وحلولها

### ❌ خطأ 1: `Permission denied` على `./gradlew` في Actions
**السبب:** الـ gradlew مش ليه permission تنفيذ على الـ runner
**الحل:** أضف قبل Build APKs في الـ workflow:
```yaml
- name: Make gradlew executable
  run: chmod +x ./gradlew
```
أو في Termux:
```bash
git update-index --chmod=+x gradlew
git commit -m "fix: make gradlew executable"
```

### ❌ خطأ 2: `exec Permission denied` عند فتح التطبيق
**السبب:** النسخة القديمة `v0.118.0` - الـ bootstrap بتاعها بيتنزل بدون صلاحيات تنفيذ كافية
**الحل:** استخدم `v0.119.0-beta.3` - فيها `termux-bootstrap-second-stage.sh` بيتضبط تلقائي

### ❌ خطأ 3: New Session بيفتح Termux الأصلي مش Termux Extra
**السبب:** `shortcuts.xml` كان فيه `targetPackage="com.termux"` hardcoded
**الحل:** تغيير كل `targetPackage` لـ `"com.termux.extra"` في shortcuts.xml

### ❌ خطأ 4: الأيقونة لم تتغير رغم تعديل الـ PNG
**السبب:** Android 8+ بيستخدم Adaptive Icons من ملف XML مش الـ PNG مباشرة
**الحل:** تعديل `mipmap-anydpi-v26/ic_launcher.xml` + إضافة اللون في `colors.xml`

---

## ليه v0.119.0-beta.3 أفضل من v0.118.0؟

| الميزة | v0.118.0 | v0.119.0-beta.3 |
|--------|----------|-----------------|
| Bootstrap second stage | ❌ غير موجود | ✅ موجود - يحل Permission denied |
| Fix Android 16 crash | ❌ | ✅ |
| جلسات متعددة (swipe) | ✅ | ✅ |
| توافق مع bootstrap الحالي | ⚠️ قديم | ✅ محدث |

---

## ملاحظات مهمة

- **لا تخلط** بين APK من GitHub وAPK من F-Droid - signing key مختلف
- أول فتحة للتطبيق هتنزل bootstrap (~70MB) من النت تلقائياً
- بيانات Termux الأصلي محفوظة في `/data/data/com.termux/` ومحدش لمسها
- بيانات Termux Extra في `/data/data/com.termux.extra/` منفصلة تماماً
- لو Bootstrap فشل، امسح بيانات التطبيق من الإعدادات وافتحه تاني
