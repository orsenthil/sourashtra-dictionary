# Learnings from the Sourashtra books

Senthil pointed Komali to two books on 2026-12-13 as invaluable resources for learning Sourashtra. This note records what was actually extracted from them. Source files are not committed; the books live in `~/Downloads/blog sauraashtra poti.pdf` and `~/git/sourashtra-dictionary/workspace/Yummy-Sourashtra-Volume-2.pdf`.

## 1. `sauraaShTra bhaaShaa vattaan` (ꢱꣃꢬꢵꢰ꣄ꢜ꣄ꢬ ꢨꢵꢰꢵ)

A 56-page phrasebook. Its text layer is readable in Roman; the Sourashtra-script glyphs render as mangled bytes in extraction, so trust the Roman + English columns. Structure: each page gives `SOU IN ENG` / `SOU IN TAM` / `ENG VATH` / `AIDE VATH` (English word / Tamil word / Sourashtra word / auxiliary word).

### Greetings and courtesies (book page 03)
| Sourashtra | English | Cross-check in `words/` |
| --- | --- | --- |
| namaskaar | Hi / Hello | `namaskaar` = greeting (Religious-Institutions.csv) |
| phaltiphaar namaskaar, soLaphaar namaskaar | Good morning | `phaltiphaar` = dawn (Time.csv) |
| dhuvaar namaskaar | Good afternoon | — |
| veeL namaskaar | Good evening | — |
| subha raat | Good night | — |
| dhanyavaat | Thanks | — |
| maap | Sorry | — |
| kshamo | Forgive | — |
| savan | Forgiveness / excuse / patience | — |
| praNaman | Salutation | — |

### Days of the week (book page 03)
aitaar / aadityavaar = Sunday; somaar / sOmavaar = Monday; mon`Laar / man`gaLvaar = Tuesday; budvaar / budavaar = Wednesday; bestaar / guruvaar = Thursday; sukraar / sukravaar = Friday; senmaar / sanivaar = Saturday.

### Useful nouns (book page 03)
husri / paaTasaalaa / vidhyaalayaa = school; baala huri = preschool; haaramba huri = primary school; madhya huri = middle school; un~ca huri = high school; mahaa huri = college; visva huri = world school; sarvakalaa huri = university. pusaav / pusni = question (Education.csv `pusaav`); javaab / javni = answer (Education.csv `javaab`); jEm = gift (Education.csv `jem` = prize); an`k = number; san`khyo = number/strength (Grammar.csv `sankhyo'`). vuttar = north; dekShiN / dekShaN = south; poorva / khaunas = east; pachchim / ostho / ostha = west.

### Animals (book pages 04–07)
Domestic: suno = dog (Animals.csv `suno'`), manjiri = cat, bhendu = lamb, kudo = cock (Birds.csv `kud'o'`), gaai = cow, badul = goat, dukkar = pig, dudo = calf, kudi = hen (Birds.csv `kud'i`), bheis = buffalo, ghedad = donkey, muya = camel. Animal sounds are taught too: dog `doddo`, cat `miyaav`, goat `mey`, cock `kokkarakko`, cow `bho`, duck `bak`.
Wild: simmam = lion, vaag = tiger (Animals.csv `vaag`), khoLo = jackal/fox, haistu = elephant, kiis = monkey, bhallu = bear (Animals.csv), saap = snake, hundir = rat, harin = deer, kundel = rabbit, paalo = lizard, nakul = mongoose.

### Vegetables (book page 08)
mulo = radish, bhendikaiLo = ladies finger, vangi = brinjal (Plants.csv `vangi`), kallo = bitter gourd (Vegetables.csv `kallo'`), sevaakaiLo = drumstick, kacci kelo = green plantain, khovLo = pumpkin, bhoVLo = bottle gourd, dongo = ridge gourd.

### Verbs (later pages, extracted from the verb tables)
`meno / menuvo` = tell (Simple-Verbs.csv `men` = say); `biso / bisuvo` = drink; `khavaDo / khavaDuvo` = eat; `kaaT` = sing (book), but the dictionary's `kaat'` = cut — treat the book as authoritative for speech; `karuvo / keruvo` = ask; `maar` = kill (Simple-Verbs.csv); `haan` = beat (Simple-Verbs.csv); `bello / belluvo` = come with; `phiro / phiruvo` = kick; `lato / latuvo` = make; `sijjaDo` = fry; `lucho / luchuvo` = pull; `oTcho / oTchuvo` = spill; `huDo / huDuvo` = wake; `pikkaaD` = close; `ghaal` = bury; `sOD` = throw (Simple-Verbs.csv `sod'` = leave); `doNci` = swim; `vilin~ci` = bring; `junni` = survive in the book, but Simple-Verbs.csv `junni` = plough — flag for Senthil.

### Relatives (book pages with `(RELATIVES NAMES)`)
amba / maa = father; beTaa = son; bei = daughter; bhein = sister; ajjabaa / ajjaa = grandfather (enate); ajjambaa / ajji = grandmother (enate); novro = groom; novri = bride; pon natte = great grandson; pon natini = great granddaughter. The book distinguishes agnate and enate grandparents; dictionary `words/Kinship.csv` is the cross-check.

### Child language (pilla bhashe)
buvvo = rice; (child word for water); hoo = heat; aapuku kar / ker = eat. These are babytalk forms, distinct from adult `bhaat` (boiled rice) and `khaa` (eat).

## 2. `Yummy Sourashtra, Volume 2`

A 144-page recipe book by O.K. Ramesh Babu and K.K. Kasthuri. The recipes are written in English, but each recipe carries a **Sourashtra name** line (`Sourashtra : ...`) — about 60 dish names, a compact food lexicon. Examples: `Ambat Bhath`, `Sambar Baath`, `Muri pongal / Mohri bhat`, `Arkul Upma`, `Adai Didho`, `Ando Dido`, `Gulle Appam`, `Ragi Puttu`, `Rava Didho`, `Paneer Chapati`, `Thakkali Chaar`, `Bhajji Chaar`, `Losto`, `Ambat Bhajji`, `Kandhullo`, `Viskaila Kolgar`, `Dhoodhum Dhowlo`, `Meedum Dhowlo`. Useful word parts: `bhath/bhat` = rice/meal, `ambat` = sour (cf. tamarind dishes), `didho` = dosa-like, `char` = gravy, `upma`, `pongal`, `puttu`, `appam`, `poriyal`.

The preface (by Senthil Kumaran) confirms the project's aim: recipes narrated in spoken Sourashtra on YouTube and YummySourashtra.com, with 6000 subscribers; the book itself is in English for accessibility.

## How to use these books going forward

- The phrasebook is the best source for greetings, days, animals, vegetables, relatives and basic verbs — areas the dictionary corpus is thin on.
- Always cross-check a book word against `words/*.csv` and `corpus/sourashtradictionary.com/*.csv` before treating it as settled; several book forms disagree with the dictionary (see `kaaT`, `junni`, `sOD` above) and need Senthil's ruling.
- Note the interlinear tone markers (1–4) in the phrasebook: they encode Sourashtra tones, which the Roman-only dictionary loses. Preserve them when recording spoken forms.
- Never copy book text verbatim into `words/` or `dictpress/`; new headwords still go through the draft + expert-approval gate.
