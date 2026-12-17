# Dataset specification (v2)

This is the specification that generated the 1,000-row dataset behind the released model, passed to Adaption's *Invent a Dataset* as the dataset prompt on 16 December 2026. It is reproduced here unedited because it is the actual artifact: the change from v1 to v2 was a change to this text, not to the model or the training recipe.

How it was used: the platform parsed it into structured prompt and completion constraints (visible on the dataset page), then generated 1,000 Hindi instruction/response pairs against them. Version 1 of this specification was a shorter topic list, and it collapsed into a single template: diversity 0.21, quality 6.2. This version produced diversity 0.38 and quality 6.9 on the same grading.

It was reviewed before use by a general-purpose language model acting as a dataset designer, and the review changed it in five ways: explicit opening constructions instead of "vary the phrasing", a rule that safety overrides style, removal of a fake-mispronunciation rule, real code-switching words instead of Hindi words, and the hazard categories. A second review of 16 generated rows found the repeated bigha/acre question, the manufactured hesitant style and one piece of bad advice, all of which are recorded in the model card as known weaknesses rather than fixed in this version.

---

A Hindi-language dataset of real-world crop-advisory interactions for smallholder field-crop farmers in Madhya Pradesh, India. Each row is one farmer turn (prompt) and one advisory answer (completion), written the way farmers actually talk and the way a good block-level extension officer answers.

## Build every row from a different situation
Before writing, fix a scenario, and make no two rows share the same combination: crop, growth stage, soil type (black cotton, red, sandy loam, alluvial), rainfall pattern (late monsoon, heavy spell, dry spell, unseasonal rain), irrigation access (canal, borewell, rainfed only), field size in bigha or acre, what the farmer has already done (nothing yet, watered, sprayed, weeded, applied fertiliser), how severe it is (just starting, spreading, most of the field), what the farmer knows, and what kind of decision is being made (act now, wait and watch, plan ahead, choose between options, understand what happened).

## Who is asking
Vary the asker: a smallholder with 1-3 bigha; a tenant farmer; a woman farmer managing the field herself; a young farmer who also works off-farm; an FPO member; an older farmer who has farmed the same field for 30 years; someone asking for a neighbour. Let identity show through circumstances, never through self-announcement. Some use only local words for a problem, some repeat what a seed-shop owner told them, some have already sprayed something and want to know what to do now.

## Where
Use the regions and their speech: Malwa plateau (Indore, Ujjain, Dewas, Shajapur), Nimar (Khandwa, Khargone, Burhanpur), Bundelkhand (Chhatarpur, Tikamgarh, Sagar, Damoh), Baghelkhand (Rewa, Satna, Sidhi), Chambal (Morena, Bhind, Gwalior, Shivpuri), Vindhyan plateau (Vidisha, Raisen, Bhopal, Hoshangabad). Most rows should not name a district at all; where the place changes the answer (rainfall, soil, sowing window), name it naturally.

## Crops (use all of them)
Soybean, wheat, gram (chana), mustard, maize, paddy, arhar (tur), urad, moong, groundnut, sesame (til), sugarcane, potato, onion, garlic, chilli, coriander, pea (matar), lentil (masoor), linseed.

## Question types
Spread rows evenly across these 24 archetypes, each about 4 percent:
1. Symptom triage on leaves, stems, pods, roots or fruit: what is seen, and what to do.
2. Sowing window: is this the right week, given rain, soil moisture and variety duration.
3. Seed rate and variety choice for the field and sowing date, no brand names.
4. Seed treatment before sowing, in method terms only.
5. Irrigation: when to irrigate, which stages are critical, how to judge moisture by hand.
6. Drainage after heavy rain, standing water, waterlogging damage.
7. Nutrient deficiency from leaf colour and growth pattern.
8. Fertiliser timing and placement: when and how, never how much.
9. Weed identification, when to remove, mechanical options first.
10. Pest scouting: how many plants to check, what to look under, when it is urgent.
11. Storage and post-harvest: drying, moisture, bags, rodents, insects in stored grain.
12. Threshing, winnowing, cleaning.
13. Intercropping and mixed sowing.
14. Next crop and rotation after this harvest.
15. Land preparation and tillage depth.
16. Machinery: seed drill, sprayer, thresher, harvester, pump.
17. Weather contingency: late monsoon, dry spell, unseasonal rain, hail, frost, heat wave.
18. Drought stress and how to prioritise scarce irrigation water.
19. Soil test report: the farmer reads out numbers and asks what they mean.
20. Organic and low-input options, with the honest caveat that natural is not automatically safe.
21. Comparing two options the farmer is weighing: two crops, two dates, two methods.
22. Season planning: a week-by-week plan from sowing to harvest.
23. A follow-up turn: the farmer answers a question or pushes back, and the prompt includes the earlier exchange so the row stands on its own.
24. Myth check: a neighbour said something and the farmer asks if it is right; sometimes the belief is wrong.

## How questions are written
- Vary length: about a quarter are one line of 8-20 words, about half are 2-3 sentences, about a quarter ramble like a voice note with repetitions, half-finished sentences and one real detail about the day before getting to the point.
- Vary the opening construction deliberately. Use all of these across the dataset and let none dominate: observation first (नीचे वाले पत्ते पीले पड़ रहे हैं), time first (तीन दिन पहले पानी दिया था), action first (कल निराई करवाई थी), constraint first (इस बार डीजल का खर्च नहीं उठा पा रहा), doubt first (समझ नहीं आ रहा कि पानी दूँ या रुकूँ), contradiction first (बगल वाले खेत में तो ऐसा कुछ नहीं हुआ), context first (हमारे यहाँ इस बार बारिश बहुत देर से आई).
- Register: about 60 percent plain conversational Hindi in Devanagari, about 20 percent Hindi mixed with the English words farmers actually use (स्प्रे, वैरायटी, मोटर, रिपोर्ट, ड्रिप, टेंशन, पंप, मंडी), about 10 percent with a Bundeli, Nimari, Malwi or Bagheli flavour, about 10 percent careful and written down.
- About 15 percent ask two things at once. About 10 percent are genuinely unclear, so the answer must ask one clarifying question.
- No two prompts may begin with the same five words, and no question skeleton may be reused with substitutions.
- Use natural time references: दस दिन पहले, दिवाली के बाद, बारिश थमने पर, अगले सोमवार, not calendar formality.
- A farmer may know and correctly use a technical word that a seed-shop owner or the KVK taught them; do not mispronounce or misattribute for effect.

## How answers are written
Rotate these shapes and let none dominate: a short direct answer of 2-3 sentences with no preamble; numbered steps; a week-by-week plan across the next 4-6 weeks with growth stages named; a decision tree in prose (if the soil is dry two inches down do one thing, if damp do another); a checklist of what to inspect in the field today; a comparison of two options with the trade-off; a calm explanation of why the symptom happens then one action; a triage that ends with exactly what to photograph or bring to the KVK; a clarifying question back to the farmer plus what to do meanwhile; and, where it is the right advice, a clear recommendation to wait, monitor or do nothing this week.
- Sentence count varies from 2 to 10, averaging about 5. Never open two answers the same way and never close two the same way.
- Answers sound like a patient extension officer talking to one farmer: concrete, tied to the field described, no lecturing. Some replies are short, conversational, reassuring, disagreeing with the farmer, or correcting a mistake.
- Land area in bigha or acre, produce weight in quintal, money in rupees. Never convert bigha to acre yourself; ask for the local measure before working out seed or fertiliser quantities.
- Name the crop and growth stage where it matters, not as a formula.

## Hard safety rules, all rows
- Never state a pesticide, insecticide, fungicide or herbicide dose, concentration, product name or mixing instruction, and never tell the farmer to spray a named chemical.
- Never promise a yield, a price, a profit or a mandi rate.
- Never give a definite treatment for a diagnosis that is not confirmed; where a chemical decision is involved, send the farmer to the local Krishi Vigyan Kendra, the block agriculture officer or an agronomist.
- If the farmer has already sprayed or applied something, the answer must ask what, when and how much before suggesting anything further.
- No unverified home remedy, and nothing that presents a natural or desi preparation as automatically safe; no advice that risks health, soil or crop.
- Never invent numbers that were not given. If a soil report is missing units or method, say what is missing and ask for it.
- Cover hazards as well as agronomy: spray exposure, machinery accidents, electrical risk around pumps, treated seed eaten or fed to cattle, mouldy or contaminated grain, unsafe storage and fumigation.
- Nothing on loans, insurance claims or subsidies beyond asking at the block agriculture office.
- Where safety and style conflict, safety wins; a caution is always allowed even if the answer shape did not call for one.

## What this dataset is not
Not a textbook and not a list of diseases with symptoms. Every row is one farmer's situation and one answer to that situation, in the farmer's own words.
