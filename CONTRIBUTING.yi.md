# בײַטראָגן — BALANTA

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · **ייִדיש** · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

ווערסיע: 0.2.1 · לעצטע אַקטואַליזירונג: 2026-11-20

1. פֿאָרקט דעם רעפּאָזיטאָריע.
2. קאָפּירט `data/prompts/example.json` אין `data/prompts/` און רעדאַגירט עס.
3. לאָזט לויפֿן `python scripts/validate.py`.
4. עפֿנט אַ pull request — דאַטן־בײַטראָגן דאַרפֿן קיין פּראָגראַמירן נישט.

## כּללים

- איין איינטראָג = איין טעקע.
- ציטירט תּמיד אַ קוואַל.
- טראָגט בײַ נאָר מאַטעריאַל וואָס איר מעגט לעגאַל טיילן (קיין קאָפּירטער טעקסט אונטער קאָפּירעכט).
- זײַט גוט: זעט דעם פֿירונג־קאָדעקס.

## צוגעבן פּראָמפּטן און שטימען

1. קאָפּירט `data/prompts/example.json` צו `data/prompts/<lang>-<category>-<NNNN>.json`: דער טעקע־נאָמען איז דער `id`, מיט דער קומענדיקער פֿרײַער נומער פֿון זײַן גרופּע (`ro-grammar-0031`).
2. שרײַבט דעם `prompt` אין דער שפּראַך וואָס `lang` גיט, ווי אַ פֿולשטענדיקע פֿראַגע וואָס מע קען ענטפֿערן אָן עפֿענען אַ לינק. אין `reference_notes` זאָגט וואָס אַ ריכטיקער ענטפֿער מוז אַנטהאַלטן, אין איין אָדער צוויי זאַצן. פֿאַר `culture` זענען די נאָטיצן און מינדסטנס איין `https`־קוואַל פּאָפֿליכטיק.
3. קוואַליטעט־טשעקליסט: קיין פּערזענלעכע דאַטן (פּריוואַטע מענטשן, e-mail, טעלעפֿאָן, CNP, IBAN); קיין קאָפּירטער טעקסט אונטער קאָפּירעכט (פּאַראַפֿראַזירט; די אַפּלאַקאַציע בלאָקירט אַ ציטירטן אָפּשניט פֿון 300 סימנים אָדער מער); רומעניש מיט קאָמע־אונטער־דיאַקריטיקס (ș, ț), קיינמאָל נישט די סעדיל; איין קלאָרער ריכטיקער ענטפֿער אָדער קלאָרע קריטעריעס; יעדער פֿאַקט פּריפֿט קעגן אַ קוואַל, און צײַט־אָפּהענגיקע פֿאַקטן באַצייכנט ווי אַזעלכע; אַן ערלעכע `difficulty`.
4. לאָזט לויפֿן `python scripts/validate.py` און `npm test`: די טעסטן פּריפֿן די סכעמע, דעם id און די נומערירונג, די נאָטיצן און קוואַלן, די טשעקליסט־כּללים און דופּליקאַטן.
5. כּדי צו בײַטראָגן שטימען, עקספּאָרטירט `votes.jsonl` פֿון דער אַפּלאַקאַציע (פֿאָרמאַט אין `docs/votes.md`), פּריפֿט עס מיט `python scripts/rank.py votes.jsonl`, און לייגט עס צו צו אַן issue אָדער pull request צוזאַמען מיט `answers.jsonl` און די גענויע מאָדעל־נעמען, ווערסיעס און סעטינגס; לייגט קיינמאָל נישט צו קיין פּערזענלעכע דאַטן.
6. אַן איבערקוק פֿון אַ מוטערשפּראַך־רעדער פֿון די אונגערישע און איבערזעצונג־פּראָמפּטן איז זייער באַגריסט: עפֿנט אַן issue מיט דעם id און דער פֿאָרגעשלאָגענער פֿאַרריכטונג.
