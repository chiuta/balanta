# BALANTA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzia: 0.2.1 · Posledná aktualizácia: 22. novembra 2026

🌐 https://balanta.chiuta.ro

> Slepé porovnávanie modelov umelej inteligencie v rumunčine vedľa seba — zadania a hlasy sú otvorené pre všetkých.

Trade-free: bez sledovania, bez reklám, bez účtov, funguje offline.

## Stav

Alfa, použiteľná: jediný súbor `index.html` porovnáva modely umelej inteligencie naslepo, offline a bez servera. Vložíte odpovede dvoch až ôsmich modelov na 92 priložených zadaní (rumunských, anglických, maďarských) alebo na vlastné, hlasujete za A alebo B bez toho, aby ste videli názvy modelov, a získate poradie podľa Bradleyho–Terryho a Elo s intervalmi spoľahlivosti, statickú stránku s výsledkami a súbor `votes.jsonl`, ktorý môže ktokoľvek prepočítať pomocou `scripts/rank.py`. Nič sa nikam neodosiela a žiadny model sa nevolá.

## Čo robí

- Dodáva 92 zadaní ako dátové súbory: rumunská gramatika (30), kultúra a dejiny so zdrojmi (20), usudzovanie (20), preklad RO→EN a EN→RO (10) a maďarská sada (12). Každé zadanie má referenčné poznámky.
- Slepé hlasovanie: vložíte odpoveď každého modelu, aplikácia skryje názvy modelov v odpovediach („[model]“), ustáli poradie a strany A/B zo semienka (seed) a zaznamená A, B, remízu alebo „obe zlé“ (klávesy 1–4, vrátenie späť, voliteľné odhalenie po každom hlase).
- Poradie: Bradley–Terry (hlavné skóre) a Elo, 95 % bootstrapové intervaly, podiel víťazstiev, podiel „obe zlé“, pozičné skreslenie, vzájomné zápasy, poradie podľa kategórií a jazykov, filtre.
- Otvorené formáty: `votes.jsonl` a `answers.jsonl` (JSON Lines, popísané v `docs/votes.md`), import, ktorý ignoruje duplicity a pomenúva chybné riadky, `scripts/rank.py`, ktorý prepočíta rovnakú tabuľku bez knižníc, statická stránka s výsledkami a tabuľka Markdown.
- Vlastné zadania, ktoré sa automaticky kontrolujú (e-mail, telefón, CNP, IBAN, dlhé citáty, rumunské diakritické znamienka) a exportujú ako súbor JSON pripravený pre pull request; rozhranie v ôsmich jazykoch, tmavá a svetlá téma, klávesnica, funguje od šírky 360 px; údaje zostávajú v prehliadači, bez siete, bez sledovania.
- Dá sa nainštalovať ako aplikácia a po prvej návšteve je dostupná offline, ak sa poskytuje cez HTTPS (service worker uchová stránku; nič iné sa neukladá ani neodosiela). Otvorená zo stiahnutého súboru funguje rovnako, bez inštalácie.

## Ako to funguje

- Jeden súbor JSON na zadanie v `data/prompts/`, kontrolovaný podľa `schema.json`; `docs/votes.md` (a `docs/votes.ro.md`) popisuje formát hlasov, algoritmy a kontrolný zoznam kvality zadaní.
- `src/engine.mjs` je jadro (bez obrazovky, bez siete): formát hlasov, Elo, Bradley–Terry (s virtuálnym kotviacim súperom, aby neporazené modely a modely bez výhry mali konečné hodnotenia), bootstrap, párovanie z hashu semienka, anonymizácia, kontroly zadaní a exporty. `scripts/rank.py` opakuje rovnakú aritmetiku v Pythone bez knižníc; testy porovnávajú oboje s presnosťou 1e-6.
- `src/ui.js`, `src/i18n.mjs` a `src/app.css` tvoria rozhranie; `node scripts/build.mjs` zostaví jediný `index.html` (`--check` overí, že sa zhoduje).
- `npm test` spúšťa testy jadra, dátových súborov a textov rozhrania; `python scripts/validate.py` kontroluje súbory JSON; testy v prehliadači sú v hube. Vývoj vyžaduje Node.js 24 alebo novší; samotná stránka potrebuje len prehliadač, ktorý pozná ES2017.
- `manifest.webmanifest`, `sw.js` a ikony vytvára `node scripts/build.mjs` prostredníctvom spoločnej súpravy (`pwa` v `src/app.json`); `--check` overuje aj ich a `npm test` kontroluje, že manifest, verzia service workera a CSP zodpovedajú stránke.

## Obmedzenia a čo nerobí

- Nevolá žiadny model: odpovede vkladáte sami. Nie sú tu kľúče API, účty ani servery.
- Slepé hlasovanie je len také dobré ako anonymizácia: aplikácia skrýva známe názvy modelov, ale štýl odpovede môže aj tak prezradiť jej autora.
- Poradie odráža preferencie hlasujúcich na vybraných zadaniach; pri málo hlasoch alebo málo zadaniach nehovorí o modeloch nič všeobecné.
- Priložené zadania boli navrhnuté s pomocou AI asistenta; najmä maďarské a prekladové čakajú na kontrolu rodenými hovorcami. Fakty v časti „kultúra“ majú zdroje, ale môžu zastarať.
- Elo závisí od poradia hlasov; Bradley–Terry nie. Intervaly sú približné (bootstrap cez hlasy, nie cez zadania).
- Údaje sú uložené v localStorage (približne 5 MB na stránku): pri veľkých reláciách pravidelne exportujte votes.jsonl a answers.jsonl.

## Prispejte za 5 minút

1. Vytvorte fork tohto repozitára.
2. Skopírujte `data/prompts/example.json` do `data/prompts/` a upravte ho.
3. Spustite `python scripts/validate.py`.
4. Otvorte pull request — príspevky s údajmi nevyžadujú programovanie.
5. Ak chcete zmeniť jadro alebo rozhranie, upravte `src/`, potom spustite `npm test` a `node scripts/build.mjs` (pozri `CONTRIBUTING.md`).

## Dobré prvé úlohy

Hotové úlohy nájdete v `ISSUES_GOOD_FIRST.md`.

## Licencia

Kód: MIT. Prispievané údaje: uveďte ich zdroj; sú vydané pod rovnakou licenciou, pokiaľ súbor neuvádza inak.

## Podpora

Ak je tento projekt užitočný, môžete mi [kúpiť kávu](https://buymeacoffee.com/echo.of.the.strings).

## Prispievatelia

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pridajte sa napísaním `@all-contributors please add @you for data` do svojho pull requestu.
