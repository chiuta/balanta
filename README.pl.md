# BALANTA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 22 listopada 2026

🌐 https://balanta.chiuta.ro

> Ślepe porównywanie modeli sztucznej inteligencji po rumuńsku, obok siebie — prompty i głosy pozostają jawne.

Trade-free: bez śledzenia, bez reklam, bez kont, działa offline.

## Stan

Alfa, nadająca się do użytku: pojedynczy plik `index.html` porównuje modele sztucznej inteligencji w ciemno, offline i bez serwera. Wklejasz odpowiedzi od dwóch do ośmiu modeli na 92 dołączone prompty (rumuńskie, angielskie, węgierskie) lub na własne, głosujesz na A albo B, nie widząc nazw modeli, i otrzymujesz ranking Bradleya–Terry'ego i Elo z przedziałami ufności, statyczną stronę wyników oraz plik `votes.jsonl`, który każdy może przeliczyć za pomocą `scripts/rank.py`. Nic nie jest nigdzie wysyłane i żaden model nie jest wywoływany.

## Co robi

- Zawiera 92 prompty jako pliki danych: gramatyka rumuńska (30), kultura i historia ze źródłami (20), rozumowanie (20), tłumaczenie RO→EN i EN→RO (10) oraz zestaw węgierski (12). Każdy prompt ma notatki referencyjne.
- Głosowanie w ciemno: wklejasz odpowiedź każdego modelu, aplikacja ukrywa nazwy modeli wewnątrz odpowiedzi („[model]”), ustala kolejność oraz strony A/B na podstawie ziarna (seed) i zapisuje A, B, remis lub „oba złe” (klawisze 1–4, cofanie, opcjonalne ujawnienie po każdym głosie).
- Ranking: Bradley–Terry (główny wynik) i Elo, 95% przedziały bootstrap, odsetek zwycięstw, odsetek „oba złe”, błąd pozycji, bezpośrednie pojedynki, kolejność według kategorii i języków, filtry.
- Otwarte formaty: `votes.jsonl` i `answers.jsonl` (JSON Lines, opisane w `docs/votes.md`), import, który pomija duplikaty i wskazuje błędne wiersze, `scripts/rank.py`, który bez bibliotek przelicza tę samą tabelę, statyczna strona wyników i tabela Markdown.
- Własne prompty, automatycznie sprawdzane (e-mail, telefon, CNP, IBAN, długie cytaty, rumuńskie znaki diakrytyczne) i eksportowane jako plik JSON gotowy do pull requestu; interfejs w ośmiu językach, ciemny i jasny motyw, klawiatura, działa od szerokości 360 px; dane zostają w przeglądarce, bez sieci, bez śledzenia.
- Można zainstalować jako aplikację i po pierwszej wizycie jest dostępna offline, gdy jest serwowana przez HTTPS (service worker przechowuje stronę; nic innego nie jest zapisywane ani wysyłane). Otwarta z pobranego pliku działa tak samo, bez instalacji.

## Jak to działa

- Jeden plik JSON na prompt w `data/prompts/`, sprawdzany przez `schema.json`; `docs/votes.md` (oraz `docs/votes.ro.md`) opisuje format głosów, algorytmy i listę kontrolną jakości promptów.
- `src/engine.mjs` to silnik (bez ekranu, bez sieci): format głosów, Elo, Bradley–Terry (z wirtualnym przeciwnikiem kotwiczącym, aby modele niepokonane i bez wygranej miały skończone oceny), bootstrap, dobieranie par z hasha ziarna, anonimizacja, sprawdzanie promptów i eksporty. `scripts/rank.py` powtarza te same obliczenia w Pythonie bez bibliotek; testy porównują oba wyniki z dokładnością do 1e-6.
- `src/ui.js`, `src/i18n.mjs` i `src/app.css` tworzą interfejs; `node scripts/build.mjs` buduje pojedynczy `index.html` (`--check` sprawdza, czy się zgadza).
- `npm test` uruchamia testy silnika, plików danych i tekstów interfejsu; `python scripts/validate.py` sprawdza pliki JSON; testy przeglądarkowe znajdują się w hubie. Do programowania potrzebny jest Node.js 24 lub nowszy; sama strona wymaga tylko przeglądarki znającej ES2017.
- `manifest.webmanifest`, `sw.js` i ikony są tworzone przez `node scripts/build.mjs` za pomocą wspólnego zestawu (`pwa` w `src/app.json`); `--check` weryfikuje także je, a `npm test` sprawdza, czy manifest, wersja service workera i CSP zgadzają się ze stroną.

## Ograniczenia i czego nie robi

- Nie wywołuje żadnego modelu: odpowiedzi wklejasz sam. Nie ma kluczy API, kont ani serwerów.
- Głosowanie w ciemno jest tak dobre, jak anonimizacja: aplikacja ukrywa znane nazwy modeli, ale styl odpowiedzi nadal może zdradzić jej autora.
- Ranking odzwierciedla preferencje głosujących na wybranych promptach; przy małej liczbie głosów lub promptów nie mówi nic ogólnego o modelach.
- Dołączone prompty zostały opracowane z pomocą asystenta AI; zwłaszcza węgierskie i tłumaczeniowe czekają na przegląd przez rodzimych użytkowników języka. Fakty w „kulturze” mają źródła, ale mogą się zdezaktualizować.
- Elo zależy od kolejności głosów; Bradley–Terry nie. Przedziały są przybliżone (bootstrap po głosach, a nie po promptach).
- Dane znajdują się w localStorage (około 5 MB na witrynę): przy dużych sesjach regularnie eksportuj votes.jsonl i answers.jsonl.

## Wnieś wkład w 5 minut

1. Zrób fork tego repozytorium.
2. Skopiuj `data/prompts/example.json` do `data/prompts/` i edytuj go.
3. Uruchom `python scripts/validate.py`.
4. Otwórz pull request — wkład w dane nie wymaga programowania.
5. Aby zmienić silnik lub interfejs, edytuj `src/`, a następnie uruchom `npm test` i `node scripts/build.mjs` (zobacz `CONTRIBUTING.md`).

## Dobre pierwsze zadania

Gotowe zadania znajdziesz w `ISSUES_GOOD_FIRST.md`.

## Licencja

Kod: MIT. Dane wnoszone: podaj ich źródło; są wydawane na tej samej licencji, chyba że plik stanowi inaczej.

## Wsparcie

Jeśli ten projekt jest przydatny, możesz [postawić mi kawę](https://buymeacoffee.com/echo.of.the.strings).

## Współtwórcy

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dodaj siebie, wpisując `@all-contributors please add @you for data` w swoim pull requeście.
