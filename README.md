# Native-SQLite-Manager-Website

Strona produktowa Native SQLite Manager — `nsm.kbksoftware.com`, hostowana na GitHub Pages z gałęzi
`master`. Statyczny HTML i jeden arkusz CSS. Bez JavaScriptu, bez fontów z sieci i bez kroku budowania.

## Podgląd lokalny

```
python3 -m http.server 8766
```

Następnie `http://localhost:8766/`. `index.html` i `privacy-policy.html` mają ścieżki względne, więc
działają też po otwarciu z dysku. `404.html` ma ścieżki od korzenia (`/assets/…`), bo GitHub Pages
podaje ją pod dowolnym adresem; ta strona wymaga serwera.

## Struktura

| Ścieżka | Rola |
|---|---|
| `index.html` | cała wizytówka: hero, przeglądarka zrzutów, funkcje, dane |
| `privacy-policy.html` | polityka prywatności. **Adres jest podany w App Store — nie zmieniać.** |
| `404.html` | strona błędu GitHub Pages |
| `llms.txt` | streszczenie strony dla modeli językowych (fakty, funkcje, odnośniki) |
| `robots.txt`, `sitemap.xml` | dla wyszukiwarek; przy zmianie treści zaktualizuj `lastmod` |
| `assets/site.css` | arkusz wspólny dla wszystkich stron |
| `assets/icon-*.png/webp`, `favicon-64.png`, `apple-touch-icon.png` | ikona aplikacji, skalowana z eksportu 1024×1024 z Icon Composer (`sips -Z <rozmiar>`). Plik źródłowy nie jest w repozytorium. |
| `assets/shots/` | zrzuty ekranu |

## Zrzuty ekranu

Źródłem są pliki PNG 2880×1800 z repozytorium aplikacji:
`Native-SQLite-Manager/fastlane/screenshots/sqlite/en-US/`. Tutaj są tylko pliki WebP w trzech
rozmiarach: `-900`, `-1600` (oba w `srcset`) i `-full` (powiększenie po kliknięciu).

```
SRC=~/Documents/repozytoria_git/Native-SQLite-Manager/fastlane/screenshots/sqlite/en-US/01_Main_Light.png
for w in 900 1600; do sips -Z $w "$SRC" --out /tmp/r.png && cwebp -q 80 -sharp_yuv /tmp/r.png -o main-light-$w.webp; done
cwebp -q 82 -sharp_yuv "$SRC" -o main-light-full.webp
```

Mapowanie nazw: `01_Main_Light` → `main-light`, `21_Main_Dark` → `main-dark`, `11`/`31_ExecutionPlan` →
`plan-light`/`plan-dark`, `05_PreferencesFontsAndColors_Light` → `themes`, `07`/`27_PreferencesQueryResult` →
`results-light`/`results-dark`, `09_PreferencesSQLiteEngines_Light` → `engines`,
`30_PreferencesSQLiteExtensions_Dark` → `extensions`.

`assets/og-image.jpg` (1200×630) to lewy górny róg `21_Main_Dark.png` (region 2400×1260).

## Jak działa przeglądarka zrzutów

Pasek zakładek to grupa pól radio w etykietach. Widoczny zrzut wybiera reguła CSS z `:has()`
(`.viewer:has(#shot-main:checked) #pane-main`). Aby dodać zakładkę, dopisz: pole radio z
`id="shot-…"`, `<figure id="pane-…">` oraz selektor w bloku `@supports selector(:has(*))` w `site.css`.
Przeglądarka bez `:has()` pokazuje wszystkie zrzuty jeden pod drugim.

## Przy zmianie treści

- Cena i wymagany system są w kilku miejscach: opis `<meta>`, JSON-LD, akapit `.facts`,
  lista `.details` i `llms.txt`.
- Liczba w pasku statusu pod siatką funkcji (`10 rows`) ma się zgadzać z liczbą wierszy.
