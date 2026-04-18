# Aspendos Academy

Demo veb-sayt — Aspendos Academy, həkimlər, rezidentlər və tibb tələbələrini Türkiyənin və dünyanın aparıcı tibbi mərkəzləri ilə əlaqələndirən akademik platformadır. Sayt beynəlxalq tibbi staj, observership və fellowship proqramlarını təqdim edir.

## Xüsusiyyətlər

- Azərbaycan dilində tam lokalizasiya edilmiş interfeys
- Editorial/premium dizayn — bənövşəyi + qızılı brend rəng palitrası
- Tam responsiv (desktop, planşet, mobil)
- Tam ekran animasiyalı mobil menyu
- Ken Burns zoom + opacity crossfade hero rotatorları
- IntersectionObserver ilə scroll-reveal animasiyaları
- Editorial timeline tipli "Müraciət prosesi" bölməsi
- Magazine-style iştirakçı həkim hekayələri
- WhatsApp "floating" əlaqə düyməsi + pulse animasiyası
- Şəffaf müraciət formu

## Texniki detallar

Tək fayllı HTML/CSS/JavaScript — heç bir build prosesi, paket idarəedici və ya framework tələb olunmur. Sadəcə `aspendos-academy-demo.html` faylını brauzerdə açmaq kifayətdir.

- **Fontlar:** Google Fonts — Playfair Display + Inter
- **İkonlar:** Feather Icons üslubu (inline SVG)
- **Şəkillər:** Unsplash (stok) + lokal `uploads/` qovluğu

## Başlatma

```bash
# Faylı birbaşa brauzerdə açın:
open aspendos-academy-demo.html

# Və ya sadə HTTP server işlədin:
python3 -m http.server 8000
# Sonra: http://localhost:8000/aspendos-academy-demo.html
```

## Struktur

```
.
├── aspendos-academy-demo.html   # Əsas sayt faylı
├── aspendos-logo.svg            # Brend loqosu
└── uploads/                     # Lokal mediafayllar
    ├── hero.webp
    ├── baskent_universitesi.jpg
    ├── koru_hastaneleri.jpg
    ├── medicana.jpg
    └── ozel_ankara_umut_hastanesi.jpg
```

## Bölmələr

1. **Hero** — Editorial başlıq + dönən yan şəkil qalereyaları
2. **Tərəfdaş qurumlar** — Logo strip (xəstəxana və universitetlər)
3. **Bizim Missiya** — Editorial pull-quote kartı
4. **Xidmətlər** — Proqram kateqoriyaları
5. **İştirakçı həkimlər** — Real həkimlərin ifşa hekayələri
6. **Statistika bandı** — Rəqəmlərlə nailiyyətlər
7. **Müraciət prosesi** — 4 addımlı vizual timeline
8. **Əlaqə** — Form + əlaqə məlumatları

## Lisenziya

Demo layihə — təqdimat üçün hazırlanmışdır.
