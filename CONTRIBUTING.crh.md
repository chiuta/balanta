# Hisse qoşuv — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · **Qırımtatarca** · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versiya: 0.2.1 · Soñki yañartuv: 2026-11-20

1. Bu repozitoriyni fork et.
2. `data/prompts/example.json`'nı `data/prompts/` içine köçür ve tüzet.
3. `python scripts/validate.py` çalıştır.
4. Pull request aç — malümat hisselerine kodlamaq kerek degil.

## Qaideler

- Bir kirdi = bir dosye.
- Er vaqıt çeşmeni köster.
- Yalıñız qanuniy paylaşa bilgen materialnı qoş (köçürilgen telif aqlı metin yoq).
- Yahşı ol: Davranış qaidelerine bak.

## Soruvlar ve ovozlar qoşmaq

1. `data/prompts/example.json`'nı `data/prompts/<lang>-<category>-<NNNN>.json` olaraq köçür: dosye adı `id`'dir, öz toplamınıñ eñ yaqın bos nomeri ile (`ro-grammar-0031`).
2. `prompt`'nı `lang` köstergen tilde yaz, bağlantını açmadan cevap berilebilir tam bir sual olaraq. `reference_notes` içinde doğru cevap neni ihtiva etmeli, bir-eki cümle ile ayt. `culture` içün notlar ve eñ azı bir `https` çeşme mecburiy.
3. Sıfat cedveli: şahsiy malümat yoq (hususiy şahıslar, e-mail, telefon, CNP, IBAN); köçürilgen telif aqlı metin yoq (başqasınen ayt; ilâve 300 ve daha çoq işaretli alıntılanğan parçanı bloklay); Romence qomma altı diakritikler (ș, ț) bilen, asla cedilla bilen degil; bir aydın doğru cevap yaki aydın ölçütler; er fakt çeşmege qarşı tekşerilgen, ve vaqıtqa bağlı faktlar bunday işaretlengen; dürüst `difficulty`.
4. `python scripts/validate.py` ve `npm test` çalıştır: sınavlar şemanı, id'ni ve nomeralaştırmanı, notlarnı ve çeşmelerni, cedvel qaidelerini ve tekrarlarnı tekşere.
5. Ovoz qoşmaq içün ilâveden `votes.jsonl`'nı ihraç et (format `docs/votes.md` içinde), onı `python scripts/rank.py votes.jsonl` ile tekşer ve `answers.jsonl` ile, aqiqiy model adları, versiyaları ve sazlamaları ile bile issue'ğa yaki pull request'ke ilâve et; asla şahsiy malümat qoşma.
6. Macar ve tercime soruvlarını ana til sahibi tekşerüvi çoq hoş qarşılana: id ve teklif etilgen tüzetme ile issue aç.
