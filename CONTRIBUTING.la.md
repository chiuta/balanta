# Conferre — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · **Latina**

Version: 0.2.1 · Last updated: 2026-11-20

1. Hoc repositorium furca (fork).
2. `data/prompts/example.json` in `data/prompts/` copia et eum ede.
3. `python scripts/validate.py` curre.
4. Pull request aperi — contributiones datorum nullum codicem requirunt.

## Regulae

- Una res = unus fasciculus.
- Semper fontem cita.
- Solum materiam confer quam legitime communicare licet (nullus textus iure auctoris protectus exscriptus).
- Benignus esto: vide Codicem morum.

## Prompta et suffragia addere

1. `data/prompts/example.json` in `data/prompts/<lang>-<category>-<NNNN>.json` copia: nomen fasciculi est `id`, cum proximo numero libero sui coetus (`ro-grammar-0031`).
2. `prompt` in lingua per `lang` data scribe, ut quaestionem completam quae sine aperiendo nexu responderi potest. In `reference_notes` dic quid responsum rectum continere debeat, una vel duabus sententiis. Pro `culture` notae et saltem unus fons `https` obligatoria sunt.
3. Index qualitatis: nulla data personalia (homines privati, e-mail, telephonum, CNP, IBAN); nullus textus iure auctoris protectus exscriptus (parapherasi; applicatio locum citatum 300 characterum vel plurium obstruit); Romanice cum diacriticis sub virgula (ș, ț), numquam cum cedilla; unum responsum rectum clarum vel criteria clara; omne factum contra fontem verificatum, et facta tempore mutabilia ut talia notata; `difficulty` sincera.
4. `python scripts/validate.py` et `npm test` curre: probationes schema, id et numerationem, notas et fontes, regulas indicis qualitatis et duplicata inspiciunt.
5. Ut suffragia conferas, `votes.jsonl` ex applicatione exporta (forma in `docs/votes.md`), cum `python scripts/rank.py votes.jsonl` inspice, et ad quaestionem vel pull request adiunge una cum `answers.jsonl` et nominibus, versionibus et optionibus exemplarium exactis; numquam data personalia include.
6. Recensio a native loquentibus promptorum Hungaricorum et translationis valde grata est: quaestionem cum id et correctione proposita aperi.
