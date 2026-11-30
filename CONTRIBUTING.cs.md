# Přispívání — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · **Čeština** · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verze: 0.2.1 · Poslední aktualizace: 2026-11-20

1. Vytvořte fork tohoto repozitáře.
2. Zkopírujte `data/prompts/example.json` do `data/prompts/` a upravte jej.
3. Spusťte `python scripts/validate.py`.
4. Otevřete pull request — datové příspěvky nevyžadují programování.

## Pravidla

- Jeden záznam = jeden soubor.
- Vždy uveďte zdroj.
- Přispívejte jen materiálem, který smíte legálně sdílet (žádný zkopírovaný text chráněný autorským právem).
- Buďte laskaví: viz Kodex chování.

## Přidávání promptů a hlasů

1. Zkopírujte `data/prompts/example.json` do `data/prompts/<lang>-<category>-<NNNN>.json`: název souboru je `id`, s dalším volným číslem jeho skupiny (`ro-grammar-0031`).
2. Napište `prompt` v jazyce daném `lang`, jako úplnou otázku, na kterou lze odpovědět bez otevírání odkazu. V `reference_notes` jednou či dvěma větami uveďte, co musí správná odpověď obsahovat. Pro `culture` jsou poznámky a alespoň jeden zdroj `https` povinné.
3. Kontrolní seznam kvality: žádné osobní údaje (soukromé osoby, e-mail, telefon, CNP, IBAN); žádný zkopírovaný text chráněný autorským právem (parafrázujte; aplikace zablokuje citovanou pasáž o 300 a více znacích); rumunština s čárkou pod písmenem (ș, ț), nikdy s cedillou; jedna jasná správná odpověď nebo jasná kritéria; každý fakt ověřený podle zdroje a časově závislé fakty označené jako takové; poctivá `difficulty`.
4. Spusťte `python scripts/validate.py` a `npm test`: testy kontrolují schéma, id a číslování, poznámky a zdroje, pravidla kontrolního seznamu a duplicity.
5. Chcete-li přispět hlasy, exportujte z aplikace `votes.jsonl` (formát v `docs/votes.md`), zkontrolujte jej pomocí `python scripts/rank.py votes.jsonl` a připojte jej k issue nebo pull requestu spolu s `answers.jsonl` a přesnými názvy modelů, verzemi a nastavením; nikdy nezahrnujte osobní údaje.
6. Kontrola rodilým mluvčím u maďarských a překladových promptů je velmi vítaná: otevřete issue s id a navrhovanou opravou.
