# Zoznam zmien

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · **Slovenčina** · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: keď prehliadač úložisko blokuje alebo ho nemá (`localStorage`/`sessionStorage` vyhodia výnimku alebo chýbajú), stránka sa teraz spustí s dočasným úložiskom v pamäti namiesto zastavenia; údaje sa po zatvorení stránky neuchovajú.
- fff-kit 1.8.1: sprievodca, ktorý zväčšuje malé ovládacie prvky na 44 px, teraz meria aj šírku tela stránky a rodiča, takže rad tlačidiel už nemôže vybehnúť z obrazovky (skupina sa nechá nedotknutá, ak by zväčšenie spravilo príliš širokou).

## [0.2.0] - 2026-11-17

### Added
- Engine v `src/engine.mjs`: hlasy ako JSON Lines (`votes.jsonl`, s verziou, s pomenovaným kódom chyby pre každý chybný riadok), Elo, Bradley–Terry s intervalmi bootstrap, priame porovnanie, skreslenie pozície, párovanie zo seedu, anonymizácia, kontroly promptov, exporty Markdown a statického HTML.
- `scripts/rank.py`: rovnaké poradie v Pythone bez knižníc; testy kontrolujú, že sa zhoduje s enginom v JavaScripte na 1e-6.
- 92 promptov v `data/prompts/`: rumunská gramatika (30), kultúra a história so zdrojmi (20), uvažovanie (20), preklad RO→EN a EN→RO (10) a maďarská sada (12), všetky s referenčnými poznámkami; `schema.json` teraz odmieta neznáme polia a akceptuje `sources`.
- Rozhranie v `src/ui.js`, `src/i18n.mjs` a `src/app.css`: nastavenie, odpovede, slepé hlasovanie, výsledky a vlastné prompty; osem jazykov, tmavá a svetlá téma, klávesnica, funguje od šírky 360 px; údaje zostávajú v prehliadači.
- `docs/votes.md` a `docs/votes.ro.md`: formát hlasov, algoritmy a kontrolný zoznam kvality promptov (aj v `CONTRIBUTING.md`).
- Testy: `npm test` (engine, dátové súbory a texty rozhrania) a testy v prehliadači v hube (osem jazykov, prístupnosť, nepriateľský uložený stav, import a export, malé obrazovky).
- `src/` a `scripts/build.mjs`: jediný `index.html` sa teraz zostavuje zo zdrojov a `--check` ho overuje.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT preložené do všetkých ôsmich jazykov.
- README v angličtine, rumunčine, francúzštine, taliančine, španielčine, portugalčine, nemčine a maďarčine: sekcie o stave a plánovanom rozsahu (odvodené z `ISSUES_GOOD_FIRST.md`).
- Inštalovateľné (PWA): `manifest.webmanifest`, `sw.js` a ikony vygenerované spoločnou sadou (`fff-kit/pwa`); stránka funguje offline po prvej návšteve cez HTTPS.

### Changed
- Workflow beží na Ubuntu 26.04 s Node.js 26 a spúšťa aj testy, kontrolu zostavenia a validáciu dát.
- `data/prompts/example.json` je teraz šablóna s vyhradeným id `ro-culture-0000`; nie je súčasťou dodávanej sady.

## [0.1.0] - 2026-11-13

### Added
- Úvodná kostra: štruktúra, dátová schéma alebo prvé príklady, príručky pre prispievateľov v ôsmich jazykoch.
