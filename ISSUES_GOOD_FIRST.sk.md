# Dobré prvé issues

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · **Slovenčina** · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Nechať rodených hovoriacich skontrolovať 12 maďarských promptov a 10 prekladových promptov (RO→EN, EN→RO): formuláciu, referenčné poznámky a výber idiómov
- [ ] Znovu skontrolovať fakty 22 promptov o kultúre voči ich zdrojom, ku každému pridať druhý zdroj a označiť fakty, ktoré sa môžu časom meniť
- [ ] Pridať 20 rumunských promptov pre kategóriu `law` (základy ústavy, práva spotrebiteľa, zmluvy) s referenčnými poznámkami a oficiálnymi zdrojmi
- [ ] Pridať 20 rumunských promptov pre kategóriu `science` (fyzika, chémia, biológia, matematika) s overenými referenčnými odpoveďami
- [ ] Pridať prompty `creative` (krátky text, rým, register), ktorých referenčné poznámky uvádzajú jasné kritériá hodnotenia a ktoré nežiadajú reprodukovať chránené diela
- [ ] Pridať prompty `code` (krátke úlohy v Pythone a JavaScripte s rumunskými komentármi), ktorých referenčné poznámky obsahujú test overujúci odpoveď
- [ ] Pridať sady promptov vo francúzštine, nemčine, taliančine, španielčine alebo portugalčine pre kategórie, ktoré sa hodia (rozhranie a schéma tieto jazyky už akceptujú)
- [ ] Napísať `scripts/agreement.py`: keď dvaja ľudia hlasujú o tých istých pároch, nahlásiť ich zhodu (Cohenovo kappa) a páry, v ktorých sa líšia, s testami na malom príklade
- [ ] Napísať pomocný skript, ktorý premení výstup lokálneho spúšťača modelov na `answers.jsonl` (žiadne kľúče API v repozitári, žiadne sieťové volania zo stránky)
- [ ] Pridať bootstrap nad promptmi (nielen nad hlasmi) do `src/engine.mjs` a `scripts/rank.py`, zobraziť oba intervaly vo výsledkoch a otestovať, že sa oba programy zhodujú

Všetky ich vytvoríte na GitHube pomocou `scripts/create_issues.sh` (vyžaduje `gh` CLI).
