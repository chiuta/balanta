# Dnevnik promjena

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · **Hrvatski** · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kad preglednik blokira pohranu ili je nema (`localStorage`/`sessionStorage` bacaju iznimku ili nedostaju), stranica se sada pokreće s privremenom pohranom u memoriji umjesto da stane; podaci se ne zadržavaju nakon zatvaranja stranice.
- fff-kit 1.8.1: vodič koji povećava male kontrole na 44 px sada mjeri i širinu tijela stranice i roditelja, pa red tipki više ne može izaći izvan zaslona (skupina se ne dira kad bi povećanje bilo preširoko).

## [0.2.0] - 2026-11-17

### Added
- Pogon u `src/engine.mjs`: glasovi kao JSON Lines (`votes.jsonl`, s verzijama, s imenovanim kodom pogreške za svaki neispravan redak), Elo, Bradley–Terry s bootstrap intervalima, izravni dvoboji, pristranost položaja, uparivanje iz sjemena, anonimizacija, provjere upita, izvozi u Markdown i statični HTML.
- `scripts/rank.py`: isto rangiranje u Pythonu bez biblioteka; testovi provjeravaju da se slaže s JavaScript pogonom do 1e-6.
- 92 upita u `data/prompts/`: rumunjska gramatika (30), kultura i povijest s izvorima (20), zaključivanje (20), prijevod RO→EN i EN→RO (10) i mađarski skup (12), svi s referentnim bilješkama; `schema.json` sada odbija nepoznata polja i prihvaća `sources`.
- Sučelje u `src/ui.js`, `src/i18n.mjs` i `src/app.css`: postavljanje, odgovori, slijepo glasanje, rezultati i vaši vlastiti upiti; osam jezika, tamna i svijetla tema, tipkovnica, radi od širine 360 px; podaci ostaju u pregledniku.
- `docs/votes.md` i `docs/votes.ro.md`: format glasova, algoritmi i kontrolni popis kvalitete upita (također u `CONTRIBUTING.md`).
- Testovi: `npm test` (pogon, datoteke s podacima i tekstovi sučelja) i testovi preglednika u hubu (osam jezika, pristupačnost, neprijateljsko pohranjeno stanje, uvoz i izvoz, mali zasloni).
- `src/` i `scripts/build.mjs`: jedinstveni `index.html` sada se gradi iz izvora, a `--check` ga provjerava.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT prevedeni na svih osam jezika.
- README na engleskom, rumunjskom, francuskom, talijanskom, španjolskom, portugalskom, njemačkom i mađarskom: odjeljci o statusu i planiranom opsegu (izvedeni iz `ISSUES_GOOD_FIRST.md`).
- Instalabilno (PWA): `manifest.webmanifest`, `sw.js` i ikone generirane zajedničkim kitom (`fff-kit/pwa`); stranica radi izvanmrežno nakon prvog posjeta preko HTTPS‑a.

### Changed
- Tijek rada izvodi se na Ubuntu 26.04 s Node.js 26 te također izvodi testove, provjeru izgradnje i validaciju podataka.
- `data/prompts/example.json` sada je predložak s rezerviranim id‑om `ro-culture-0000`; nije dio isporučenog skupa.

## [0.1.0] - 2026-11-13

### Added
- Početni kostur: struktura, shema podataka ili prvi primjeri, vodiči za doprinos na osam jezika.
