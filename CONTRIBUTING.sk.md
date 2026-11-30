# Prispievanie — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · **Slovenčina** · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verzia: 0.2.1 · Posledná aktualizácia: 2026-11-20

1. Forknite tento repozitár.
2. Skopírujte `data/prompts/example.json` do `data/prompts/` a upravte ho.
3. Spustite `python scripts/validate.py`.
4. Otvorte pull request — príspevky dát nevyžadujú programovanie.

## Pravidlá

- Jeden záznam = jeden súbor.
- Vždy uveďte zdroj.
- Prispievajte iba materiálom, ktorý môžete legálne zdieľať (žiadny skopírovaný text chránený autorským právom).
- Buďte milí: pozri Kódex správania.

## Pridávanie promptov a hlasov

1. Skopírujte `data/prompts/example.json` do `data/prompts/<lang>-<category>-<NNNN>.json`: názov súboru je `id`, s ďalším voľným číslom svojej skupiny (`ro-grammar-0031`).
2. Napíšte `prompt` v jazyku určenom `lang`, ako úplnú otázku, na ktorú sa dá odpovedať bez otvárania odkazu. V `reference_notes` v jednej alebo dvoch vetách uveďte, čo musí správna odpoveď obsahovať. Pre `culture` sú poznámky a aspoň jeden zdroj `https` povinné.
3. Kontrolný zoznam kvality: žiadne osobné údaje (súkromné osoby, e-mail, telefón, CNP, IBAN); žiadny skopírovaný text chránený autorským právom (parafrázujte; aplikácia blokuje citovaný úryvok s 300 a viac znakmi); rumunčina s diakritikou s čiarkou pod písmenom (ș, ț), nikdy s cedillou; jedna jasná správna odpoveď alebo jasné kritériá; každý fakt overený voči zdroju a fakty závislé od času označené ako také; úprimná `difficulty`.
4. Spustite `python scripts/validate.py` a `npm test`: testy kontrolujú schému, id a číslovanie, poznámky a zdroje, pravidlá kontrolného zoznamu a duplikáty.
5. Ak chcete prispieť hlasmi, exportujte `votes.jsonl` z aplikácie (formát v `docs/votes.md`), skontrolujte ho pomocou `python scripts/rank.py votes.jsonl` a pripojte ho k issue alebo pull requestu spolu s `answers.jsonl` a presnými názvami modelov, verziami a nastaveniami; nikdy nezahŕňajte osobné údaje.
6. Recenzia maďarských a prekladových promptov rodeným hovoriacim je veľmi vítaná: otvorte issue s id a navrhovanou opravou.
