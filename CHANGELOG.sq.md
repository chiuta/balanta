# Regjistri i ndryshimeve

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · **Shqip** · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formati: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kur shfletuesi e bllokon ose i mungon ruajtja (`localStorage`/`sessionStorage` hedhin gabim ose mungojnë), faqja tani niset me ruajtje të përkohshme në memorie në vend që të ndalojë; të dhënat nuk ruhen pas mbylljes së faqes.
- fff-kit 1.8.1: udhëzuesi që zmadhon kontrollet e vogla në 44 px tani mat edhe gjerësinë e trupit të faqes dhe të prindit, kështu që një rresht butonash nuk mund të dalë më jashtë ekranit (grupi lihet i paprekur kur zmadhimi do ta bënte shumë të gjerë).

## [0.2.0] - 2026-11-17

### Added
- Motori te `src/engine.mjs`: votat si JSON Lines (`votes.jsonl`, me version, me një kod gabimi të emërtuar për çdo rresht të gabuar), Elo, Bradley–Terry me intervale bootstrap, ballë për ballë, ananshmëria e pozicionit, çiftëzimi nga një farë, anonimizimi, kontrollet e prompteve, eksporte Markdown dhe HTML statik.
- `scripts/rank.py`: i njëjti klasifikim në Python pa biblioteka; testet kontrollojnë që përputhet me motorin JavaScript deri në 1e-6.
- 92 prompte te `data/prompts/`: gramatika rumune (30), kulturë dhe histori me burime (20), arsyetim (20), përkthim RO→EN dhe EN→RO (10) dhe një set hungarisht (12), të gjitha me shënime reference; `schema.json` tani refuzon fusha të panjohura dhe pranon `sources`.
- Ndërfaqja te `src/ui.js`, `src/i18n.mjs` dhe `src/app.css`: konfigurimi, përgjigjet, votimi i verbër, rezultatet dhe promptet tuaja; tetë gjuhë, tema e errët dhe e çelët, tastierë, funksionon nga 360 px gjerësi; të dhënat qëndrojnë në shfletues.
- `docs/votes.md` dhe `docs/votes.ro.md`: formati i votave, algoritmet dhe lista e kontrollit të cilësisë së prompteve (gjithashtu te `CONTRIBUTING.md`).
- Teste: `npm test` (motori, skedarët e të dhënave dhe tekstet e ndërfaqes) dhe teste shfletuesi në hub (tetë gjuhë, aksesueshmëria, gjendje e ruajtur armiqësore, import dhe eksport, ekrane të vogla).
- `src/` dhe `scripts/build.mjs`: `index.html` i vetëm tani ndërtohet nga burimet, dhe `--check` e verifikon.
- ISSUES_GOOD_FIRST dhe CODE_OF_CONDUCT të përkthyera në të tetë gjuhët.
- README në anglisht, rumanisht, frëngjisht, italisht, spanjisht, portugalisht, gjermanisht dhe hungarisht: seksione statusi dhe fushëveprimi të planifikuar (nxjerrë nga `ISSUES_GOOD_FIRST.md`).
- I instalueshëm (PWA): `manifest.webmanifest`, `sw.js` dhe ikonat e gjeneruara nga kit-i i përbashkët (`fff-kit/pwa`); faqja funksionon offline pas vizitës së parë mbi HTTPS.

### Changed
- Workflow ekzekutohet në Ubuntu 26.04 me Node.js 26 dhe ekzekuton gjithashtu testet, kontrollin e ndërtimit dhe validimin e të dhënave.
- `data/prompts/example.json` tani është një shabllon me id-në e rezervuar `ro-culture-0000`; nuk është pjesë e setit të bashkangjitur.

## [0.1.0] - 2026-11-13

### Added
- Skeleti fillestar: struktura, skema e të dhënave ose shembujt e parë, udhëzues kontributi në tetë gjuhë.
