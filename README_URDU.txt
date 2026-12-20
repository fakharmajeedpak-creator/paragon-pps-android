Paragon PPS Android Project

یہ Android WebView پروجیکٹ آپ کی PPS SOFTWARE.html فائل کو ایپ میں کھولتا ہے۔

APK بنانے کا آسان موبائل طریقہ (GitHub Actions):
1) GitHub پر نیا repository بنائیں۔
2) اس ZIP کے اندر موجود pps_android فولڈر کے تمام مواد repository میں upload کریں۔
3) GitHub repository میں Actions ٹیب کھولیں۔
4) Build Paragon PPS APK workflow منتخب کرکے Run workflow دبائیں۔
5) مکمل ہونے کے بعد workflow run کے نیچے Artifacts سے ParagonPPS-debug-apk ڈاؤن لوڈ کریں۔
6) ZIP extract کریں؛ app-debug.apk انسٹال کریں۔

اہم حدود:
- یہ debug APK ہے، عوامی تقسیم کے لیے signed release نہیں۔
- اصل HTML میں Tailwind, Chart.js, QRCode.js, face-api.js, jsQR اور Google Fonts کے CDN links موجود ہیں۔
  اس لیے موجودہ پروجیکٹ پہلی مرتبہ ان اجزاء کو لوڈ کرنے کے لیے انٹرنیٹ مانگ سکتا ہے؛ مکمل offline بنانے کے لیے
  ان لائبریریوں اور face models کو مقامی assets میں شامل کرنا اور پھر ٹیسٹ کرنا باقی ہے۔
- QR/Face camera، backup/restore، printing اور IndexedDB کو حقیقی فون پر ٹیسٹ کرنا ضروری ہے۔
- APK کی کامیاب compilation اور فون پر درست کام کرنے کی ضمانت build/test کے بعد ہی دی جا سکتی ہے۔
