# BALANTA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verze: 0.2.1 · Poslední aktualizace: 22. listopadu 2026

🌐 https://balanta.chiuta.ro

> Slepé srovnávání modelů umělé inteligence v rumunštině vedle sebe — zadání a hlasy zůstávají otevřené.

Trade-free: bez sledování, bez reklam, bez účtů, funguje offline.

## Stav

Alfa, použitelná: jediný soubor `index.html` porovnává modely umělé inteligence naslepo, offline a bez serveru. Vložíte odpovědi dvou až osmi modelů na 92 přibalených zadání (rumunských, anglických, maďarských) nebo na vlastní, hlasujete pro A nebo B, aniž byste viděli názvy modelů, a získáte pořadí podle Bradleyho–Terryho a Elo s intervaly spolehlivosti, statickou stránku s výsledky a soubor `votes.jsonl`, který může kdokoli přepočítat pomocí `scripts/rank.py`. Nic se nikam neodesílá a žádný model se nevolá.

## Co dělá

- Dodává 92 zadání jako datové soubory: rumunská gramatika (30), kultura a dějiny se zdroji (20), usuzování (20), překlad RO→EN a EN→RO (10) a maďarská sada (12). Každé zadání má referenční poznámky.
- Slepé hlasování: vložíte odpověď každého modelu, aplikace skryje názvy modelů uvnitř odpovědí („[model]“), ze semínka (seed) pevně určí pořadí a strany A/B a zaznamená A, B, remízu nebo „obě špatné“ (klávesy 1–4, vrácení zpět, volitelné odhalení po každém hlasu).
- Pořadí: Bradley–Terry (hlavní skóre) a Elo, 95% bootstrapové intervaly, podíl výher, podíl „obě špatné“, poziční zkreslení, vzájemné zápasy, pořadí podle kategorií a jazyků, filtry.
- Otevřené formáty: `votes.jsonl` a `answers.jsonl` (JSON Lines, popsané v `docs/votes.md`), import, který ignoruje duplicity a pojmenuje vadné řádky, `scripts/rank.py`, který bez knihoven přepočítá stejnou tabulku, statická stránka s výsledky a tabulka Markdown.
- Vlastní zadání, automaticky kontrolovaná (e-mail, telefon, CNP, IBAN, dlouhé citace, rumunská diakritika) a exportovaná jako soubor JSON připravený pro pull request; rozhraní v osmi jazycích, tmavý a světlý motiv, klávesnice, funguje od šířky 360 px; data zůstávají v prohlížeči, bez sítě, bez sledování.
- Lze nainstalovat jako aplikaci a po první návštěvě je dostupná offline, pokud je poskytována přes HTTPS (service worker uchovává stránku; nic jiného se neukládá ani neodesílá). Otevřená ze staženého souboru funguje stejně, bez instalace.

## Jak to funguje

- Jeden soubor JSON na zadání v `data/prompts/`, kontrolovaný podle `schema.json`; `docs/votes.md` (a `docs/votes.ro.md`) popisuje formát hlasů, algoritmy a kontrolní seznam kvality zadání.
- `src/engine.mjs` je jádro (bez obrazovky, bez sítě): formát hlasů, Elo, Bradley–Terry (s virtuálním kotevním soupeřem, aby měly neporažené modely i modely bez výhry konečná hodnocení), bootstrap, párování z hashe semínka, anonymizace, kontroly zadání a exporty. `scripts/rank.py` opakuje stejnou aritmetiku v Pythonu bez knihoven; testy porovnávají obojí s přesností 1e-6.
- `src/ui.js`, `src/i18n.mjs` a `src/app.css` tvoří rozhraní; `node scripts/build.mjs` sestaví jediný `index.html` (`--check` ověří, že se shoduje).
- `npm test` spouští testy jádra, datových souborů a textů rozhraní; `python scripts/validate.py` kontroluje soubory JSON; testy v prohlížeči jsou v hubu. Vývoj vyžaduje Node.js 24 nebo novější; samotná stránka potřebuje jen prohlížeč, který zná ES2017.
- `manifest.webmanifest`, `sw.js` a ikony vytváří `node scripts/build.mjs` prostřednictvím sdílené sady (`pwa` v `src/app.json`); `--check` ověřuje i je a `npm test` kontroluje, že manifest, verze service workeru a CSP odpovídají stránce.

## Omezení a co nedělá

- Nevolá žádný model: odpovědi vkládáte sami. Nejsou zde klíče API, účty ani servery.
- Slepé hlasování je jen tak dobré jako anonymizace: aplikace skrývá známé názvy modelů, ale styl odpovědi může stále prozradit jejího autora.
- Pořadí odráží preference hlasujících na vybraných zadáních; při malém počtu hlasů nebo zadání neříká o modelech nic obecného.
- Přibalená zadání byla navržena s pomocí AI asistenta; zejména maďarská a překladová čekají na kontrolu rodilými mluvčími. Fakta v části „kultura“ mají zdroje, ale mohou zastarat.
- Elo závisí na pořadí hlasů; Bradley–Terry ne. Intervaly jsou přibližné (bootstrap přes hlasy, nikoli přes zadání).
- Data jsou uložena v localStorage (asi 5 MB na web): při velkých relacích pravidelně exportujte votes.jsonl a answers.jsonl.

## Přispějte za 5 minut

1. Vytvořte fork tohoto repozitáře.
2. Zkopírujte `data/prompts/example.json` do `data/prompts/` a upravte jej.
3. Spusťte `python scripts/validate.py`.
4. Otevřete pull request — příspěvky s daty nevyžadují programování.
5. Chcete-li změnit jádro nebo rozhraní, upravte `src/`, poté spusťte `npm test` a `node scripts/build.mjs` (viz `CONTRIBUTING.md`).

## Dobré první úkoly

Hotové úkoly najdete v `ISSUES_GOOD_FIRST.md`.

## Licence

Kód: MIT. Přispívaná data: uveďte jejich zdroj; jsou vydána pod stejnou licencí, pokud soubor neuvádí jinak.

## Podpora

Pokud je tento projekt užitečný, můžete mi [koupit kávu](https://buymeacoffee.com/echo.of.the.strings).

## Přispěvatelé

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Přidejte se napsáním `@all-contributors please add @you for data` do svého pull requestu.
