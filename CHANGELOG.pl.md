# Dziennik zmian

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · **Polski** · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: gdy przeglądarka blokuje pamięć trwałą lub jej nie ma (`localStorage`/`sessionStorage` zgłaszają wyjątek lub nie istnieją), strona uruchamia się teraz z tymczasową pamięcią w RAM zamiast się zatrzymać; dane nie są zachowywane po zamknięciu strony.
- fff-kit 1.8.1: przewodnik powiększający małe kontrolki do 44 px mierzy teraz także szerokość treści strony i elementu nadrzędnego, więc rząd przycisków nie może już wyjść poza ekran (grupa pozostaje nietknięta, gdy powiększenie uczyniłoby ją zbyt szeroką).

## [0.2.0] - 2026-11-17

### Added
- Silnik w `src/engine.mjs`: głosy jako JSON Lines (`votes.jsonl`, z wersjonowaniem, z nazwanym kodem błędu dla każdego wadliwego wiersza), Elo, Bradley–Terry z przedziałami bootstrapowymi, pojedynki bezpośrednie, obciążenie pozycją, dobieranie par z ziarna, anonimizacja, kontrole promptów, eksporty Markdown i statycznego HTML.
- `scripts/rank.py`: ten sam ranking w Pythonie bez bibliotek; testy sprawdzają, że zgadza się z silnikiem JavaScript z dokładnością 1e-6.
- 92 prompty w `data/prompts/`: gramatyka rumuńska (30), kultura i historia ze źródłami (20), rozumowanie (20), tłumaczenie RO→EN i EN→RO (10) oraz zestaw węgierski (12), wszystkie z notatkami referencyjnymi; `schema.json` odrzuca teraz nieznane pola i akceptuje `sources`.
- Interfejs w `src/ui.js`, `src/i18n.mjs` i `src/app.css`: konfiguracja, odpowiedzi, głosowanie w ciemno, wyniki i własne prompty; osiem języków, motywy ciemny i jasny, klawiatura, działa od szerokości 360 px; dane pozostają w przeglądarce.
- `docs/votes.md` i `docs/votes.ro.md`: format głosów, algorytmy i lista kontrolna jakości promptów (także w `CONTRIBUTING.md`).
- Testy: `npm test` (silnik, pliki danych i teksty interfejsu) oraz testy przeglądarkowe w hubie (osiem języków, dostępność, wrogi zapisany stan, import i eksport, małe ekrany).
- `src/` i `scripts/build.mjs`: pojedynczy `index.html` jest teraz budowany ze źródeł, a `--check` go weryfikuje.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT przetłumaczone na wszystkie osiem języków.
- README po angielsku, rumuńsku, francusku, włosku, hiszpańsku, portugalsku, niemiecku i węgiersku: sekcje statusu i planowanego zakresu (wyprowadzone z `ISSUES_GOOD_FIRST.md`).
- Instalowalne (PWA): `manifest.webmanifest`, `sw.js` i ikony generowane przez wspólny zestaw (`fff-kit/pwa`); strona działa offline po pierwszej wizycie przez HTTPS.

### Changed
- Workflow działa na Ubuntu 26.04 z Node.js 26 i uruchamia także testy, kontrolę budowania i walidację danych.
- `data/prompts/example.json` jest teraz szablonem z zarezerwowanym identyfikatorem `ro-culture-0000`; nie wchodzi w skład dołączonego zestawu.

## [0.1.0] - 2026-11-13

### Added
- Szkielet początkowy: struktura, schemat danych lub pierwsze przykłady, przewodniki dla współtwórców w ośmiu językach.
