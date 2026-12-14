# ATLAS — Android & GitHub Pages Kurulum Paketi

Bu paket, **ATLAS — Konuşma Pratiği & İletişim Stüdyosu** uygulamasını GitHub Pages üzerinden yayınlayıp Android telefonuna uygulama simgesi ve bildirim desteğiyle kurman için hazırlandı.

## Paket İçeriği
- `index.html` — Uygulamanın tamamı (75 senaryo, 1.195 kelime & cümle, sesli AI partner, bildirim sistemi)
- `manifest.json` — Android tam ekran uygulama (PWA) kimlik dosyası
- `sw.js` — Çevrimdışı önbellek ve Android bildirim servisi (Service Worker)
- `icon-192.png` / `icon-512.png` — Poseidon mızrağı uygulama ikonları

## 3 Adımda GitHub Pages + Android Kurulumu
1. **GitHub Deposu Oluştur:** [github.com/new](https://github.com/new) üzerinden `atlas-app` adında yeni bir **Public** depo aç.
2. **Dosyaları Yükle:** Bu ZIP'in içindeki 5 dosyayı (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) doğrudan deponun ana dizinine yükleyip **Commit** et.
3. **GitHub Pages'i Aç:** Depo ayarlarında **Settings → Pages → Branch: `main` / `/ (root)` → Save** seç. 1 dakika içinde `https://<kullanici-adin>.github.io/atlas-app/` linkin aktif olacak.

## Android Telefona Yükleme
1. Oluşan GitHub Pages linkini Android telefonunda **Chrome** ile aç.
2. Sağ üst menüden (**⋮**) **Uygulamayı Yükle** (veya *Ana Ekrana Ekle*) seçeneğine dokun.
3. Poseidon mızrağı logolu **ATLAS** ana ekranına kurulur. Uygulamayı açıp üst bardaki **Bildirim** butonundan izin vererek günlük pratik bildirimlerini aktif edebilirsin.

> İsteğe bağlı APK: Doğrudan `.apk` dosyası üretmek istersen yayındaki GitHub Pages linkini [pwabuilder.com](https://www.pwabuilder.com/) adresine yapıştırıp tek tıkla Android APK/AAB paketi alabilirsin.
