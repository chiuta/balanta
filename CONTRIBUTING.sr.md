# Допринос — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · **Српски** · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Version: 0.2.1 · Last updated: 2026-11-20

1. Направите fork овог репозиторијума.
2. Копирајте `data/prompts/example.json` у `data/prompts/` и уредите га.
3. Покрените `python scripts/validate.py`.
4. Отворите pull request — доприноси подацима не захтевају програмирање.

## Правила

- Један унос = једна датотека.
- Увек наведите извор.
- Доприносите само материјал који можете законито да делите (без копираног текста заштићеног ауторским правима).
- Будите љубазни: видети Кодекс понашања.

## Додавање упита и гласова

1. Копирајте `data/prompts/example.json` у `data/prompts/<lang>-<category>-<NNNN>.json`: име датотеке је `id`, са следећим слободним бројем његове групе (`ro-grammar-0031`).
2. Напишите `prompt` на језику датом у `lang`, као потпуно питање на које се може одговорити без отварања везе. У `reference_notes` кажите у једној или две реченице шта тачан одговор мора да садржи. За `culture` су белешке и најмање један `https` извор обавезни.
3. Контролна листа квалитета: без личних података (приватне особе, е-пошта, телефон, CNP, IBAN); без копираног текста заштићеног ауторским правима (парафразирајте; апликација блокира цитирани одломак од 300 карактера или више); румунски са дијакритицима са зарезом испод (ș, ț), никада са седиљом; један јасан тачан одговор или јасни критеријуми; свака чињеница проверена према извору, а чињенице осетљиве на време означене као такве; искрена `difficulty`.
4. Покрените `python scripts/validate.py` и `npm test`: тестови проверавају шему, id и нумерацију, белешке и изворе, правила контролне листе и дупликате.
5. Да бисте допринели гласове, извезите `votes.jsonl` из апликације (формат у `docs/votes.md`), проверите га помоћу `python scripts/rank.py votes.jsonl` и приложите га issue-у или pull request-у заједно са `answers.jsonl` и тачним називима модела, верзијама и подешавањима; никада не укључујте личне податке.
6. Преглед мађарских и преводних упита од стране изворних говорника је веома добродошао: отворите issue са id-јем и предложеном исправком.
