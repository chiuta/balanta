# Список змін

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · **Русиньскый язык** · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Формат: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Нєвиданє]

## [0.2.1] - 2026-11-20

### Зменене
- fff-kit 1.8.1: кед прегляднїк блокує або нєма складовиско (`localStorage`/`sessionStorage` кидаю хибу або хибя), старонка тераз почина зоз привременим складовиском у памети намисто того, жеби ше застановела; даты ше не задзержую по заперцу старонки.
- fff-kit 1.8.1: водїч, хтори розширює мали контроли на 44 px, тераз меря и шырину тела старонки и родительского елемента, так же рад тастерох нїґда вецей не вийдзе з екрана (ґрупа ше не дотика кед би ше розширйованє зробело заширока).

## [0.2.0] - 2026-11-17

### Додате
- Двигатель у `src/engine.mjs`: ґласи як JSON Lines (`votes.jsonl`, зоз верзию, зоз меном кода хиби за кажди похибни ряд), Elo, Bradley–Terry зоз bootstrap интервалами, змаганє єден на єдного, пристрасносц позициї, паренє по seed-у, анонимизация, провирки промптох, експорти у Markdown и статичним HTML.
- `scripts/rank.py`: тот самий ранґ у Python без библиотекох; тести провиряю, же ше злєгая зоз JavaScript двигателём по 1e-6.
- 92 промпти у `data/prompts/`: румунска ґраматика (30), култура и історія зоз жридлами (20), розважованє (20), превод RO→EN и EN→RO (10) и мадярски скуп (12), вшитки зоз референтнима бешками; `schema.json` тераз одбива незнати поля и приймає `sources`.
- Интерфейс у `src/ui.js`, `src/i18n.mjs` и `src/app.css`: настава, одвити, слепе ґласованє, резултати и власни промпти; осем язики, темна и сьвитла тема, тастатура, роби од шырини 360 px; даты остаю у прегляднїку.
- `docs/votes.md` и `docs/votes.ro.md`: формат ґласох, алґоритми и контролна лїста квалитету промптох (теж у `CONTRIBUTING.md`).
- Тести: `npm test` (двигатель, датотеки даты и тексти интерфейсу) и тести у прегляднїку у hub-у (осем язики, приступносц, неприятельски складовани стан, імпорт и експорт, мали екрани).
- `src/` и `scripts/build.mjs`: єдини `index.html` ше тераз ґенерує з жридлох, а `--check` го провиря.
- ISSUES_GOOD_FIRST и CODE_OF_CONDUCT преложени на вшитки осем язики.
- README на анґлиским, румунским, французским, талиянским, шпаньолским, португалским, нємецким и мадярским язику: часци о статусу и планованим обсягу (одведзени з `ISSUES_GOOD_FIRST.md`).
- Инсталабилне (PWA): `manifest.webmanifest`, `sw.js` и ікони, хтори ґенерує заєднїцки кіт (`fff-kit/pwa`); старонка роби офлайн по першим одвидзованю прейґ HTTPS.

### Зменене
- Workflow роби на Ubuntu 26.04 зоз Node.js 26 и пуща и тести, провирку збудови и валидацию даты.
- `data/prompts/example.json` є тераз шаблон зоз резервованим id `ro-culture-0000`; нє є часц додатого скупу.

## [0.1.0] - 2026-11-13

### Додате
- Початкови скелет: структура, схема даты або першы приклади, упутства за допринос у осемох язикох.
