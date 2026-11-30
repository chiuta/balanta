# Kontribuado — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · **Esperanto** · [Latina](CONTRIBUTING.la.md)

Versio: 0.2.1 · Lasta ĝisdatigo: 2026-11-20

1. Forku ĉi tiun deponejon.
2. Kopiu `data/prompts/example.json` en `data/prompts/` kaj redaktu ĝin.
3. Rulu `python scripts/validate.py`.
4. Malfermu tirpeton (pull request) — datumaj kontribuoj ne bezonas programadon.

## Reguloj

- Unu ero = unu dosiero.
- Ĉiam citu fonton.
- Kontribuu nur materialon, kiun vi rajtas legale kunhavigi (neniu kopiita kopirajta teksto).
- Estu afabla: vidu la Kondutkodon.

## Aldoni promptojn kaj voĉojn

1. Kopiu `data/prompts/example.json` al `data/prompts/<lang>-<category>-<NNNN>.json`: la dosiernomo estas la `id`, kun la sekva libera nombro de ĝia grupo (`ro-grammar-0031`).
2. Skribu la `prompt` en la lingvo donita de `lang`, kiel kompletan demandon, al kiu eblas respondi sen malfermi ligilon. En `reference_notes` diru, kion devas enhavi ĝusta respondo, en unu aŭ du frazoj. Por `culture` la notoj kaj almenaŭ unu fonto `https` estas devigaj.
3. Kontrolo-listo pri kvalito: neniuj personaj datumoj (privataj personoj, retpoŝto, telefono, CNP, IBAN); neniu kopiita kopirajta teksto (parafrazu; la apo blokas cititan pasaĝon de 300 signoj aŭ pli); la rumana kun diakritaj signoj kun komo malsupre (ș, ț), neniam kun cedilo; unu klara ĝusta respondo aŭ klaraj kriterioj; ĉiu fakto kontrolita kontraŭ fonto, kaj tempo-sentemaj faktoj markitaj kiel tiaj; honesta `difficulty`.
4. Rulu `python scripts/validate.py` kaj `npm test`: la testoj kontrolas la skemon, la id kaj la numeradon, la notojn kaj fontojn, la regulojn de la kontrolo-listo kaj duplikatojn.
5. Por kontribui voĉojn, eksportu `votes.jsonl` el la apo (formato en `docs/votes.md`), kontrolu ĝin per `python scripts/rank.py votes.jsonl`, kaj aldonu ĝin al problemo aŭ tirpeto kune kun `answers.jsonl` kaj la precizaj modelnomoj, versioj kaj agordoj; neniam inkluzivu personajn datumojn.
6. Revizio de denaskaj parolantoj de la hungaraj kaj tradukaj promptoj estas tre bonvena: malfermu problemon kun la id kaj la proponita korekto.
