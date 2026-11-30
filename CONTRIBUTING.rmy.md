# Contributing — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · **Romani čhib** · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Version: 0.2.1 · Paluni aktualizacija: 2026-11-20

1. Kerel fork le kava repositoryosko.
2. Kopiin `data/prompts/example.json` ando `data/prompts/` thaj paruv les.
3. Startin `python scripts/validate.py`.
4. Ušťar jekh pull request — e data kontribucije na mangen kod.

## Pravilurja

- Jekh entry = jekh file.
- Ni kana na bistrav jekh izvor.
- Kontribuin samo material so šaj te ažutines legalo (bi kopiime text le autorsko hakaja).
- Ker lačho: dikh o Code of Conduct.

## Sar te thos prompts thaj glasurja

1. Kopiin `data/prompts/example.json` ko `data/prompts/<lang>-<category>-<NNNN>.json`: o file nav si o `id`, le majaver slobodo numeroha ando lakri grupa (`ro-grammar-0031`).
2. Pišin o `prompt` ando čhib so del `lang`, sar jekh kompleto puchipe so šaj te del pes dovipe bi te ušťares jekh link. Ando `reference_notes` phen so trebul te si ando jekh čačo dovipe, ando jekh vaj duj propozicije. Vaś `culture` e notiči thaj minimum jekh `https` izvor si obligatorii.
3. Quality checklist: bi personale data (privat manuša, e-mail, telefono, CNP, IBAN); bi kopime text le autorsko hakaja (parafrazin; i app phandel jekh citime kotor katar 300 karakterurja vaj majbut); rumunikano le diakritikurjenca comma-below (ș, ț), ni kana le cedilla; jekh čačo čačipnaskero dovipe vaj čače kriteriji; sako fakto kontrolime pe jekh izvor, thaj e faktura so paruven pes ando vaxt markime sar kala; jekh čačo `difficulty`.
4. Startin `python scripts/validate.py` thaj `npm test`: e testurja kontrolin e schema, o id thaj o numaripe, e notiči thaj e izvorja, e checklist pravilurja thaj e duplikaturja.
5. Te kontribuines glasurja, eksportin `votes.jsonl` katar i app (format ando `docs/votes.md`), kontrolin les le `python scripts/rank.py votes.jsonl`, thaj thov les ko jekh issue vaj pull request jekhe le `answers.jsonl` thaj le čače model nava, versiji thaj setingurja; ni kana na thov personale data.
6. Review katar manuša so vakeren e čhiba vaś e ungrikane thaj e prevod prompts si but kamlo: ušťar jekh issue le id thaj le proponime sastaripa.
