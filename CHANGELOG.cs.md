# Seznam změn

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · **Čeština** · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: když prohlížeč úložiště blokuje nebo nemá (`localStorage`/`sessionStorage` vyhazují chybu nebo chybí), stránka se nyní spustí s dočasným úložištěm v paměti místo zastavení; data se po zavření stránky neuchovají.
- fff-kit 1.8.1: průvodce, který zvětšuje malé ovládací prvky na 44 px, nyní měří také šířku těla stránky a rodiče, takže řada tlačítek už nemůže přetéct z obrazovky (skupina se nechá beze změny, pokud by zvětšení způsobilo, že bude příliš široká).

## [0.2.0] - 2026-11-17

### Added
- Engine v `src/engine.mjs`: hlasy jako JSON Lines (`votes.jsonl`, verzované, s pojmenovaným chybovým kódem pro každý vadný řádek), Elo, Bradley–Terry s bootstrapovými intervaly, přímé souboje, zkreslení pozicí, párování ze seedu, anonymizace, kontroly promptů, exporty do Markdownu a statického HTML.
- `scripts/rank.py`: stejné řazení v Pythonu bez knihoven; testy kontrolují, že se s enginem v JavaScriptu shoduje na 1e-6.
- 92 promptů v `data/prompts/`: rumunská gramatika (30), kultura a historie se zdroji (20), uvažování (20), překlad RO→EN a EN→RO (10) a maďarská sada (12), všechny s referenčními poznámkami; `schema.json` nyní odmítá neznámá pole a přijímá `sources`.
- Rozhraní v `src/ui.js`, `src/i18n.mjs` a `src/app.css`: nastavení, odpovědi, slepé hlasování, výsledky a vlastní prompty; osm jazyků, tmavý a světlý motiv, klávesnice, funguje od šířky 360 px; data zůstávají v prohlížeči.
- `docs/votes.md` a `docs/votes.ro.md`: formát hlasů, algoritmy a kontrolní seznam kvality promptů (také v `CONTRIBUTING.md`).
- Testy: `npm test` (engine, datové soubory a texty rozhraní) a testy v prohlížeči v hubu (osm jazyků, přístupnost, nepřátelský uložený stav, import a export, malé obrazovky).
- `src/` a `scripts/build.mjs`: jediný `index.html` se nyní sestavuje ze zdrojů a `--check` jej ověřuje.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT přeloženy do všech osmi jazyků.
- README v angličtině, rumunštině, francouzštině, italštině, španělštině, portugalštině, němčině a maďarštině: sekce o stavu a plánovaném rozsahu (odvozené z `ISSUES_GOOD_FIRST.md`).
- Instalovatelné (PWA): `manifest.webmanifest`, `sw.js` a ikony vygenerované sdíleným kitem (`fff-kit/pwa`); stránka po první návštěvě přes HTTPS funguje offline.

### Changed
- Workflow běží na Ubuntu 26.04 s Node.js 26 a také spouští testy, kontrolu sestavení a validaci dat.
- `data/prompts/example.json` je nyní šablona s vyhrazeným id `ro-culture-0000`; není součástí přibalené sady.

## [0.1.0] - 2026-11-13

### Added
- Úvodní kostra: struktura, datové schéma nebo první příklady, příručky pro přispěvatele v osmi jazycích.
