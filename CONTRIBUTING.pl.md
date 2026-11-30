# Współtworzenie — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · **Polski** · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 2026-11-20

1. Zrób fork tego repozytorium.
2. Skopiuj `data/prompts/example.json` do `data/prompts/` i edytuj go.
3. Uruchom `python scripts/validate.py`.
4. Otwórz pull request — wkład w postaci danych nie wymaga programowania.

## Zasady

- Jeden wpis = jeden plik.
- Zawsze podawaj źródło.
- Wnoś tylko materiał, który możesz legalnie udostępniać (bez kopiowanych tekstów chronionych prawem autorskim).
- Bądź uprzejmy: zob. Kodeks postępowania.

## Dodawanie promptów i głosów

1. Skopiuj `data/prompts/example.json` do `data/prompts/<lang>-<category>-<NNNN>.json`: nazwa pliku jest `id`, z następnym wolnym numerem jego grupy (`ro-grammar-0031`).
2. Napisz `prompt` w języku podanym w `lang`, jako kompletne pytanie, na które można odpowiedzieć bez otwierania linku. W `reference_notes` napisz w jednym lub dwóch zdaniach, co musi zawierać poprawna odpowiedź. Dla `culture` notatki i co najmniej jedno źródło `https` są obowiązkowe.
3. Lista kontrolna jakości: żadnych danych osobowych (osoby prywatne, e-mail, telefon, CNP, IBAN); żadnego kopiowanego tekstu chronionego prawem autorskim (parafrazuj; aplikacja blokuje cytowany fragment od 300 znaków wzwyż); rumuński z diakrytykami z przecinkiem poniżej (ș, ț), nigdy z cedillą; jedna jasna poprawna odpowiedź lub jasne kryteria; każdy fakt sprawdzony ze źródłem, a fakty zmienne w czasie oznaczone jako takie; uczciwy `difficulty`.
4. Uruchom `python scripts/validate.py` i `npm test`: testy sprawdzają schemat, id i numerację, notatki i źródła, reguły listy kontrolnej oraz duplikaty.
5. Aby wnieść głosy, wyeksportuj `votes.jsonl` z aplikacji (format w `docs/votes.md`), sprawdź go poleceniem `python scripts/rank.py votes.jsonl` i dołącz do zgłoszenia lub pull requesta razem z `answers.jsonl` oraz dokładnymi nazwami modeli, wersjami i ustawieniami; nigdy nie dołączaj danych osobowych.
6. Recenzja promptów węgierskich i tłumaczeniowych przez rodzimych użytkowników języka jest bardzo mile widziana: otwórz zgłoszenie z id i proponowaną poprawką.
