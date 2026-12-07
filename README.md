# catch-all-documentation

Zdroj obsahu a stylů pro samostatný web dokumentace **Data Catch-all Repository**
(https://datarepo.eosc.cz). Renderuje se přes image **`cerit.io/docs/fuma:v16.19.0`**
(Fumadocs 16.19.0, Next.js 16.4.6 – stejná verze jako https://docs.nrp.eosc.cz).

Produkce: https://catch-all-docs.dyn.cloud.e-infra.cz

> Pozor na tagy: `cerit.io/docs/fuma:v16.19.3` je **jiná, generická aplikace**
> (bez `[lang]` rout, i18n a Ask AI) – s tímto repem nefunguje. Tag `:latest`
> v registru neexistuje.

## Jak to funguje

Repo je **overlay**. Při startu kontejneru spustí `/start.sh` (env `URL` +
`BRANCH`) `git clone` větve a `cp -r` jejího obsahu přes `/opt/fumadocs`.
Soubory z repa tak **přepíšou** stejnojmenné soubory baked-in aplikace. Pak se
spustí `pnpm build` a `pnpm start`.

```
content/docs/             obsah (MDX + meta.json – pořadí stránek v menu)
public/                   obrázky + grafika (fonty, logo, pozadí, publicity)
app/[lang]/global.css     téma (barvy, pozadí, hover odkazů, tabulky)
app/[lang]/docs/docs.css  rozložení sloupců (horní odsazení, sidebar)
app/[lang]/docs/layout.tsx, lib/, components/   nav logo, footer, Ask AI
```

Proměnné prostředí:

| Proměnná | Hodnota | Účel |
|---|---|---|
| `URL` | `https://github.com/dmiksik/catch-all-documentation.git` | repo s overlay |
| `BRANCH` | `fumadocs` | větev |
| `STARTPAGE` | `/en/docs/catch-all-repository-introduction` | kam přesměruje `/`; **bez ní build spadne** („Invalid redirects found“) |
| `AUTH_SECRET` | náhodný řetězec | next-auth (Ask AI) |

Build běží až v kontejneru a potřebuje paměť – počítej se zhruba **4 GiB**
(s 2 GiB build padá na `OOMKilled`).

## Psaní obsahu – pravidla

- Nová stránka = `content/docs/<jméno>.mdx` + zapsat `<jméno>` do
  `content/docs/meta.json` (jinak se v menu nezobrazí).
- Obrázky do `public/img/...`, odkaz absolutní cestou: `![popis](/img/nrp/catch-all-data-repository/x.png)`.
- Je to **MDX, ne Markdown**: autolinky `<https://…>` nefungují (build spadne) –
  piš `[https://…](https://…)`.
- Odkazy mezi weby (catch-all ↔ docs.nrp.eosc.cz) viz [LINKING.md](LINKING.md).

## Spuštění lokálně

### A) Živý náhled (dev, bez commitu)

Změny v `content/` se projeví hned po uložení, **včetně stylů** z repa (ty se
zkopírují při startu; po změně stylů/`lib`/`components` kontejner restartuj).

```bash
R=~/catch-all-documentation
docker run --rm --name catch-all-docs-dev -p 3000:3000 \
  -e STARTPAGE=/en/docs/catch-all-repository-introduction \
  -e AUTH_SECRET=$(openssl rand -base64 32) \
  -v $R:/src:ro -v $R/content:/opt/fumadocs/content:ro \
  --entrypoint bash cerit.io/docs/fuma:v16.19.0 -c '
    cd /src && tar -c --exclude=./content --exclude=./.git . | tar -x -C /opt/fumadocs &&
    cd /opt/fumadocs && exec pnpm dev'
```

Otevři http://localhost:3000. (Vestavěný dev režim image přes `docs-local` je ve
v16.19.0 rozbitý – proto vlastní příkaz.)

### B) Věrný náhled jako v produkci (URL + BRANCH)

Bere obsah z GitHubu, takže **napřed pushni** do `fumadocs`:

```bash
docker run -d --name catch-all-docs-local -p 3000:3000 \
  -e STARTPAGE=/en/docs/catch-all-repository-introduction \
  -e AUTH_SECRET=$(openssl rand -base64 32) \
  -e URL=https://github.com/dmiksik/catch-all-documentation.git \
  -e BRANCH=fumadocs \
  cerit.io/docs/fuma:v16.19.0

docker logs -f catch-all-docs-local     # čekej na „✓ Ready“
```

Po dalším pushi stačí `docker restart catch-all-docs-local`.

### C) Kontrola produkčního buildu bez pushe

```bash
docker run --rm -e STARTPAGE=/en/docs/catch-all-repository-introduction \
  -v ~/catch-all-documentation:/src:ro --entrypoint bash cerit.io/docs/fuma:v16.19.0 -c '
    cd /src && tar -c --exclude=./.git . | tar -x -C /opt/fumadocs &&
    cd /opt/fumadocs && pnpm build'
```

## Nasazení změn do produkce

Produkce si obsah stahuje jen při startu kontejneru. Po pushi do `fumadocs` proto
kontejner restartuj (redeploy). Build trvá ~2 minuty; mezitím web vrací 502.

## Správa kontejneru

```bash
docker stop catch-all-docs-local
docker rm -f catch-all-docs-local       # nutné po přejmenování/mazání souborů obsahu
```
