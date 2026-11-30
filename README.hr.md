# BALANTA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzija: 0.2.1 · Zadnje ažuriranje: 22. studenoga 2026.

🌐 https://balanta.chiuta.ro

> Slijepa usporedba modela umjetne inteligencije na rumunjskom jeziku, jedan uz drugi — upiti i glasovi ostaju otvoreni.

Trade-free: bez praćenja, bez oglasa, bez računa, radi izvan mreže.

## Stanje

Alfa, upotrebljiva: jedina datoteka `index.html` uspoređuje modele umjetne inteligencije naslijepo, izvan mreže i bez poslužitelja. Zalijepite odgovore dvaju do osam modela na 92 priložena upita (rumunjska, engleska, mađarska) ili na vlastite, glasate za A ili B ne vidjevši nazive modela i dobivate Bradley–Terry i Elo poredak s intervalima pouzdanosti, statičku stranicu s rezultatima i datoteku `votes.jsonl` koju svatko može ponovno izračunati pomoću `scripts/rank.py`. Ništa se nigdje ne šalje i nijedan se model ne poziva.

## Što radi

- Isporučuje 92 upita kao podatkovne datoteke: rumunjska gramatika (30), kultura i povijest s izvorima (20), zaključivanje (20), prijevod RO→EN i EN→RO (10) i mađarski skup (12). Svaki upit ima referentne bilješke.
- Slijepo glasanje: zalijepite odgovor svakog modela, aplikacija skriva nazive modela unutar odgovora („[model]“), fiksira redoslijed i strane A/B iz početne vrijednosti (seed) i bilježi A, B, neriješeno ili „oba loša“ (tipke 1–4, poništavanje, neobavezno otkrivanje nakon svakog glasa).
- Poredak: Bradley–Terry (glavna ocjena) i Elo, 95 % bootstrap intervali, udio pobjeda, udio „oba loša“, pozicijska pristranost, izravni susreti, poredak po kategorijama i jezicima, filtri.
- Otvoreni formati: `votes.jsonl` i `answers.jsonl` (JSON Lines, opisani u `docs/votes.md`), uvoz koji zanemaruje duplikate i imenuje neispravne retke, `scripts/rank.py` koji bez biblioteka ponovno izračunava istu tablicu, statička stranica s rezultatima i Markdown tablica.
- Vlastiti upiti, automatski provjereni (e-pošta, telefon, CNP, IBAN, dugi citati, rumunjski dijakritički znakovi) i izvezeni kao JSON datoteka spremna za pull request; sučelje na osam jezika, tamna i svijetla tema, tipkovnica, radi od širine 360 px; podaci ostaju u pregledniku, bez mreže, bez praćenja.
- Može se instalirati kao aplikacija i dostupna je izvan mreže nakon prvog posjeta kada se poslužuje preko HTTPS-a (service worker čuva stranicu; ništa se drugo ne sprema niti šalje). Otvorena iz preuzete datoteke radi jednako, bez instalacije.

## Kako radi

- Jedna JSON datoteka po upitu u `data/prompts/`, provjerava se pomoću `schema.json`; `docs/votes.md` (i `docs/votes.ro.md`) opisuje format glasova, algoritme i kontrolni popis kvalitete upita.
- `src/engine.mjs` je jezgra (bez zaslona, bez mreže): format glasova, Elo, Bradley–Terry (s virtualnim sidrenim protivnikom kako bi neporaženi modeli i modeli bez pobjede imali konačne ocjene), bootstrap, sparivanje iz hasha seeda, anonimizacija, provjere upita i izvozi. `scripts/rank.py` ponavlja istu aritmetiku u Pythonu bez biblioteka; testovi uspoređuju oboje s točnošću 1e-6.
- `src/ui.js`, `src/i18n.mjs` i `src/app.css` čine sučelje; `node scripts/build.mjs` gradi jedinstveni `index.html` (`--check` provjerava podudara li se).
- `npm test` pokreće testove jezgre, podatkovnih datoteka i tekstova sučelja; `python scripts/validate.py` provjerava JSON datoteke; testovi u pregledniku nalaze se u hubu. Za razvoj je potreban Node.js 24 ili noviji; samoj stranici treba samo preglednik koji poznaje ES2017.
- `manifest.webmanifest`, `sw.js` i ikone proizvodi `node scripts/build.mjs` putem zajedničkog kompleta (`pwa` u `src/app.json`); `--check` provjerava i njih, a `npm test` provjerava podudaraju li se manifest, verzija service workera i CSP sa stranicom.

## Ograničenja i što ne radi

- Ne poziva nijedan model: odgovore lijepite sami. Nema API ključeva, računa ni poslužitelja.
- Slijepo glasanje dobro je koliko i anonimizacija: aplikacija skriva poznate nazive modela, ali stil odgovora ipak može odati njegova autora.
- Poredak odražava sklonosti glasača na odabranim upitima; uz malo glasova ili malo upita ne govori ništa općenito o modelima.
- Priloženi upiti sastavljeni su uz pomoć AI asistenta; osobito mađarski i prijevodni čekaju provjeru izvornih govornika. Činjenice u „kulturi“ imaju izvore, ali mogu zastarjeti.
- Elo ovisi o redoslijedu glasova; Bradley–Terry ne ovisi. Intervali su približni (bootstrap po glasovima, a ne po upitima).
- Podaci se čuvaju u localStorageu (oko 5 MB po web-mjestu): za velike sesije redovito izvozite votes.jsonl i answers.jsonl.

## Doprinesite za 5 minuta

1. Napravite fork ovog repozitorija.
2. Kopirajte `data/prompts/example.json` u `data/prompts/` i uredite ga.
3. Pokrenite `python scripts/validate.py`.
4. Otvorite pull request — doprinos podacima ne zahtijeva programiranje.
5. Za promjenu jezgre ili sučelja uredite `src/`, zatim pokrenite `npm test` i `node scripts/build.mjs` (vidi `CONTRIBUTING.md`).

## Dobri prvi zadaci

Gotove zadatke potražite u `ISSUES_GOOD_FIRST.md`.

## Licencija

Kod: MIT. Doprineseni podaci: navedite njihov izvor; objavljuju se pod istom licencijom osim ako datoteka ne kaže drugačije.

## Podrška

Ako vam je ovaj projekt koristan, možete mi [kupiti kavu](https://buymeacoffee.com/echo.of.the.strings).

## Suradnici

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dodajte se tako da u svoj pull request napišete `@all-contributors please add @you for data`.
