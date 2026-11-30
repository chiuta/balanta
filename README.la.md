# BALANTA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

Versio: 0.2.1 · Ultimum renovatum: die 22 Novembris 2026

🌐 https://balanta.chiuta.ro

> Aestimatio caeca et iuxta posita exemplarum intellegentiae artificialis Romanice — mandata et suffragia aperta servantur.

Sine mercatura: sine vestigatione, sine reclamis, sine rationibus, sine rete operatur.

## Status

Alpha, usui idonea: unicum `index.html` exemplaria intellegentiae artificialis caece, sine rete et sine servitore comparat. Responsa duorum ad octo exemplarum ad 92 mandata inclusa (Romanice, Anglice, Hungarice) vel ad tua propria inseris, suffragium A vel B fers nominibus exemplarum non visis, et ordinem secundum Bradley–Terry et Elo cum intervallis fiduciae, paginam fixam eventuum, et fasciculum `votes.jsonl` accipis, quem quisque per `scripts/rank.py` recomputare potest. Nihil usquam mittitur et nullum exemplar vocatur.

## Quid faciat

- 92 mandata ut fasciculos datorum praebet: grammaticam Romanicam (30), culturam et historiam cum fontibus (20), ratiocinationem (20), translationem RO→EN et EN→RO (10) et copiam Hungaricam (12). Omne mandatum notas referentiae habet.
- Suffragatio caeca: responsum cuiusque exempli inseris, applicatio nomina exemplarum intra responsa celat (“[model]”), ordinem et latera A/B ex semine (seed) figit, et A, B, parem vel utrumque malum notat (claves 1–4, revocatio, revelatio optativa post quodque suffragium).
- Ordinatio: Bradley–Terry (calculus principalis) et Elo, intervalla bootstrap 95%, proportio victoriarum, proportio “utrumque malum”, pronitas positionis, certamen singulare, ordo per categoriam et per linguam, filtra.
- Formae apertae: `votes.jsonl` et `answers.jsonl` (JSON Lines, in `docs/votes.md` descripti), importatio quae duplicata neglegit et lineas vitiosas nominat, `scripts/rank.py` quod eandem tabulam sine bibliothecis recomputat, pagina fixa eventuum et tabula Markdown.
- Tua propria mandata, sponte examinata (cursus electronicus, telephonum, CNP, IBAN, citationes longae, signa diacritica Romanica) et ut fasciculus JSON ad pull request paratus exportata; interfacies octo linguarum, themata obscurum et lucidum, tabula clavium, operatur ab latitudine 360 px; data in navigatro manent, sine rete, sine vestigatione.
- Ut applicatio installari potest et post primam visitationem sine rete praesto est, cum per HTTPS praebetur (service worker paginam servat; nihil aliud reconditur aut mittitur). Ex fasciculo deposito apertum eodem modo operatur, sine installatione.

## Quomodo operetur

- Unus fasciculus JSON pro quoque mandato in `data/prompts/`, per `schema.json` examinatus; `docs/votes.md` (et `docs/votes.ro.md`) formam suffragiorum, algorithmos et indicem qualitatis mandatorum describit.
- `src/engine.mjs` est motor (sine tabula, sine rete): forma suffragiorum, Elo, Bradley–Terry (cum adversario virtuali ancora, ut exempla invicta et sine victoria aestimationes finitas accipiant), bootstrap, copulatio ex hash seminis, anonymizatio, examina mandatorum et exportationes. `scripts/rank.py` eandem arithmeticam in Python sine bibliothecis iterat; probationes utrumque ad 1e-6 comparant.
- `src/ui.js`, `src/i18n.mjs` et `src/app.css` sunt interfacies; `node scripts/build.mjs` unicum `index.html` aedificat (`--check` verificat ut congruat).
- `npm test` probationes motoris, fasciculorum datorum et textuum interfaciei exsequitur; `python scripts/validate.py` fasciculos JSON examinat; probationes navigatri in hub sunt. Evolutio Node.js 24 vel recentius requirit; ipsa pagina tantum navigatrum requirit quod ES2017 intellegat.
- `manifest.webmanifest`, `sw.js` et icones per `node scripts/build.mjs` ope instrumentorum communium (`pwa` in `src/app.json`) producuntur; `--check` ea quoque verificat, et `npm test` examinat ut manifestum, versio service worker et CSP cum pagina congruant.

## Fines et quae non faciat

- Nullum exemplar vocat: responsa ipse inseris. Non sunt claves API, rationes aut servitores.
- Suffragatio caeca tam bona est quam anonymizatio: applicatio nomina exemplarum nota celat, sed stilus responsi auctorem etiam prodere potest.
- Ordinatio suffragantium praeferentias de mandatis electis refert; cum paucis suffragiis vel paucis mandatis nihil generale de exemplaribus dicit.
- Mandata inclusa auxilio adiutoris intellegentiae artificialis conscripta sunt; praesertim Hungarica et translationis a locutoribus nativis recognitionem exspectant. Facta in “cultura” fontes habent, sed obsolescere possunt.
- Elo ab ordine suffragiorum pendet; Bradley–Terry non. Intervalla approximata sunt (bootstrap super suffragia, non super mandata).
- Data in localStorage manent (circiter 5 MB per situm): pro sessionibus magnis votes.jsonl et answers.jsonl regulariter exporta.

## Contribue in 5 minutis

1. Hoc repositorium fork fac.
2. `data/prompts/example.json` in `data/prompts/` exscribe et recense.
3. `python scripts/validate.py` exsequere.
4. Pull request aperi — contributiones datorum programmationem non requirunt.
5. Ut motorem vel interfaciem mutes, `src/` recense, deinde `npm test` et `node scripts/build.mjs` exsequere (vide `CONTRIBUTING.md`).

## Quaestiones primae bonae

Vide `ISSUES_GOOD_FIRST.md` pro muneribus paratis.

## Licentia

Codex: MIT. Data collata: fontem indica; sub eadem licentia eduntur, nisi fasciculus aliter dicit.

## Auxilium

Si hoc propositum utile est, potes mihi [capulum emere](https://buymeacoffee.com/echo.of.the.strings).

## Contributores

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Te ipsum adde per `@all-contributors please add @you for data` in tuo pull request.
