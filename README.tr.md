# BALANTA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 0.2.1 · Son güncelleme: 22 Kasım 2026

🌐 https://balanta.chiuta.ro

> Yapay zekâ modellerinin Rumence olarak kör, yan yana değerlendirilmesi — istemler ve oylar herkese açık.

Trade-free: izleme yok, reklam yok, hesap yok, çevrimdışı çalışır.

## Durum

Alfa, kullanılabilir: tek `index.html` dosyası yapay zekâ modellerini kör, çevrimdışı ve sunucusuz karşılaştırır. İki ila sekiz modelin yanıtlarını, dahil edilmiş 92 istemin (Rumence, İngilizce, Macarca) ya da kendi istemlerinizin altına yapıştırırsınız, model adlarını görmeden A veya B için oy verirsiniz ve güven aralıklı bir Bradley–Terry ve Elo sıralaması, statik bir sonuç sayfası ve herkesin `scripts/rank.py` ile yeniden hesaplayabileceği bir `votes.jsonl` dosyası elde edersiniz. Hiçbir yere hiçbir şey gönderilmez ve hiçbir model çağrılmaz.

## Ne yapar

- 92 istemi veri dosyaları olarak sunar: Rumence dilbilgisi (30), kaynaklı kültür ve tarih (20), akıl yürütme (20), RO→EN ve EN→RO çeviri (10) ve bir Macarca küme (12). Her istemin başvuru notları vardır.
- Kör oylama: her modelin yanıtını yapıştırırsınız, uygulama model adlarını yanıtların içinde gizler («[model]»), sırayı ve A/B taraflarını bir tohum (seed) değerinden sabitler ve A, B, beraberlik veya «ikisi de kötü» seçimini kaydeder (1–4 tuşları, geri alma, her oydan sonra isteğe bağlı gösterme).
- Sıralama: Bradley–Terry (ana puan) ve Elo, %95 bootstrap aralıkları, kazanma oranı, ikisi de kötü oranı, konum yanlılığı, birebir karşılaştırma, kategoriye ve dile göre sıralama, süzgeçler.
- Açık biçimler: `votes.jsonl` ve `answers.jsonl` (JSON Lines, `docs/votes.md` içinde açıklanmıştır), yinelenenleri yok sayan ve hatalı satırları belirten içe aktarma, aynı tabloyu kütüphanesiz yeniden hesaplayan `scripts/rank.py`, statik bir sonuç sayfası ve bir Markdown tablosu.
- Kendi istemleriniz otomatik olarak denetlenir (e-posta, telefon, CNP, IBAN, uzun alıntılar, Rumence aksanlı harfler) ve bir pull request için hazır JSON dosyası olarak dışa aktarılır; sekiz dilde arayüz, koyu ve açık temalar, klavye, 360 px genişlikten itibaren çalışır; veriler tarayıcıda kalır, ağ yok, izleme yok.
- HTTPS üzerinden sunulduğunda uygulama olarak kurulabilir ve ilk ziyaretten sonra çevrimdışı kullanılabilir (bir service worker sayfayı saklar; başka hiçbir şey saklanmaz veya gönderilmez). İndirilmiş bir dosyadan açıldığında kurulum olmadan aynı şekilde çalışır.

## Nasıl çalışır

- `data/prompts/` içinde istem başına bir JSON dosyası, `schema.json` ile denetlenir; `docs/votes.md` (ve `docs/votes.ro.md`) oy biçimini, algoritmaları ve istem kalitesi denetim listesini açıklar.
- `src/engine.mjs` motordur (ekran yok, ağ yok): oy biçimi, Elo, Bradley–Terry (yenilmemiş ve hiç kazanmamış modellerin sonlu puan alması için sanal bir çapa rakibiyle), bootstrap, tohumun özetinden eşleştirme, anonimleştirme, istem denetimleri ve dışa aktarımlar. `scripts/rank.py` aynı aritmetiği Python'da kütüphanesiz yeniden yapar; testler ikisini 1e-6 hassasiyetle karşılaştırır.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` arayüzdür; `node scripts/build.mjs` tek `index.html` dosyasını derler (`--check` onunla eşleştiğini doğrular).
- `npm test` motorun, veri dosyalarının ve arayüz metinlerinin testlerini çalıştırır; `python scripts/validate.py` JSON dosyalarını denetler; tarayıcı testleri hub içindedir. Geliştirme için Node.js 24 veya daha yenisi gerekir; sayfanın kendisi yalnızca ES2017'yi bilen bir tarayıcı ister.
- `manifest.webmanifest`, `sw.js` ve simgeler, ortak takım (`src/app.json` içindeki `pwa`) aracılığıyla `node scripts/build.mjs` tarafından üretilir; `--check` bunları da doğrular ve `npm test` manifestonun, service worker sürümünün ve CSP'nin sayfayla eşleştiğini denetler.

## Sınırlar ve yapmadıkları

- Hiçbir modeli çağırmaz: yanıtları kendiniz yapıştırırsınız. API anahtarı, hesap veya sunucu yoktur.
- Kör oylama, anonimleştirme kadar iyidir: uygulama bilinen model adlarını gizler, ancak bir yanıtın üslubu yine de yazarını ele verebilir.
- Sıralama, seçilen istemlerde oy verenlerin tercihlerini yansıtır; az oy veya az istemle modeller hakkında genel bir şey söylemez.
- Dahil edilen istemler bir yapay zekâ asistanıyla taslaklandı; özellikle Macarca ve çeviri istemleri ana dili konuşanların incelemesini bekliyor. «Kültür» bölümündeki olguların kaynakları var ama eskiyebilir.
- Elo oyların sırasına bağlıdır; Bradley–Terry bağlı değildir. Aralıklar yaklaşıktır (istemler üzerinden değil, oylar üzerinden bootstrap).
- Veriler localStorage içinde durur (site başına yaklaşık 5 MB): büyük oturumlarda votes.jsonl ve answers.jsonl dosyalarını düzenli olarak dışa aktarın.

## 5 dakikada katkıda bulunun

1. Bu depoyu fork edin.
2. `data/prompts/example.json` dosyasını `data/prompts/` içine kopyalayın ve düzenleyin.
3. `python scripts/validate.py` komutunu çalıştırın.
4. Bir pull request açın — veri katkıları kodlama gerektirmez.
5. Motoru veya arayüzü değiştirmek için `src/` içini düzenleyin, ardından `npm test` ve `node scripts/build.mjs` çalıştırın (bkz. `CONTRIBUTING.md`).

## İyi ilk işler

Hazır görevler için `ISSUES_GOOD_FIRST.md` dosyasına bakın.

## Lisans

Kod: MIT. Katkı verileri: kaynağını belirtin; dosya aksini söylemedikçe aynı lisansla yayımlanır.

## Destek

Bu proje işinize yarıyorsa [bana bir kahve ısmarlayabilirsiniz](https://buymeacoffee.com/echo.of.the.strings).

## Katkıda bulunanlar

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pull request'inizde `@all-contributors please add @you for data` yazarak kendinizi ekleyin.
