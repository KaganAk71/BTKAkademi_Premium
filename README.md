<div align="center">

# BTKAkademi Premium

<p>
  <b>Sınırsız Video Hızlandırıcı & Otonom AES-128 Medya İndirici Tarayıcı Eklentisi</b>
</p>

<p>
  <a href="#türkçe">🇹🇷 Türkçe</a> •
  <a href="#english">🇬🇧 English</a> •
  <a href="#tech-stack">🛠️ Tech Stack / Teknoloji Stack</a> •
  <a href="#star-history">📈 Star History</a>
</p>

<p>
  <img src="https://img.shields.io/github/stars/KaganAk71/BTKAkademi_Premium?style=for-the-badge&color=ff0080" alt="GitHub Stars" />
  <img src="https://img.shields.io/github/forks/KaganAk71/BTKAkademi_Premium?style=for-the-badge&color=00eaff" alt="GitHub Forks" />
  <img src="https://img.shields.io/github/issues/KaganAk71/BTKAkademi_Premium?style=for-the-badge&color=ffe600" alt="GitHub Issues" />
  <img src="https://img.shields.io/github/license/KaganAk71/BTKAkademi_Premium?style=for-the-badge&color=7CFF00" alt="License" />
</p>

<p>
  <em>An advanced, local-first browser extension for unlimited Cinema8 playback speed and autonomous AES-128 HLS media downloading.</em><br/>
  <em>BTK Akademi'deki Cinema8 video oynatıcısı için sınırsız hızlandırma ve otonom AES-128 HLS medya indirme sunan yerel tarayıcı eklentisi.</em>
</p>

</div>

---

## Preview / Önizleme

<p align="center">
  <img src="Screenshots/image.png" alt="BTKAkademi Premium Screenshot" width="90%" />
</p>

---

<h2 id="tech-stack">🛠️ Tech Stack / Teknoloji Stack</h2>

<div align="center">

![Manifest V3](https://img.shields.io/badge/Manifest_V3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_ES2022-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![WebCrypto API](https://img.shields.io/badge/WebCrypto_API-111827?style=for-the-badge&logo=letsencrypt&logoColor=white)
![Mux.js](https://img.shields.io/badge/Mux.js-FF6F00?style=for-the-badge)

</div>

| Katman / Layer | Teknoloji / Technology | Açıklama / Description |
| :--- | :--- | :--- |
| **Extension Core** | **Browser Extension (Manifest V3)** | Arka plan ağ/HLS yakalama ve sayfa içi komut enjeksiyonu (`manifest.json`, `background.js`, `content.js`) |
| **Decryption & Remuxing** | **WebCrypto API & `mux.min.js`** | AES-128 şifreli HLS segmentlerini yerel olarak çözme ve MP4 / TS / WAV formatlarına dönüştürme (`downloader.js`) |
| **Popup & Downloader UI** | **HTML5, CSS3 & Vanilla JavaScript** | Hız kontrolü, hızlı tamamlama ve indirme yöneticisi arayüzü (`popup.html`, `popup.js`, `downloader.html`) |
| **Privacy** | **100% Local Processing** | Tüm şifre çözme ve medya birleştirme işlemleri tarayıcı içinde yerel olarak çalışır |

---

<h2 id="türkçe">🇹🇷 Türkçe</h2>

### BTKAkademi Premium Nedir?

**BTKAkademi Premium**, BTK Akademi altyapısında kullanılan **Cinema8** video sistemindeki kısıtlamaları kaldıran, **yerel çalışan** ve **gizlilik odaklı** gelişmiş bir tarayıcı eklentisidir.

Sisteminizin izin verdiği ölçüde videoları sınırsızca hızlandırmanıza, dersleri tek tıkla tamamlamanıza ve arka planda AES-128 ile şifrelenmiş HLS video akışlarını (`m3u8`) yerel olarak çözerek bilgisayarınıza indirmenize olanak tanır.

### 🚀 Özellikler
- ⚡ **Sınırsız Hız Kontrolü:** Tarayıcı sınırlarına takılmadan video hızını dilediğiniz gibi artırın (`1x`, `2x`, `4x`, `8x`, `16x` ve arası).
- 🔒 **Otonom AES-128 Şifre Çözücü:** Şifreli video segmentlerini WebCrypto API kullanarak yerel olarak çözer ve birleştirir.
- 📦 **Çoklu Format Desteği:** İndirilen medyaları **MP4** (Önerilen), **TS** (Ham Akış) veya **WAV** (Sadece Ses) olarak kaydedin.
- 🏁 **Hızlı Bitir (Quick Complete):** İzlediğiniz dersi tek tıkla veya kısayolla anında `%100` tamamlandı olarak işaretleyin.
- 📸 **Gelişmiş Ekran Görüntüsü:** HTML5 Canvas üzerinden videonun o anki karesini yüksek kalitede yakalayıp kaydedin.
- 🎹 **Özelleştirilebilir Kısayollar:** Hızlandırma, yavaşlatma, tamamlama ve ekran görüntüsü işlemlerini klavyenizden yönetin.

### ⚙️ Kurulum (Geliştirici Modu)
1. Bu depoyu klonlayın veya ZIP olarak indirin:
   ```bash
   git clone https://github.com/KaganAk71/BTKAkademi_Premium.git
   ```
2. Tarayıcınızın eklenti yönetimi sayfasına gidin:
   - **Chrome / Edge / Brave:** `chrome://extensions/`
   - **Firefox:** `about:debugging#/runtime/this-firefox`
3. Sağ üstteki **"Geliştirici Modu" (Developer Mode)** seçeneğini aktif edin.
4. **"Paketlenmemiş öğe yükle" (Load unpacked)** butonuna tıklayın ve bu klasörü seçin. *(Firefox için `manifest.json` dosyasını seçerek geçici eklenti olarak yükleyebilirsiniz.)*

### 🧪 Kullanım
1. BTK Akademi üzerinden bir video ders sayfası açın.
2. Eklenti arka planda video akışını (`master.m3u8`) otomatik olarak yakalayacaktır.
3. Açılır menüden (Popup) video hızını ayarlayabilir veya **Hızlı Bitir** butonunu kullanabilirsiniz.
4. **İndiriciyi Aç** butonuna tıklayarak açılan arayüzden istediğiniz kaliteyi ve formatı seçip indirmeyi başlatabilirsiniz.

---

<h2 id="english">🇬🇧 English</h2>

### What is BTKAkademi Premium?

**BTKAkademi Premium** is an advanced, privacy-focused browser extension designed to lift limitations on the **Cinema8** video player used by the BTK Akademi platform.

It lets you increase video playback speed without restrictions, mark lectures as completed in one click, and autonomously decrypt AES-128 encrypted HLS streams (`m3u8`) locally in your browser.

### 🚀 Features
- ⚡ **Infinite Speed Control:** Break past default player limits and scale playback speed up to `16x` or more.
- 🔒 **Autonomous AES-128 Decryptor:** Decrypts encrypted video chunks locally on the fly using the browser's native WebCrypto API.
- 📦 **Multiple Output Formats:** Export downloaded media as **MP4** (Recommended), **TS** (Raw Stream), or **WAV** (Audio Only).
- 🏁 **Quick Complete:** Mark the active lecture/video as `100%` completed instantly with a single click or hotkey.
- 📸 **Video Frame Screenshot:** Capture and download high-quality screenshots directly from the HTML5 Canvas player.
- 🎹 **Customizable Hotkeys:** Manage speed adjustments, completion, and screenshots with keyboard shortcuts.

### ⚙️ Installation (Developer Mode)
1. Clone or download this repository:
   ```bash
   git clone https://github.com/KaganAk71/BTKAkademi_Premium.git
   ```
2. Navigate to your browser's extensions page:
   - **Chrome / Edge / Brave:** `chrome://extensions/`
   - **Firefox:** `about:debugging#/runtime/this-firefox`
3. Enable **Developer Mode** in the top right corner.
4. Click **Load unpacked** and select this project directory.

### 🧪 Usage
1. Open a video lecture page on BTK Akademi.
2. The extension automatically captures the video stream (`master.m3u8`) in the background.
3. Adjust playback speed or trigger **Quick Complete** from the popup menu.
4. Click **Open Downloader** to pick your preferred quality and output format (`MP4`, `TS`, or `WAV`).

---

## 🗺️ Roadmap / Yol Haritası

- [x] Core Extension Architecture (Manifest V3)
- [x] AES-128 Decryption Engine (WebCrypto)
- [x] Multi-Format Remuxer (MP4 / TS / WAV via Mux.js)
- [x] Speed Injector & Custom Hotkeys
- [x] Quick Complete Integration
- [x] Turkish & English Support
- [ ] Cloud Sync for Settings
- [ ] Auto-Skip Quizzes

---

## 🤝 Contributing / Katkı

Pull request, issue ve fikirler memnuniyetle karşılanır!  
Contributions, issues, and feature requests are welcome!

---

<h2 id="star-history">📈 Star History</h2>

<a href="https://www.star-history.com/?repos=KaganAk71%2FBTKAkademi_Premium&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/image?repos=KaganAk71/BTKAkademi_Premium&type=date&theme=dark&legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/image?repos=KaganAk71/BTKAkademi_Premium&type=date&legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/image?repos=KaganAk71/BTKAkademi_Premium&type=date&legend=top-left" />
  </picture>
</a>

---

## Destek / Support

Eğer bu projeyi beğendiyseniz sağ üstten `☆ Star` vererek destek olabilirsiniz!  
If you like this project, please consider giving it a `☆ Star` on GitHub to show your support!

<p>
  <a href="https://github.com/KaganAk71/BTKAkademi_Premium/stargazers">
    <img src="https://img.shields.io/github/stars/KaganAk71/BTKAkademi_Premium?style=social" alt="Star on GitHub" />
  </a>
</p>
