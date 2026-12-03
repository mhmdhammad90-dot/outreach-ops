# حاسبة Z-score — تطبيق أندرويد

غلاف أندرويد (Capacitor 8) لحاسبة درجة Z الموجودة في `../zscore/index.html`.

- يُبنى تلقائياً عبر GitHub Actions (`.github/workflows/zscore-android.yml`) عند أي تعديل على `zscore/` أو `zscore-android/`.
- آخر نسخة APK: https://github.com/mhmdhammad90-dot/outreach-ops/releases/latest/download/hasibat-zscore.apk
- ملف AAB لـ Google Play في صفحة الإصدار نفسها.
- التوقيع: `signing/zscore-release.p12` (مشفّر)، وكلمة مروره في السر `ZSCORE_KEYSTORE_PASSWORD`.
- رقم الإصدار: `version` في `package.json`، ورقم البناء = 100 + رقم التشغيل.
- يتطلب البناء أن يكون طول كلمة المرور في السر 28 حرفاً بالضبط.
