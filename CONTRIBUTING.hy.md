# Ներդրում. BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · **Հայերեն** · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Տարբերակ՝ 0.2.1 · Վերջին թարմացում՝ 2026-11-20

1. Fork արեք այս պահոցը։
2. Պատճենեք `data/prompts/example.json`-ը `data/prompts/`-ում և խմբագրեք այն։
3. Գործարկեք `python scripts/validate.py`։
4. Բացեք pull request. տվյալների ներդրումները կոդավորում չեն պահանջում։

## Կանոններ

- Մեկ գրառում = մեկ ֆայլ։
- Միշտ նշեք աղբյուր։
- Ներդրեք միայն այնպիսի նյութ, որը օրինական իրավունք ունեք կիսելու (առանց պատճենված հեղինակային իրավունքով պաշտպանված տեքստի)։
- Եղեք բարի. տես Վարքագծի կանոնագիրքը։

## Հուշումների և ձայների ավելացում

1. Պատճենեք `data/prompts/example.json`-ը `data/prompts/<lang>-<category>-<NNNN>.json`-ում. ֆայլի անունը `id`-ն է՝ իր խմբի հաջորդ ազատ համարով (`ro-grammar-0031`)։
2. Գրեք `prompt`-ը `lang`-ով նշված լեզվով՝ որպես ամբողջական հարց, որին կարելի է պատասխանել առանց հղում բացելու։ `reference_notes`-ում մեկ-երկու նախադասությամբ ասեք, թե ինչ պետք է պարունակի ճիշտ պատասխանը։ `culture`-ի համար նշումները և առնվազն մեկ `https` աղբյուր պարտադիր են։
3. Որակի ստուգացանկ. ոչ մի անձնական տվյալ (մասնավոր անձինք, էլ. փոստ, հեռախոս, CNP, IBAN). ոչ մի պատճենված հեղինակային իրավունքով պաշտպանված տեքստ (վերաձևակերպեք. հավելվածն արգելափակում է 300 կամ ավելի նիշանոց մեջբերված հատվածը). ռումիներենը՝ ստորակետով տառանշաններով (ș, ț), երբեք ոչ թե ցեդիլով. մեկ հստակ ճիշտ պատասխան կամ հստակ չափանիշներ. յուրաքանչյուր փաստ ստուգված աղբյուրով, իսկ ժամանակի հետ փոփոխվող փաստերը՝ որպես այդպիսիք նշված. ազնիվ `difficulty`։
4. Գործարկեք `python scripts/validate.py` և `npm test`. թեստերը ստուգում են սխեման, id-ն և համարակալումը, նշումները և աղբյուրները, ստուգացանկի կանոնները և կրկնօրինակները։
5. Ձայներ ներդնելու համար հավելվածից արտահանեք `votes.jsonl` (ձևաչափը՝ `docs/votes.md`-ում), ստուգեք այն `python scripts/rank.py votes.jsonl`-ով և կցեք issue-ին կամ pull request-ին՝ `answers.jsonl`-ի և մոդելների ճշգրիտ անունների, տարբերակների ու կարգավորումների հետ միասին. երբեք մի ներառեք անձնական տվյալներ։
6. Հունգարերեն և թարգմանության հուշումների վերանայումը մայրենի խոսողի կողմից շատ ողջունելի է. բացեք issue՝ id-ով և առաջարկվող ուղղմամբ։
