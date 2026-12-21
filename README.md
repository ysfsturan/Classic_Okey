<h1 align="center">Classic Okey (Klasik Türk Okeyi)</h1>

<p align="center">
  Web-based Classic Turkish Okey &amp; 101 Yüzbir Okey game with 3 AI opponents, 2-tier wooden Istaka rack, smart sorters, and Web Audio API sound effects.<br />
  <em>3 yapay zekâ rakip, 2 katlı ahşap ıstaka, akıllı per sıralayıcılar ve Web Audio API ses efektleri içeren tarayıcı tabanlı Klasik &amp; 101 Yüzbir Okey oyunu.</em>
</p>

<p align="center">
  <a href="https://ysfsturan.github.io/Classic_Okey/">
    <img src="https://img.shields.io/badge/Live%20Demo-Play%20Now-2EA44F?style=flat-square&logo=githubpages&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Audio-Web%20Audio%20API-5E81AC?style=flat-square" alt="Web Audio API" />
  <img src="https://img.shields.io/badge/License-MIT-3B4252?style=flat-square" alt="License: MIT" />
</p>

<p align="center">
  <a href="#english"><img src="https://img.shields.io/badge/Language-English-5E81AC?style=flat-square" alt="English" /></a>
  <a href="#türkçe"><img src="https://img.shields.io/badge/Dil-T%C3%BCrk%C3%A7e-3B4252?style=flat-square" alt="Türkçe" /></a>
</p>

---

## English

### ✨ Features
- **Two Game Modes in One:** Classic Okey (14-tile meld completion &amp; 15th tile finish) and 101 Yüzbir Okey (21/22-tile hands, live meld point calculator, table hand-opening, and penalty tracking).
- **Smart Auto-Sorters:** `Seri Diz` (consecutive runs with 1-slot gaps), `Düz Diz` (same-number color sets), and `Çift Diz` (matching pairs).
- **Green Felt &amp; 28-Slot Wooden Istaka:** 2-tier rack with drag-and-drop tiles across 4 colors plus Fake Okeys (*Sahte Okey*), Okey crown badges, and revealed *Gösterge*.
- **3 AI Opponents (Doğu, Kuzey, Batı):** Evaluates draws, 101 hand-opening thresholds, and dead tile discards across both game modes.
- **Offline Web Audio API Synthesizer:** Procedural sound effects for tile draws, clacks, Istaka sliding, and victory chimes with zero external audio files.
- **Complete 106-Tile Rules Engine:** Standard 14-tile meld &amp; 7-pair winning validator, accurate Okey calculation, and 15th-tile discard finishing.

### 📸 Preview
- **Play Online:** **[https://ysfsturan.github.io/Classic_Okey/](https://ysfsturan.github.io/Classic_Okey/)**
- **Turkish Community Version (oyunati.com):** **[https://oyunati.com/oyun/okey/](https://oyunati.com/oyun/okey/)** — adapted for mobile/narrow screens with touch controls

### 🚀 Quick Start
Play directly via **[Live Demo](https://ysfsturan.github.io/Classic_Okey/)**, double-click [`index.html`](index.html), or serve locally:

```bash
git clone https://github.com/ysfsturan/Classic_Okey.git
cd Classic_Okey
python -m http.server 8080
```

Then visit `http://localhost:8080` in your browser.

---

## Türkçe

### ✨ Özellikler
- **İki Oyun Modu Bir Arada:** Klasik Düz Okey (14 taş per tamamlama ve 15. taş ile bitiş) ve 101 Yüzbir Okey (21/22 taşlı el, canlı 101 per puanı hesaplayıcı, yere el açma ve ceza puanı takibi).
- **Akıllı Sıralayıcılar:** `Seri Diz` (ardışık serileri 1 yuva boşlukla dizer), `Düz Diz` (aynı sayıdaki farklı renkleri gruplar) ve `Çift Diz` (eşleşen çiftleri yan yana dizer).
- **Yeşil Çuha Masa &amp; 28 Yuvalı Ahşap Istaka:** 4 renkte 3B görünümlü taşlar, Sahte Okey taşları, Okey tacı rozeti, açık Gösterge ve sürükle-bırak dizilim.
- **3 Akıllı Yapay Zekâ Rakip (Doğu, Kuzey, Batı):** Hem Klasik hem 101 modunda stratejik taş çeker, açma eşiğini değerlendirir ve işlevsiz taşları atar.
- **Çevrimdışı Web Audio API Ses Sentezleyicisi:** Harici MP3 dosyası olmadan taş çekme, şaklama, ıstaka kaydırma ve galibiyet sesleri üretir.
- **Tam 106 Taşlık Kural Motoru:** Doğru Gösterge/Okey hesaplaması, 14 taş per ve 7 çift kazanç doğrulaması.

### 📸 Önizleme
- **Canlı Oyna:** **[https://ysfsturan.github.io/Classic_Okey/](https://ysfsturan.github.io/Classic_Okey/)**
- **Türkçe Oynanabilir Sürüm (oyunati.com):** **[https://oyunati.com/oyun/okey/](https://oyunati.com/oyun/okey/)** — dar ekran/mobil ve dokunmatik kontrollere uyarlanmış sürüm

### 🚀 Kurulum ve Hızlı Başlangıç
Doğrudan **[Canlı Demo](https://ysfsturan.github.io/Classic_Okey/)** üzerinden oynayabilir, [`index.html`](index.html) dosyasını tarayıcıda açabilir veya yerelde başlatabilirsiniz:

```bash
git clone https://github.com/ysfsturan/Classic_Okey.git
cd Classic_Okey
python -m http.server 8080
```

Ardından tarayıcıda `http://localhost:8080` adresini açın.

---

## 📁 Proje Yapısı / Project Structure

```text
Classic_Okey/
├── index.html        # Table layout, seats & Istaka DOM
├── style.css         # Green felt, 3D tiles & animations
├── js/
│   ├── audio.js      # Web Audio API sound synthesizer
│   ├── engine.js     # 106-tile deck, melds & AI rules
│   ├── ui.js         # Istaka & table renderer
│   └── app.js        # Game loop & player event handlers
├── .gitignore        # Git ignore rules
├── LICENSE           # MIT License
└── README.md
```

## 📄 Lisans / License

Bu proje [MIT License](LICENSE) altında lisanslanmıştır.  
*(This project is open-source under the [MIT License](LICENSE).)*

---

<p align="center">
  Made w/❤️ by <strong>Yusuf Sami Turan</strong> ·
  <a href="https://ysfsturan.github.io/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/yusufsamituran/">LinkedIn</a>
</p>
