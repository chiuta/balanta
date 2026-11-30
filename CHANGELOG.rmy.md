# Lista le paruvimaske

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · **Romani čhib** · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Paruvde
- fff-kit 1.8.1: kana o browser phandel vaj na si les storage (`localStorage`/`sessionStorage` shudel greša vaj nane), i pagina akana startil le temporar storage ando memorija ando than te ačhel; e data na ikerel pes pala so phandel pes i pagina.
- fff-kit 1.8.1: o ghid so baril e cikne kontrolurja dži ko 44 px akana mezurinel vi o laćipe le pagina trupostar thaj le dadeskero, aj jekh rig butonenqi ni kana na nikhlel avri katar o ekrano (e grupa ačhel na pipime kana o baripe šaj te kerel les buti but baro).

## [0.2.0] - 2026-11-17

### Thode
- O motoro ando `src/engine.mjs`: e glasurja sar JSON Lines (`votes.jsonl`, le versionja, le anavdo kod greškako vaś sako phagardo rig), Elo, Bradley–Terry le bootstrap intervalurjenca, head to head, position bias, pairing katar jekh seed, anonimizacija, prompt kontrolurja, Markdown thaj static HTML exporturja.
- `scripts/rank.py`: o ista ranking ando Python bi biblioteki; e testurja kontrolin kaj lesko rezultato si jekh le JavaScript motoroha dži ko 1e-6.
- 92 promptsurja ando `data/prompts/`: rumunikani gramatika (30), kultura thaj istorija le izvorjenca (20), rationament (20), prevod RO→EN thaj EN→RO (10) thaj jekh ungrikano set (12), sa le referenca notičenca; `schema.json` akana na primil na-džandine ćheta thaj primil `sources`.
- Interface ando `src/ui.js`, `src/i18n.mjs` thaj `src/app.css`: setup, dovipa, blind voting, rezultatura thaj ćire korkore promptsurja; oxto čhiba, tamni thaj svetle temi, keyboard, kerel buti katar 360 px laćipe; e data ačhen ando browser.
- `docs/votes.md` thaj `docs/votes.ro.md`: o format le glasurjenqo, e algoritmurja thaj o prompt-quality checklist (vi ando `CONTRIBUTING.md`).
- Testurja: `npm test` (o motoro, e data file-urja thaj e interface textura) thaj browser testurja ando hub (oxto čhiba, accessibility, dušmanikano ikerdo state, import thaj export, cikne ekranurja).
- `src/` thaj `scripts/build.mjs`: o jekhutno `index.html` akana kerel pes katar e izvorja, aj `--check` kontrolil les.
- ISSUES_GOOD_FIRST thaj CODE_OF_CONDUCT prevodime ando sa o oxto čhiba.
- README ando anglikano, rumunikano, fransuzikano, italikano, spanjolikano, portugalikano, nemcikano thaj ungrikano: status thaj planned scope kotora (lende katar `ISSUES_GOOD_FIRST.md`).
- Instalibli (PWA): `manifest.webmanifest`, `sw.js` thaj e ikonurja kerde katar o jekhutno kit (`fff-kit/pwa`); i pagina kerel buti offline pala o angluno dikhipe ko HTTPS.

### Paruvde
- O workflow kerel buti pe Ubuntu 26.04 le Node.js 26 thaj kerel vi e testurja, o build check thaj e data validacija.
- `data/prompts/example.json` si akana jekh template le rezervuime id `ro-culture-0000`; na si kotor katar o bundled set.

## [0.1.0] - 2026-11-13

### Thode
- Angluno scaffold: struktura, data schema vaj e angluna misalurja, ghide vaś e kontribuitorura ando oxto čhiba.
