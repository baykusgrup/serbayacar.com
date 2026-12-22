# Serbay ACAR — serbayacar.com

Eski **serbayacar.com** WordPress yedeklerinden (`cpmove-serb4103.tar.gz`, 2019 ve
`backup-11.7.2017_11-05-43_serb4103.tar.gz`, 2017) kurtarılan gerçek içerikle
hazırlanmış, [Vercel](https://vercel.com)'de yayınlanabilen bağımsız statik portfolyo
sitesi. PHP/MySQL gerektirmez; ham HTML + CSS + JS kullanılır.

## İçerik

- **Hero:** 2016 tasarımındaki orman arka planı (`SerbayACAR.png` → `assets/forest-bg.jpg`),
  `v1` sitesinden profil fotoğrafı (`assets/serbay.jpg`) ve "Yazılım Geliştirici /
  Android Geliştirici" başlığı korundu.
- **Hakkımda:** `v1` statik sitesindeki (2017) özgün biyografi metni.
- **Deneyim & Eğitim:** WordPress veritabanındaki *Öz Geçmiş* sayfasından
  (Gladius Technology, SERCEV, Türkiye Bilişim Derneği, Gate Electronic, YGA, InterGIS).
- **Blog (Not Defterimden):** 2017 yedeğindeki veritabanından çıkarılan 5 gerçek
  yazı (2013–2015), orijinal metinleriyle.
- **İletişim:** Yedekteki e-posta, telefon ve sosyal bağlantılar
  (Twitter/Facebook/LinkedIn/epfarki.com). Öz geçmiş PDF'i `v1` sitesinden alındı.

### Yapılan değişiklikler

- WordPress + PHP altyapısı yerine tamamen statik bir uygulama (Vercel'de
  PHP/MySQL çalışmadığından).
- İletişim formu (Contact Form 7) yerine doğrudan `mailto:` / `tel:` bağlantıları.
- Yetenekler, eski temadaki yüzde barları yerine etiket kartları olarak gösterildi
  (yüzdeler yedekte bulunamadı, uydurulmadı).
- WordPress demo içerikleri ("Merhaba Dünya", örnek sayfa, portfolya demo görselleri,
  spam yorumlar) siteye taşınmadı.

## Yapı

```text
.
├── index.html          # Tek sayfalık portfolyo (Türkçe)
├── styles.css          # Koyu/orman temalı tasarım, duyarlı düzen
├── main.js             # Mobil menü + kaydırma animasyonları
├── favicon.svg
├── robots.txt
├── vercel.json         # Güvenlik başlıkları ve önbellek
└── assets/             # Fotoğraflar, orman arka planı, OG görseli, CV PDF
```

## Yerel önizleme

```bash
npx serve .
# veya
python3 -m http.server 8000
```

## Vercel'e dağıtım

```bash
npm i -g vercel
vercel          # önizleme
vercel --prod   # üretim
```

Alan adı (`serbayacar.com`) Vercel projesine **Settings → Domains** üzerinden
eklenebilir; DNS sunucuları Vercel'e taşındığında otomatik doğrulanır.
