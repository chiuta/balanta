# BALANTA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 0.2.1 · Soñki yañartma: 2026 senesi 22 Kasım

🌐 https://balanta.chiuta.ro

> Suniy zekâ modellerinin romence körlemesine, yan-yana añlamı — talaplar ve ovozlar açıq tutula.

Trade-free: közetüv yoq, reklâma yoq, hesap yoq, oflayn çalışa.

## Ahval

Alfa, qullanıla bilgen: bir `index.html` suniy zekâ modellerini körlemesine, oflayn ve serversiz qıyaslay. Eki sekizge qadar modelniñ cevaplarını 92 azır talapqa (romence, inglizce, macarca) yaki öz talaplarıñıznen yapıştırasıñız, model adlarını körmeden A yaki B içün ovoz beresiñiz ve añlaşma aralıqlı Bradley–Terry ve Elo sıralamasını, statik netice saifesini ve er kes `scripts/rank.py` ile yañıdan esaplay bilgen `votes.jsonl` dosyasını alasıñız. Hiç bir yerge bir şey yollanmay ve hiç bir model çağırılmay.

## Ne yapa

- 92 talapnı veri dosyaları olaraq bere: romence grammatika (30), menbalı medeniyet ve tarih (20), mantıqiy fikir yürütüv (20), RO→EN ve EN→RO tercime (10) ve bir macarca toplam (12). Er talapnıñ añlatma notaları bar.
- Körlemesine ovoz berüv: er modelniñ cevabını yapıştırasıñız, ilâve model adlarını cevaplarnıñ içinde gizley («[model]»), sıranı ve A/B taraflarını bir tohumdan (seed) sabitley ve A, B, beraberlik yaki «ekisi de fena» saylavını yazıp ala (1–4 töşleri, keri aluv, er ovozdan soñra istege köre açuv).
- Sıralama: Bradley–Terry (asıl bal) ve Elo, %95 bootstrap aralıqları, yeñiş nisbeti, ekisi de fena nisbeti, mevqe tarafgirligi, birebir qıyaslav, kategoriyağa ve tilge köre sıralama, süzgüçler.
- Açıq formatlar: `votes.jsonl` ve `answers.jsonl` (JSON Lines, `docs/votes.md` içinde tasvirlengen), eki kere kelgenlerni saymağan ve yañlış satırlarnı köstergen import, ayni cedvelni kitaphanesiz yañıdan esaplağan `scripts/rank.py`, statik netice saifesi ve Markdown cedveli.
- Öz talaplarıñız avtomatik tekşerile (e-mail, telefon, CNP, IBAN, uzun alıntılar, romence diakritik işaretler) ve pull request içün azır JSON dosyası olaraq çıqarıla; sekiz tilde arayüz, qara ve açıq temalar, klaviatura, 360 px enlikten başlap çalışa; veriler brauzerde qala, ağ yoq, közetüv yoq.
- HTTPS üzerinden berilgende ilâve olaraq qurulup ilk ziyaretten soñra oflayn qullanıla bile (service worker saifeni saqlay; başqa hiç bir şey saqlanmay ya da yollanmay). Yüklenip alınğan dosyadan açılğanda quruluvsız ayni şekilde çalışa.

## Nasıl çalışa

- `data/prompts/` içinde er talap içün bir JSON dosyası, `schema.json` ile tekşerile; `docs/votes.md` (ve `docs/votes.ro.md`) ovoz formatını, algoritmalarnı ve talap kalitesi tekşerüv cedvelini tasvirley.
- `src/engine.mjs` motordır (ekran yoq, ağ yoq): ovoz formatı, Elo, Bradley–Terry (yeñilmegen ve hiç yeñmegen modellerniñ sonlu baha alması içün sanal bir daya raqibinen), bootstrap, tohumnıñ heşinden cüft yasav, anonimleştirüv, talap tekşerüvleri ve çıqarmalar. `scripts/rank.py` ayni esaplarnı Python'da kitaphanesiz tekrarlay; testler ekisini 1e-6 ceklikke qadar qıyaslay.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` arayüzdir; `node scripts/build.mjs` bir `index.html` toplay (`--check` onıñ kelgenini tasdıqlay).
- `npm test` motornıñ, veri dosyalarınıñ ve arayüz metinleriniñ testlerini çalıştıra; `python scripts/validate.py` JSON dosyalarını tekşere; brauzer testleri hub'da. İnkişaf içün Node.js 24 yaki yañısı kerek; saifeniñ özü yalıñız ES2017'ni bilgen brauzerni talap ete.
- `manifest.webmanifest`, `sw.js` ve işaretler ortaq kit (`src/app.json` içinde `pwa`) vasıtasınen `node scripts/build.mjs` tarafından yaratıla; `--check` olarnı da tekşere ve `npm test` manifestniñ, service worker sürüminiñ ve CSP'niñ saifege kelgenini tekşere.

## Sıñırlar ve ne yapmay

- Hiç bir modelni çağırmay: cevaplarnı özüñiz yapıştırasıñız. API açarları, hesaplar yaki serverler yoq.
- Körlemesine ovoz berüv anonimleştirüv qadar yahşıdır: ilâve belli model adlarını gizley, amma cevapnıñ üslübı yine de müellifini añlata bile.
- Sıralama saylanğan talaplarda ovoz bergenlerniñ tercihlerini aks ettire; az ovoz yaki az talapta modeller aqqında umumiy bir şey aytmay.
- Azır talaplar suniy zekâ yardımcısınen taslaqlanğan; bilhassa macarca ve tercime talapları ana tilli bilgenlerniñ tekşerüvini bekley. «Medeniyet»teki faktlarnıñ menbaları bar, amma eskirip bile.
- Elo ovozlarnıñ sırasına bağlıdır; Bradley–Terry bağlı degil. Aralıqlar taqribiy (talaplar üzerinden degil, ovozlar üzerinden bootstrap).
- Veriler localStorage'de tura (sayt başına taqriben 5 MB): büyük seanslar içün votes.jsonl ve answers.jsonl dosyalarını muntazam çıqarıñız.

## 5 daqiqada ilâve ekle

1. Bu repozitoriyni fork etiñiz.
2. `data/prompts/example.json` dosyasını `data/prompts/` içine kopiyalañız ve tüzetiñiz.
3. `python scripts/validate.py` komandasını çalıştırıñız.
4. Pull request açıñız — veri ilâveleri kodlamanı talap etmey.
5. Motornı yaki arayüzni deñiştirmek içün `src/` içini tüzetiñiz, soñra `npm test` ve `node scripts/build.mjs` çalıştırıñız (bax `CONTRIBUTING.md`).

## Yahşı ilk işler

Azır vazifeler içün `ISSUES_GOOD_FIRST.md` dosyasına bakıñız.

## Lisenziya

Kod: MIT. Ilâve etilgen veriler: menbasını kösteriñiz; dosya başqasını aytmasa, ayni lisenziya altında çıqarıla.

## Destek

Bu proyekt faydalı olsa, [maña bir qaveni alıp bere bilesiñiz](https://buymeacoffee.com/echo.of.the.strings).

## Ilâve ekleyiciler

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pull request'iñizde `@all-contributors please add @you for data` yazıp özüñizni ekleñiz.
