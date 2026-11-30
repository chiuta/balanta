# Özgerişler jurnalı

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · **Qırımtatarca** · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: brauzer saqlavnı bloklağanda yaki saqlav olmağanda (`localStorage`/`sessionStorage` hata ata yaki yoq), saife toqtamaq yerine muvaqqat yad içindeki saqlav ile başlana; saife qapatılğanından soñ malümat saqlanmay.
- fff-kit 1.8.1: kiçik kontrollerni 44 px'ke büyütken rehber endi saife gövdesiniñ ve ata ögeniñ enini de ölçe, bunıñ içün tüyme sırası ekrannıñ tışına çıqamaz (büyütüv toplamnı çoq keniş yapacaq olsa, toplam tuqunılmay qala).

## [0.2.0] - 2026-11-17

### Added
- `src/engine.mjs` içindeki motor: JSON Lines (`votes.jsonl`, versiyalı, er hatalı satır içün adlı hata kodı) olaraq ovozlar, Elo, bootstrap aralıqlı Bradley–Terry, baş-başa, mevqi yanlılığı, tohumdan eşleştirme, anonimleştirme, soruv tekşerüvleri, Markdown ve statik HTML ihraçları.
- `scripts/rank.py`: aynı sıralama Python'da kitaphanesiz; sınavlar onıñ JavaScript motorı ile 1e-6 aqiqiylığına qadar tüşkenini tekşere.
- `data/prompts/` içinde 92 soruv: Romen grammatikası (30), çeşmeli medeniyet ve tarih (20), mantıq (20), tercime RO→EN ve EN→RO (10) ve Macar toplamı (12), cümlesi qaynaq notları ile; `schema.json` endi bilinmegen saalarnı ret ete ve `sources` qabul ete.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` içindeki interfeys: qurulım, cevaplar, körleme ovoz berüv, neticeler ve öz soruvlarıñız; sekiz til, qara ve açıq temalar, klaviatura, 360 px eninden başlap çalışa; malümat brauzerde qala.
- `docs/votes.md` ve `docs/votes.ro.md`: ovoz formatı, algoritmler ve soruv sıfatı tekşerüv cedveli (`CONTRIBUTING.md` içinde de).
- Sınavlar: `npm test` (motor, malümat dosyeleri ve interfeys metinleri) ve hub'da brauzer sınavları (sekiz til, erişilebilirlik, zararlı saqlanğan alet, içeri/dışarı alıv, kiçik ekranlar).
- `src/` ve `scripts/build.mjs`: bir `index.html` endi çeşmelerden yığıla, ve `--check` onı tekşere.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz tilniñ cümlesine tercime etildi.
- İngliz, Romen, Fransuz, İtalyan, İspan, Portugal, Alman ve Macar tillerindeki README: vaziyet ve planlanğan çerçeve bölükleri (`ISSUES_GOOD_FIRST.md` esasında).
- Qurulabilir (PWA): `manifest.webmanifest`, `sw.js` ve paylaşılğan kit (`fff-kit/pwa`) yarattığı ikonlar; saife HTTPS üzerinde ilk ziyaretten soñ oflayn çalışa.

### Changed
- İş aqımı Ubuntu 26.04 ve Node.js 26 üzerinde çalışa ve sınavlarnı, yığım tekşerüvini ve malümat tasdıqlavını da çalıştıra.
- `data/prompts/example.json` endi saqlanğan `ro-culture-0000` id'li şablondır; o içine yığılğan toplamnıñ bir parçası degil.

## [0.1.0] - 2026-11-13

### Added
- İptidaiy iskelet: yapı, malümat şeması yaki ilk nümuneler, sekiz tilde hisse rehberleri.
