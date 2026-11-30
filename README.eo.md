# BALANTA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

Versio: 0.2.1 · Laste ĝisdatigita: 22 novembro 2026

🌐 https://balanta.chiuta.ro

> Blinda, flank-al-flanka takso de artefaritaj inteligentaj modeloj en la rumana — instigoj kaj voĉdonoj restas malfermaj.

Sen komerco: sen spurado, sen reklamoj, sen kontoj, funkcias senrete.

## Stato

Alfa, uzebla: la sola `index.html` komparas modelojn de artefarita inteligento blinde, senrete kaj sen servilo. Vi algluas la respondojn de du ĝis ok modeloj al la 92 kunliveritaj instigoj (rumana, angla, hungara) aŭ al viaj propraj, voĉdonas A aŭ B sen vidi la nomojn de la modeloj, kaj ricevas rangotabelon laŭ Bradley–Terry kaj Elo kun konfidaj intervaloj, senmovan paĝon de rezultoj kaj dosieron `votes.jsonl`, kiun ĉiu povas rekalkuli per `scripts/rank.py`. Nenio estas sendata ien kaj neniu modelo estas alvokata.

## Kion ĝi faras

- Liveras 92 instigojn kiel datumdosierojn: rumana gramatiko (30), kulturo kaj historio kun fontoj (20), rezonado (20), traduko RO→EN kaj EN→RO (10) kaj hungara aro (12). Ĉiu instigo havas referencajn notojn.
- Blinda voĉdonado: vi algluas la respondon de ĉiu modelo, la aplikaĵo kaŝas la nomojn de la modeloj en la respondoj (“[model]”), fiksas la ordon kaj la flankojn A/B laŭ semo (seed), kaj registras A, B, egalon aŭ ambaŭ malbonaj (klavoj 1–4, malfaro, laŭvola malkaŝo post ĉiu voĉdono).
- Rangigo: Bradley–Terry (la ĉefa poentaro) kaj Elo, 95%-aj bootstrap-intervaloj, venkoprocento, procento de “ambaŭ malbonaj”, pozicia biaso, duelo unu kontraŭ unu, ordigo laŭ kategorio kaj lingvo, filtriloj.
- Malfermaj formatoj: `votes.jsonl` kaj `answers.jsonl` (JSON Lines, priskribitaj en `docs/votes.md`), importo kiu preterlasas duoblaĵojn kaj nomas la erarajn liniojn, `scripts/rank.py` kiu rekalkulas la saman tabelon sen bibliotekoj, senmova paĝo de rezultoj kaj Markdown-tabelo.
- Viaj propraj instigoj, aŭtomate kontrolataj (retpoŝto, telefono, CNP, IBAN, longaj citaĵoj, rumanaj diakritaĵoj) kaj eksportataj kiel JSON-dosiero preta por pull request; interfaco en ok lingvoj, malhela kaj hela temoj, klavaro, funkcias ekde 360 px larĝo; datumoj restas en la foliumilo, sen reto, sen spurado.
- Instalebla kiel aplikaĵo kaj disponebla senrete post la unua vizito kiam servata per HTTPS (service worker konservas la paĝon; nenio alia estas konservata aŭ sendata). Malfermite el elŝutita dosiero ĝi funkcias same, sen instalo.

## Kiel ĝi funkcias

- Unu JSON-dosiero por ĉiu instigo en `data/prompts/`, kontrolata per `schema.json`; `docs/votes.md` (kaj `docs/votes.ro.md`) priskribas la voĉdonan formaton, la algoritmojn kaj la kontrollisto pri kvalito de instigoj.
- `src/engine.mjs` estas la motoro (sen ekrano, sen reto): voĉdona formato, Elo, Bradley–Terry (kun virtuala ankra kontraŭulo, por ke nevenkitaj kaj sen-venkaj modeloj ricevu finiajn taksojn), bootstrap, parigo el haŝo de la semo, anonimigo, kontroloj de instigoj kaj eksportoj. `scripts/rank.py` refaras la saman aritmetikon en Python sen bibliotekoj; la testoj komparas ambaŭ ĝis 1e-6.
- `src/ui.js`, `src/i18n.mjs` kaj `src/app.css` estas la interfaco; `node scripts/build.mjs` konstruas la solan `index.html` (`--check` kontrolas ke ĝi kongruas).
- `npm test` plenumas la testojn de la motoro, de la datumdosieroj kaj de la interfacaj tekstoj; `python scripts/validate.py` kontrolas la JSON-dosierojn; la foliumilaj testoj troviĝas en la hub. Evoluigo bezonas Node.js 24 aŭ pli novan; la paĝo mem bezonas nur foliumilon, kiu konas ES2017.
- `manifest.webmanifest`, `sw.js` kaj la piktogramoj estas produktataj de `node scripts/build.mjs` per la komuna ilaro (`pwa` en `src/app.json`); `--check` kontrolas ankaŭ ilin, kaj `npm test` kontrolas ke la manifesto, la versio de service worker kaj la CSP kongruas kun la paĝo.

## Limoj kaj kion ĝi ne faras

- Ĝi alvokas neniun modelon: vi mem algluas la respondojn. Ne ekzistas API-ŝlosiloj, kontoj aŭ serviloj.
- Blinda voĉdonado estas nur tiel bona kiel la anonimigo: la aplikaĵo kaŝas konatajn nomojn de modeloj, sed la stilo de respondo ankoraŭ povas malkaŝi ĝian aŭtoron.
- La rangotabelo reflektas la preferojn de la voĉdonintoj pri la elektitaj instigoj; kun malmultaj voĉoj aŭ instigoj ĝi diras nenion ĝeneralan pri la modeloj.
- La kunliveritaj instigoj estis redaktitaj per artefarita inteligenta asistanto; precipe la hungaraj kaj tradukaj atendas kontrolon de denaskaj parolantoj. Faktoj en “kulturo” havas fontojn, sed povas malnoviĝi.
- Elo dependas de la ordo de la voĉdonoj; Bradley–Terry ne. La intervaloj estas proksimumaj (bootstrap super voĉdonoj, ne super instigoj).
- Datumoj loĝas en localStorage (ĉirkaŭ 5 MB por retejo): por grandaj seancoj regule eksportu votes.jsonl kaj answers.jsonl.

## Kontribuu en 5 minutoj

1. Forku ĉi tiun deponejon (repository).
2. Kopiu `data/prompts/example.json` en `data/prompts/` kaj redaktu ĝin.
3. Rulu `python scripts/validate.py`.
4. Malfermu pull request — datumaj kontribuoj ne postulas programadon.
5. Por ŝanĝi la motoron aŭ la interfacon, redaktu `src/`, poste rulu `npm test` kaj `node scripts/build.mjs` (vidu `CONTRIBUTING.md`).

## Bonaj unuaj taskoj

Vidu `ISSUES_GOOD_FIRST.md` por pretaj taskoj.

## Licenco

Kodo: MIT. Kontribuitaj datumoj: indiku ilian fonton; ili estas publikigataj sub la sama licenco, krom se la dosiero diras alie.

## Subteno

Se ĉi tiu projekto estas utila, vi povas [aĉeti al mi kafon](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuantoj

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Aldonu vin per `@all-contributors please add @you for data` en via pull request.
