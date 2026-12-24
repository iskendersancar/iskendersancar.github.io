# Kişisel akademik site

Quarto ile yazıldı. R veya Python gerekmez.

## Bilgisayarında aç

1. [Quarto'yu kur](https://quarto.org/docs/get-started/).
2. Terminalde bu klasöre gir ve `quarto preview` yaz. Site tarayıcıda açılır, dosyayı her kaydettiğinde yenilenir.

## Hangi dosya ne yapar

| Dosya | İçerik |
|---|---|
| `_quarto.yml` | Site adı, menü, alt bilgi |
| `index.qmd` | Ana sayfa |
| `research.qmd` | Araştırma alanları ve yazılım |
| `publications.yml` | Yayın listesi. Yeni yayını buraya eklersin |
| `publications.ejs` | Yayınların nasıl görüneceği |
| `notes/` | Yazılar. Her yazı bir klasör ve içinde `index.qmd` |
| `cv.qmd` | Özgeçmiş |
| `theme.scss` | Renkler ve yazı tipleri |

## Önce bunları değiştir

- `index.qmd`: unvan, kurum, ORCID ve Google Scholar adresleri. Fotoğraf için `images/profile.jpg` koy ve `image:` ile `image-alt:` satırlarını değiştir.
- `_quarto.yml`: alt bilgideki ORCID ve Google Scholar adresleri.
- `publications.yml`: dört örnek kaydın yerine kendi yayınların.
- `research.qmd` ve `cv.qmd`: köşeli parantez içindeki yerler.

## Renkler

| Renk | Kod | Kaynak |
|---|---|---|
| Ana mavi | `#2C5697` | [Tartu Ülikool stil rehberi](https://sisu.ut.ee/cvi/en/varvid/pohivarvid/) |
| Koyu mavi | `#1B365D` | Tartu Ülikool stil rehberi |
| Açık mavi | `#96C8E6` | Tartu Ülikool stil rehberi |
| Mor | `#6638B6` | [ETAG, Brandfetch kaydı](https://brandfetch.com/etag.ee) |
| Sarı | `#FFE97E` | ETAG, Brandfetch kaydı |

## Yayınla

`.github/workflows/publish.yml` her push'ta siteyi derler ve yayınlar. GitHub'da bir kez **Settings → Pages → Source: GitHub Actions** seçilmelidir.

Yazı tipleri (Petrona, Raleway) SIL Open Font License ile dağıtılır. Lisanslar `fonts/` içindedir.
