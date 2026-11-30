# Dobré první úkoly

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · **Čeština** · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Nechat rodilé mluvčí zkontrolovat 12 maďarských promptů a 10 překladových promptů (RO→EN, EN→RO): formulace, referenční poznámky a výběr idiomů
- [ ] Znovu zkontrolovat fakta 22 promptů z oblasti kultury podle jejich zdrojů, ke každému přidat druhý zdroj a označit fakta, která se mohou časem měnit
- [ ] Přidat 20 rumunských promptů pro kategorii `law` (základy ústavy, práva spotřebitelů, smlouvy) s referenčními poznámkami a oficiálními zdroji
- [ ] Přidat 20 rumunských promptů pro kategorii `science` (fyzika, chemie, biologie, matematika) s ověřenými referenčními odpověďmi
- [ ] Přidat prompty `creative` (krátký text, rým, stylová rovina), jejichž referenční poznámky uvádějí jasná kritéria hodnocení a které nevyžadují reprodukci chráněných děl
- [ ] Přidat prompty `code` (krátké úlohy v Pythonu a JavaScriptu s rumunskými komentáři), jejichž referenční poznámky obsahují test ověřující odpověď
- [ ] Přidat sady promptů ve francouzštině, němčině, italštině, španělštině nebo portugalštině pro kategorie, které se hodí (rozhraní i schéma tyto jazyky už přijímají)
- [ ] Napsat `scripts/agreement.py`: když dva lidé hlasují o stejných dvojicích, uvést jejich shodu (Cohenovo kappa) a dvojice, v nichž se liší, s testy na malém příkladu
- [ ] Napsat pomocný skript, který převede výstup lokálního spouštěče modelů na `answers.jsonl` (žádné klíče API v repozitáři, žádná síťová volání ze stránky)
- [ ] Přidat do `src/engine.mjs` a `scripts/rank.py` bootstrap přes prompty (nejen přes hlasy), zobrazit oba intervaly ve výsledcích a otestovat, že se oba programy shodují

Vytvořte je všechny na GitHubu pomocí `scripts/create_issues.sh` (vyžaduje CLI `gh`).
