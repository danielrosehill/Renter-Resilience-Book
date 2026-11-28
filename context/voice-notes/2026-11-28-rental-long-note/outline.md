# Outline: long voice note, 2026-11-28, Jerusalem (about 98 min)

Source: /tmp/vnk/long-note/asr/transcript-timed.txt (AssemblyAI, 5,878 s of timestamps). Timestamps are mm:ss. Quotes are verbatim from the ASR, so they may contain ASR errors. Inferences are marked "(inference)".

## Topic map

| Start | End | Topic |
|---|---|---|
| 00:00 | 00:58 | Intro: date, location (looking at the Knesset), wife Hannah and son Ezra, names OK in public (aside to Claude) |
| 00:58 | 02:26 | Two years ago (Thanksgiving, Hannah in the US) he discovered Whisper. Now fine-tuning Parakeet for code-switching, 100+ hours of recorded notes, a reading-based training-data app (Ben Gurion history) |
| 02:26 | 04:13 | Skills, plugins, MCPs. Builds a skill for each recurring task (e.g. post-office booking, wrapped in an "Israel Post Skills" plugin) |
| 04:13 | 07:39 | Why voice: ASR crossed the "fixing dictation costs less than recording" threshold. Long context-seeding prompts. Advice to a friend on a therapy bot: context, data sovereignty |
| 07:39 | 10:07 | "Voice to action" as the second phase after ASR. Voicenotes.com. Classifier into about 10 categories, then orchestrator and subagent actuators |
| 10:07 | 12:08 | Aside: just waking up, out with a friend last night. This long note is intentionally public as realistic training material (disfluencies, false starts) |
| 12:08 | 12:47 | Text transformations (post-processing prompts) and turning the important ones into skills |
| 12:47 | 13:55 | Purpose of the recording: voice note to book. Personal facts: age 37, wife close in age, Ezra 16 months |
| 13:55 | 15:59 | Moved to Israel 2015 from Cork, met Hannah (from Dallas) soon after. Renting 10+ years. How to reconcile with renting indefinitely. The Knesset view and civic-mindedness |
| 15:59 | 24:39 | The leak story at the last apartment and the retaliatory lease end (Jan) |
| 24:39 | 29:35 | Income loss, house hunt, agents' VAT fee, AI-generated listing photos, "the law is useless" |
| 29:35 | 31:35 | Self-move in summer heat, financial strain, burnout |
| 31:35 | 34:49 | Previous move (landlord gifted flat to daughter), the 10,000 shekel move, municipality caseworker's skepticism |
| 34:49 | 36:29 | Worst experience: first summer in Israel, toilet removed, sewage flooding, lost deposit |
| 36:29 | 40:17 | Current flat: internet trouble, home office shared with nursery, construction noise and bars, exit plan with Claude, no rental reform in elections |
| 40:17 | 45:20 | Why record his story, renters' organisation, daily life in the current flat, moving admin (va'ad bayit, arnona, utilities), cost of unfurnished flats |
| 45:20 | 48:48 | Sir Ronald Cohen, loss of faith that work pays, "Svalbard" |
| 48:48 | 52:32 | Micro-costs of each move (Ethernet, baby-proofing, cameras, Home Assistant, DIY electrics), business impact, "ratcheting effect", not feeling home |
| 52:32 | 55:26 | Pivot to the resilience idea. ChatGPT query on proper storage leads to Euroboxes. Boxes used as move containers |
| 55:26 | 59:42 | "Posture" of readiness. Inventory system (HomeBox fork), decluttering with Claude, Ziploc bags |
| 59:42 | 66:15 | Aesthetics vs industrial storage, platform trucks, tilt/picking bins, the plan to get everything onto the Eurobox standard, Hannah's colour idea |
| 66:15 | 67:13 | Next-move runbook: pallet-sized units, "military operation" |
| 67:13 | 72:33 | Network and tech documentation: home server, OPNsense, switches, photos and a PDF made with Claude. Podcast episode on diplomats, military and roadies |
| 72:33 | 77:05 | Inventory-system lessons (labels, TZe printer, NFC and QR). The goal: a "readiness practice", with periodic run-throughs. Mental simulation with Claude |
| 77:05 | 82:22 | Book concept stated explicitly: "location resilient without becoming a minimalist". London minimalism story |
| 82:22 | 91:27 | Euroboxes as heroes of the move. Dollies, lifts, movers vs self-move, home office first, internet installer visits, wheels, ratchet straps |
| 91:27 | 94:45 | Uline catalog, industrial products, the Israeli equivalent of Grainger doesn't exist, prices |
| 94:45 | 98:00 | Closing: lobbying for tenants' rights, generational gap, failed broker-fee law, rental as the biggest negative of his life as an oleh, "over and out" |

## The book

### Decided or stated as the target output
- 77:05, "the target outputs for me are the guide. ... The guide meaning a book." The point of the recording is "voice note to blog post, sorry, voice note to book, and maybe some other outputs as well" (12:47). It is not clear whether he settled on a single book or several outputs.
- Working title: none stated. Closest phrases are "location resilient without becoming a minimalist" (78:51), "book about preparedness" (94:58), and "the guide" (77:05).
- Thesis and framing, 77:05-78:51: take "this shitty rental market and treat it like the shitty beast that it is. Meaning it's gonna crush people and treat us like subhumans." The response is to "stand up the most crazy efficient logistics operation inside a private home that can give us the kind of flexibility that you'd only previously associate with professional logisticians or forward deployed IT teams."
- Contents he lists, 77:36-78:51:
  - Your belongings in order, "you know where everything is".
  - A plan for move-out day.
  - Being ready "when it's going to happen".
  - Money saved for the move.
  - Knowing what vans are available from which companies, what your licence covers, and the maximum weight.
- The "tale of woe" is "the color to it" (77:05), meaning his story is the narrative backbone or jumping-off point ("let's use this as the jumping off point", 78:51).
- Broader than renting, 78:51: "I kind of actually don't even like thinking of this as just a rental, rental bound thing. It's more like how can you be location resilient without becoming a minimalist?" The stated reasons are that even owners can default on a mortgage or relocate internationally.
- Middle path, 80:28: "don't go to either extreme". Own little without being forced into an unrealistically small number of possessions. Counter-examples are his 20s minimalism in London (one frying pan, "under 100 things") and his mother's remark about the tripod. See also 81:56: "prepared and resilient and flexible and ready to go without having to confine yourself to an unrealistically small amount of possessions".
- Audience: not stated directly. Implied audience is renters, especially in Israel, and families with lots of possessions ("a family just has a lot of possessions", 81:56). Also implied is anyone who wants location resilience, including owners (78:51). (Inference)
- Tone: candid, raw, with grievance and humour. The note itself says it "ends on an unoptimistic note" (97:58). He wants to draw "some kind of a positive from this experience" (30:08, said as "I want to get to that part later").
- Mental-health angle, 61:04: the project is "as much a practical project as it is a mental health project". The pain is "the lack of control, the lack of agency and the dread of I'm stuck here". The goal is a "runbook" so that being told "you have a month left on the contract" does not bring "that stomach turning feeling" (61:49-62:14).
- Book-relevant practices and chapters implicit in the note (inference from the content, not his chapter list):
  - Euroboxes (60x40, 23 cm tall, 34x40 half boxes, 60 cm deep shelving) as the standard modular unit: interlocking, stackable, standard dimension (65:34).
  - Inventory system: HomeBox fork, stickers for boxes and for assets, TZe label printer, QR and NFC (56:54, 72:33). Only key things need labelling (73:44).
  - Ziploc bags for sub-grouping (58:33).
  - Moving equipment: a platform truck, with wheels as key, pneumatic or big casters, non-folding, check the weight rating. Ratchet straps (89:42-91:27).
  - The next-move runbook: pallets, wrapping, layout planned beforehand (66:15-66:43).
  - Network documentation: photos, port labels, one PDF (69:32-71:48).
  - Home office first on moving day (86:38).
  - Periodic run-throughs: duplicates, items to sell or discard, network documented, runbook current (74:38).
  - Mental simulation or "steel man" of moving day with Claude (76:05).
  - Know your van options, licence and weight limits (77:36).
  - Aesthetic compromise: design living areas nicely, industrial storage hidden (59:19-59:42).
- Content to incorporate: the note's long grievance section is the "colour" (77:05). The note also contains a lobbying thread (see below).
- Format and publishing: no explicit format (print, e-book, site) is mentioned. The only publishing statement is that the transcript is open-sourced (see below). Voice note to blog post, and "maybe some other outputs" (12:47).
- What makes it different (his claim): professional logistics and military or IT-deployment discipline applied to a private home (77:36). Inspired by Uline and industrial catalogues (91:54-92:47). The Israeli market lacks a Grainger equivalent (93:33). He also draws on the podcast episode about diplomats, military and roadies (67:29-68:34).

### Floated, not decided
- Lobbying: "I keep thinking there needs to be lobby about this in Israel for tenants rights people in parliament" (94:58). Earlier: "there needs to be lobby about this" (28:31); "the movement to reform will need to come from organization among renters" (40:17). He says collecting renters' stories "would not be hard to collect" for anyone motivated (40:17).
- A coloured, non-blue Eurobox, via custom HDPE manufacture, which he says is not realistic at his order size (63:38-64:55). This is Hannah's idea, not the book.
- Mental simulation with Claude, "maybe one way" (76:05).
- Asking Claude "tomorrow" for an exit plan and runbook (61:04). Earlier he had already asked Claude for an "exit plan" (38:10).

## The rental situation

### Background
- 00:00-00:58, 13:34: Recorded 2026-11-28 in Jerusalem city centre with a view of the Knesset. Hannah and Ezra are in the US ("they're in the US", 00:58). Hannah is due back "this time next week" (74:13).
- 13:34: He is 37. Hannah is close in age. Ezra is 16 months. He moved to Israel in 2015 from Cork, Ireland. Hannah grew up in Dallas and is an architect (59:19). They met "fairly soon after I arrived" in 2015. He has rented in Israel for more than 10 years.
- 44:08, 50:04: Both are self-employed. His structure is "Osek Mershe" (said "Osek Mershah"). Hannah is a business owner. They are a "two person company". He works in AI and tech, with clients mostly in Tel Aviv (25:26).
- 81:24: he has no relatives in Israel and visits abroad often. 29:35: their parents do not live in Israel.

### Timeline, most recent first
1. Current apartment (Jerusalem centre, Knesset view). They moved in summer 2026 and had not planned it: "we planned that our last apartment would be our last rental" (15:34). Moved after the lease ended (see 3). The move was largely a self-move in mid-summer (29:35). Ezra was about 5 months old then, with no daycare yet. There is now daycare (50:04).
   - Problems: construction noise "from 7 in the morning ... to about 4", then bar noise from about 6 until the music stops about 1am (40:58). The agent had said "it's quiet, we've got great double glazed windows" (37:11). Dust and cigarette smoke on the balcony. The balcony is only usable on Shabbat (38:39).
   - Internet: the home office is shared with the nursery, in a safe room "where the Internet doesn't really get in" (36:29). The installer had to come out 3-4 times, each visit about two weeks apart, and it worked "a couple of weeks ago" (87:27-88:10).
   - No TV and no place to hang one yet (44:30). He did electrical runs himself because there was no money in the summer (49:47). Ethernet was run with adhesive clips because drilling is not allowed (49:00, 96:50).
   - The agent charged "one month VAT plus two" (38:10, said as "one month VAT plus two", probably a month plus VAT, see 27:29 and 37:11). The city is "challenging the bars and the Supreme Court" (38:29). He doubts anything will change.
   - He tells Claude to make "an exit plan" and a plan for "a normal, quality life" (38:10-38:39). He says he will "enjoy the mere dignity" of a quiet apartment until "tomorrow", which is the last quiet day before the workweek starts (40:58, because of Shabbat, inference).
   - The elevator is decent (88:10). A small 2-3 mm lip at a platform repeatedly stops the platform truck (89:09).
2. Previous apartment (Jerusalem, a roof-level old building, tiny lift, stairs, traffic noise): lived about two years, "three years if we had made it to the summer" (15:59). Leak in winter, roughly the winter before the recording (see 3). Ezra "a few months old", "born last summer", about 6 months (16:34). The inventory system was reset after moving out (56:54). Traffic junction noise: "you can hear the honking in the bedroom" (37:11). Cigarette smoke on the balcony (38:39).
3. Leak and lease end at the previous apartment (16:34-24:39):
   - Winter storm in Jerusalem. Water leaked into the bedroom. They went upstairs to the neighbours, in a roof apartment above (a "very nice couple"), who said it was not coming from their place (17:24).
   - Notified the landlord the same night, "several hours later" (17:24). The leak got worse, spread across the ceiling. He sent photos and used an app "Proof Mode" (said "Proof Mode", presumably ProofMode) to document daily (18:01).
   - After two weeks the landlord "gets in touch with the guy upstairs and kind of intimidates him", saying "you built your apartment illegally". The upstairs neighbour brought in "repellers" (probably rope-access or abseiling workers, said "repellers", see ASR errors), with no fix (18:10-18:49).
   - It straddled the start of the war with Iran (18:49). He has asthma. Mold formed. Water dripped on the bed. The couple moved to the couch, and Ezra was in the adjoining room (18:49-19:41).
   - The landlord finally came after about two weeks (19:41). He recorded the visit secretly on his phone ("I have this on tape", 20:08). The landlord said he would fix it immediately, but when asked where they should live he said "I can't tell you to keep living here. If you want to leave, find somewhere else to live" (20:32).
   - A lawyer later told them the landlord "owns lots of investment properties" (20:32).
   - They stayed with Hannah's relative, who has a safe room, during the Iran war (21:25). The old apartment had paint chipping onto belongings and two buckets to fill and empty ("unpaid work for the landlord", 22:02).
   - The day after the visit, the landlord emailed that he was "very disappointed by the condition of the apartment" and "decided to end your lease now" (22:02). He had said nothing about the condition during the visit. The tenants say they kept the apartment well and fixed things, sometimes at their own cost (22:02). He calls it "the craziest email".
   - Timing: "in January" (23:06). He says that in Israel "you do not need any reason to end a tenancy" and tenancies are typically one year (22:48).
   - The landlord never fixed the leak. The tenants repaired it themselves, and the landlord then said they could not repair it either (23:16). A chunk of the column by their bed was left exposed, with concrete hanging (23:38). The landlord said he would not pay "a shekel" (24:12).
   - Moisture-meter readings were 90-100% after the leak stopped. About three weeks of active water intrusion (24:12). Mold under the wall. They also had colds (24:12).
   - They consulted a lawyer (23:38). No outcome is stated.
   - No help from the Jerusalem municipality: they contacted "every single municipality office", and the answer was "silence" or skepticism. The caseworker said "you're exaggerating" about moving costs, then "God should help you" (32:47-33:40).
4. Previous-previous apartment (south Jerusalem): the landlord announced he would "gift the apartment" to his daughter, who "I think lived there for six months". He lives abroad and may own several apartments (31:35). He calls it a "retaliatory end of lease", though "we paid every single shekel due" (31:35). The move from south to central Jerusalem cost 10,000 shekels ("2, 3,000 dollars", 32:47). The mover said "please try to find a place to buy" (33:59). Chronology is ambiguous, because the "last move" quoted costs are discussed at 32:47 and 85:47. (Inference: the 10,000 shekel move was from the south Jerusalem place to the central-Jerusalem place that ended with the leak. This is not certain.)
5. First summer in Israel, 2015: a "shoebox in the city center". The landlord said neighbours reported a leak, and his repair person physically removed the toilet while Daniel was at work. The bathroom was rubble, wastewater came up, clothes were covered in sewer water and thrown out. A contractor told him to leave. He believes he "never got my deposit back" ("Deposit theft", 34:49-35:50). He made a video, and "Made it into a blog" (35:50, partly ambiguous).

### Money and costs
- Agent fees: "you have to pay them a month rent plus VAT", "a multi thousand dollar transaction", usually no receipt, although "the law says" tenants should not pay (27:29-28:31). If you refuse, the agent will not show the apartment.
- Move cost 10,000 shekels once (32:47). In the self-move, he moved "half or two thirds" of the contents himself and movers did the rest in "a couple of hours", "much cheaper". He estimates saving "like a thousand dollars" (85:47).
- Income hit: one main freelance contract ended when the client moved to a different country (24:39). Reduced income plus moving costs put him in "a very uncomfortable financial position" (29:35). He is "not bankrupt" (29:35). Parents may be asked for help with budget (27:01). The business is "starting to like, recover" (50:04).
- Arnona: Jerusalem requires paying for a full year regardless of renting, with no monthly instalments for renters (42:06). Also va'ad bayit (42:06).
- Utilities connection and disconnection are on the tenant (44:30).
- Unfurnished rental: oven, dishwasher and other appliances belong to the tenant (44:08).
- Eurobox spend: bought gradually for cash flow (64:55). Said to be "not the most financially prudent decision" at the time (54:13) but "worth every cent" (84:30).
- Saved deposit risk: he spent "frantically" cleaning the old place so the deposit would not be "stolen" (30:08). No outcome stated.

### Legal and market points he made
- Landlords can end a one-year tenancy without reason (22:48). Notice periods apply (44:30).
- Brokers' fee of one month plus VAT is "an illegal scheme" and the law "is useless" (27:29-28:31, 96:07).
- The rental law reform attempt "failed so gratuitously" and no one tried again (96:07). Rental is absent from election manifestos (39:48).
- Without an agent, almost nothing livable is available (27:29). Realtors now admit in fine print that listing images are AI-enhanced, and "one guy did a remote viewing" (27:01).
- Generational gap: older families bought cheaply and gift flats to relatives at marriage (95:26). Older people he meets "think renting is for poor people" (inference from 95:26-96:07).
- Rentals in Israel are typically unfurnished (44:08). Tenants cannot drill into walls (49:00).
- Municipality: "backwards in every respect I've seen", "building up and running it into the ground" (42:41). He is "not a Jerusalem fan" (25:26): religiosity "over the top and off putting" (25:26), clients are in Tel Aviv. Hannah is a fan of urbanism and walkability and has lived in Jerusalem a long time (25:26).
- House search: they widened the radius but stayed in Jerusalem because a move to another city on top of everything was "too much" (25:26). They saw "garbage by realtors who don't even pretend to care" (27:01).

### Lessons and opinions
- Cumulative effect, not one move: "the pattern of them" (28:31); "ratcheting effect" (50:54).
- Not feeling at home: "How can it feel like home when it's someone else's?" (51:39).
- Rental is "without any doubt the most negative determinant of my experience in Israel as an ole", more than the job market or cost of living, and it has pushed him to think about leaving "many times" (96:50).
- Time cost: "if I were to charge my consulting rate" for the hours, "I'd be a millionaire" (96:50).
- Investor landlords see the property as an asset and do not think about where the tenant lives (20:32).
- Moving "is not just let's get some moving boxes" (44:08). Setup after the move includes baby-proofing, cameras, Home Assistant, network (49:22-49:47).
- Lesson: work-first setup: the home office comes first (86:38). With a workspace, "I figure out the rest".
- Pay for movers for the bulk, do the home office yourself (86:16).
- Do not buy folding dollies. Pneumatic wheels. Weight rating. Ratchet straps (89:42-91:27).
- Feeling "trapped" is what makes him "cave" (38:10).
- Class and inequality awareness: "a pulverized member of the under society" (43:05).
- Work and meaning: the system makes you ask "what's the point?", "you begin googling living in Svalbard" (47:48). He says he does not actually think this, because he values work (47:13).
- Sir Ronald Cohen, whom he worked for for some years, understood "the fundamental contract is broken" but, in Daniel's view, has not felt the real-life consequences and his reforms are not radical enough (45:20-46:28).
- Health: asthma (18:49, 38:39). Back in "bits for like a month" after the self-move (30:08). Possible ADHD speculation (52:32).

## Other projects and plans

- Parakeet fine-tune for code-switching, 01:17: "currently working on a fine tune of Parakeet for code switching." Just past 100 hours of recorded voice notes that week. He has not typed on a keyboard for two years.
- Reading-based training-data app, 01:59: an app that makes reading training data "like just reading a book", currently reading about David Ben-Gurion. Accuracy is improving.
- Long note as training material, 10:21-12:08 and 76:29: public on purpose, with disfluencies, false starts, word repetition, pauses. He says reading these synthetically "just sounds wrong" (11:34-11:48, 694 s).
- Skills and plugins, 02:26-04:13: he defines a skill whenever something recurs, then wraps skills in plugins. Example: post-office appointment booking becomes a skill, in a plugin called "Israel Post Skills". Plans to keep iterating. He says MCP is "challenging at the moment" and expects the ecosystem to sort itself out.
- Voice-to-action app, 06:59-10:07: classifier (10 categories from 1000 notes, e.g. to-do, shopping list, tech, minor prompts, editing instructions for dev and Claude Code), then orchestrator and subagent actuators with MCP connections (e.g. Todoist). Currently button-press, intended to become autonomous (09:55 area, 595 s).
- Text-transformation presets turned into skills, 12:08.
- Voice note to book (see The book).
- Voice-sovereignty advice, 05:48-06:45: always advocate data sovereignty and keep your own context copies.
- Inventory system (HomeBox fork), 56:54-57:28: reset after this move. Review with Claude for duplicates and items to sell or donate (58:01). He sells little secondhand because his experience in Israel has been poor (58:33).
- Claude tasks he plans: tomorrow ask Claude about the readiness runbook and mental health project (61:04); the move simulation and steel-man (76:05); the network PDF already done (71:48).
- Eurobox buying, 64:55-66:15: continue incrementally from the local industrial plastic supplier. Hannah's colour idea (63:38). Anti-slip tape bought (62:53).
- Home-office desk: asks a friend ("can be bribed with sorbet") to help flip the desk (36:29). Aims to finish setting up by next week, before Hannah returns (74:13).
- Networking: replace the two switches with one 16-port PoE 2.5G switch when affordable (69:32). Document the OPNsense port mapping (70:43). Cables with IDs like the army (71:09). Patch panel and colour-coded cables, which he can't yet justify (68:34).
- AI podcast: he created one himself ("my Word Prompts", 30:54, probably MWP, see ASR errors) and listens to episodes. He made an episode on frequent movers (diplomats, military, roadies) before the last move (67:29).
- Pallet jack: may rent one for the next move (66:15).
- Ask Hannah to bring back or send Uline catalogs (94:45). He plans to order one: "I need to go and get one" (94:58). (He said he asked his father-in-law for 3 catalogs while in the US this summer, 91:54.)
- Recording setup questions: none posed directly. He mentions that a Neumann studio mic is not needed, "can be your phone" (05:48).
- Mentions a second microphone and spare he keeps (81:56). Mentions YouTube videos he used to make (80:28).
- Lobbying and organisation of renters, 40:17 and 94:58, as an idea only.

## Instructions to the AI

- 00:30-00:58 (a dictated aside): when Claude asks whether he's sure about his wife's and child's names being public, "I say, yes, it's happened before. It's okay, it's done with my frequency. And Claude, calm down. You're amazing. ... I tell you when I want you to check for stuff, and you do a great job, but this is not one of those occasions."
- 15:59-16:34: "Claude can help me out with any little factual updates later because I have the old contract and everything" (i.e. exact dates for the previous lease can be filled in from his contract documents).
- 10:21: "the transcript will bear testimony to my asides". Intentional public release as exhibits.
- 04:13 area: none addressed to Claude directly.
- 76:05: he imagines asking Claude to mentally simulate moving day: "All those Euro boxes that you mentioned, Daniel, how are you going to get them out to the lift...?" This is the imagined voice of Claude, not an instruction.
- 61:04: "what I'm thinking of asking Claude for tomorrow". This is a future prompt, not a present instruction.
- 12:47-13:34: purpose statement: voice note to blog post or book and maybe other outputs. This is the implicit instruction for this outline.
- No explicit instruction on what not to do with the note, other than the names being fine (00:46).

## Publication flags

Excludes Hannah and Ezra, which he has cleared. Excludes his own information.

- 18:10-18:49 and 20:32: legal-ish claims about a landlord (not named) who "intimidates" the upstairs neighbour, is "not a very pleasant person", "slumlord" ("I don't want to use the word slumlord, but I do want to use the word slum lord", 19:41), "owns lots of investment properties" per a lawyer. No name is given here, so identification risk depends on context, since the Knesset view plus city centre plus neighbourhood hints could narrow it. (Inference.)
- 17:24-18:49: the neighbours "a very nice couple" upstairs, with an "apartment on the roof" that the landlord accused of being built "illegally". Not named, but a claim about a third party's building legality.
- 18:49: "I recorded" a landlord without his knowledge (20:08, "I have this on tape"). In Israel one-party consent usually applies, but this is a flag about admitting secret recording and about the landlord's recorded words.
- 22:02-23:38: accusations that the landlord ended the lease in retaliation, never fixed the leak, and would not pay "a shekel". No landlord name.
- 31:35: another landlord living abroad who gifted the apartment to his daughter, with a "retaliatory end of lease" accusation. No name.
- 33:16-33:59: municipality caseworker quoted ("you're exaggerating", "God should help you"). Unnamed.
- 33:59: a mover's remark. Unnamed.
- 34:49-35:50: the 2015 landlord and repair person, "Deposit theft". Unnamed.
- 27:29-28:31: agents are accused of an "illegal scheme", i.e. illegal fees. No agent named. Possible defamation exposure if he later names them.
- 37:11, 40:58: a rental agent who said "it's quiet" ("another case of agent misrepresentation"). Unnamed.
- 13:55-14:21: place of recording: "Jerusalem city center", looking at the Knesset. He deliberately says "undisclosed recording location" (00:00) and "without identifying exactly what pinpoint on the map" (14:21). Combined with other clues (Knesset view, safe room, 7am construction, bars, a decent lift) it is a partial location signal, not an exact address.
- 21:25: "Hannah's relative" with a safe room. Not named. Health or location details are not given.
- 18:49, 24:12, 38:39: his asthma and mold exposure (his own, not flagged).
- 24:39: client "moves back to a different country". Client unnamed.
- 45:20-47:13: names Sir Ronald Cohen and says Cohen's reforms "go [nowhere] near far enough", and that Cohen has not "experienced the actual real life repercussions". This is an opinion about a named, public person and a former employer. He notes he is "more at liberty to say this after I'm not working for him anymore" (46:28). Flag for third-party review.
- 5:19 and 63:59 area: names a shop, "Yossi box" (said "Yossi box", 83:24), an industrial supplier. Positive, low risk. Also Uline, Ikea, Grainger, Stanley (a dolly he binned, 90:07).
- 91:54-92:47: his father-in-law is mentioned (not named) and his family's US house. "I was in the US this summer", "my in laws place".
- 81:24: no family in Israel. His mother visited and commented on his possessions (80:28). She is unnamed.
- Phone numbers, ID or account numbers, exact addresses, email addresses: none found.
- Specific amounts in disputes: 10,000 shekel move (32:47, 85:47). Deposit amounts are not stated. Agent fee is "a month rent plus VAT" without a number.
- Hannah's location: "they're in the US" (00:58), with Hannah "in the US currently" (94:45). This announces that the home is empty of Hannah and Ezra, and the home is partly identifiable (Knesset view). Not a third-party issue, but it is a household-safety signal, so the caller may want to consider it. (Inference. This is information about his own household, which he said not to judge, so mention only.)

## Likely ASR errors

- "Claude, before you tell me, are you sure ... " (00:30): this is a dictated imagined Claude question, not an error.
- "Neumann studio condenser" (05:48): probably correct (Neumann microphones).
- "Voice work clothes" (00:00, "various manner of voice work clothes"): probably "voice workflows".
- "Mcps" (02:47): MCPs.
- "Israel Post Skills" (03:45): possibly a real plugin name. Leave as is.
- "Parakeet" (01:17): NVIDIA Parakeet, probably correct.
- "Whisper" at 00:58: correct.
- "Grok Bot" (05:35, "Grok Bot"): probably "Grok" or a bot built on Grok.
- "fell out with a list" (08:35): probably "I came up with a list".
- "my Word Prompts is one of my proudest creations" (30:54): probably "MWP" (his AI podcast, initials, see the agent list in the harness environment which refers to "MWP") or similar. Uncertain.
- "Proof Mode" (18:01): ProofMode (Guardian Project app). Probably correct.
- "repellers" (18:49-19:00, "literally repellers"): likely "rappellers" (rope-access workers). Inference.
- "that tendency ended" (16:34): "that tenancy ended".
- "tendency" at 22:48 ("There's tendency it will here"): "tenancy" or "it's the law here" (unclear).
- "Osek Mershah" (44:08): Osek Murshe (עוסק מורשה), licensed dealer.
- "vadbai" (42:06): va'ad bayit (building committee fees).
- "ARNONA" (42:06): arnona (municipal property tax).
- "Intellaviva" (96:07): "Tel Aviv".
- "ole" (96:50): oleh (immigrant), probably correct as said.
- "Sir Ronald Cohen" (45:20): correct name (Sir Ronald Cohen, impact investing). "ing articulated well" (46:28) is a garble, likely "he's articulated well".
- "the Chinese movement of lying down" (45:20): "tang ping" (lying flat) movement.
- "apartment churches" (26:39, "most, most apartment churches in Jerusalem"): probably "apartment searches".
- "frac ass" (50:04, "this whole frac ass began"): "fracas".
- "a gener." (50:54): truncated, "generation".
- "Euro pallet", "Eurobox" are fine. "Arcalit" (60:40, "what are called arcalit"): likely "Arkal" or "Arkalit" (Israeli brand of plastic storage bins, said as Hebrew). "tilt bins", "picking bins" are fine.
- "htpe, High density pellet" (63:59): HDPE, high-density polyethylene. "Pellet" is an error for "polyethylene".
- "boatless shelving that you need a mallet for" (92:47): "boltless shelving".
- "OpenSense" and "opn sense" (69:32, 71:09): OPNsense. "RSP Sense" at 53:34 area ("RSP Sense could probably thought of a better comparison"): "pfSense", or a mis-hearing of "OPNsense".
- "TZE 231" (73:12): Brother P-touch TZe-231 label tape, a "TZe" printer, as he says "the TZE 231 printer", meaning a Brother P-touch using TZe-231 tape. Inference.
- "open box or sorry, homebox" (56:54): HomeBox (self-hosted inventory app). "open box" is a self-correction.
- "Home Assistant" (49:27): correct.
- "AdGuard" (71:09, "adguard"): AdGuard Home.
- "Svalbard" (47:48): correct.
- "Uline", "Grainger" (91:54, 93:33): correct.
- "Yossi box" (83:24): probably a shop name, spelling uncertain (possibly "Yossi Box" or "Yosi Box").
- "Guide had to come out three times" (87:27): "the guy had to come out" (the internet installer).
- "Sir Ronald came to my mind" (47:13): correct.
- "co divided with the nursery" (36:29): "co-located" or "co-habited with the nursery". Inference.
- "can be bribed with sorbet" (36:29): probably correct.
- "Wind the Clock back" (51:39): "Wind the clock back".
- "Mershah" see above. "Cork" correct.
- "commando style" fine. "Stanley thing" fine.
- Ezra is 16 months now (13:34), so born about July 2025. A January 2026 leak gives about 6 months, consistent. The summer 2026 move would make him about 12 months, so "5 month old" at 29:35 looks like a misstatement or ASR slip (inference).
