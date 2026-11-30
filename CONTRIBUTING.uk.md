# Участь у проєкті — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · **Українська** · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версія: 0.2.1 · Останнє оновлення: 2026-11-20

1. Зробіть форк цього репозиторію.
2. Скопіюйте `data/prompts/example.json` до `data/prompts/` і відредагуйте його.
3. Запустіть `python scripts/validate.py`.
4. Відкрийте pull request — внески даних не потребують програмування.

## Правила

- Один запис = один файл.
- Завжди вказуйте джерело.
- Вносьте лише матеріали, якими ви можете законно ділитися (жодного скопійованого тексту, захищеного авторським правом).
- Будьте доброзичливими: див. Кодекс поведінки.

## Додавання запитів і голосів

1. Скопіюйте `data/prompts/example.json` до `data/prompts/<lang>-<category>-<NNNN>.json`: назва файлу є `id`, з наступним вільним номером його групи (`ro-grammar-0031`).
2. Напишіть `prompt` мовою, заданою в `lang`, як повне запитання, на яке можна відповісти, не відкриваючи посилання. У `reference_notes` вкажіть одним-двома реченнями, що має містити правильна відповідь. Для `culture` нотатки та щонайменше одне джерело `https` обов'язкові.
3. Контрольний список якості: жодних персональних даних (приватні особи, e-mail, телефон, CNP, IBAN); жодного скопійованого тексту, захищеного авторським правом (перефразовуйте; застосунок блокує цитований уривок з 300 символів і більше); румунська з діакритикою з комою внизу (ș, ț), ніколи не з седилем; одна чітка правильна відповідь або чіткі критерії; кожен факт перевірено за джерелом, а чутливі до часу факти позначено як такі; чесний `difficulty`.
4. Запустіть `python scripts/validate.py` і `npm test`: тести перевіряють схему, id і нумерацію, нотатки та джерела, правила контрольного списку й дублікати.
5. Щоб внести голоси, експортуйте `votes.jsonl` із застосунку (формат у `docs/votes.md`), перевірте його за допомогою `python scripts/rank.py votes.jsonl` і додайте до issue чи pull request разом з `answers.jsonl` та точними назвами моделей, версіями й налаштуваннями; ніколи не включайте персональні дані.
6. Перевірка носіями мови угорських запитів і запитів на переклад дуже вітається: відкрийте issue з id і запропонованим виправленням.
