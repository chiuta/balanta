# Участие в разработке — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · **Русский** · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версия: 0.2.1 · Последнее обновление: 2026-11-20

1. Сделайте форк этого репозитория.
2. Скопируйте `data/prompts/example.json` в `data/prompts/` и отредактируйте его.
3. Выполните `python scripts/validate.py`.
4. Откройте pull request — для вклада в данные программирование не требуется.

## Правила

- Одна запись = один файл.
- Всегда указывайте источник.
- Вносите только тот материал, которым вы вправе законно делиться (никакого скопированного текста, защищённого авторским правом).
- Будьте доброжелательны: см. Кодекс поведения.

## Добавление запросов и голосов

1. Скопируйте `data/prompts/example.json` в `data/prompts/<lang>-<category>-<NNNN>.json`: имя файла — это `id`, со следующим свободным номером своей группы (`ro-grammar-0031`).
2. Напишите `prompt` на языке, заданном в `lang`, как полный вопрос, на который можно ответить, не открывая ссылку. В `reference_notes` в одном-двух предложениях укажите, что должен содержать правильный ответ. Для `culture` примечания и хотя бы один источник `https` обязательны.
3. Контрольный список качества: никаких персональных данных (частные лица, e-mail, телефон, CNP, IBAN); никакого скопированного текста, защищённого авторским правом (перефразируйте; приложение блокирует цитируемый фрагмент от 300 символов); румынский с диакритикой с запятой снизу (ș, ț), никогда с седилью; один ясный правильный ответ или ясные критерии; каждый факт проверен по источнику, а факты, зависящие от времени, отмечены как таковые; честная `difficulty`.
4. Выполните `python scripts/validate.py` и `npm test`: тесты проверяют схему, id и нумерацию, примечания и источники, правила контрольного списка и дубликаты.
5. Чтобы внести голоса, экспортируйте `votes.jsonl` из приложения (формат в `docs/votes.md`), проверьте его командой `python scripts/rank.py votes.jsonl` и приложите к задаче или pull request вместе с `answers.jsonl` и точными названиями моделей, версиями и настройками; никогда не включайте персональные данные.
6. Проверка носителями языка венгерских и переводческих запросов очень приветствуется: откройте задачу с id и предлагаемым исправлением.
