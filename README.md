# Kişisel akademik site

Quarto ile yazıldı. R veya Python kodu gerekmez.

## Hangi dosyayı düzenleyeceksin

| Ne değişecek | Dosya |
|---|---|
| Atıf rozetleri: ORCID numarası | `index.qmd` içindeki `orcid:` satırı |
| Ana sayfa: unvan, kurum, tanıtım yazısı, fotoğraf, ikon adresleri | `index.qmd` |
| Yayınlar (Research sayfası) | `publications.yml` |
| Research sayfasının giriş yazısı | `research.qmd` |
| Projeler | `projects.yml` |
| Projects sayfasındaki Software bölümü | `projects.qmd` |
| Haberler | `news/` içinde her haber için bir klasör ve içinde `index.qmd` |
| CV | ETIS sayfasına gider. Adresi `_quarto.yml`, `index.qmd` ve `research.qmd` içinde |
| Menü ve alt bardaki sosyal medya adresleri | `_quarto.yml` |
| Renkler ve yazı tipleri | `theme.scss` |

`templates/` klasörüne dokunman gerekmez. `_site/` klasörünü Quarto üretir, elle değiştirme.

## RStudio ile çalışma

İlk kurulum, bir kez:

1. [Git](https://git-scm.com/downloads) ve [Quarto](https://quarto.org/docs/get-started/) kur.
2. RStudio: File → New Project → Version Control → Git. Adres: `https://github.com/iskendersancar/iskendersancar.github.io`
3. Sağ üstteki Git sekmesinde dal adının `master` olduğunu kontrol et.

Her çalışmada:

1. **Pull**: GitHub'daki son hali bilgisayarına indirir.
2. Dosyayı düzenle, kaydet. Terminal sekmesinde `quarto preview` ile sonucu gör.
3. **Commit**: değiştirdiğin dosyaları işaretle, kısa bir not yaz.
4. **Push**: değişikliği GitHub'a gönderir. Site birkaç dakika içinde kendiliğinden güncellenir.

## Renkler

ETAG: mor `#6638B6`, koyu mavi `#06357A`, sarı `#FFE97E`. Kaynak: [Brandfetch](https://brandfetch.com/etag.ee), ETAG'ın kendi rehberi değil.

## Yayınlama

`master` dalına giren her değişiklikte `.github/workflows/publish.yml` siteyi derler ve yayınlar. GitHub'da bir kez **Settings → Pages → Source: GitHub Actions** seçilmelidir.

Yazı tipleri (Petrona, Raleway) ve ikon yazı tipi (Academicons) SIL Open Font License ile dağıtılır. Bilgiler `fonts/` içindedir. R ve Quarto logoları Simple Icons setindendir (CC0).
