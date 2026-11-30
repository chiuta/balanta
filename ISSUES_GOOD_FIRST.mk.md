# Први добри задачи

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · **Македонски** · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Нека мајчински говорители ги прегледаат 12-те унгарски промптови и 10-те промптови за превод (RO→EN, EN→RO): формулацијата, референтните белешки и изборот на идиоми
- [ ] Повторно проверете ги фактите на 22-те промптови за култура според нивните извори, додајте втор извор на секој и означете ги фактите што можат да се менуваат со времето
- [ ] Додајте 20 романски промптови за категоријата `law` (уставни основи, права на потрошувачите, договори) со референтни белешки и официјални извори
- [ ] Додајте 20 романски промптови за категоријата `science` (физика, хемија, биологија, математика) со проверени референтни одговори
- [ ] Додајте промптови `creative` (краток текст, рима, регистар) чии референтни белешки наведуваат јасни критериуми за оценување и што не бараат репродукција на заштитени дела
- [ ] Додајте промптови `code` (кратки задачи на Python и JavaScript со романски коментари) чии референтни белешки вклучуваат тест што го проверува одговорот
- [ ] Додајте сетови промптови на француски, германски, италијански, шпански или португалски за категориите што одговараат (интерфејсот и шемата веќе ги прифаќаат овие јазици)
- [ ] Напишете `scripts/agreement.py`: кога две лица гласаат за истите парови, пријавете ја нивната согласност (Cohen’s kappa) и паровите каде се разликуваат, со тестови врз мал пример
- [ ] Напишете помошна скрипта што го претвора излезот на локален извршувач на модели во `answers.jsonl` (без API-клучеви во складиштето, без мрежни повици од страницата)
- [ ] Додајте bootstrap врз промптовите (не само врз гласовите) во `src/engine.mjs` и `scripts/rank.py`, прикажете ги двата интервала во резултатите и тестирајте дека двете програми се согласуваат

Создајте ги сите на GitHub со `scripts/create_issues.sh` (потребен е `gh` CLI).
