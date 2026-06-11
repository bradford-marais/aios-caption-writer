---
tags: [caption-writer, v4, corpus, anchors]
---

# Caption Anchors — v4 Corpus

28 real viral Instagram captions across 7 niche buckets. Harvested 2026-06-01 via Apify from the **same reels** behind `script-writer/references/script-anchors.md` — so every caption here is paired to its script anchor. "Caption matches the script" is built into the corpus.

(7 of the 35 script anchors are TikTok/YouTube sources with no scrapeable IG caption — those buckets carry 3-4 caption anchors instead of 5.)

## How the picker uses this file

When writing a caption, the model:
1. Identifies the client's niche bucket from `context/business.md`
2. Detects the caption's job (CTA / value / engagement / story) from the script in context (or topic if standalone)
3. Pulls 1-2 matching anchors from this file
4. Writes a fresh caption against the anchor's energy + mechanic profile — using the client's voice, topic, and offer

**Anchors teach by example. The model does NOT copy them verbatim** — captions are topic-tangled like scripts. Match the anchor's opening move, body shape, length, CTA pattern, and hashtag behavior; fill with the client's specifics.

---

## Cross-niche caption patterns observed during harvest

These are the load-bearing heuristics that emerged across all 28 captions. They CORRECT the guesses baked into caption-writer v3. The SKILL.md picker applies them at write-time.

1. **The caption is NOT a transcript.** Almost none of these restate the spoken script. newageceo's spoken reel is a long forgiveness monologue; the caption is a tight 3-sentence reframe on a different beat. The caption complements the video — it does not summarize it. (Rare exception: kallaway's caption IS the full breakdown, used when the video is a visual teaser and the caption carries the depth — only works for tech/business "rabbit hole" storytelling.)

2. **Hashtags scale INVERSELY with reach — and never exceed ~5.** The biggest reels use almost none: robertsecond53 (33M) = 0, newageceo (23M) = 1 branded, iamhoniakader (7M) = 0, rpn (2.3M) = 0, codiesanchez (2.6M) = 0. Mid-tier reels use 3-5 *niche-specific* tags. **Zero captions in the corpus used more than 8, and the one that did (kallaway, 8) was the weakest hashtag set.** → v3's reflexive "5-10 tiered hashtags" is wrong. Default: 3-5 niche tags for discovery (right for Brad's 64K scale), never aspirational, often fewer. At true viral scale, drop to 0-1.

3. **The first line IS the caption.** IG truncates at ~125 chars. Every strong caption front-loads one of three moves in the first ~8 words: a hook ("Mom left them $500,000 each in a Roth IRA"), a value promise ("The 4 legal documents every kid needs at 18"), or an engagement bait ("Howwww is Jessica 45 years old next month"). If the topic/payoff isn't visible before the "...more" cut, the caption doesn't exist for most scrollers.

4. **CTA captions are SHORT and single-purpose.** taxleveragejd (30 words, pure ask), codiesanchez ("Comment BIGDEAL if you want to watch the full episode"), foxterradesign ("Comment 'book'..."). When the job is conversion, the caption is mostly the CTA. Don't bury the ask under a value essay.

5. **Comment-keyword DM is the dominant CTA mechanism.** "Comment book / botox / ENROLL / REAL TAX / BIGDEAL" appears in 7 of the conversion captions. The keyword is one short topic-relevant word, and it doubles as engagement (every one of these has a comment count spike). This validates script-writer's "Comment [KEYWORD]" CTA — and the caption is where it lives.

6. **Engagement captions end on an open question and add NOTHING after it.** lauren_thelawyer "Let me know your thoughts", briantboyd "Thoughts on this?", dannywang "Would you hangout here?", colindaytoday "Do your kids know what to do with your Roth?". The question does the work; the loop stays open so the comment becomes the closure. Short. (Confirms v3's "engagement = never close the loop" instinct — the rest of v3 was the problem, not this.)

7. **Story captions run long — the exception to the length rule.** iamhoniakader (291w), thephysiofix (full arc), theptinitiative (recovery log), rpn (147w). When the job is emotional connection, length earns its place via a slow burn: short punchy lines, heavy line breaks, build to a turn ("The doctors were shocked. But we weren't."). Length is niche-and-job-dependent, NOT a fixed cap — which is why "too long" is a structure problem (transcript-writing), not a word-count problem.

8. **Regulated/professional captions carry the disclaimer + credential.** colindaytoday appends the full SECURE Act compliance block; drjeremylondon and robertsecond53 state the credential in the caption. For silent/visual reels with no voiceover (robertsecond53, foxterradesign), the caption is where authority and the offer live — the video is pure visual.

9. **Line breaks are non-negotiable.** Every strong caption uses generous whitespace and one-idea-per-line. The dense single-block captions (mona.the.pa) underperform their potential. Mobile readers scan, they don't read paragraphs.

10. **Trades/aesthetics often append a "business card" block** (booking links, locations, @handles — injectorbunny, killowenconstruction). It works for local lead-gen but reads cluttered. Treat as a niche convention to offer, not a model to copy — keep it BELOW the value/CTA, never in the first line.

---

## Niche bucket index

- [Personal Branding / Creator-Coach](#personal-branding--creator-coach) — 5 anchors
- [Movement & Wellness Professional](#movement--wellness-professional) — 3 anchors
- [Custom Trades Operator](#custom-trades-operator) — 4 anchors
- [Local Legal Authority](#local-legal-authority) — 5 anchors
- [Aesthetic & Beauty Specialist](#aesthetic--beauty-specialist) — 4 anchors
- [Financial & Wealth Advisor](#financial--wealth-advisor) — 4 anchors
- [Medical Authority (broad specialty)](#medical-authority-broad-specialty) — 3 anchors

---

## Personal Branding / Creator-Coach

### Anchor 1: newageceo — VALUE reframe
**Paired script anchor:** Personal Branding / myth_bust
**Source:** https://www.instagram.com/reel/DYUzO1Nh9Ug/
**Views:** 23.0M | **Hashtags:** 1 (branded)

**Full caption (verbatim):**
Some people don't want forgiveness, they want their position back.

Forgiveness isn't a welcome back party. It's just you deciding that what they did doesn't get to live in your body anymore. The door can stay closed and your heart can still be free. #runtheplay

**Mechanic annotations:**
- Opening move: a fresh aphorism, NOT the spoken hook. The reel opens "Oh, I forgave you, I just don't want you near me anymore"; the caption opens on a different line ("...they want their position back") — same theme, new entry.
- Body shape: 3 sentences, one reframe. Definition → metaphor → liberation line.
- CTA: none. Pure value.
- Length: 45 words. Tight.
- Hashtag reality: 1 branded tag (#runtheplay) at 23M views — proof that scale needs no hashtags.
- Complement: deepens the video's emotional thesis with a sharper line the video didn't say.
**Energy signal:** Calm, quotable, screenshot-bait. The last line is the share trigger.

### Anchor 2: iamhoniakader — STORY (long-form emotional)
**Paired script anchor:** Personal Branding / personal_story
**Source:** https://www.instagram.com/reel/DWHrT6jjuvg/
**Views:** 7.0M | **Hashtags:** 0

**Full caption (verbatim):**
It's my birthday today… / and I can't stop thinking about her. / If March 2023 me sat across from me today… / she wouldn't believe a word I say. // She was 30… / feeling like she was running out of time. [...continues — past-self portrait → turn ("everything that felt like a breakdown was actually a redirection") → direct address to reader ("if you're reading this right now… you choose it. You decide.")]

**Mechanic annotations:**
- Opening move: timestamp + emotional confession ("It's my birthday today… and I can't stop thinking about her").
- Body shape: past-self portrait (the struggle) → the turn → direct second-person address that hands the lesson to the reader.
- CTA: none explicit — the close ("the life you want is on the other side of the decisions you've been avoiding") is a soft self-identification trigger.
- Length: 291 words — the long exception. Earns it via slow burn.
- Hashtag reality: 0 at 7M views.
- Complement: the video is the past/future-self dialogue; the caption is the same arc written as a letter — different medium, same soul.
**Energy signal:** Line-by-line cascade, heavy line breaks, each line one beat. Builds. The whitespace is the pacing.

### Anchor 3: kallaway — VALUE (caption-carries-the-depth, rare)
**Paired script anchor:** Personal Branding / breakdown_explainer
**Source:** https://www.instagram.com/reel/C_iVgDcJLd1/
**Views:** 7.1M | **Hashtags:** 8

**Full caption (verbatim, excerpt):**
This is what designing a home will look like in the future. // These are called Lifesize Floor Plans. // [company explainer] [...] The Australian test concept store did $1.1M in revenue [...] running at ~90% gross margin. They charge $1100 for an hour session and are sold out every day. // I think a home builder [...] could bring this to the US and absolutely crush. // My favorite thing to do is find rabbit holes that cover the intersection of tech and business.

**Mechanic annotations:**
- Opening move: future-state hook ("This is what designing a home will look like in the future").
- Body shape: name the thing → how it works → the business numbers → the opportunity → personal signature.
- CTA: none — the signature line ("my favorite thing to do is find rabbit holes...") is brand-positioning, not a CTA.
- Length: 214 words. Caption carries the full breakdown because the video is a visual walkthrough.
- Hashtag reality: 8 tags — the weakest, most scattershot set in the corpus. Even the high performer over-tagged here.
- Complement: this is the EXCEPTION to "caption isn't a transcript" — when the video is silent/visual, the caption can carry the depth. Use sparingly.
**Energy signal:** Curiosity-explainer, number-anchored ($1.1M, 90%, $1100). The numbers are the proof.

### Anchor 4: rpn — VALUE (philosophy essay)
**Paired script anchor:** Personal Branding / reaction (philosophical)
**Source:** https://www.instagram.com/reel/C9sN8PKJ240/
**Views:** 2.3M | **Hashtags:** 0

**Full caption (verbatim, excerpt):**
Create to serve. I think this message is more relevant now than ever. [...] Do you want to build an audience? Ask yourself — what's in it for them? [...] When you think about it, success is always rooted in service. [...] Fall in love with the journey. You can't lose.

**Mechanic annotations:**
- Opening move: a 3-word thesis ("Create to serve.") + why-now framing.
- Body shape: thesis → rhetorical questions → principle restated through different lenses (audience, startup, burnout) → benediction close.
- CTA: none. Movement-building, not conversion.
- Length: 147 words.
- Hashtag reality: 0 at 2.3M.
- Complement: caption restates the video's philosophy as a manifesto the reader can screenshot.
**Energy signal:** Measured, declarative, almost scripture-like. Short paragraphs, lots of air.

### Anchor 5: codiesanchez — CTA (keyword DM)
**Paired script anchor:** Personal Branding / breakdown_explainer (interview)
**Source:** https://www.instagram.com/reel/DWE7U2EAepC/
**Views:** 2.6M | **Hashtags:** 0

**Full caption (verbatim):**
In my interview with Nir Eyal, we dive into how your environment built your perspective and how your mindset finds the gaps.

Comment BIGDEAL if you want to watch the full episode

**Mechanic annotations:**
- Opening move: context line that names the value (the interview + what it covers).
- Body shape: 1 context sentence → 1 keyword-DM CTA. Two lines, done.
- CTA: Comment-keyword DM ("Comment BIGDEAL"). The keyword routes to the full episode.
- Length: 32 words.
- Hashtag reality: 0.
- Complement: the reel is a clip; the caption's job is purely to route the click. No value padding.
**Energy signal:** Frictionless. Value tease → ask. Nothing wasted.

---

## Movement & Wellness Professional

### Anchor 1: thephysiofix — STORY + soft CTA (vote ask)
**Paired script anchor:** Movement & Wellness / personal_story
**Source:** https://www.instagram.com/reel/DV_J9vnkcgQ/
**Views:** 913K | **Hashtags:** 5

**Full caption (verbatim, excerpt):**
never in my wildest dreams did I think that my 37 year old husband would ever have a stroke / + ARDS, pneumonia, a pulmonary embolism & lung failure…. / but that's exactly what happened 18 months ago. [...10% survival odds → "I decided to take matters into my own hands" → "as a physio, I have treated thousands of patients… but this time, it was personal" → "The doctors were shocked. But we weren't." → vote ask for @american_heart "stroke hero"]

**Mechanic annotations:**
- Opening move: "never in my wildest dreams" + the specific catastrophe (stroke at 37). Stakes immediate.
- Body shape: catastrophe → odds → decision → credential-at-peak-skepticism ("as a physio… but this time it was personal") → turn ("The doctors were shocked. But we weren't.") → the ask.
- CTA: soft — a vote request (story first, ask last). Not conversion; advocacy.
- Length: long (~330 words). Story exception.
- Hashtag reality: 5 niche tags (#strokerehab #neurorehab #physio).
- Complement: the video is the rehab footage; the caption is the emotional backstory + the favor ask.
**Energy signal:** Raw, first-person, line-break cascade. Credential dropped mid-story, not at the top.

### Anchor 2: davidgreyrehab — VALUE + program-list soft CTA
**Paired script anchor:** Movement & Wellness / breakdown_explainer (contrarian)
**Source:** https://www.instagram.com/reel/DXy6zC8NSOs/
**Views:** 77K | **Hashtags:** ~0 (one malformed)

**Full caption (verbatim, excerpt):**
Most mobility work you see online (in the rehab space) is overcomplicated and ineffective. // As a coach, sure, you need a toolbox [...] But most people will make serious progress with just tweaks of the 3 exercises above [...] // [contrarian nuance on structural limits] // —— // Are you interested in our work [...] Check out our offerings below: 👉 Knee Program 👉 Hip Program 👉 Foot, Ankle & Achilles Program 👉 1-1 Online & In-Person Rehab

**Mechanic annotations:**
- Opening move: contrarian claim ("Most mobility work you see online is overcomplicated and ineffective").
- Body shape: contrarian thesis → concede partial truth ("As a coach, sure, you need a toolbox") → core value → `——` divider → offer menu.
- CTA: soft offer list below a visual divider — value above the line, offers below.
- Length: ~175 words.
- Hashtag reality: effectively 0 (one parsing artifact).
- Complement: the video shows the 3 exercises; the caption argues WHY simple beats complex, then routes to programs.
**Energy signal:** Authority-with-humility (sandwich pattern). The `——` divider separates teaching from selling.

### Anchor 3: theptinitiative — STORY + engagement
**Paired script anchor:** Movement & Wellness / case_study (before-after)
**Source:** https://www.instagram.com/reel/DYFB6_IRnd1/
**Views:** 74K | **Hashtags:** 2

**Full caption (verbatim, excerpt):**
This was the hardest injury rehab I've ever gone through. I fully ruptured my left Achilles Tendon playing basketball back in November. [...specifics: "MRI confirmed a full tear with 4cm separation" → surgery → "calf atrophy was shocking" → "It helped being a PT so I could rehab myself" → "I've got a part 2 video coming" → "Have questions? Drop them below!"]

**Mechanic annotations:**
- Opening move: stakes + specific injury ("hardest injury rehab… fully ruptured my left Achilles").
- Body shape: chronological recovery log with specific numbers (4cm separation, 4.5 weeks no weight) → empathy to fellow sufferers → sequel tease → engagement question.
- CTA: engagement ("Have questions? Drop them below!") + content loop ("part 2 coming").
- Length: ~230 words. Story exception.
- Hashtag reality: 2 hyper-specific (#achillestendonrupture #achilles).
- Complement: the video documents the rehab; the caption gives the medical specifics + emotional reassurance.
**Energy signal:** Documentary, number-anchored, peer-to-peer empathy. Dash separators between every beat.

---

## Custom Trades Operator

### Anchor 1: foxterradesign — CTA (silent reveal + keyword book)
**Paired script anchor:** Custom Trades / silent_reveal
**Source:** https://www.instagram.com/reel/DYfFNduCHfa/
**Views:** 1.4M | **Hashtags:** 5

**Full caption (verbatim):**
Wait until you see the front entrance 😍
Comment "book" to schedule your free design & build consultation call today! 📩
#dreamhouse #pooldesign #landscapedesign #luxuryhomes #backyardgoals

**Mechanic annotations:**
- Opening move: curiosity tease that extends the visual reveal ("Wait until you see the front entrance").
- Body shape: 1 tease line → 1 keyword CTA → hashtags. Three rows.
- CTA: Comment-keyword DM ("Comment 'book'") for a free consult.
- Length: ~20 words.
- Hashtag reality: 5 niche tags (#luxuryhomes #pooldesign) — discovery-driven for a visual niche.
- Complement: the video is a silent walkthrough; the caption adds zero exposition — just extends the curiosity and routes the lead.
**Energy signal:** Minimal. The visual carries everything; the caption is a lead funnel.

### Anchor 2: dannywangdesign — ENGAGEMENT + soft CTA
**Paired script anchor:** Custom Trades / silent_reveal (transformation)
**Source:** https://www.instagram.com/reel/DWNS86UCZ5X/
**Views:** 366K | **Hashtags:** 0

**Full caption (verbatim):**
Backyard project with raised rimflow pool, waterfeature wall, floating decks, and 2 outdoor kitchen. Would you hangout here?

📲 contact us for your interior exterior design

**Mechanic annotations:**
- Opening move: spec-list descriptor (names the features the video shows) → engagement question.
- Body shape: feature inventory → "Would you hangout here?" → soft contact line.
- CTA: engagement question primary; soft "contact us" secondary.
- Length: 26 words.
- Hashtag reality: 0.
- Complement: caption labels the features so the viewer knows what they're looking at, then invites a reaction.
**Energy signal:** Plain, descriptive, low-pressure. The engagement Q drives the comments.

### Anchor 3: killowenconstruction — VALUE-minimal + credits/business-card
**Paired script anchor:** Custom Trades / craft_closeup
**Source:** https://www.instagram.com/reel/DYVjfOFgsxa/
**Views:** 1.2M | **Hashtags:** 5

**Full caption (verbatim, excerpt):**
It's not a perfect solution, but it helps a lot.
•
•
Builder: @killowenconstruction / Architect: @clayton_vance_architecture / Designer: @lauren_oviatt
•
#killowenconstruction #utahbuilder #parkcity #utahsbestbuilder #homebuilding [+ keyword-stuffed plain text]

**Mechanic annotations:**
- Opening move: a humble one-liner tied to the craft detail the video shows ("It's not a perfect solution, but it helps a lot").
- Body shape: one line → `•` separators → project credits → hashtags + keyword stuffing.
- CTA: none — pure portfolio/credit caption.
- Length: caption proper is ~10 words; the rest is credits + tags.
- Hashtag reality: 5 niche tags + a tail of comma-separated plain-text keywords (an SEO attempt — looks cluttered, do not copy).
- Complement: the video is the technique; the caption credits the team. Minimal exposition.
**Energy signal:** Understated craftsman. The work speaks; the caption just signs it.

### Anchor 4: foxterradesign — CTA (project tour + keyword book)
**Paired script anchor:** Custom Trades / project_tour
**Source:** https://www.instagram.com/reel/DWWp2HYAo9i/
**Views:** 894K | **Hashtags:** 0

**Full caption (verbatim):**
& suddenly staying home seems way more fun 🌴
Comment "book" to schedule your free design & build consultation today! 📩

**Mechanic annotations:**
- Opening move: a payoff line that lands the montage's emotional result ("& suddenly staying home seems way more fun").
- Body shape: 1 payoff line → 1 keyword CTA.
- CTA: Comment-keyword DM ("Comment 'book'").
- Length: ~18 words.
- Hashtag reality: 0 (same creator as Anchor 1, dropped tags here — they vary tags post-to-post).
- Complement: the video is the build montage; the caption lands the feeling + routes the lead.
**Energy signal:** Same lead-funnel minimalism as Anchor 1. Note: same account, different hashtag count — they rotate.

---

## Local Legal Authority

### Anchor 1: attorneyadamashby — CTA (follow + consult)
**Paired script anchor:** Local Legal / case_warning
**Source:** https://www.instagram.com/reel/DXsvrD-DjL1/
**Views:** 854K | **Hashtags:** 2

**Full caption (verbatim):**
Your child's life is at risk.
👉 Follow Adam Ashby, Esq - Criminal Defense Attorney for more - not legal advice.
In Arizona? Give us a call at (480) 480-3641 for a free consultation on personal injury or defense law.
#LegalTips #KnowYourRights

**Mechanic annotations:**
- Opening move: high-stakes hook line that mirrors the video's warning ("Your child's life is at risk").
- Body shape: stakes line → Follow CTA + disclaimer → geo-qualified phone CTA → hashtags.
- CTA: dual — Follow (top of funnel) + call (bottom of funnel, geo-qualified "In Arizona?").
- Length: 45 words.
- Hashtag reality: 2 broad-legal tags.
- Complement: the video is the warning scenario; the caption restates the stakes and routes by intent level.
**Energy signal:** Urgent, authority-credentialed (Esq), compliance-aware ("not legal advice").

### Anchor 2: lauren_thelawyer — ENGAGEMENT
**Paired script anchor:** Local Legal / myth_bust (commentary)
**Source:** https://www.instagram.com/reel/DW6pkG7jd-c/
**Views:** 791K | **Hashtags:** 5

**Full caption (verbatim):**
My mind is blown. Let's discuss #attorneysofinstagram #divorceattorney #familylawyer #divorce #childcustody

**Mechanic annotations:**
- Opening move: emotional reaction ("My mind is blown") — invites the viewer to share the reaction.
- Body shape: 2-word reaction + "Let's discuss" + hashtags. That's the whole caption.
- CTA: engagement ("Let's discuss") — opens the comments as the discussion space.
- Length: 4 words + tags.
- Hashtag reality: 5 niche tags.
- Complement: the video is the surprising legal fact; the caption deliberately withholds — the loop stays open so people comment.
**Energy signal:** Maximally short. The video did the work; the caption just opens the floor.

### Anchor 3: mrkeepyououttajail — minimal hook-only
**Paired script anchor:** Local Legal / scenario_walkthrough
**Source:** https://www.instagram.com/reel/DWNA76Akgu_/
**Views:** 511K | **Hashtags:** 5 (inline)

**Full caption (verbatim):**
Don't let the #NYPD trick you into handcuffs… #nyc #criminaldefense #nyclawyer #shutup

**Mechanic annotations:**
- Opening move: the warning hook doubles as the whole caption ("Don't let the NYPD trick you into handcuffs").
- Body shape: one warning sentence with hashtags woven inline.
- CTA: none — the warning is the value.
- Length: 12 words.
- Hashtag reality: 5, woven INTO the sentence (#NYPD inline) + appended. Niche + a personality tag (#shutup).
- Complement: video is the scenario; caption is the one-line takeaway.
**Energy signal:** Punchy, streetwise, no fluff. Hashtags double as emphasis.

### Anchor 4: lauren_thelawyer — ENGAGEMENT (storytime)
**Paired script anchor:** Local Legal / case_storytime
**Source:** https://www.instagram.com/reel/DWE3BXHAIAo/
**Views:** 134K | **Hashtags:** 5

**Full caption (verbatim):**
I will never forget this day in court. Let me know your thoughts. #familylawyer #attorneysofinstagram #divorceattorney #divorcediaries #storytime

**Mechanic annotations:**
- Opening move: personal-stakes teaser ("I will never forget this day in court").
- Body shape: teaser line → "Let me know your thoughts" → tags.
- CTA: engagement ("Let me know your thoughts").
- Length: 11 words + tags.
- Hashtag reality: 5 niche + format tag (#storytime, #divorcediaries).
- Complement: the video is the court story; the caption frames the emotional weight and opens comments.
**Energy signal:** Same creator's house style as Anchor 2 — tiny caption, open loop, niche tags. Consistent and it works.

### Anchor 5: lawmotherco — CTA + VALUE (keyword + list)
**Paired script anchor:** Local Legal / authority_explainer (list)
**Source:** https://www.instagram.com/reel/DUamo5TDRF8/
**Views:** 612K | **Hashtags:** 3

**Full caption (verbatim):**
Comment "book" for a free copy of my bestseller, Legally Ever After.

The 4 legal documents every kid needs at 18:
1. Medical Power of Attorney/HIPPAA
2. Advanced Health Care Directive
3. Financial Power of Attorney
4. Simple Will

Simple reason: at 18, parental rights end.

Without these, schools, banks, and hospitals can't share information or let you help, even in an emergency. #estateplan #youngadult #powerofattorney

**Mechanic annotations:**
- Opening move: keyword CTA FIRST ("Comment 'book' for a free copy of my bestseller") — the offer leads.
- Body shape: CTA → the value list (4 documents) → the reason → the stakes → tags. CTA at top, value reinforces.
- CTA: Comment-keyword DM for a lead magnet (the book).
- Length: 66 words.
- Hashtag reality: 3 niche tags.
- Complement: the video lists the documents; the caption repeats them as a save-able reference AND leads with the lead-magnet ask. This is the "utility list + lead magnet" pattern.
**Energy signal:** Authority-list, scannable (numbered), CTA-forward. The list makes it a save.

---

## Aesthetic & Beauty Specialist

### Anchor 1: injectorbunny — ENGAGEMENT + business-card block
**Paired script anchor:** Aesthetic & Beauty / before_after_reveal
**Source:** https://www.instagram.com/reel/DV96LqAEYsK/
**Views:** 118K | **Hashtags:** 5

**Full caption (verbatim, excerpt):**
Howwwwwwww is Jessica 45 years old next month. She's looking soooo amazing. Do you guys agree!??? 👇🏻👇🏻👇🏻👇🏻
[ — followed by a long booking block: provider names, Patreon links, 2 location addresses, booking emails, team @handles — ]
#beforeandafter #antiaging #fillers #skincare #aesthetic

**Mechanic annotations:**
- Opening move: exaggerated reaction + age reveal ("Howwww is Jessica 45 next month") → engagement Q ("Do you guys agree???").
- Body shape: hook + engagement Q (the only part that matters for the feed) → big "business card" block (booking/locations/team) → tags.
- CTA: engagement Q primary; the booking block is a passive directory for ready buyers.
- Length: hook is ~20 words; the directory balloons it.
- Hashtag reality: 5 niche tags.
- Complement: the video is the before/after; the caption drives the "do you agree" debate and parks booking info below.
**Energy signal:** High-energy, emoji-heavy, casual. The first line is the reel; everything after is logistics. Keep the business-card block BELOW the hook.

### Anchor 2: drtimpearce — VALUE + CTA (B2B peer)
**Paired script anchor:** Aesthetic & Beauty / anatomy_walkthrough (B2B)
**Source:** https://www.instagram.com/reel/DWyP3QyDyow/
**Views:** 84K | **Hashtags:** 0

**Full caption (verbatim, excerpt):**
Stop thinking arteries are everywhere like this 👇 / That mindset makes injecting feel risky and overwhelming. / Instead, focus on where they aren't: / 👉 Cheek: stay deep on bone / 👉 Lips: stay superficial [...] ✔️ This approach reduces risk [...] / Anatomy becomes practical when you simplify it. / 📅 Last chance this Easter weekend to get 57% off Anatomy360 [...] Comment ENROLL and I'll send you the details.

**Mechanic annotations:**
- Opening move: contrarian instruction to a PEER audience ("Stop thinking arteries are everywhere").
- Body shape: contrarian reframe → bulleted practical list (the actual teaching) → benefit → offer + urgency (57% off) → keyword CTA.
- CTA: Comment-keyword DM ("Comment ENROLL").
- Length: 125 words.
- Hashtag reality: 0 — B2B peer content relies on the feed/followers, not discovery tags.
- Complement: the video shows the skull/anatomy; the caption is the practical cheat-sheet + the course pitch. B2B tone (talks to injectors, not patients).
**Energy signal:** Peer-to-peer teaching, emoji-bulleted, offer-forward. Audience tier = B2B (practitioners), not lay patients.

### Anchor 3: mona.the.pa — VALUE (myth-bust essay)
**Paired script anchor:** Aesthetic & Beauty / myth_bust
**Source:** https://www.instagram.com/reel/DYNjprby7s5/
**Views:** 88K | **Hashtags:** 0

**Full caption (verbatim):**
Have you ever wondered why some people look incredible and are aging suspiciously well while others look obviously overfilled? Let's dive into what those two groups are doing differently while shedding a little insight into my philosophy on Botox/filler and how to still look like YOU. So much of this lies in the injector that you select. Finding someone who listens closely to your goals, understands facial anatomy, sets realistic expectations, and will say no when needed is so important. Next time you have a skewed perception on injectables, just remember that you're only noticing the bad work.

**Mechanic annotations:**
- Opening move: a curiosity question ("why do some people age suspiciously well while others look overfilled").
- Body shape: question → the differentiator (the injector you select) → what to look for → reframe close ("you're only noticing the bad work").
- CTA: none.
- Length: 98 words — but a SINGLE dense block (no line breaks). Underperforms its potential; this is the "dense block" anti-pattern from cross-niche #9.
- Hashtag reality: 0.
- Complement: the video shows good vs bad work; the caption argues that selection is the variable.
**Energy signal:** Educational, measured. NOTE: contains "Let's dive into" — a banned AI tell. Good content, weak formatting + one banned phrase. Use as a what-to-improve reference, not a copy-verbatim model.

### Anchor 4: dr.rebecka.gardell — CTA (keyword + Patreon)
**Paired script anchor:** Aesthetic & Beauty / faq_comparison (silent tutorial + lead-gen)
**Source:** https://www.instagram.com/reel/DX4lwlKNita/
**Views:** 77K | **Hashtags:** 0 | **Comments:** 3,079 (keyword-driven)

**Full caption (verbatim):**
Comment "botox" to recieve PM on injection depth for all these injections drawn in the video.

To learn how to inject full face tox like in this video, join my Patreon. We post new educational injection videos EVERY day. Link to my Patreon on my instagram page.

**Mechanic annotations:**
- Opening move: keyword CTA FIRST ("Comment 'botox' to receive PM on injection depth").
- Body shape: keyword CTA → the upsell (Patreon) → frequency proof ("EVERY day") → where to find it.
- CTA: Comment-keyword DM (drove 3,079 comments on 77K views — a 4% comment rate, exceptional) + Patreon upsell.
- Length: 47 words.
- Hashtag reality: 0 — the keyword CTA IS the engagement engine, not tags.
- Complement: the silent video draws the injection map; the caption routes the value (depth info) via DM and upsells the deep content.
**Energy signal:** Lead-gen machine. The comment-keyword is doing the algorithmic work. Proof that a sharp CTA beats hashtags for reach.

---

## Financial & Wealth Advisor

### Anchor 1: colindaytoday — ENGAGEMENT + follow + compliance
**Paired script anchor:** Financial / client_scenario_math
**Source:** https://www.instagram.com/reel/DX5Lka1vs2L/
**Views:** 48K | **Hashtags:** 1

**Full caption (verbatim, excerpt):**
Mom left them $500,000 each in a Roth IRA. / But one decision creates a $135,000 tax event for one sibling. / Do your kids know what to do with your Roth? / #colindaytoday / 👋 Hi there! Follow @colindaytoday if you're looking to build your wealth using tax planning. [...] / This video is for educational purposes only. Under the SECURE Act of 2019, most non-spouse beneficiaries must distribute inherited retirement accounts within 10 years [...long disclaimer]

**Mechanic annotations:**
- Opening move: number-anchored scenario hook ("Mom left them $500,000 each in a Roth IRA. But one decision creates a $135,000 tax event").
- Body shape: scenario hook → engagement Q ("Do your kids know...") → branded follow CTA → full compliance disclaimer.
- CTA: engagement Q + Follow.
- Length: scenario is ~30 words; the disclaimer triples it.
- Hashtag reality: 1 branded.
- Complement: the video walks the math; the caption restates the stakes as a parent-facing question + carries the legal compliance (SECURE Act).
**Energy signal:** Specific-number authority, then a wall of compliance. For regulated finance, the disclaimer lives in the caption — keep it BELOW the hook + CTA.

### Anchor 2: taxleveragejd — CTA (pure keyword)
**Paired script anchor:** Financial / authority_cta (Buy Borrow Die)
**Source:** https://www.instagram.com/reel/DYCxn7FisW6/
**Views:** 97K | **Hashtags:** 0 | **Comments:** 643

**Full caption (verbatim):**
If you want me to send you the link to all my free tax resources so you can see which strategies would actually withstand an IRS audit, comment 'REAL TAX'

**Mechanic annotations:**
- Opening move: the conditional offer IS the caption ("If you want me to send you the link... comment 'REAL TAX'").
- Body shape: one conditional-CTA sentence. That's it.
- CTA: Comment-keyword DM ("REAL TAX") for a free resource.
- Length: 30 words.
- Hashtag reality: 0.
- Complement: the video makes the authority argument; the caption is pure lead capture. No value duplication.
**Energy signal:** Single-purpose conversion. The specificity ("withstand an IRS audit") makes the free resource feel valuable.

### Anchor 3: briantboyd — ENGAGEMENT + VALUE (authority)
**Paired script anchor:** Financial / case_study_math (stat-shock warning)
**Source:** https://www.instagram.com/reel/DX-QefDu09A/
**Views:** 34K | **Hashtags:** 5

**Full caption (verbatim):**
Thoughts on this?

Everyone wants passive income until this happens.
As a tax attorney and investor I look at the downside first, not just the rent.

One bad tenant can erase months of profit fast.

#lawyer #landlordlife #realestateinvesting #taxtips #taxlawyer

**Mechanic annotations:**
- Opening move: engagement bait FIRST ("Thoughts on this?") → contrarian line ("Everyone wants passive income until this happens").
- Body shape: engagement Q → contrarian hook → credential ("As a tax attorney and investor") → the sharp takeaway → tags.
- CTA: engagement ("Thoughts on this?").
- Length: 40 words.
- Hashtag reality: 5 niche tags.
- Complement: the video shows the bad-tenant scenario; the caption adds the credentialed perspective ("downside first") + invites debate.
**Energy signal:** Provocative, credential-anchored, debate-driving. Engagement Q at the very top.

### Anchor 4: naderaccountancy — VALUE + CTA (follow)
**Paired script anchor:** Financial / stat_shock myth_bust (CPA reaction)
**Source:** https://www.instagram.com/reel/DVh0zgTAYoH/
**Views:** 1.4M | **Hashtags:** 5

**Full caption (verbatim):**
CPA Reacts to $100K Japan Travel Write-Off

Writing off $100K in travel expenses because you filmed some videos in Japan is not how tax deductions work.

Just because something made your business money doesn't make it ordinary and necessary.

Follow for more tax content that's actually accurate

#tax #taxtips #financialfreedom #taxplanning #writeoff

**Mechanic annotations:**
- Opening move: a title-style hook ("CPA Reacts to $100K Japan Travel Write-Off") — frames the reaction.
- Body shape: title → the correction → the named principle ("ordinary and necessary") → Follow CTA → tags.
- CTA: Follow ("Follow for more tax content that's actually accurate").
- Length: 52 words.
- Hashtag reality: 5 niche tags.
- Complement: the video is the reaction; the caption names the legal principle ("ordinary and necessary") the reaction hinges on. Named-mechanism-as-credibility.
**Energy signal:** Authority-correction, principle-named, Follow-CTA. "actually accurate" is the positioning jab.

---

## Medical Authority (broad specialty)

### Anchor 1: robertsecond53 — VALUE/emotional (silent reveal, authority-in-caption)
**Paired script anchor:** Medical Authority / specialty_story (silent visual)
**Source:** https://www.instagram.com/reel/DXm-SOMmaXM/
**Views:** 33.0M | **Hashtags:** 0

**Full caption (verbatim):**
As an Anesthesiologist, I see moms go through the most excruciating pain, survive major blood loss, pregnancy complications, spinal headaches… please treat mom right this year. 🙏🏾

**Mechanic annotations:**
- Opening move: credential + witnessed-suffering ("As an Anesthesiologist, I see moms go through the most excruciating pain").
- Body shape: credential → list of what they witness → emotional ask ("please treat mom right this year").
- CTA: none — an emotional appeal, not conversion.
- Length: 27 words.
- Hashtag reality: 0 at 33M — the single biggest reel in the corpus, zero tags.
- Complement: the video is SILENT visual; the caption carries 100% of the authority + the message. For silent reels, the caption is the script.
**Energy signal:** Credential-led, emotionally direct, single ask. Proof that for silent reels the caption does all the talking — and needs no tags at scale.

### Anchor 2: drjeremylondon — VALUE-minimal + CTA (newsletter)
**Paired script anchor:** Medical Authority / authority_list (Q&A)
**Source:** https://www.instagram.com/reel/DVq8QxJjXv5/
**Views:** 986K | **Hashtags:** 4

**Full caption (verbatim):**
Number 1 thing a Heart Surgeon would avoid ⚠️🫀

If you enjoyed this content, then check out my free newsletter at www.drjeremylondon.com

#doctor #surgeon #hearthealth #fitness heartattack

**Mechanic annotations:**
- Opening move: the video's title restated as the caption hook ("Number 1 thing a Heart Surgeon would avoid") — works because it names the credential + the curiosity.
- Body shape: title hook → newsletter CTA → tags.
- CTA: newsletter link (off-platform lead capture).
- Length: ~27 words.
- Hashtag reality: 4 niche tags (+ one un-hashed "heartattack" — a typo, don't replicate).
- Complement: the video answers the question; the caption restates the credentialed hook + routes to the newsletter.
**Energy signal:** Credential-forward, clean, single CTA. The title doubles as the caption hook.

### Anchor 3: manvirdosanjh — minimal hook-only (stat shock)
**Paired script anchor:** Medical Authority / stat_shock (symptom checklist)
**Source:** https://www.instagram.com/reel/DX-lbByAd8m/
**Views:** 2.2M | **Hashtags:** 3 | **Comments:** 48,748 (keyword "Info")

**Full caption (verbatim):**
this is a silent killer and up to 50% of people already have it 🤯

#hormoneimbalance #type2diabetes #fatloss

**Mechanic annotations:**
- Opening move: the stat-shock hook IS the caption ("this is a silent killer and up to 50% of people already have it").
- Body shape: one stat-shock line → tags. The video + an implied comment-keyword ("Info") drove 48K comments.
- CTA: implied keyword (the video says comment "Info"); caption itself is just the hook.
- Length: 18 words.
- Hashtag reality: 3 niche tags.
- Complement: the caption withholds the answer (what the silent killer IS) so the viewer must watch + comment. Curiosity gap preserved into the caption.
**Energy signal:** Withholding, stat-driven, lowercase-casual. The gap drives the 48K comments.

---

## End of corpus

**Coverage note:** 28 anchors across 7 buckets. Personal Branding (5), Local Legal (5), Custom Trades (4), Aesthetic (4), Financial (4), Wellness (3), Medical (3). Buckets short of 5 lost their TikTok/YouTube-sourced script anchors (no scrapeable IG caption). Expansion path: re-harvest after Sandcastles credits reset (~22 June 2026) to backfill Wellness + Medical to 5 each, and add a dedicated creator/coach AI-niche set for Brad's own content.
