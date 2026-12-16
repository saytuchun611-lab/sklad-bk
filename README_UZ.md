# СКЛАД — iPhone ilovasi (Safari'siz)

Bu loyiha `skladbk-15.vercel.app` dagi СКЛАД tizimini iPhone uchun alohida ilova oynasiga joylaydi. Ilova ochilganda Safari ilovasi ishga tushmaydi. iOS ichidagi WKWebView ishlaydi.

## Nimalar tayyorlangan

- Ilova nomi: `СКЛАД`
- Bundle ID: `kg.alimobile.sklad`
- iPhone uchun app icon
- iPhone ekranining pastki qismida Товары / Продано / История / Выйти navigatsiyasi
- IMEI skaneri uchun kamera ruxsati
- Web sahifa fayllari ilova ichiga joylanadi; Vercel sahifasini ochishga bog'lanmagan
- Firebase login va Firestore bazasi, shuningdek ZXing skaner kutubxonasi internetdan foydalanadi

**Internet kerak:** telefon ma'lumotlari Firebase bazasiga yuboriladi. Shu sabab internet bo'lmasa login va ma'lumotlarni sinxronlash ishlamaydi. Kamera ishlashi uchun iPhone so'raganda Camera ruxsatini bering.

## MacBook'siz IPA yaratish

Bu papkada `codemagic.yaml` bor. U Codemagic bulutidagi macOS kompyuterida iOS loyihasini yig'ib, Windows'da imzolab o'rnatish uchun `Sklad-unsigned.ipa` faylini chiqaradi.

1. GitHub.com saytida yangi **Private repository** yarating. Masalan: `ali-mobile-sklad-ios`.
2. Shu papkadagi barcha fayllarni repository'ning asosiy papkasiga yuklang. `codemagic.yaml` eng yuqori darajada turishi kerak.
3. Codemagic.io saytiga kiring va GitHub orqali ulang.
4. **Add application** orqali shu repository'ni tanlang.
5. Codemagic build sozlamalarida `codemagic.yaml` konfiguratsiyasini ishlating va build'ni boshlang.
6. Build tugagach, **Artifacts** bo'limidan `Sklad-unsigned.ipa` faylini yuklab oling.

## Windows kompyuterdan iPhone'ga o'rnatish

1. Windows'ga iTunes'ni Apple rasmiy saytidan va Sideloadly'ni `https://sideloadly.io` saytidan o'rnating.
2. iPhone'ni USB kabel bilan ulang va iPhone'da **Trust This Computer** ni bosing.
3. Sideloadly'ni ishga tushiring, `Sklad-unsigned.ipa` faylini tanlang va o'zingizning Apple ID'ingiz bilan imzolang.
4. **Start** ni bosing. O'rnatilgandan keyin kerak bo'lsa iPhone'da **Settings → Privacy & Security → Developer Mode** ni yoqing va qurilmani qayta ishga tushiring.
5. Zarur bo'lsa, **Settings → General → VPN & Device Management** ichida ishlab chiquvchi profiliga Trust bering.
6. Bosh ekranda `СКЛАД` ikonkasini bosing. Safari ochilmasdan alohida ilova ishga tushadi.

## Bepul Apple ID cheklovi

Bepul Apple ID bilan imzolangan sideload ilova odatda 7 kundan keyin qayta imzolanishi/yangilanishi kerak. Sideloadly avtomatik yangilash uchun Windows kompyuter USB yoki Wi-Fi orqali mavjud bo'lishini talab qiladi. Bepul profil bilan bir vaqtda o'rnatiladigan sideload ilovalar soni ham cheklangan. Doimiyroq tarqatish va TestFlight uchun Apple Developer Program talab qilinadi.

## Muhim texnik eslatma

Bu Safari ilovasiga shortcut emas. Bu Capacitor asosidagi mustaqil iOS app paketi bo'lib, ichida WKWebView ishlaydi. Hozirgi saytdagi HTML/JS funksiyalari saqlangan. Kamera skanerini real iPhone'da birinchi build'dan keyin sinab ko'ring; iOS ruxsat oynasida kameraga ruxsat berish kerak.
