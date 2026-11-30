# Допринос — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · **Русиньскый язык** · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Верзия: 0.2.1 · Остатня актуализация: 2026-11-20

1. Направ fork того репозиторию.
2. Копируй `data/prompts/example.json` до `data/prompts/` и уреджуй го.
3. Пущи `python scripts/validate.py`.
4. Отвор pull request — допринос даты нє потребує програмованє.

## Правила

- Єдно вношенє = єдна датотека.
- Все наведзце жридло.
- Додавайце лєм материял, хторий вам правно вольно дзелїц (без копированого авторско заштитеного тексту).
- Будзце добри: позри Кодекс поведзеня.

## Додаванє промптох и ґласох

1. Копируй `data/prompts/example.json` до `data/prompts/<lang>-<category>-<NNNN>.json`: мено датотеки є `id`, зоз наступним слободним числом своєй ґрупи (`ro-grammar-0031`).
2. Напиши `prompt` у язику, хтори дава `lang`, як цале питанє, на хторе ше може одвидзиц без отвераня лінку. У `reference_notes` повидз у єдней або дзвох реченїцох, цо мусі содржовац правилни одвит. За `culture` бешки и найменєй єдно `https` жридло суть обовязкови.
3. Контролна лїста квалитету: без особних даты (приватни особи, e-mail, телефон, CNP, IBAN); без копированого авторско заштитеного тексту (парафразуй; апликация блокує цитовани уривок од 300 знакох або вецей); румунски зоз дияком под знаком (ș, ț), нїґда зоз седилю; єден ясни правилни одвит або ясни критериї; кажди факт провирени проти жридла, а факти, хтори ше мєня зоз часом, означени як таки; чесна `difficulty`.
4. Пущи `python scripts/validate.py` и `npm test`: тести провиряю схему, id и нумерацию, бешки и жридла, правила контролней лїсти и дупликати.
5. Жебы допринєсли ґласи, експортуй `votes.jsonl` з апликациї (формат у `docs/votes.md`), провер го зоз `python scripts/rank.py votes.jsonl` и придай го до задачи або pull request-а заєдно зоз `answers.jsonl` и точнима менами, верзиями и настави моделох; нїґда нє давай особни даты.
6. Рецензия натівного ґоворнїка за мадярски и промпти превода є барз витана: отвор задачу зоз id-ом и предложену справку.
