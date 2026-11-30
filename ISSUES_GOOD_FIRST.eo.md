# Bonaj unuaj problemoj

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · **Esperanto** · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Ke denaskaj parolantoj reviziu la 12 hungarajn promptojn kaj la 10 tradukajn promptojn (RO→EN, EN→RO): formulado, referencaj notoj kaj elekto de idiomaĵoj
- [ ] Rekontroli la faktojn de la 22 kulturaj promptoj kontraŭ iliaj fontoj, aldoni duan fonton al ĉiu, kaj marki la faktojn, kiuj povas ŝanĝiĝi kun la tempo
- [ ] Aldoni 20 rumanajn promptojn por la kategorio `law` (konstituciaj bazoj, konsumantaj rajtoj, kontraktoj) kun referencaj notoj kaj oficialaj fontoj
- [ ] Aldoni 20 rumanajn promptojn por la kategorio `science` (fiziko, kemio, biologio, matematiko) kun kontrolitaj referencaj respondoj
- [ ] Aldoni promptojn `creative` (mallonga teksto, rimo, registro), kies referencaj notoj deklaras klarajn juĝkriteriojn kaj kiuj ne petas reprodukti protektitajn verkojn
- [ ] Aldoni promptojn `code` (mallongaj taskoj en Python kaj JavaScript kun rumanaj komentoj), kies referencaj notoj inkluzivas teston, kiu kontrolas la respondon
- [ ] Aldoni promptarojn en la franca, germana, itala, hispana aŭ portugala por la taŭgaj kategorioj (la interfaco kaj la skemo jam akceptas ĉi tiujn lingvojn)
- [ ] Skribi `scripts/agreement.py`: kiam du homoj voĉdonas la samajn parojn, raporti ilian konsenton (kappo de Cohen) kaj la parojn, kie ili malsamas, kun testoj sur malgranda ekzemplo
- [ ] Skribi helpan skripton, kiu transformas la eligon de loka modelrulilo en `answers.jsonl` (neniuj API-ŝlosiloj en la deponejo, neniaj retaj vokoj el la paĝo)
- [ ] Aldoni bootstrap super promptoj (ne nur super voĉoj) al `src/engine.mjs` kaj `scripts/rank.py`, montri ambaŭ intervalojn en la rezultoj kaj testi, ke la du programoj konsentas

Kreu ilin ĉiujn en GitHub per `scripts/create_issues.sh` (bezonas la `gh` CLI).
