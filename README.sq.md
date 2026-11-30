# BALANTA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versioni: 0.2.1 · Përditësuar së fundi: 22 nëntor 2026

🌐 https://balanta.chiuta.ro

> Vlerësim i verbër, krah për krah, i modeleve të IA-së në rumanisht — porositë dhe votat mbahen të hapura.

Pa tregti: pa gjurmim, pa reklama, pa llogari, funksionon pa internet.

## Gjendja

Alfa, e përdorshme: `index.html` i vetëm krahason modelet e IA-së në mënyrë të verbër, pa internet dhe pa server. Ngjitni përgjigjet e dy deri në tetë modeleve për 92 porositë e përfshira (rumanisht, anglisht, hungarisht) ose për porositë tuaja, votoni A ose B pa parë emrat e modeleve, dhe merrni një renditje Bradley–Terry dhe Elo me intervale besimi, një faqe statike me rezultatet dhe një skedar `votes.jsonl` që çdokush mund ta rillogarisë me `scripts/rank.py`. Asgjë nuk dërgohet askund dhe asnjë model nuk thirret.

## Çfarë bën

- Përmban 92 porosi si skedarë të dhënash: gramatikë rumune (30), kulturë dhe histori me burime (20), arsyetim (20), përkthim RO→EN dhe EN→RO (10) dhe një set hungarisht (12). Çdo porosi ka shënime referimi.
- Votim i verbër: ngjitni përgjigjen e çdo modeli, aplikacioni fsheh emrat e modeleve brenda përgjigjeve (“[model]”), fikson radhën dhe anët A/B nga një farë (seed), dhe regjistron A, B, baraspeshë ose të dyja të këqija (tastet 1–4, zhbërje, zbulim opsional pas çdo vote).
- Renditja: Bradley–Terry (pikët kryesore) dhe Elo, intervale bootstrap 95%, përqindja e fitoreve, përqindja “të dyja të këqija”, anshmëria e pozicionit, ballë për ballë, renditje sipas kategorisë dhe sipas gjuhës, filtra.
- Formate të hapura: `votes.jsonl` dhe `answers.jsonl` (JSON Lines, përshkruar te `docs/votes.md`), import që shpërfill dyfishimet dhe emërton rreshtat e gabuar, `scripts/rank.py` që rillogarit të njëjtën tabelë pa bibliotekat, një faqe statike me rezultatet dhe një tabelë Markdown.
- Porositë tuaja, të kontrolluara automatikisht (e-mail, telefon, CNP, IBAN, citime të gjata, diakritikë rumunë) dhe të eksportuara si skedar JSON gati për pull request; ndërfaqe në tetë gjuhë, tema e errët dhe e çelët, tastierë, funksionon nga gjerësia 360 px; të dhënat mbeten në shfletues, pa rrjet, pa gjurmim.
- Instalohet si aplikacion dhe është i disponueshëm pa internet pas vizitës së parë kur shërbehet përmes HTTPS (një service worker e ruan faqen; asgjë tjetër nuk ruhet apo dërgohet). I hapur nga një skedar i shkarkuar, funksionon njësoj, pa instalim.

## Si funksionon

- Një skedar JSON për çdo porosi te `data/prompts/`, i kontrolluar nga `schema.json`; `docs/votes.md` (dhe `docs/votes.ro.md`) përshkruan formatin e votave, algoritmet dhe listën e kontrollit të cilësisë së porosive.
- `src/engine.mjs` është motori (pa ekran, pa rrjet): formati i votave, Elo, Bradley–Terry (me një kundërshtar virtual spirancë që modelet e pamposhtura dhe pa asnjë fitore të marrin vlerësime të fundme), bootstrap, çiftimi nga një hash i farës, anonimizimi, kontrollet e porosive dhe eksportet. `scripts/rank.py` e përsërit të njëjtën aritmetikë në Python pa bibliotekat; testet i krahasojnë të dyja deri në 1e-6.
- `src/ui.js`, `src/i18n.mjs` dhe `src/app.css` janë ndërfaqja; `node scripts/build.mjs` ndërton `index.html` e vetme (`--check` verifikon që përputhet).
- `npm test` ekzekuton testet e motorit, të skedarëve të të dhënave dhe të teksteve të ndërfaqes; `python scripts/validate.py` kontrollon skedarët JSON; testet e shfletuesit janë në hub. Zhvillimi kërkon Node.js 24 ose më të ri; vetë faqja kërkon vetëm një shfletues që njeh ES2017.
- `manifest.webmanifest`, `sw.js` dhe ikonat prodhohen nga `node scripts/build.mjs` përmes kitit të përbashkët (`pwa` te `src/app.json`); `--check` i verifikon edhe ato, dhe `npm test` kontrollon që manifesti, versioni i service worker dhe CSP të përputhen me faqen.

## Kufijtë dhe çfarë nuk bën

- Nuk thërret asnjë model: përgjigjet i ngjitni vetë. Nuk ka çelësa API, llogari apo serverë.
- Votimi i verbër është aq i mirë sa anonimizimi: aplikacioni fsheh emrat e njohur të modeleve, por stili i një përgjigjeje mund ta zbulojë prapë autorin.
- Renditja pasqyron preferencat e votuesve për porositë e zgjedhura; me pak vota ose pak porosi nuk thotë asgjë të përgjithshme për modelet.
- Porositë e përfshira u hartuan me një asistent IA; veçanërisht ato hungareze dhe të përkthimit presin rishikim nga folës amtarë. Faktet te “kultura” kanë burime, por mund të vjetrohen.
- Elo varet nga radha e votave; Bradley–Terry jo. Intervalet janë të përafërta (bootstrap mbi votat, jo mbi porositë).
- Të dhënat jetojnë në localStorage (rreth 5 MB për sajt): për seanca të mëdha, eksportoni rregullisht votes.jsonl dhe answers.jsonl.

## Kontribuo në 5 minuta

1. Bëni fork të këtij depozitimi (repository).
2. Kopjoni `data/prompts/example.json` te `data/prompts/` dhe redaktojeni.
3. Ekzekutoni `python scripts/validate.py`.
4. Hapni një pull request — kontributet me të dhëna nuk kërkojnë programim.
5. Për të ndryshuar motorin ose ndërfaqen, redaktoni `src/`, pastaj ekzekutoni `npm test` dhe `node scripts/build.mjs` (shihni `CONTRIBUTING.md`).

## Çështje të mira për fillim

Shihni `ISSUES_GOOD_FIRST.md` për detyra të gatshme.

## Licenca

Kodi: MIT. Të dhënat e kontribuara: tregoni burimin; ato publikohen me të njëjtën licencë, përveç nëse skedari thotë ndryshe.

## Mbështetje

Nëse ky projekt është i dobishëm, mund të [më blini një kafe](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuuesit

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Shtoni veten me `@all-contributors please add @you for data` në pull request-in tuaj.
