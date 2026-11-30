# Katkıda bulunma — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · **Türkçe** · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Sürüm: 0.2.1 · Son güncelleme: 2026-11-20

1. Bu depoyu çatallayın (fork).
2. `data/prompts/example.json` dosyasını `data/prompts/` içine kopyalayın ve düzenleyin.
3. `python scripts/validate.py` çalıştırın.
4. Bir çekme isteği (pull request) açın — veri katkıları kodlama gerektirmez.

## Kurallar

- Bir girdi = bir dosya.
- Her zaman bir kaynak belirtin.
- Yalnızca yasal olarak paylaşabileceğiniz içerik katkılayın (telifli metin kopyalamayın).
- Nazik olun: bkz. Davranış Kuralları.

## İstem ve oy ekleme

1. `data/prompts/example.json` dosyasını `data/prompts/<lang>-<category>-<NNNN>.json` olarak kopyalayın: dosya adı `id` değeridir ve grubunun bir sonraki boş numarasını taşır (`ro-grammar-0031`).
2. `prompt` metnini `lang` ile belirtilen dilde, bir bağlantı açmadan yanıtlanabilecek eksiksiz bir soru olarak yazın. `reference_notes` içinde, doğru bir yanıtın neleri içermesi gerektiğini bir veya iki cümleyle söyleyin. `culture` için notlar ve en az bir `https` kaynağı zorunludur.
3. Kalite denetim listesi: kişisel veri yok (özel kişiler, e-posta, telefon, CNP, IBAN); telifli metin kopyası yok (özetleyin; uygulama 300 karakter veya daha uzun bir alıntı pasajı engeller); Rumence, virgül altlı aksanlarla (ș, ț), asla sedilla ile değil; tek bir net doğru yanıt veya net ölçütler; her olgu bir kaynağa karşı denetlenmiş ve zamana duyarlı olgular öyle işaretlenmiş; dürüst bir `difficulty`.
4. `python scripts/validate.py` ve `npm test` çalıştırın: testler şemayı, kimliği ve numaralandırmayı, notları ve kaynakları, denetim listesi kurallarını ve kopyaları denetler.
5. Oy katkılamak için uygulamadan `votes.jsonl` dosyasını dışa aktarın (biçim `docs/votes.md` içindedir), `python scripts/rank.py votes.jsonl` ile denetleyin ve bunu `answers.jsonl` ile ve tam model adları, sürümleri ve ayarlarıyla birlikte bir konuya veya çekme isteğine ekleyin; kişisel veri asla eklemeyin.
6. Macarca ve çeviri istemlerinin ana dili konuşanlarca gözden geçirilmesi çok makbuldür: kimlik ve önerilen düzeltmeyle bir konu açın.
