# Принос — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · **Български** · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версия: 0.2.1 · Последно обновяване: 2026-11-20

1. Направете fork на това хранилище.
2. Копирайте `data/prompts/example.json` в `data/prompts/` и го редактирайте.
3. Изпълнете `python scripts/validate.py`.
4. Отворете pull request — приносите на данни не изискват програмиране.

## Правила

- Един запис = един файл.
- Винаги посочвайте източник.
- Давайте като принос само материал, който законно можете да споделяте (без копиран текст, защитен с авторско право).
- Бъдете любезни: вж. Кодекса за поведение.

## Добавяне на заявки и гласове

1. Копирайте `data/prompts/example.json` в `data/prompts/<lang>-<category>-<NNNN>.json`: името на файла е `id`, със следващия свободен номер от групата му (`ro-grammar-0031`).
2. Напишете `prompt` на езика, зададен в `lang`, като пълен въпрос, на който може да се отговори, без да се отваря връзка. В `reference_notes` кажете какво трябва да съдържа верният отговор, в едно-две изречения. За `culture` бележките и поне един източник с `https` са задължителни.
3. Контролен списък за качество: без лични данни (частни лица, имейл, телефон, CNP, IBAN); без копиран текст, защитен с авторско право (перифразирайте; приложението блокира цитиран откъс от 300 или повече знака); румънски с диакритики със запетая отдолу (ș, ț), никога със седиля; един ясен верен отговор или ясни критерии; всеки факт проверен спрямо източник, а фактите, чувствителни към времето, обозначени като такива; честна `difficulty`.
4. Изпълнете `python scripts/validate.py` и `npm test`: тестовете проверяват схемата, id и номерацията, бележките и източниците, правилата от контролния списък и дубликатите.
5. За да дадете като принос гласове, експортирайте `votes.jsonl` от приложението (форматът е в `docs/votes.md`), проверете го с `python scripts/rank.py votes.jsonl` и го приложете към задача или pull request заедно с `answers.jsonl` и точните имена, версии и настройки на моделите; никога не включвайте лични данни.
6. Прегледът от носители на езика на унгарските заявки и на заявките за превод е много желан: отворете задача с id и предложената поправка.
