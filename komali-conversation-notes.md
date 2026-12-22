# Komali — Sourashtra conversation notes

Learned by Komali (Senthil's WhatsApp assistant) on 2026-12-13 from Senthil's corrections plus the local dictionary and sentence corpus. This is a learning log for conversational Sourashtra. The dictionary sources in `words/`, `dictpress/` and `corpus/` are not changed by this file.

## How Komali learns

- Run the offline lookup `scripts/sou_lookup.py "<text>"` (in the `komali-whatsapp-thinnal` skill) on every inbound message before interpreting it. Latin letters are not automatically English: Sourashtra is mainly spoken and spellings vary (elle/ella, kaayo/kayo, dov/dhov).
- Check `words/*.csv` and the sentence pairs in `corpus/sourashtradictionary.com/*.csv` for patterns, not just single-word glosses. A starter phrasebank of 40 everyday lines lives in the skill's `references/starter-phrasebank.md`.
- When unsure, say so plainly or label the guess. Senthil prefers an honest "I don't know" over a confident bluff, then supplies the real meaning, which gets saved in the `sourashtra-phrases-from-senthil` skill.
- Speaking: only on an explicit "speak in Sourashtra" request; one call to `scripts/speak_sourashtra.py "<text>"`, attach the resulting `/tmp/komali_speech.wav`. TTS models: male/female × Sourashtra/Tamil script, 22.05 kHz mono WAV.
- Style: short, natural replies; no formulaic "Askitengo Namaskar", no emojis, no word-by-word glosses.

## Phrases confirmed by Senthil

| Roman Sourashtra | Meaning | Notes |
| --- | --- | --- |
| kaai kerariyo / kai keroryo (kaai kerariyi) | "What are you doing?" | CORRECTED by Suriya 2026-12-18. Komali first took it as "How are you?" from hanomatimes.com's "Kaai kerariyo, aski thenu savuriyam yaa?" = "What are you doing? How is everything going?" The "How are you?" gloss was wrong — discard it. `kal keroryo` was Komali's typo, not a real phrase. |
| thumi sowriyam ya | "How are you?" | Suriya confirmed 2026-12-18, correcting Komali. `thumi/tumi` = you, `sowriyam/savuriyam` = health/wellbeing; literally "you health (are) what". Use this for "How are you?", not `kaai kerariyo`. |
| dhannu | thanks / thank you | Senthil corrected 2026-12-17: "Dhanyavaat nha, dhannu meni sangi" — prefer native `dhannu`, not the Sanskrit-flavoured `dhanyavaat`. Dictionary `dhannu` ꢤꢥ꣄ꢥꢸ = gratitude (Concepts.csv); corpus `manners.csv` த4ன்னு = "Thanks, Thank you". |
| maap / maap keruvO | sorry / excuse / pardon / forgive | Senthil's preferred word for "sorry" (2026-12-17). `maap keruvO` in corpus `manners.csv` ("Sorry, Excuse, Pardon, Forgive"); `maap maay` = "Apologize"; phrasebook confirms `maap` = sorry. Not in `words/*.csv`, but in corpus and phrasebook. |
| atthe'ngut' | from now on / hereafter | Dictionary `Function-Verbs.csv`: ꢂꢡ꣄ꢡꢾꢖ꣄ꢔꢸꢜ꣄ = "hereafter". |
| likki | write | Dictionary `Simple-Verbs.csv`: ꢭꢶꢒ꣄ꢒꢶ = "write". |
| bothul | reply | Nageswaran supplied 2026-12-18; not in `words/*.csv` or corpus (false friend `poTTul` = temple). |
| thessuvaal / dhessuvaal | ten times | Nageswaran supplied 2026-12-18; not in dictionary or corpus. |
| me aththengud Hindim bothul sangunaa meni thessuvaal likki | "From now on, if you speak Hindi, I will reply in Sourashtra ten times" | Nageswaran's sentence; Komali's standing rule: when Hindi is spoken, reply in Sourashtra ten times over, never in Hindi. |
| savuriyam | health / wellbeing | Dictionary form `savriyam` (Health.csv, ꢱꢮ꣄ꢬꢶꢫꢪ꣄ / ஸௌரியம்), from Sanskrit *saukhyam* (su + kha, comfort/ease). |
| solovar hoiyiro | "Is it morning yet?" | `ho/hoi` = become/happen; `-ro` marks the question. The earlier Sanskrit-root guess "soma-vāra / Monday" was wrong — discarded. (`so'mvaar` in Time.csv really is Monday, but not this phrase.) |
| me thure singhadi khalaro | "I am playing with you" | `thure` = your, `singhadi` = friend (Senthil confirmed; his earlier "signadhi" was a typo), `khalaro` = take this. Dictionary: `singati` (Concepts.csv) = friend. |
| thure naav kayo | "What is your name?" | Matches corpus `tore naav kaayo?` = "What is your name?" (pron.csv). `thure/tore` = your, `naav` = name (not the dictionary's "boat"), `kayo/kaayo` = what. |
| thogo Sourashtra vatoo keroto kalai ya? | "Do you know how to speak in Sourashtra?" | `thogo` = to you, `vatto` = word (Education.csv, ꢮꢡ꣄ꢡꣁ). The dictionary hit `keroto` = "male monkey" is a false match. |
| mogo sourashtra vatto keroto kalai | "I can speak Sourashtra" | `mogo` = me, `vatto` = word. Companion to the question above. |
| raddhi khato aav | "come eat at night" = have dinner | The usual native idiom. `raadi/raddhi` = night (Time.csv: ꢬꢵꢣꢶ / ராதி, "night"), `khato/khaa` = eat (Simple-Verbs.csv: ꢓꢵ / கா2), `aav` = come. |
| singhaadi (senggaadi) | "together / with you" | Senthil confirmed 2026-12-13. Corpus `pron.csv`: `senggaaDi` ꢱꢾꢖ꣄ꢗꢵꢜꢶ / ஸெங்கா3டி3 = "With, By" ("tore senggaaDi kOn avariyo?" = "Who is coming with you?"). Distinct from `singhadi` = friend — the long vowel changes the meaning. |
| Dhuvaari bhaat khaattak kOT jiyen? | "Where shall we go to eat in the afternoon?" | Senthil confirmed 2026-12-13. `dhuvaari bhaat` = midday meal, `kOT jiyen` = where go. Corpus `food.csv` gloss: "Where to go for lunch?". |
| Haar paaynj thovli go rhaanaayaa? | "Won't you keep quiet by folding your hands and legs." | Senthil confirmed 2026-12-13. Corpus `body.csv` has "Can't you sit idly by with your hands and legs?". |
| BharaaT handaarkan se, haatudivo khalli javo | "It is dark outside, take a hand lamp and go" | Senthil confirmed 2026-12-13. Corpus `household.csv`: "take the torch with you". `haatudivo` = hand lamp. |
| Tenu more senggo poLgaraas | "They are mingling with me" | Senthil confirmed 2026-12-13. Corpus `pron.csv`: "He is getting along with me". `senggo` = with. |
| raajjeman | dinner / supper | In `corpus/sourashtradictionary.com/food.csv` (ராஜ்ஜெமன் / "Supper, Dinner", e.g. "raajjemanuk avre ghEr avDuvo" = "Come to our house for dinner"). Correct as a noun, but for "eat dinner" Senthil prefers `raddhi khato aav`. |

## Pitfalls found today

- A word-for-word dictionary reading can be technically right but idiomatically wrong: `raajjeman khaa` ("dinner eat") was replaced by `raddhi khato aav`.
- False friends from loose/variant matching: English "dinner" matched `dinnu` = day/date; "saharsha" matched `samaksha` = "superior class of being"; "avvo" matched a turmeric-tilak entry; "bhojan" matched "younger brother's wife". Check the sentence corpus before trusting a match.
- Vowel length changes meaning: `singhadi` = friend, `singhaadi` = together/with you. Do not collapse them when reading romanized Sourashtra.
- "Saharsha, dinner khaa avvo" was handled as a request to tell Saharsha to eat dinner; the spoken form used the dinner word from the dictionary. Next time prefer the Senthil-approved idiom.

## Open practice plan

- Senthil asked Komali to practise ~25 Sourashtra sentences a day, ask for meanings of unknown words, keep them in a draft dictionary, and only move approved entries into the main dictionary after expert review.
- A 56-page lesson PDF, `sauraaShTra bhaaShaa vattaan` (ꢱꣃꢬꢵꢰ꣄ꢜ꣄ꢬ ꢨꢵꢰꢵ, ꢲꢳ꣄ꢡ꣄ꢡꢵ), with Tamil/English glosses was found in the Hermes cache as a possible practice source.
- No unresolved phrases right now: `thure naav kayo` ("What is your name?") and `singhadi` (friend) were confirmed by Senthil on 2026-12-13. Do not bluff on future unknowns; ask Senthil.

## References

- Repo: https://github.com/orsenthil/sourashtra-dictionary — dictionary online at https://dictionary.thinnal.org; training dataset at https://huggingface.co/datasets/orsenthil/sourashtra.
- Local clone used for lookups: `~/git/sourashtra-dictionary`; the sentence corpus `corpus/sourashtradictionary.com/*.csv` is curated by M.M. Subramaniam and extracted by Chandra Mohan Lingam.
- Komali's TTS models: SpireLab VITS (Coqui TTS), `~/.hermes/models/sourashtra-tts/models/`.
