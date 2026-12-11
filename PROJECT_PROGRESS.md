# سجل تقدم المشروع وحالة التنفيذ (Project Progress & Handover Log)
> **حالة المشروع:** مكتمل من حيث البنية الكاملة وأكواد التطبيق الأصلية (`Kotlin + Jetpack Compose`) واختبارات الوحدة وإعداد البناء التلقائي (`GitHub Actions`).

---

## 1. القواعد الصارمة للمشروع (Constitution Rules)
1. **التقنية:** تطبيق أندرويد أصلي فقط (**Kotlin + Jetpack Compose**)، أقل إصدار مدعوم `API 26 (Android 8.0)`.
2. **العمل دون إنترنت (Offline-First):** لا توجد صلاحية `android.permission.INTERNET` في `AndroidManifest.xml`.
3. **الأمان والصلاحيات:** المعلم لا يستطيع تعديل الجدول؛ يُقبل ملف `.tsch` مع التحقق من الإصدار والتوقيع الرقمي `Ed25519`، ووضع الإدارة محمي بـ `PIN` مشفر عبر `Android Keystore + PBKDF2`.
4. **الواجهة:** واجهة عربية بالكامل تدعم `RTL`.
5. **جودة الكود:** جميع الملفات أقل من الحد الأقصى (300 سطر) دون إضافات غير ضرورية.
6. **الاختبارات:** مضمّنة في `app/src/test/java/com/idealschool/teacheralarm/CoreScheduleAndPlannerTest.kt`.

---

## 2. الخطوات التي تم تنفيذها بالكامل (Completed Steps)
- [x] **المرحلة 0 (الأساس):** `settings.gradle.kts`، `gradle/libs.versions.toml`، `app/build.gradle.kts`، `AndroidManifest.xml` (بدون الإنترنت)، `strings.xml`، `file_paths.xml`، و `ScheduleModels.kt`.
- [x] **المرحلة 1 (النواة والاختبارات):** `ScheduleParser.kt`، `VersionChecker.kt`، `Ed25519SignerAndVerifier.kt`، `AlarmPlanner.kt` (دالة نقية للـ 7 أيام القادمة مع مراعاة الاستثناءات والإجازات والفترات المعدّلة)، و `CoreScheduleAndPlannerTest.kt`.
- [x] **المرحلة 2 (نظام المنبهات والبطارية):** `AlarmScheduler.kt` (`AlarmManager.setAlarmClock` / `setAndAllowWhileIdle`)، `AlarmReceiver.kt`، `AlarmRingActivity.kt`، `BootReceiver.kt`، `DailyRescheduleWorker.kt`، وشاشة الإعدادات والبطارية `SettingsAndBatteryScreen.kt`.
- [x] **المرحلة 3 (واجهة المعلم):** استيراد `.tsch` عبر منتقي الملفات و`Intent Filter`، اختيار المعلم وحفظه في `DataStore`، عرض جدول اليوم والأسبوع (`TodayAndWeekScreen.kt`)، وتخصيص دقائق التنبيه `N`.
- [x] **المرحلة 4 (وضع الإدارة والتوقيع):** `AdminSecurityManager.kt` (`Android Keystore AES-GCM + PBKDF2`)، `AdminScreen.kt` لإدارة المعلمين والحصص والإجازات وتوليد مفاتيح `Ed25519` وتوقيع ومشاركة `.tsch`.
- [x] **المرحلة 5 (البناء الآلي والاختبار):** إعداد `.github/workflows/build-apk.yml` لتشغيل اختبارات الوحدة وبناء APK تلقائياً.

---

## 3. الخطوة الحالية قيد التنفيذ (Current Step In-Progress)
- لا توجد خطوات برمجية متبقية ضمن النطاق الأساسي؛ المشروع جاهز للبناء عبر `./gradlew testDebugUnitTest assembleDebug` أو عبر GitHub Actions، ثم الاختبار الميداني على أجهزة المعلمين الفعلية (Samsung / Xiaomi / Oppo / Pixel).

---

## 4. باقي الخطوات المتبقية (Optional Post-MVP / Field QA)
- [ ] اختبار ميداني فعلي على أجهزة Samsung و Xiaomi/Oppo و Pixel بعد خمول طويل وإعادة تشغيل الهاتف.
- [ ] ميزات اختيارية لاحقة: ويدجت الحصة القادمة، ومشاركة الجدول كصورة.
