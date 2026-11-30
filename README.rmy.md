# BALANTA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versia: 0.2.1 · Ultimo nevkeripen: 22 novembre 2026

🌐 https://balanta.chiuta.ro

> Korlo, rig-rigate paruvipen le modelurenqo AI pe rumunikani chib — le pučipen thaj le glasura phundrade sarenge.

Trade-free: bi dikhimasqo, bi reklame, bi kontura, kerel buti offline.

## Than

Alfa, kamlo te pheres lesa: o jekh `index.html` paruvel le modelurenqe AI korlo, offline thaj bi serveri. Chivesa le achipena le duje dži le oxto modelurenqe pe 92 pučipen so si andre (rumunikane, anglikane, ungrikane) vaj pe tire, del glaso A vaj B bi te dikhes le modelurenqe nava, thaj premis jekh rangiri Bradley–Terry thaj Elo e pharipnasqe intervalenca, jekh statiko lil le rezultatenqo thaj jekh file `votes.jsonl` so sako šaj les pale hisabil le `scripts/rank.py`. Ništi na bičhalel pe niči thaj ni jekh model na vičinel pes.

## So kerel

- Anel 92 pučipen sar file le datenqe: rumunikani gramatika (30), kultura thaj istoria e izvorenca (20), gindipen (20), prevodo RO→EN thaj EN→RO (10) thaj jekh ungrikano set (12). Sako pučipen si les nota sar referinca.
- Korlo glasuimo: chives o ačhipen vaš sako model, e aplikacia garavel le modelurenqe nava andre ande ačhipena («[model]»), thovel o rig thaj e rigi A/B dop jekh seed thaj skrijil A, B, egalitate vaj «duj bilačhe» (tasta 1–4, anulišaripen, opcionalo sikavipen palal sako glaso).
- Rangiri: Bradley–Terry (o bango skori) thaj Elo, intervalura bootstrap 95%, procento le phagiripnasqo, procento «duj bilačhe», pozitionalo bias, jekh-pe-jekh, rendo pe kategorie thaj pe čhiba, filtre.
- Phundrade formate: `votes.jsonl` thaj `answers.jsonl` (JSON Lines, ramome ande `docs/votes.md`), importo so na dikhel le duplikate thaj phenel le xarabe rindura, `scripts/rank.py` so pale kerel e sasti tabela bi bibliotek, jekh statiko lil le rezultatenqo thaj jekh tabela Markdown.
- Tire pučipen, kontrolime korkoro (e-mail, telefon, CNP, IBAN, bare citate, rumunikane diakritike) thaj eksportime sar file JSON gata vaš pull request; interfaca ande oxto čhiba, kalipe thaj parnipe temi, tastiera, kerel buti dži ke 360 px sirinesa; le datura ačhon ando browseri, bi rrjeta, bi dikhimasqo.
- Šaj instalisaras sar aplikacia thaj si offline palal e ptimo dikhimos kana si servime pe HTTPS (jekh service worker rakhel e fletka; ništi aver na rakhel pes thaj na bičhalel pes). Phundrado andar jekh telecharkardo file, kerel buti sar kodoja, bi instalacia.

## Sar kerel buti

- Jekh file JSON vaš sako pučipen ando `data/prompts/`, kontrolime katar `schema.json`; `docs/votes.md` (thaj `docs/votes.ro.md`) ramol o formato le glasurenqo, le algoritmuren thaj e lista vaš e kalitate le pučipenqi.
- `src/engine.mjs` si o motori (bi ekrano, bi rrjeta): formato le glasurenqo, Elo, Bradley–Terry (e virtualo ankora-protivnikosa so te ovel le modelurenqe bi pobedi thaj bi phagiripe končime ratinguri), bootstrap, perechiluvipen katar hash le seed, anonimizacia, kontrole le pučipenqe thaj eksporturi. `scripts/rank.py` kerel pale o ismo hisabo ande Python bi biblioteki; e probe peršaren le duje dži ko 1e-6.
- `src/ui.js`, `src/i18n.mjs` thaj `src/app.css` si e interfaca; `node scripts/build.mjs` kerel o jekh `index.html` (`--check` dikhel te si jekh).
- `npm test` startil e probe le motoresqe, le file le datenqe thaj le teksturenqe le interfacako; `python scripts/validate.py` dikhel le file JSON; e probe ando browseri si ando hub. Vaš e dezvoltacia kampel Node.js 24 vaj nevo; e fletka korkori kampel numai jekh browseri so džanel ES2017.
- `manifest.webmanifest`, `sw.js` thaj e ikone kerde si katar `node scripts/build.mjs` prekal o skupno kit (`pwa` ando `src/app.json`); `--check` dikhel vi len, thaj `npm test` dikhel te e manifesto, e versia le service worker thaj o CSP si sar e fletka.

## Granice thaj so na kerel

- Na vičinel ni jekh model: tu korkoro chives le ačhipena. Si bi API kheia, bi kontura, bi serveri.
- O korlo glasuimo si ajci šukar sar e anonimizacia: e aplikacia garavel le džanle modelurenqe nava, ama o stilo le ačhipnasqo šaj te sikavel thaj akana ko ramosardo.
- O rangiri sikavel so kamen le glasuinde pe lenge alosarde pučipen; e cikne glasurenca vaj cikne pučipenca na phenel ništi generalo vaš le modelura.
- E pučipen so si andre sas ramome e jekh asistentosa AI; e ungrikane thaj e prevodoqe maj but užarden te dikhen len manuša so xalen e čhiba sar dajaqi. E fakturi ande «kultura» si len izvora, ama šaj te phuranen.
- O Elo zavisil katar o rendo le glasurenqo; o Bradley–Terry na. E intervalura si približne (bootstrap pe glasura, na pe pučipen).
- E datura bešen ando localStorage (dži ke 5 MB vaš sako sajto): vaš bare sesii, eksportin o votes.jsonl thaj o answers.jsonl sakovar.

## Pomožin ande 5 minute

1. Ker fork e kala repozitorijumeske.
2. Kopiraisar `data/prompts/example.json` ando `data/prompts/` thaj paruv les.
3. Startil `python scripts/validate.py`.
4. Phundra jekh pull request — e datenqi pomoš na kamel programišaripen.
5. Te parudes o motori vaj e interfaca, paruv `src/`, pale startil `npm test` thaj `node scripts/build.mjs` (dikh `CONTRIBUTING.md`).

## Šukar peršo buti

Dikh `ISSUES_GOOD_FIRST.md` vaš gata buti.

## Licenca

Kodo: MIT. E datura so si dine: phen lengo izvori; si dine tela e ista licenca, te na phenel aver o file.

## Podrška

Te si kado projekto xasnoso, šaj [kinesa mange jekh kafa](https://buymeacoffee.com/echo.of.the.strings).

## Kontributorura

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Ramos tut korkoro e `@all-contributors please add @you for data` ande tiri pull request.
