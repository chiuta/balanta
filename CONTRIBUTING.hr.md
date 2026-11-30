# Doprinos — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · **Hrvatski** · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Version: 0.2.1 · Last updated: 2026-11-20

1. Forkajte ovaj repozitorij.
2. Kopirajte `data/prompts/example.json` u `data/prompts/` i uredite ga.
3. Pokrenite `python scripts/validate.py`.
4. Otvorite pull request — doprinosi podacima ne zahtijevaju programiranje.

## Pravila

- Jedan unos = jedna datoteka.
- Uvijek navedite izvor.
- Doprinosite samo materijal koji smijete zakonito dijeliti (bez kopiranog teksta zaštićenog autorskim pravom).
- Budite ljubazni: vidi Kodeks ponašanja.

## Dodavanje upita i glasova

1. Kopirajte `data/prompts/example.json` u `data/prompts/<lang>-<category>-<NNNN>.json`: ime datoteke je `id`, sa sljedećim slobodnim brojem njegove skupine (`ro-grammar-0031`).
2. Napišite `prompt` na jeziku zadanom u `lang`, kao potpuno pitanje na koje se može odgovoriti bez otvaranja poveznice. U `reference_notes` u jednoj ili dvije rečenice navedite što točan odgovor mora sadržavati. Za `culture` su bilješke i barem jedan `https` izvor obavezni.
3. Kontrolni popis kvalitete: bez osobnih podataka (privatne osobe, e-pošta, telefon, CNP, IBAN); bez kopiranog teksta zaštićenog autorskim pravom (parafrazirajte; aplikacija blokira citirani odlomak od 300 ili više znakova); rumunjski s dijakriticima sa zarezom ispod (ș, ț), nikad sa cedilom; jedan jasan točan odgovor ili jasni kriteriji; svaka činjenica provjerena prema izvoru, a vremenski osjetljive činjenice označene kao takve; iskrena `difficulty`.
4. Pokrenite `python scripts/validate.py` i `npm test`: testovi provjeravaju shemu, id i numeraciju, bilješke i izvore, pravila kontrolnog popisa i duplikate.
5. Za doprinos glasova izvezite `votes.jsonl` iz aplikacije (format u `docs/votes.md`), provjerite ga s `python scripts/rank.py votes.jsonl` i priložite issueu ili pull requestu zajedno s `answers.jsonl` i točnim nazivima modela, verzijama i postavkama; nikad ne uključujte osobne podatke.
6. Pregled upita na mađarskom i prijevodnih upita od strane izvornih govornika vrlo je dobrodošao: otvorite issue s id‑om i predloženim ispravkom.
