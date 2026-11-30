# Jó első feladatok

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · **Magyar** · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Anyanyelvi beszélőkkel átnézetni a 12 magyar promptot és a 10 fordítási promptot (RO→EN, EN→RO): megfogalmazás, referenciajegyzetek és a szólások kiválasztása
- [ ] A 22 kultúra-prompt tényeinek újraellenőrzése a forrásaikban, mindegyikhez egy második forrás hozzáadása, és az idővel változó tények megjelölése
- [ ] 20 román prompt hozzáadása a `law` kategóriához (alkotmányos alapfogalmak, fogyasztói jogok, szerződések), referenciajegyzetekkel és hivatalos forrásokkal
- [ ] 20 román prompt hozzáadása a `science` kategóriához (fizika, kémia, biológia, matematika), ellenőrzött referenciaválaszokkal
- [ ] `creative` promptok hozzáadása (rövid szöveg, rím, stílusréteg), amelyek referenciajegyzetei egyértelmű értékelési szempontokat adnak, és nem kérik védett művek reprodukálását
- [ ] `code` promptok hozzáadása (rövid Python- és JavaScript-feladatok román megjegyzésekkel), amelyek referenciajegyzetei tartalmaznak a választ ellenőrző tesztet
- [ ] Francia, német, olasz, spanyol vagy portugál promptkészletek hozzáadása a megfelelő kategóriákhoz (a felület és a séma már elfogadja ezeket a nyelveket)
- [ ] A `scripts/agreement.py` megírása: ha ketten ugyanazokra a párokra szavaznak, jelentse az egyezésüket (Cohen-kappa) és azokat a párokat, ahol eltérnek, tesztekkel egy kis példán
- [ ] Segédszkript írása, amely egy helyi modellfuttató kimenetét `answers.jsonl` fájllá alakítja (nincs API-kulcs a tárolóban, nincs hálózati hívás az oldalról)
- [ ] A `src/engine.mjs` és a `scripts/rank.py` kiegészítése promptok feletti bootstrappel (nemcsak a szavazatok felettivel), mindkét intervallum megjelenítése az eredményekben, és annak tesztelése, hogy a két program egyezik

Hozd létre mindet GitHubon a `scripts/create_issues.sh` szkripttel (a `gh` CLI szükséges).
