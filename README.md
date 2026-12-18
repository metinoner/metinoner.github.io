# Uzm. Dr. Metin Öner — Kişisel Web Sitesi

Acil Tıp Uzmanı Uzm. Dr. Metin Öner için statik, bağımlılıksız (framework'süz) tanıtım sitesi.
Vercel üzerinde ücretsiz olarak yayınlanır.

## Yapı

| Dosya | Açıklama |
|---|---|
| `index.html` | Tek sayfalık site: Hakkımda, Uzmanlık, Deneyim, Eğitim, İletişim |
| `styles.css` | Tüm stiller, duyarlı (responsive) tasarım |
| `script.js` | Mobil menü, kaydırma animasyonları |
| `favicon.svg` | Site ikonu |
| `vercel.json` | Güvenlik başlıkları (CSP, HSTS, X-Frame-Options vb.) |

## Güvenlik

- Sunucu tarafı kod, veritabanı, form veya gizli anahtar yoktur — saldırı yüzeyi minimaldir.
- `vercel.json` ile katı CSP, HSTS, `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`,
  `Permissions-Policy` ve COOP başlıkları uygulanır.
- GitHub deposu **private** tutulur; git geçmişine hiçbir zaman şifre/anahtar eklenmez.

## Yerel önizleme

`index.html` dosyasını tarayıcıda açın veya:

```bash
npx serve .
```

## Vercel'e yayınlama

Vercel, bağlı GitHub deposuna her push'ta otomatik olarak yeni bir production deploy üretir.

## Yayın adresleri

- GitHub Pages: https://metinoner.github.io
- Vercel: https://dr-metin-oner-site.vercel.app
