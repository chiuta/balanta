# Ŝanĝoprotokolo

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · **Esperanto** · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kiam la retumilo blokas aŭ mankas stokado (`localStorage`/`sessionStorage` ĵetas eraron aŭ mankas), la paĝo nun komencas kun portempa stokado en memoro anstataŭ halti; datumoj ne estas konservataj post la fermo de la paĝo.
- fff-kit 1.8.1: la gvidilo, kiu pligrandigas malgrandajn regilojn ĝis 44 px, nun mezuras ankaŭ la larĝon de la paĝa korpo kaj de la gepatro, por ke vico da butonoj ne plu elŝoviĝu el la ekrano (la grupo restas netuŝita, kiam pligrandigo igus ĝin tro larĝa).

## [0.2.0] - 2026-11-17

### Added
- La motoro en `src/engine.mjs`: voĉoj kiel JSON Lines (`votes.jsonl`, versiitaj, kun nomita erarkodo por ĉiu erara linio), Elo, Bradley–Terry kun bootstrap-intervaloj, vizaĝ-al-vizaĝo, pozicia biaso, paro-farado el greno, anonimigo, kontroloj de promptoj, eksportoj en Markdown kaj senmova HTML.
- `scripts/rank.py`: la sama rangigo en Python sen bibliotekoj; la testoj kontrolas, ke ĝi konsentas kun la JavaScript-motoro ĝis 1e-6.
- 92 promptoj en `data/prompts/`: rumana gramatiko (30), kulturo kaj historio kun fontoj (20), rezonado (20), traduko RO→EN kaj EN→RO (10) kaj hungara aro (12), ĉiuj kun referencaj notoj; `schema.json` nun rifuzas nekonatajn kampojn kaj akceptas `sources`.
- Interfaco en `src/ui.js`, `src/i18n.mjs` kaj `src/app.css`: agordo, respondoj, blinda voĉdonado, rezultoj kaj viaj propraj promptoj; ok lingvoj, malhela kaj hela etosoj, klavaro, funkcias ekde 360 px larĝe; datumoj restas en la retumilo.
- `docs/votes.md` kaj `docs/votes.ro.md`: la voĉdona formato, la algoritmoj kaj la kontrolo-listo pri prompta kvalito (ankaŭ en `CONTRIBUTING.md`).
- Testoj: `npm test` (la motoro, la datumdosieroj kaj la interfacaj tekstoj) kaj retumilaj testoj en la nabo (ok lingvoj, alirebleco, malamika konservita stato, importo kaj eksporto, malgrandaj ekranoj).
- `src/` kaj `scripts/build.mjs`: la unusola `index.html` nun estas konstruata el fontoj, kaj `--check` kontrolas ĝin.
- ISSUES_GOOD_FIRST kaj CODE_OF_CONDUCT tradukitaj en ĉiujn ok lingvojn.
- README en la angla, rumana, franca, itala, hispana, portugala, germana kaj hungara: sekcioj pri stato kaj planita amplekso (derivitaj el `ISSUES_GOOD_FIRST.md`).
- Instalebla (PWA): `manifest.webmanifest`, `sw.js` kaj piktogramoj generitaj de la komuna ilaro (`fff-kit/pwa`); la paĝo funkcias senrete post la unua vizito per HTTPS.

### Changed
- La laborfluo rulas sur Ubuntu 26.04 kun Node.js 26 kaj rulas ankaŭ la testojn, la konstrukontrolon kaj la validigon de datumoj.
- `data/prompts/example.json` nun estas ŝablono kun la rezervita id `ro-culture-0000`; ĝi ne estas parto de la kunpakita aro.

## [0.1.0] - 2026-11-13

### Added
- Komenca skeleto: strukturo, datuma skemo aŭ unuaj ekzemploj, kontribuaj gvidiloj en ok lingvoj.
