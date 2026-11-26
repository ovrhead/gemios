# Gemios 🚀

**Google Gemini** iOS uygulaması — WebView wrapper, unsigned IPA.  
iOS **15.8.8** için optimize edilmiş, **GitHub Actions** ile otomatik build.

---

## 📦 Özellikler

- ✅ **iOS 15.8.8** desteği
- ✅ **Unsigned IPA** — sideload ile yüklenebilir
- ✅ **Google Gemini** tam deneyim (`gemini.google.com`)
- ✅ **Desktop user-agent** — mobil kısıtlamaları bypass
- ✅ **WKWebView** — Google login otomatik çalışır
- ✅ **GitHub Actions** — Windows'tan push, macOS runner'da build

---

## 🔧 Kurulum (Sideload)

### 1️⃣ IPA İndir
GitHub'da **Actions** sekmesine git → en son workflow'u seç → **Artifacts** bölümünden `gemios-unsigned-ipa.zip` indir ve aç.

### 2️⃣ iPhone'a Yükle

| Araç | Windows Desteği | Yöntem |
|------|----------------|--------|
| **AltStore** | ✅ Var | [AltServer](https://altstore.io/) kur → USB bağla → IPA'yı yükle (7 günde bir yenile) |
| **Sideloadly** | ✅ Var | [Sideloadly](https://sideloadly.io/) indir → Apple ID gir → IPA'yı seç |
| **TrollStore** | ⚠️ Jailbreak gerekli | iOS 15.8.8 uyumluluğunu kontrol et, kalıcı yükleme |
| **Esign (cihaz üzerinde)** | ❌ | IPA'yı AirDrop ile iPhone'a gönder → Esign ile imzala |

### 3️⃣ Güven Ayarı
iPhone'da: **Ayarlar → Genel → VPN ve Cihaz Yönetimi** → Apple ID'ni seç → **Güven**

---

## 🛠️ Yerel Geliştirme (macOS gerekli)

```bash
git clone https://github.com/ovrhead/gemios.git
cd gemios
npm install
npx cap add ios      # İlk seferlik
npx cap sync ios     # Web varlıklarını iOS'a kopyala
npx cap open ios     # Xcode'u aç
```

Xcode'da **Product → Archive** → **Distribute App** → **Ad Hoc** seçip IPA'yı export et.

---

## 🚀 GitHub Actions Build

Her push otomatik tetikler:
1. Node.js 20 kur
2. Capacitor iOS projesi oluştur
3. Xcode ile unsigned archive yap
4. IPA olarak paketleyip artifact'a yükle

**Manuel trigger:** GitHub'da **Actions** → **Build Unsigned IPA** → **Run workflow**

---

## 🎨 Nasıl Çalışır?

### 1. Desktop User-Agent
Gemini mobil tarayıcılarda sınırlı arayüz sunar. Capacitor config'de:
```json
"preferredContentMode": "desktop"
```
Bu ayar WKWebView'e masaüstü Safari kimliği verir.

### 2. Google Login
WKWebView otomatik olarak Safari çerezlerini kullanır — ayrı bir login flow'u gerekmez.

### 3. UI Patches
`www/index.html` içinde Gemini arayüzünden gereksiz elemanları gizleyen CSS injectionları var (banner, download prompts vs.).

---

## 📱 Sistem Gereksinimleri

| Öğe | Minimum | Önerilen |
|-----|---------|----------|
| **iOS** | 15.0 | 15.8.8 |
| **Xcode** (build için) | 14.x | 15.x |
| **Node.js** | 18.x | 20.x |
| **macOS** (CI runner) | 12 Monterey | 14 Sonoma |

---

## 📄 Lisans

MIT License — kullanmakta özgürsünüz.

---

## 🤝 Katkı

PR'lar kabul edilir! Öneriler:
- [ ] In-app dark mode toggle
- [ ] Push notification desteği
- [ ] Custom splash screen
- [ ] Offline mode fallback

---

## ⚠️ Yasal Uyarı

Bu proje **educational/personal use** içindir. Google Gemini'nin kullanım şartlarına uymak kullanıcının sorumluluğundadır. Unsigned IPA'lar App Store dışında dağıtıldığı için Apple'ın geliştirici program kurallarına tabi değildir, ancak cihazınızda sideload ile çalıştırabilirsiniz.

---

**Yapımcı:** [@ovrhead](https://github.com/ovrhead)  
**Repo:** [github.com/ovrhead/gemios](https://github.com/ovrhead/gemios)
