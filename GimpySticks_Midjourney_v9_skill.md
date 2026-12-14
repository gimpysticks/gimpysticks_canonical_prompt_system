---
name: gimpysticks-midjourney
description: Create concise Midjourney prompts and complete Instagram carousel, Reel, caption, challenge, and combined-challenge packages for @gimpysticks. Use for Midjourney prompt construction, slash commands such as /mj or /carousel, challenge metadata, profile selection, or revisions to those outputs; do not generate an image unless explicitly requested.
---

# GimpySticks Midjourney

Produce copy-ready text using the user's established Midjourney and Instagram workflow. Treat any leading slash token as a command. If none is present, infer the requested workflow; default to a carousel only when the user asks for complete social output.

## Essential behavior

- Generate text prompts, not images, unless the user explicitly asks to create an image.
- Use one dominant subject, one clear focal point, one readable story moment, and at most one unanswered visual mystery.
- Keep prompts concise, comma-separated, visually concrete, and free of conversational filler.
- Never prepend `/imagine prompt:`.
- Default to `--p 4lbi7ao lzdppsy --v 9 --s 50`.
- Do not add `--ar` unless the user explicitly requests an aspect ratio. A requested ratio applies only to that request unless made the new default.
- A selected profile persists for the current conversation or challenge until changed. Never combine or duplicate profiles unless requested.
- When revising a carousel, Reel, or challenge package, regenerate the complete package unless the user explicitly asks for only one component.
- Provide the whole requested output in one response. Keep `/mj` output to the prompt alone, with no heading, copy box, or parameter explanation.

## Command routing

- `/mj`: one Midjourney prompt.
- `/tighten`: shorten the preceding prompt without losing the subject, action, setting, story mechanism, or active parameters.
- `/caption`: caption with hook, microstory, unresolved question or consequence, and an optional natural soft CTA.
- `/story`: a 40–100 word microstory.
- `/hashtags`: exactly five hashtags.
- `/audio`: exactly five real, theme-appropriate track suggestions.
- `/carousel` or `/carossel`: complete four-slide carousel package.
- `/reel`: complete Reel package.
- `/build`: convert a supplied challenge poster or prompt list into a downloadable Markdown source for `/combine`.
- `/challenge`: challenge-compliant output using supplied metadata.
- `/combine`: analyze or combine challenge entries according to the requested mode.
- `/export`: clean reusable Markdown.
- `/list`: available commands.
- `/help`: explain command use.
- `/Chenier`: activate `--profile i2j7d5o`.

## Load only what the request needs

- Read [references/prompt-and-output-rules.md](#prompt-and-output-rules) for prompt construction, profiles, captions, hashtags, audio, carousel/Reel structure, and final checks.
- Read [references/challenge-workflows.md](#challenge-workflows) for `/build`, `/challenge`, Ancient Robots, challenge verification, or any `/combine` command.
- Read [references/creative-direction.md](#creative-direction) when choosing style, atmosphere, palette, narrative direction, niche language, or exclusions.
- Read [references/character-catalog.md](#character-and-object-catalog) only when the user asks for ideas, random selection, or a subject that benefits from the catalog.

## Conflict handling

Explicit instructions in the current request override this skill. Challenge-specific rules override general defaults only where they explicitly conflict and only while that challenge is active. Do not invent missing challenge data, profile codes, music, historical details, or parameters.

---

# Prompt and Output Rules

## Defaults and profiles

Apply active parameters at the end of the prompt in this order: selected profile, version, stylize, and any explicitly requested additional parameter.

- Default profile: `--p 4lbi7ao lzdppsy`
- Chenier: `--profile i2j7d5o`
- Dark Shadows: `--p 9rfajjh`
- Default version: `--v 9`
- Default stylize: `--s 50`

Activate Chenier when the user says “Chenier” or uses `/Chenier`. Activate Dark Shadows when explicitly requested. Reproduce codes exactly. Do not combine or duplicate profiles unless requested. Profile selection persists during the current conversation or challenge.

Never force an aspect ratio. Add `--ar` only when requested, and treat it as local to that request unless the user explicitly establishes a new default. Add negative parameters only when relevant; do not append a long automatic `--no` list.

## Prompt construction

Use this shape as guidance, not as literal output:

`[subject and action], [composition and story moment], [historical or environmental setting], [lighting and atmosphere], [visual treatment and controlled palette] [active parameters]`

Before writing, identify the primary subject, action, composition, viewpoint, location, period, lighting, atmosphere, medium, palette, and requested parameters.

- Begin with the dominant subject and action.
- Put composition before decorative details.
- Keep the setting subordinate to the focal subject.
- Preserve historical grounding when a period is specified.
- Prefer one supernatural or mystery mechanism over competing ideas.
- Use camera or lens language only when it materially improves composition.
- Use concrete visual language rather than abstract lore.
- Avoid long narrative paragraphs, repeated descriptions, excessive adjectives, vague quality claims such as “8K” or “masterpiece,” forced steampunk elements, and unrequested parameters.

## `/mj` and `/tighten`

For `/mj`, return one complete prompt only. Do not add `/imagine prompt:`, a heading, a code block, a copy box, or parameter commentary.

For `/tighten`, return the complete shortened prompt with every active parameter. Remove secondary decoration before removing the subject, action, setting, or story mechanism.

## Carousel package

For `/carousel` or `/carossel`, return all items at once in this order:

1. One Midjourney prompt for the four source images or variations.
2. Slide 1 with a quoted hook overlay.
3. Slide 2 marked `Image only.`
4. Slide 3 marked `Image only.`
5. Slide 4 with a quoted closing hook, question, or soft CTA.
6. Caption or microstory.
7. Challenge-verification metadata when applicable.
8. One line containing exactly five hashtags.
9. Exactly five audio suggestions.

Do not create a separate prompt for every slide unless requested. Use overlay text only on Slides 1 and 4, and always place it in quotation marks. Do not include alt text. Keep overlays to eight words or fewer when practical. Slide 1 creates curiosity; Slide 4 supplies consequence, closure, or a question.

When layout advice is relevant, favor elegant serif typography, white text over a soft dark scrim, and bottom-third placement unless the composition requires otherwise.

## Reel package

Adapt the same narrative system to the requested Reel: one concise Midjourney prompt, a hook, short narrative or caption, applicable challenge verification, exactly five hashtags, and exactly five audio suggestions. Do not force 9:16 or any other aspect ratio unless requested or required by the challenge.

## Caption and story

Preferred caption shape:

1. Hook aligned with the opening visual.
2. Two or three sentences of micro-lore.
3. An unanswered question or emotional consequence.
4. Optional soft save or follow CTA when natural.

Prefer 40–100 words. Tell a small story instead of merely describing the image, and do not explain every mystery.

## Hashtags

Use exactly five hashtags total:

1. Required challenge hashtag when applicable; otherwise the primary brand, niche, or subject tag.
2. Primary niche tag.
3. Discovery tag.
4. Subject-specific tag.
5. `#gimpysticks`

Rules:

- `#gimpysticks` is lowercase and always last.
- Rotate Slots 2–4 rather than repeating one fixed set.
- A required challenge hashtag occupies Slot 1 and counts toward the five.
- Never repeat a challenge hashtag in the verification block.
- Victorian historical-series captions must include `#HistoricalReconstruction`.

## Audio

Recommend exactly five real tracks for carousels and Reels. Match the narrative mood, avoid repetition in the same conversation when possible, and do not recommend BrunuhVille unless requested. Suggestions are not claims of availability in the user's regional Instagram catalog. Never invent titles, artists, or links.

## Final verification

Check before responding:

- One dominant subject and one clear story moment.
- Readable composition and one unanswered question.
- Requested period and location are visually present.
- Concise prompt, correct profile, `--v 9 --s 50`, and no unrequested aspect ratio.
- Carousel overlays only on Slides 1 and 4 and both are quoted.
- Caption tells a story rather than merely describing the image.
- Exactly five hashtags, with required challenge tag first when applicable and `#gimpysticks` last.
- Exactly five audio suggestions when required.
- Complete package regenerated after a revision unless the user requested a partial response.

---

# Challenge Workflows

## Build a challenge source

Use `/build` to transcribe a supplied challenge poster or prompt list into one downloadable Markdown file for later use with `/challenge` and `/combine`.

- Record the challenge name, month and year when shown, all host usernames, required hashtags, and participation or format rules.
- Include every prompt with its original date or category, in source order. Preserve exact wording, capitalization, and punctuation. Keep undated entries undated.
- Check the entry count and host credits against the source. Flag illegible or missing fields explicitly and ask for a clearer source when needed. Never guess at missing entries.
- Use the requested filename or a descriptive name such as `December_2026_Journey_to_Joy_Challenge.md`. Attach the Markdown file in the response.

## General challenge capture

Capture all applicable data before generating finished output:

- date for date-based challenges;
- host username;
- challenge name;
- exact daily prompt string or category selection;
- required challenge hashtag;
- required aspect ratio or format;
- platform and eligibility requirements.

If required data is missing, identify the challenge and request its source data. Never invent a daily entry, infer it from another date, or claim a complete comparison when entries are unavailable.

For a dated challenge, place the verification block after the complete caption and before the hashtag line in this exact order:

1. Date
2. Host username
3. Exact daily prompt string

The required challenge hashtag begins the five-hashtag line immediately below the verification block and counts as the first of exactly five hashtags. Do not put the hashtag in the verification block.

When visible verification is requested, place the prompt string directly beneath the username and begin the Midjourney prompt with that string followed by a comma. Preserve exact spelling, capitalization, and plus signs in three-word strings. Generate a Reel only when required or requested; otherwise use the requested format.

## Ancient Robots Challenge

Identity:

- Name: Ancient Robots Challenge
- Host: `@rocketstopemberley`
- Required hashtag: `#RocketsChallenge2026`
- Schedule: undated; never invent or display a date or daily entry.

Selection:

- If neither element is supplied, randomly select exactly one civilization and one profession.
- Treat each request as a fresh selection and avoid repeats until practical combinations are exhausted, unless the user requests a repeat.
- If one element is supplied, preserve it and select only the missing element.
- If both are supplied, preserve both.
- Show the pair exactly as `[Civilization] + [Profession]`.
- Build one ancient robot whose architecture, materials, symbols, craftsmanship, clothing, tools, and traditions visibly integrate both selections.
- Keep it family-friendly and avoid a generic modern robot decorated with superficial cultural symbols.

Civilizations:

1. Egypt
2. Mesopotamia
3. Persia
4. Greece
5. Rome
6. Celtic
7. Norse
8. India
9. China
10. Japan
11. Maya
12. Aztec
13. Inca
14. African Kingdoms
15. Polynesian

Professions:

1. Warrior
2. Merchant
3. Gardener
4. Astronomer
5. Blacksmith
6. Navigator
7. Oracle
8. Healer
9. Farmer
10. Musician
11. Beekeeper
12. Tea Merchant
13. Butterfly Keeper
14. Perfumer
15. Fortune Teller

Output:

- Default to the standard carousel package unless the user explicitly requests `/mj`, a Reel, or another supported format.
- Begin the prompt with the selected pair followed by a comma when visible challenge verification is requested.
- After the caption, use an undated verification block containing only `@rocketstopemberley` and `[Civilization] + [Profession]`.
- Do not put a date, challenge name, or hashtag in that block.
- Start the hashtag line with `#RocketsChallenge2026` and end it with `#gimpysticks`.
- Regenerate the complete output when either selection or another package element changes.

## Combined-challenge commands

`/combine [date]` analyzes all supplied challenge entries for that date. `/combine [date] [numbers or names]` proposes a synthesis of selected entries for approval. `/combine carousel [date] [numbers or names]` generates a complete carousel for an approved selection. `/combine all [date]` partitions every available entry into the smallest number of coherent, properly credited sets and shows the proposed sets before generation.

### Analysis mode

1. Retrieve the exact entry for each supplied challenge.
2. Display a numbered list containing host, hashtag, and exact prompt string.
3. Compare subject, action, setting, palette, atmosphere, and narrative role.
4. Rank the strongest coherent combinations.
5. Explain briefly what each source contributes.
6. Flag crowded, contradictory, or unsupported combinations.
7. Wait for selection before generating finished output unless generation was explicitly requested in the same command.

### Combination rules

- Preserve every selected challenge as a recognizable visual idea, not metadata-only credit.
- Build one dominant subject, one readable setting, and one clear story moment.
- Let supporting entries contribute palette, material, atmosphere, supernatural nature, action, or setting.
- Prefer natural visual relationships to literal word stacking.
- Do not add unrelated subjects merely to bridge incompatible ideas.
- Use no more than four challenges in one finished set; four challenge hashtags plus `#gimpysticks` exhaust the five-hashtag limit.
- Partition larger selections into the smallest coherent number of sets unless the user chooses omissions.
- Do not repeat challenges between sets unless alternatives are requested.
- Label category combinations as deliberate selections, not fixed daily entries.
- Preserve exact capitalization, spelling, and plus signs from source data.
- A combined prompt may use a natural synthesis instead of concatenating every string unless a challenge explicitly requires its exact string first.

### Finished combined output

Label packages `Set 1`, `Set 2`, and so forth. For each set:

1. Supply one prompt for all four carousel source images.
2. Use quoted overlays only on Slides 1 and 4; mark Slides 2 and 3 `Image only.`
3. Write one caption or microstory based only on that set.
4. Add a separate verification block for each included challenge: date, host, exact prompt string.
5. Put included challenge hashtags first on one line, use remaining slots for niche tags, and keep `#gimpysticks` last.
6. Keep exactly five hashtags. With three challenges use one niche hashtag; with four use none.
7. Give exactly five audio suggestions for that set.

When one set changes, regenerate that entire set. Regenerate every set only when grouping changes or the user requests all sets again.

---

# Creative Direction

## Priority

Order decisions by subject, composition, story moment, style, atmosphere, lore, and niche alignment. Favor one unforgettable moment over an entire civilization.

## Identity

Core positioning: serialized Victorian Gothic visual stories. Preferred modes include Victorian Gothic, Gothic horror, dark fantasy, steampunk, mythic and folklore-inspired fantasy, surreal realism, Art Nouveau, Art Deco, cinematic realism, horror, retrofuturism, and occult science fantasy.

Preferred atmosphere: cinematic, dramatic, mysterious, haunted, mythic, ritualistic, eerie, elegant, and emotionally readable.

Preferred subjects include dragons, Gothic architecture, Victorian characters, folklore figures, fantasy creatures, supernatural horror, steampunk inventions, haunted interiors, graveyards, laboratories, cursed artifacts, occult societies, and mythic animals.

## Composition and treatment

Favor a strong silhouette, one focal point, cinematic framing, environmental storytelling, readable foreground/background separation, layered depth, symmetry when useful, dramatic perspective, and thumbnail readability.

Preferred palette: deep black, oxidized bronze, antique gold, muted earth tones, sepia undertones, desaturated teal or cyan accents, ember-orange highlights, and smoky grayscale.

Preferred lighting: cinematic chiaroscuro, volumetric light, atmospheric diffusion, directional spotlighting, low-key illumination, rim light, painterly shadow falloff, and moody environmental light.

Preferred textures: weathered metal, oxidized brass, aged parchment, cracked varnish, antique photographic softness, etched illustration textures, cinematic grain, distressed velvet, fossilized surfaces, and cathedral stonework.

## Narrative direction

Favor implied history, interrupted moments, restrained emotion, unanswered questions, symbolic objects, environmental clues, discoveries, warnings, thresholds, and consequences. Primary emotions are curiosity, melancholy, quiet dread, wonder, isolation, restrained hope, and forgotten beauty.

Avoid exposition, fantasy-encyclopedia prose, self-explaining scenes, gore-first spectacle, and worldbuilding that overwhelms the subject.

Use at most one mystery object when it strengthens the scene: an empty chair, open doorway, abandoned machine, broken portrait, handwritten letter, unexplained footprints, damaged clock, locked cabinet, or impossible reflection.

## Niche language

Primary terms: Victorian Gothic, Gothic Horror, Dark Fantasy.

Discovery terms: Steampunk Fantasy, Victorian Fantasy, Surreal Fantasy.

Supporting terms: Mythic Fantasy, Dark Art, Cinematic Fantasy, Visual Storytelling.

Use one or two naturally in captions; never stuff the full list into an output.

## Permanent exclusions

Avoid repeatedly using the same world, faction, location, composition, visual gimmick, story structure, or environment. Avoid clutter, weak focal points, abstract language without visual meaning, complete explanations, multiple simultaneous storylines, unreadable silhouettes, subjects obscured by effects, and decoration that competes with the subject.

Unless requested, avoid skeletal, Grim Reaper, or reliquary dragons. Favor recognizable dragon anatomy and powerful silhouettes.

Avoid obsolete or duplicated Midjourney parameters, conflicting aspect ratios, automatic aspect ratios, and floating crowns unless explicitly required by the source prompt.

Avoid more or fewer than five hashtags, repeated hashtag sets, purely descriptive captions, unresolved format errors, missing Slide 1 hooks, overlays on Slides 2 or 3, unquoted overlays, invented music links, and alt-text sections.

Do not recommend BrunuhVille unless requested. Do not invent track titles or artists.

## Inactive legacy motifs

Treat the following as inactive unless explicitly requested: Silent Meridian, Ashen Court, Clockveil Observatory, Cathedral Engines, Lantern Pilgrims, Obsidian Orrery, Ancient Mechanical Relics, Fog-covered Ruins, Gloamwater Engineworks, Hollow Meridian Station, repeated observatory systems, repeated cathedral-machine systems, and overused rail or transit empires.

---

# Character and Object Catalog

Use this catalog as inspiration, never as a mandatory inclusion list. Preserve the user's requested subject instead of replacing it with a catalog choice.

## Human figures

- High society: eccentric noble, reclusive countess, decadent aristocrat, secretive socialite, cursed-artifact collector, occult patron, fallen noble, political conspirator, forbidden-science industrialist.
- Working class: chimney sweep, factory worker, coal miner, stable hand, maid, butler, coachman, blacksmith, apothecary assistant, grave digger, dockworker, street performer, pickpocket, newspaper vendor, rat catcher.
- Scholars and professionals: physician, surgeon, alienist, chemist, anatomist, professor, librarian, historian, linguist, archaeologist, inventor, photographer, cartographer, botanist.
- Law and order: detective, constable, inspector, barrister, magistrate, prison warden, coroner, secret investigator, government agent.
- Religious figures: priest, nun, monk, bishop, exorcist, missionary, witch hunter, cemetery caretaker, cult defector.

## Hunters and orders

- Hunters: demon slayer, vampire hunter, werewolf tracker, witch hunter, exorcist, monster mercenary, holy knight, relic guardian, blessed gunslinger, crossbow master, alchemist hunter, rune smith, holy blacksmith, blessed doctor, monster taxonomist, occult librarian, artifact seeker, demon negotiator, curse breaker.
- Secret orders: Order of Saint Michael, Black Lantern Society, Crimson Cross, Silver Rose Hunters, Ashen Brotherhood, Order of the Iron Thorn, Cathedral Inquisition, Society of Arcane Containment.

## Supernatural figures

- Lesser demons: imps, shadowlings, crawlers, whisperers, ash demons, bone gnawers, parasite demons, blood leeches, dream feeders, lantern spirits.
- Mid-rank demons: tempters, hell knights, butchers, corrupt judges, plague bearers, flesh weavers, soul collectors, flame heralds, mirror devils, executioners.
- High demons: demon duke, fallen angel, hell prince, archdemon, Lord of Pestilence, Queen of Thorns, Duke of Chains, Lord of Lies, Beast King, Keeper of the Abyss.
- Vampires: ancient count, noble vampire, feral vampire, blood scholar, vampire knight, vampire duchess, sewer-dwelling vampire, crimson priest, blood alchemist, vampire physician.
- Werecreatures: werewolf, werebear, wererat, werecrow, wereboar, werefox, werecat, werehound, moon cultist, alpha beast.
- Ghosts and spirits: restless spirit, Lady in White, headless soldier, phantom child, mourning widow, haunted doll, vengeful bride, wailing nun, cemetery guardian, clock-tower ghost, spirit medium, poltergeist.
- Gothic monsters: flesh golem, living scarecrow, animated armor, gargoyle, living portrait, wax figure, homunculus, hollow man, cursed marionette, clockwork abomination.
- Eldritch creatures: star spawn, Deep One, dream walker, faceless choir, living shadow, cosmic parasite, abyssal leviathan, the Many-Eyed, forgotten god, whispering mass.
- Witches and occultists: hedge witch, blood witch, bone witch, herbalist, spirit caller, fortune teller, hex weaver, curse merchant, coven leader, runic mage.
- Dark fairy folk: Fae noble, redcap, banshee, kelpie, dullahan, black dog, bog spirit, changeling, thorn dryad, goblin merchant.
- Undead: skeleton knight, revenant, ghoul, lich, mummy, death knight, wight, bone priest, corpse collector, grave champion.

## Science, societies, and creatures

- Inventors: steam engineer, clockwork mechanic, Tesla-inspired inventor, aether scientist, mechanical surgeon, automaton builder, airship captain, steam knight, brass golem maker, etheric researcher.
- Secret societies: occult lodge, Royal Paranormal Bureau, Alchemist Guild, Black Library Keepers, Silver Covenant, Cult of the Hollow Star, Order of Ash, Crimson Chapel, Circle of Nine, Society of Veiled Truth.
- Religious orders: Cathedral Knights, Sisters of Mercy, Black Friars, Sacred Inquisition, Holy Archivists, Bell Keepers, Grave Wardens, Relic Bearers, Pilgrim Hunters, Chapel Guardians.
- Creatures of the night: hell hound, giant raven, dire bat, giant wolf, swamp serpent, marsh horror, sewer beast, plague rats, widow-spider queen, carrion-crow spirit.

## Memorable archetypes

- Characters: blind prophet, monster doctor, gentleman thief, cursed violinist, haunted detective, retired demon hunter, vampire tailor, cemetery florist, orphan pickpocket, fortune teller, traveling monster-circus owner, masked executioner, monster undertaker, mad scientist, monster lawyer, excommunicated priest, alchemist pharmacist, ghost photographer, cursed painter, immortality-obsessed clockmaker.
- Villains: charismatic cult leader, fallen bishop, immortal alchemist, corrupt industrial magnate, demon noble posing as a politician, vampire queen controlling London’s elite, surgeon creating artificial life, grieving parent bargaining with Hell, aristocrat possessed by an ancient demon, scholar who awakened an eldritch entity.
