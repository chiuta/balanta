# Changelog

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · **Türkçe** · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Biçim: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: tarayıcı depolamayı engellediğinde veya depolama bulunmadığında (`localStorage`/`sessionStorage` hata verir veya yoktur), sayfa artık durmak yerine geçici bellek içi depolamayla başlar; sayfa kapatıldıktan sonra veriler korunmaz.
- fff-kit 1.8.1: küçük denetimleri 44 px'e büyüten kılavuz artık sayfa gövdesinin ve üst öğenin genişliğini de ölçer; böylece bir düğme sırası ekranın dışına taşamaz (büyütme grubu çok genişletecekse grup olduğu gibi bırakılır).

## [0.2.0] - 2026-11-17

### Added
- `src/engine.mjs` içindeki motor: JSON Lines biçiminde oylar (`votes.jsonl`, sürümlü, her hatalı satır için adlandırılmış bir hata koduyla), Elo, önyükleme (bootstrap) aralıklı Bradley–Terry, kafa kafaya karşılaştırma, konum yanlılığı, tohumdan eşleştirme, anonimleştirme, istem denetimleri, Markdown ve statik HTML dışa aktarmaları.
- `scripts/rank.py`: aynı sıralamanın kütüphanesiz Python sürümü; testler, bunun JavaScript motoruyla 1e-6 hassasiyetle uyuştuğunu denetler.
- `data/prompts/` içinde 92 istem: Rumence dilbilgisi (30), kaynaklı kültür ve tarih (20), akıl yürütme (20), RO→EN ve EN→RO çeviri (10) ve bir Macarca küme (12); hepsi referans notlarıyla; `schema.json` artık bilinmeyen alanları reddeder ve `sources` kabul eder.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` içinde arayüz: kurulum, yanıtlar, kör oylama, sonuçlar ve kendi istemleriniz; sekiz dil, koyu ve açık temalar, klavye, 360 px genişlikten itibaren çalışır; veriler tarayıcıda kalır.
- `docs/votes.md` ve `docs/votes.ro.md`: oy biçimi, algoritmalar ve istem kalitesi denetim listesi (`CONTRIBUTING.md` içinde de).
- Testler: `npm test` (motor, veri dosyaları ve arayüz metinleri) ve hub'da tarayıcı testleri (sekiz dil, erişilebilirlik, düşmanca saklanmış durum, içe ve dışa aktarma, küçük ekranlar).
- `src/` ve `scripts/build.mjs`: tek `index.html` artık kaynaklardan derleniyor ve `--check` bunu doğruluyor.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz dilin hepsine çevrildi.
- İngilizce, Rumence, Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca README: durum ve planlanan kapsam bölümleri (`ISSUES_GOOD_FIRST.md` içinden türetilmiştir).
- Kurulabilir (PWA): `manifest.webmanifest`, `sw.js` ve paylaşılan kit (`fff-kit/pwa`) tarafından üretilen simgeler; sayfa, HTTPS üzerinden ilk ziyaretten sonra çevrimdışı çalışır.

### Changed
- İş akışı Ubuntu 26.04 ve Node.js 26 üzerinde çalışır ve ayrıca testleri, derleme denetimini ve veri doğrulamasını çalıştırır.
- `data/prompts/example.json` artık ayrılmış `ro-culture-0000` kimliğiyle bir şablondur; paketlenmiş kümenin parçası değildir.

## [0.1.0] - 2026-11-13

### Added
- İlk iskelet: yapı, veri şeması veya ilk örnekler, sekiz dilde katkı rehberleri.
