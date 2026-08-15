# DERİN — Kuyu 7

Tarayıcıda çalışan yeraltı maden ve kazı oyunu.

## Dosyalar
| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Oyunun tamamı (tek dosya) |
| `manifest.json` | Uygulama bilgileri: ad, ikon, tam ekran, yatay kilit |
| `sw.js` | Çevrimdışı çalışma |
| `icon-192.png` / `icon-512.png` | Uygulama ikonu |

## Yeni sürüm yüklerken önemli
`sw.js` dosyasını aç, içindeki `derin-v1` yazısını `derin-v2` yap
(sonraki güncellemede v3, v4...). Bunu yapmazsan telefon eski sürümü
göstermeye devam eder.
