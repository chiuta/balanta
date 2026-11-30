# Дневник промена

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · **Српски** · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Формат: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: када прегледач блокира или нема складиште (`localStorage`/`sessionStorage` бацају грешку или недостају), страница сада стартује са привременим складиштем у меморији уместо да стане; подаци се не чувају након затварања странице.
- fff-kit 1.8.1: водич који увећава мале контроле на 44 px сада мери и ширину тела странице и родитеља, тако да ред дугмади више не може да искочи са екрана (група се оставља нетакнута када би увећање било сувише широко).

## [0.2.0] - 2026-11-17

### Added
- Мотор у `src/engine.mjs`: гласови као JSON Lines (`votes.jsonl`, са верзијом, са именованим кодом грешке за сваки неисправан ред), Elo, Bradley–Terry са bootstrap интервалима, непосредно поређење, пристрасност позиције, упаривање из семена, анонимизација, провере упита, Markdown и статички HTML извози.
- `scripts/rank.py`: исто рангирање у Python-у без библиотека; тестови проверавају да се слаже са JavaScript мотором до 1e-6.
- 92 упита у `data/prompts/`: румунска граматика (30), култура и историја са изворима (20), резоновање (20), превод RO→EN и EN→RO (10) и мађарски скуп (12), сви са референтним белешкама; `schema.json` сада одбија непозната поља и прихвата `sources`.
- Интерфејс у `src/ui.js`, `src/i18n.mjs` и `src/app.css`: подешавање, одговори, слепо гласање, резултати и ваши сопствени упити; осам језика, тамна и светла тема, тастатура, ради од ширине 360 px; подаци остају у прегледачу.
- `docs/votes.md` и `docs/votes.ro.md`: формат гласова, алгоритми и контролна листа квалитета упита (такође у `CONTRIBUTING.md`).
- Тестови: `npm test` (мотор, датотеке са подацима и текстови интерфејса) и тестови у прегледачу у чворишту (осам језика, приступачност, непријатељско сачувано стање, увоз и извоз, мали екрани).
- `src/` и `scripts/build.mjs`: једини `index.html` сада се гради из извора, а `--check` га проверава.
- ISSUES_GOOD_FIRST и CODE_OF_CONDUCT преведени на свих осам језика.
- README на енглеском, румунском, француском, италијанском, шпанском, португалском, немачком и мађарском: одељци о статусу и планираном обиму (изведени из `ISSUES_GOOD_FIRST.md`).
- Инсталабилно (PWA): `manifest.webmanifest`, `sw.js` и иконе које генерише заједнички кит (`fff-kit/pwa`); страница ради офлајн након прве посете преко HTTPS-а.

### Changed
- Радни ток ради на Ubuntu 26.04 са Node.js 26 и такође извршава тестове, проверу изградње и валидацију података.
- `data/prompts/example.json` је сада шаблон са резервисаним id-јем `ro-culture-0000`; није део приложеног скупа.

## [0.1.0] - 2026-11-13

### Added
- Почетни костур: структура, шема података или први примери, водичи за доприносе на осам језика.
