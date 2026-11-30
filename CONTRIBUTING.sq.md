# Kontribut — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · **Shqip** · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versioni: 0.2.1 · Përditësuar së fundi: 2026-11-20

1. Bëni fork të këtij repozitori.
2. Kopjoni `data/prompts/example.json` te `data/prompts/` dhe redaktojeni.
3. Ekzekutoni `python scripts/validate.py`.
4. Hapni një pull request — kontributet me të dhëna nuk kërkojnë programim.

## Rregullat

- Një hyrje = një skedar.
- Citoni gjithmonë një burim.
- Kontribuoni vetëm material që mund ta ndani ligjërisht (pa tekst të kopjuar me të drejta autori).
- Jini të sjellshëm: shihni Kodin e Sjelljes.

## Shtimi i prompteve dhe votave

1. Kopjoni `data/prompts/example.json` te `data/prompts/<lang>-<category>-<NNNN>.json`: emri i skedarit është `id`, me numrin e radhës të lirë të grupit të tij (`ro-grammar-0031`).
2. Shkruani `prompt` në gjuhën e dhënë nga `lang`, si një pyetje e plotë që mund të përgjigjet pa hapur një lidhje. Te `reference_notes` thoni çfarë duhet të përmbajë një përgjigje e saktë, në një ose dy fjali. Për `culture` shënimet dhe të paktën një burim `https` janë të detyrueshme.
3. Lista e kontrollit të cilësisë: pa të dhëna personale (persona privatë, e-mail, telefon, CNP, IBAN); pa tekst të kopjuar me të drejta autori (parafrazoni; aplikacioni bllokon një pjesë të cituar prej 300 karakteresh ose më shumë); rumanisht me diakritikë me presje poshtë (ș, ț), kurrë me cedilën; një përgjigje e saktë e qartë ose kritere të qarta; çdo fakt i kontrolluar kundrejt një burimi, dhe faktet e ndjeshme ndaj kohës të shënuara si të tilla; një `difficulty` e ndershme.
4. Ekzekutoni `python scripts/validate.py` dhe `npm test`: testet kontrollojnë skemën, id-në dhe numërimin, shënimet dhe burimet, rregullat e listës së kontrollit dhe dublikatat.
5. Për të kontribuar vota, eksportoni `votes.jsonl` nga aplikacioni (formati te `docs/votes.md`), kontrollojeni me `python scripts/rank.py votes.jsonl`, dhe bashkëngjiteni te një issue ose pull request së bashku me `answers.jsonl` dhe emrat, versionet dhe cilësimet e sakta të modeleve; mos përfshini kurrë të dhëna personale.
6. Rishikimi nga folës amtarë i prompteve hungarisht dhe të përkthimit është shumë i mirëpritur: hapni një issue me id-në dhe korrigjimin e propozuar.
