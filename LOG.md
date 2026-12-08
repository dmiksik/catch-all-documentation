# Log změn – catch-all dokumentace

Veřejný log změn obsahu a nastavení. Provozní údaje o nasazení jsou v lokálním
souboru `INTERNAL.md` (v `.gitignore`, mimo repo).

## 2026-12-07

### Image `cerit.io/docs/fuma:v16.19.0`

Web přešel z `v16.11.1` na `v16.19.0` – stejnou verzi jako
https://docs.nrp.eosc.cz (Fumadocs 16.19.0, Next.js 16.4.6).

- **`v16.19.3` s tímto repem nefunguje.** Pod tímto tagem je jiná, generická
  aplikace (bez `[lang]` rout, i18n, Ask AI). Její start dělá `git pull` do
  aplikace a padá na souborech, které jsou v repu i v image
  (`components/footer.tsx`, `public/fonts/*`).
- **`v16.19.0`** naklonuje repo a `cp -r` ho přes aplikaci – soubory z repa mají
  přednost.
- Build v16.19.0 potřebuje ~4 GiB paměti.
- Tag `:latest` v registru neexistuje.

### README

Přepsáno pro v16.19.0: princip overlay, proměnné prostředí (bez `STARTPAGE`
build spadne), pravidla pro MDX, lokální náhled (vestavěný dev režim image je
ve v16.19.0 rozbitý → vlastní příkaz), kontrola buildu bez pushe.

### Nové stránky – historie verzí

Převzato z `NRP-CZ/documentation`
(`content/docs/end_users/catch-all-data-repository/`):

- `release-history`, `release-history-brief`, `release-history-accordion`
  + obrázky `cesid-consent.png`, `cesid-find-institution.png`
- `release-history-image-zoom` – `ImageZoom` + `Lightbox`
- vše zapsáno do `content/docs/meta.json`

Úpravy oproti zdroji:

- odlišné titulky v menu: „(brief)“, „(accordion)“, „(image zoom)“
- autolinky `<https://…>` → `[url](url)` (MDX je nepodporuje, build padal) –
  **stejná chyba zůstává ve zdrojových souborech v NRP-CZ/documentation**
- odkaz `repository-api` → absolutní URL na docs.nrp.eosc.cz (stránka na
  catch-all webu není)

### Úprava `release-history-accordion`

Nová struktura vydání:

1. H2 `14.5.0 — December 1, 2026`
2. čtyři odrážky se shrnutím
3. accordion „Read the full release notes for 14.5.0“
   (`id="release-notes-14-5-0"`) s plnými poznámkami

Číslo verze je v titulku i `id` kvůli opakování u dalších vydání. Screenshoty
CESiD uvnitř accordionu jsou přes `Lightbox` + `ImageZoom`.

### Sloučení na jednu stránku (2026-12-08)

Testovací overlay sjednocen s podobou odeslanou do upstreamu
(`NRP-CZ/documentation#32`):

- `release-history.mdx` = dřívější `release-history-accordion` (titulek
  „Release History“), tj. shrnutí + accordion s plnými poznámkami + `Lightbox`
  a `ImageZoom` u screenshotů CESiD
- smazány varianty `release-history-brief`, `release-history-accordion`,
  `release-history-image-zoom`
- `meta.json` obsahuje jedinou položku `release-history`
- autolinky `<https://…>` zůstávají převedené na `[url](url)` (MDX je neumí)
