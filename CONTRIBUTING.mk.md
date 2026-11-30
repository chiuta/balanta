# Придонесување — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · **Македонски** · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Верзија: 0.2.1 · Последно ажурирање: 2026-11-20

1. Направете fork на ова складиште.
2. Копирајте го `data/prompts/example.json` во `data/prompts/` и уредете го.
3. Извршете `python scripts/validate.py`.
4. Отворете pull request — придонесите на податоци не бараат програмирање.

## Правила

- Еден внес = една датотека.
- Секогаш наведете извор.
- Придонесувајте само материјал што законски смеете да го споделите (без копиран текст заштитен со авторски права).
- Бидете љубезни: видете го Кодексот на однесување.

## Додавање промптови и гласови

1. Копирајте го `data/prompts/example.json` во `data/prompts/<lang>-<category>-<NNNN>.json`: името на датотеката е `id`, со следниот слободен број на својата група (`ro-grammar-0031`).
2. Напишете го `prompt` на јазикот даден со `lang`, како целосно прашање на кое може да се одговори без отворање врска. Во `reference_notes` кажете во една или две реченици што мора да содржи точниот одговор. За `culture` белешките и најмалку еден извор `https` се задолжителни.
3. Контролна листа за квалитет: без лични податоци (приватни лица, е-пошта, телефон, CNP, IBAN); без копиран текст заштитен со авторски права (парафразирајте; апликацијата блокира цитиран пасус од 300 знаци или повеќе); романски со дијакритици со запирка под (ș, ț), никогаш со седиља; еден јасен точен одговор или јасни критериуми; секој факт проверен според извор, а фактите што зависат од времето означени како такви; искрена `difficulty`.
4. Извршете `python scripts/validate.py` и `npm test`: тестовите ги проверуваат шемата, id и нумерацијата, белешките и изворите, правилата од контролната листа и дупликатите.
5. За да придонесете гласови, извезете `votes.jsonl` од апликацијата (форматот е во `docs/votes.md`), проверете го со `python scripts/rank.py votes.jsonl` и приложете го на задача или pull request заедно со `answers.jsonl` и точните имиња на моделите, верзии и поставки; никогаш не вклучувајте лични податоци.
6. Прегледот од мајчински говорители на унгарските промптови и промптовите за превод е многу добре дојден: отворете задача со id и предложената поправка.
