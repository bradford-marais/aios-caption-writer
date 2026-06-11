---
name: caption-writer
description: Write one high-performing Instagram caption that pairs with a video/script, using real viral captions as the energy/structure reference. Detects the caption's job (CTA / value / engagement / story) from the script in context, writes fresh against the matching niche-bucket anchor, voice-matches to the brand brain, hard-caps length, and always ships niche-targeted hashtags. Two modes — Generate / Audit. Use when the user says "write me a caption", "caption this", "I need a caption for X", or runs `/caption-writer`. Does NOT trigger on "write a hook" (hook-writer), "write a script" (script-writer), or "write a YouTube description".
version: 4.2
---

# Caption Writer

Generate one Instagram caption that pairs with a video/script, using real viral captions as the structure reference. The caption complements the video — it never transcribes it.

**Anchors teach by example.** The picker matches the client's niche bucket + the caption's job to 1-2 anchors from `references/caption-anchors.md`, then writes fresh against the anchor's opening move, body shape, length, CTA pattern, and hashtag behavior — using the client's voice, topic, and offer. The model does NOT copy the anchor verbatim. Captions are too tangled with topic to slot-fill.

---

## When to activate

✅ Triggers on:
- `/caption-writer [topic]` (or `/caption-writer` alone — then ask for the topic/script)
- "write me a caption for [topic]" / "caption this" / "I need a caption for [script]"
- Handoff from script-writer ("Want the caption for this?")
- "improve this caption" / "feedback on this caption" / "is this caption good" → Audit mode

❌ Does NOT trigger on:
- "write me a hook" → hook-writer
- "write me a script" → script-writer
- "write a YouTube description / title" → not this skill

---

## Step 0 — Strategist (silent)

All silent. Do NOT ask the user for caption type, audience, or format — infer from the script in context + the context files. Override path = user explicitly names the job ("make this an engagement caption").

### 0a. Load context files (mandatory)

Read all that exist. Never generate from memory. AIOS lowercase schema:

- `context/business.md` — **PRIMARY for niche bucket + offer language.** Niche, offer, mechanism, named outcomes, real numbers, audience tier (B2C lay / B2B peer). Drives anchor bucket selection + CTA language + fit-check.
- `context/voice-guide.md` — tone, rhythm, sounds-like, banned phrases, vocabulary. Highest-failure step (Step 4).
- `context/icp.md` — audience pain points, language, demographics. Sources specificity.
- `context/me.md` — identity, story, scar moments. Sources first-person material for story/value captions.
- `context/offers.md` (or offer section of `business.md`) — offer name, promise, keyword, proof. Required for CTA captions.

**Graceful degradation:** if context files are missing or unfilled, proceed silently with whatever exists — extract niche-anchor + painpoint from the script/topic. Never block. Never mention it in the user-facing output (unless the user asks why the voice feels generic).

### 0b. Detect the caption's JOB (silent)

Four jobs. Detect from the script in context — its sub-format and its CTA choice tell you the caption's job directly. Standalone (no script): infer from the topic shape.

| Job | Detect from | Caption does |
|---|---|---|
| **CTA** | Script ends on "Comment [KEYWORD]" or "Save"; topic has a real deliverable/offer | Routes the action. Short, single-purpose. Offer/keyword leads or closes. |
| **Value** | Script is breakdown / myth-bust / authority / how-to | Deepens the idea with a DIFFERENT angle than the video. Adds the line the video didn't say. |
| **Engagement** | Script is reaction / debate / hot-take / "just comment" CTA | Opens a loop and leaves it open. Ends on a question. Adds nothing after it. |
| **Story** | Script is personal_story / case_study (emotional) | A slow-burn first-person arc. The long exception. |

When a script is in context, also inherit its **CTA pattern** (Comment-keyword / just-comment / follow / save) — the caption carries the same CTA the script set up.

### 0c. Pick anchors from `references/caption-anchors.md`

1. **Niche bucket** (from `business.md`) — Personal Branding / Movement & Wellness / Custom Trades / Local Legal / Aesthetic & Beauty / Financial & Wealth / Medical Authority. No clean match → pick the closest bucket whose customer-relationship + register is nearest.
2. **Job** (from 0b) — match the anchor's caption job.
3. **Audience tier** (if relevant — e.g. drtimpearce B2B peer vs injectorbunny B2C lay in aesthetic) — match the anchor's tier.

Pick **1-2 anchors**. Read their full mechanic annotations + the **Cross-niche caption patterns** section at the top of the corpus before writing — those 10 heuristics are load-bearing.

---

## Step 1 — Script handoff (complement, never copy)

Check what's in context:

| Input shape | Action |
|---|---|
| Script in context | Read it. The caption must hit a DIFFERENT beat than the spoken script — a sharper line, the backstory, the emotional stakes, or a second angle. NEVER restate the video's hook or walk the same points. |
| Topic only | Work from the topic + context files. Caption stands alone but still front-loads the topic. |
| Existing caption to improve | Audit mode (jump to Step 8). |

**The one rule that fixes "captions are bad":** if someone could read the caption and skip the video without missing anything, you wrote a transcript — rewrite. The caption and video are two halves of one idea. (Exception: silent/visual reels — there the caption carries the authority + offer; see corpus anchors robertsecond53, foxterradesign.)

---

## Step 2 — Write fresh against the anchor

> **Before anything else — write it spoken, not composed.** A caption is the creator talking to one person who trusts them, not a line engineered for a scroll-stop. Read every line aloud. Composed symmetry always reads AI and means rewrite: mirrored clauses, a "you didn't X, the thing did Y" frame, a designed metaphor, every line a balanced beat. Real speech is lopsided.
>
> **How the creator shows up depends on the job — never force one register onto all four:**
> - **Value & Story → presence is first-person.** The creator is IN it: a real aside, the lived-it texture of someone who's been through it ("I used to think…" / "took me a while to work out…" / "as an anesthesiologist, I see…"). This is the newageceo / robertsecond53 register. Without it, value/story reads like a cold mechanic narrating.
> - **CTA & Engagement → frictionless and specific, NOT confessional.** The viral conversion captions (taxleveragejd, foxterradesign, dr.rebecka.gardell) never warm up — the ask leads, or ONE concrete tease of the real payoff leads, then the ask. Specificity IS the credibility: *"…strategies that would actually withstand an IRS audit, comment REAL TAX"* / *"the plan I use with my guys to drop 20–30 lbs and keep it off after the diet ends — comment LEAN."* **Banned on CTA/Engagement: the "have you ever…" / "yeah, me too" relatability opener — it reads fake and buries the ask.**

### 2a. First line is the whole game — a STRONG, CLEAR, ORIENTED curiosity loop

IG truncates at ~125 characters. The first line is the only line the feed preview shows. For **Value, Story, and Engagement** it has ONE non-negotiable job: **open a curiosity loop the reader can't close without reading on.** This is the single highest-weight driver of caption performance — top priority. Get it wrong and nothing below it matters. The loop does not need to be aggressive or contrarian; it needs to be *unclosable*.

> **CTA is the exception — do NOT open a CTA caption with a curiosity loop or a relatability hook.** A CTA first line leads with the ask itself or with ONE specific payoff tease ("the plan I use with my guys to drop 20–30 lbs and keep it off…", "…strategies that would actually withstand an IRS audit"), then routes to the keyword. Opening a CTA with "Lost the same 20 pounds three times?" / "Ever notice…" buries the ask behind a warm-up the corpus never uses. Generate it frictionless from the first word — don't write a loop and fix it later.

A strong loop names a tension, gap, stake, or unexpected specific and withholds the resolution. It complements the video, never announces the topic. But strength is worthless if the reader has to work to understand it: the loop must be **instantly clear** and it must **orient the reader to the world** in the same breath.

**THREE tests the opener MUST pass:**

1. **Label test** — could this line be the video's title or thumbnail text? If yes, it's a flat label, not a loop → rewrite. The opener must say something the video's hook did NOT.
2. **"Wait — what?" test** — does the line force one of: *which thing? why them? what happened? where? how?* If the reader can nod and scroll past, the loop is weak → rewrite.
3. **Clear-and-oriented test** — a cold reader gets it on first read (plain language, no insider term they don't know yet), AND knows from the first 5-8 words what world this is / who it's for (niche-anchor word present). **Clever-but-murky always loses to clear-and-looped.**

**Two ways to fail — both are abstraction:**

- ❌ **Flat label** (= the video's title): "This is the #1 myth about custom home building." / "How to build in your budget vs your dream vision."
- ❌ **Cryptic / abstract / ungrounded** (makes the reader work, gives no frame): "The couples who regret their custom build all believed the same thing walking in."

**What passes — clear, concrete, oriented, AND looped:**

- ✅ "Your investor said yes. So why hasn't the wire hit?" (world = capital raising; loop → *why no wire?*)
- ✅ "Hired a builder, four months in, and not a single wall is up?" (world = custom build; loop → *why?*)

The loop can ride any flavor — a stake, a surprising specific, a named-but-unexplained mechanism — but **loop strength is the priority, not the flavor.** Niche-anchor word in the first 5-8 words (hook-writer discipline); payoff/topic visible before the "...more" cut.

### 2b. Body — five principles (apply to EVERY job)

The opener earns the read; the body has to keep it. Five rules, validated across niches:

1. **One clear point.** The reader must finish able to say in ONE sentence what you told them — and what to do about it. Clever lines that blur the point lose to plain lines that land it. If you can't say the point in a sentence, the caption doesn't have one yet.
2. **Sustain the tension — don't resolve on line 2 (Value & Story).** The line after the opener *deepens* the loop (raises the stake, complicates it). The answer lands late, at the turn. Hand the payoff over on line 2 and you spend the curiosity — everything after reads as cleanup. **For CTA & Engagement there is no late turn — the opener loop runs straight into the ask/question. Don't manufacture a build; the loop earns the read, the ask collects it.**
3. **One red thread, momentum line-to-line.** One idea runs start to finish; every line hands off to the next. No second topic, no jargon detour. If a line doesn't pull the reader to the next one, cut it.
4. **Reads simply — show before you name.** Plain language a cold reader gets first pass. Never lean on an insider term they may not know — **show the concrete moment first, name the concept second** (show the verbal-yes-then-silence, THEN call it a "soft commit"). Clarity comes from the concrete picture, not the label. No forced connectors ("But…") announcing a turn — let cause flow into effect.
5. **Real or bracketed, never invented.** Every specific — number, client, scene — traces to `me.md` / `business.md` / `icp.md`, or becomes a `[bracket]` the client fills. Never fabricate. A bracket carries the *specific detail only* — the prose around it still has to hook and flow on its own. The bracket never carries the opener or the structural work.

**What changes by job = only the CLOSE and the LENGTH.** The opener + these five principles are universal. Length tracks what you need the reader to do: words are friction when you want action, runway when you want absorption.

- **CTA** → opens on the loop, then ONE ask tied to the real offer (`business.md`). Loop earns the read; ask collects it. Never let "short" collapse the opener into a label. Corpus default: **Comment [KEYWORD]** for a DM deliverable. *(shortest — every extra word is friction to the click.)*
- **Value** → lands the point. No offer. *(medium — needs room to build the turn and pay off.)*
- **Engagement** → setup, then ONE open question. STOP. Anything after the question competes with the reply box and kills the comment. *(shortest — words are friction to the reaction.)*
- **Story** → first-person arc, one beat per line, build to a turn, land on the meaning. *(longest, only if earned — the payoff IS the slow burn.)*

### 2c. Length — corpus-derived per job, hard cap enforced

Length is job-dependent, NOT a flat rule. From the corpus:

| Job | Target | Hard cap |
|---|---|---|
| Engagement | 5-25 words | 40 words |
| CTA | 15-40 words | 60 words |
| Value | 40-100 words | 150 words |
| Story | structured long-form | 300 words, only if every line earns it via the slow burn |

"Too long" is almost always a STRUCTURE failure (transcript-writing), not a word-count one. Fix by cutting to a different-angle complement, not by truncating.

### 2d. Line breaks are mandatory

One idea per line. Generous whitespace. 1-3 line paragraphs max. Dense single blocks underperform (see corpus mona.the.pa). Mobile readers scan.

---

## Step 3 — CTA (CTA job only)

Pull from `business.md` / `offers.md`: offer name, the real deliverable, the keyword. The corpus default is **Comment [KEYWORD]** routing to a DM deliverable — it spikes comments AND captures leads (see dr.rebecka.gardell: 3,079 comments on 77K views).

- Keyword = one short topic-relevant word (book / ENROLL / REAL TAX).
- Name the specific thing they get ("the framework", "my free tax resources that withstand an IRS audit") — never "link in bio".
- Match the script's CTA if one was set. Follow/newsletter/save are valid when no DM deliverable exists.
- One CTA. Don't stack three asks. (Business-card blocks — booking/locations — go BELOW the CTA, never in the first line.)

---

## Step 4 — Voice match (highest-failure step)

Re-read `context/voice-guide.md`, then apply per-line:

1. **Tone** — sounds like the client talking to one friend, not performing.
2. **Signature phrases** — woven where they fit, never forced.
3. **Client banned phrases** — zero tolerance.
4. **Rhythm** — vary sentence length; no uniform block.
5. **Recognition test** — remove the name: would someone who knows the client recognize the voice?

Every caption contains at least one detail that could only come from THIS client — a number, named mechanism, real experience, or audience-specific phrase from the context files. **Never fabricate** (see Step 5).

---

## Step 5 — Fit-check via `business.md` (never fabricate)

Before output, judge: *"Would a [profession from business.md], given their niche's professional + regulatory norms, actually post this?"*

- **🚨 Never fabricate first-person claims.** Any "I've done X" / "my client did Y" / "I've seen Z" must trace to `me.md` / `business.md` / `icp.md`. If not there → strip the line, don't soften.
- Implies personal experience with a condition the creator only treats in others → fails for doctors/lawyers/therapists.
- Promises a specific outcome by a timeframe → fails for regulated (medical/legal/financial).
- Marketing-claim energy ("guaranteed", "the secret") / slang that breaks the register / combative peer-attacks → soften.
- **Compliance lives in the caption** for regulated niches (see colindaytoday SECURE Act block) — if the brand needs a disclaimer, it goes below the hook+CTA.

Same gate as hook-writer Step 3.5 and script-writer Step 5. Voice/energy stay; unsupported claims get neutered.

---

## Step 6 — Hashtags (MANDATORY — always in the output)

Hashtags ship with every caption. Strategy is corpus-derived, NOT the old reflexive 5-10:

- **Default: 3-5 niche-specific tags.** Right for a sub-500K-follower account where discovery still matters. Pull from `icp.md` audience language + `business.md` niche — occupation+struggle combos, sub-niche terms (#strokerehab, #luxuryhomes, #taxtips), not broad category tags.
- **At true viral scale / huge accounts: 0-1 tags.** The biggest corpus reels (23M-33M views) used 0-1. Don't force tags onto content that doesn't need reach.
- **Never more than 5.** No corpus winner needed it; the one that used 8 had the weakest set.
- **Never aspirational/spam** (#millionairemindset, #success) — attracts bots, not buyers.
- **One broad tag max.** Use it to signal category, not to drive reach.
- **Rotate** — vary 2-3 tags across posts; same creator (foxterradesign) rotated tag count post-to-post. Don't paste an identical block every time.

If the caption is for a true-viral-scale brand AND `business.md` says reach isn't the goal, 0-1 branded tags is correct — state that choice. Otherwise default to 3-5 niche.

---

## Step 7 — Quality gate (internal — not shown to user)

Run before output. If any fails, fix and re-check.

1. **First-line curiosity-loop test (highest-weight gate)** — does the opener open a loop the reader can't close without reading on? Run all THREE (Step 2a): (a) **Label test** — could it be the video's title/thumbnail? If yes → FAIL. (b) **"Wait—what?" test** — does it force *which / why / what / where / how?* (c) **Clear-and-oriented test** — cold reader gets it first pass (no unexplained jargon) AND knows the world from the first 5-8 words. Clever-but-murky FAILS. A weak, murky, or ungrounded opener FAILS the whole caption no matter how good the body is.
2. **Body principles honored (Step 2b)** — (a) **one clear point** sayable in a sentence + what to do; (b) tension **not** resolved on line 2; (c) **one red thread**, every line pulls the next; (d) **show before you name** — no insider term leaned on before it's grounded; no forced "But…" turns; (e) every specific is **real or `[bracketed]`, never invented** — and brackets carry detail only, never the hook.
3. **Complement, not copy** — does the caption hit a different beat than the video? Could the reader skip the video and lose nothing? If yes → rewrite (unless silent-reveal niche).
4. **Length within the job's hard cap** (Step 2c).
5. **Job rules honored** — CTA has one clear ask from `business.md`; Value has no offer; Engagement ends on an open question with nothing after; Story earns its length.
6. **Voice + recognition test** (Step 4).
7. **Fit-check passed, zero fabrication** (Step 5).
8. **Hashtags present** — 3-5 niche (or 0-1 at viral scale), no aspirational, no >5.
9. **Line breaks** — no dense single block.
10. **AI-pattern scrub** — no "Let's dive in", "It's not X it's Y", "Here's the thing", "game-changer", "unlock", banned words from `.claude/rules/content-quality.md`. (The corpus itself contains one offender — mona.the.pa's "Let's dive into" — do not replicate it.)
11. **Connector + repetition check** — read each sentence aloud. Flag any clause that stacks the same connector ("and… and… and", "but… but") within a sentence or across two adjacent ones, and any key phrase repeated within 1-2 sentences (e.g. naming a term, then immediately re-quoting it). Rewrite to one connector and one mention. Connector-stacking and phrase-echo are the most common "reads clunky" failures — they pass the banned-words scrub but still sound like a stumble.

---

## Step 8 — Output

The user sees a clean caption, hashtags included. No scoring, no anchor names, no mechanic talk.

```
[Full caption text with line breaks exactly as it would appear on Instagram]

[hashtag line — 3-5 niche tags, or 0-1 at viral scale]
```

After the caption, one line: *"Want it sharper / shorter / more authority / warmer / less salesy? Tell me the direction and I'll rewrite."*

Save to `Intelligence/agents/brand-director/content-outputs/[topic-slug]-caption.md` (Apollo) — in client AIOS workspaces, follow the workspace's output convention.

---

## Audit mode (when the user pastes a caption for feedback)

Same shape as hook-writer / script-writer audit. Only feedback the client can act on — no scoring, no jargon, no anchor names.

1. **Match** the caption to the closest corpus anchor's job + niche (internal).
2. **Diagnose** the 1-2 load-bearing failures at the line level:
   - First line buries the topic past word 8 / doesn't survive the truncation cut
   - It transcribes the video instead of complementing it
   - Wrong length for the job (value essay where a CTA should be short; transcript where a complement should be)
   - Missing/forced hashtags; >5; aspirational
   - Closed loop on an engagement caption (gave the answer, so no one comments)
   - Fabricated or unsupported claim
3. **Output:**

```
CAPTION AUDIT — [first line of their caption]

What's working:
[1 line, plain language — the move they're already making]

What to change:
- [Actionable line-level fix: "Cut the recap of the video — the caption should add [specific different angle] instead." / "Move the topic to the first 5 words." / "Drop to 4 niche tags; #success is attracting bots."]
- [Optional second fix, only if load-bearing]

Sharpened version:
[A rewritten caption + hashtags they can ship as-is, job-aligned to the script.]
```

Test: could the client ship the sharpened version or rewrite their own with the same fix? If they'd need to ask "what does that mean", it's too academic — rewrite.

---

## References

| File | Purpose |
|---|---|
| `references/caption-anchors.md` | 28 real viral captions across 7 niche buckets, paired to the script anchors, + 10 cross-niche caption patterns. The load-bearing corpus. |
| `scripts/harvest_captions.py` | One-time build tool — Apify reel-URL → caption harvester. Used to build/expand the corpus. |

---

## Pairs with

- **script-writer** — upstream. After a script ships, script-writer offers "Want the caption for this?" → invokes this skill with the script in context, so job-detection + complement-not-copy fire automatically.
- **hook-writer** — the caption's first line uses the same first-5-8-words niche-anchor discipline.

---

## What changed in v4.2

- **CTA/Engagement openers no longer forced into a curiosity loop.** v4.1 made the loop opener mandatory for *every* job, which pushed CTA captions into fake "Lost the same X…? / Ever notice…" relatability warm-ups that buried the ask. Step 2a now carves CTA out: a CTA first line leads with the ask or ONE specific payoff tease, frictionless from the first word — never a loop or relatability hook. Validated 3/3 frictionless first-pass across fitness, finance, and custom-builder niches.
- **Register now splits by job (new Step 2 block).** Value & Story = first-person presence (the creator IN it — "I used to think…", "as an anesthesiologist, I see…"). CTA & Engagement = frictionless + specific, never confessional. Stops the cold-mechanic voice on value captions AND the fake warm-up on CTAs.
- **"Sustain the tension / build to a late turn" scoped to Value & Story.** It contradicted the 15–40-word CTA target; CTA & Engagement now run opener → ask with no manufactured build.
- **"Spoken, not composed" gate.** Mirrored clauses, "you didn't X, the thing did Y" frames, and designed metaphors are named AI tells — rewrite. Specificity is the credibility.

## What changed in v4.1

- **First line is now a mandatory strong + clear + oriented curiosity loop for every job** (was: one of three optional moves). Three tests: Label (can't be the video's title), "Wait—what?" (forces which/why/what/where/how), and Clear-and-oriented (cold reader gets it first pass + knows the world in 5-8 words). Both flat labels AND cryptic/abstract openers fail — they're the same root problem, abstraction. Loop strength is the highest-weight gate.
- **Step 2b rebuilt as five universal body principles** (was: per-job structure bullets): (1) one clear point sayable in a sentence; (2) sustain tension — don't resolve on line 2; (3) one red thread, momentum line-to-line; (4) reads simply, show-before-you-name (ground a term before leaning on it), no forced "But…" turns; (5) real or `[bracketed]`, never invented — bracket carries the specific only, prose still hooks around it.
- **Job now changes only the close + length, not the opener or body discipline.** Length tracks reader action vs absorption (Engagement/CTA short, Value/Story longer).
- **Gate updated** with the three-part opener test + a body-principles check. Validated across builder + syndication-attorney niches across all four jobs.

## What changed from v3

- Replaced abstract scaffolding (Attention Ladder, Reality Gap, 3 type-blueprints, 28-point scorecard) with a corpus of 28 real viral captions (`references/caption-anchors.md`) + write-fresh-against-anchor. Same pattern as hook-writer v5 and script-writer v5.
- Caption job (CTA / value / engagement / story) is now **detected silently from the script in context** — no per-caption type question.
- Context schema switched to AIOS lowercase (`business.md` / `voice-guide.md` / `icp.md` / `me.md`) — v3's `voice-core.md` / `positioning-core.md` retired.
- Length is corpus-derived per job with hard caps — fixes "too long" as a structure problem, not a flat word cap.
- Hashtags corrected by real data: default 3-5 niche (was reflexive 5-10), 0-1 at viral scale, never >5, never aspirational. Always in the output.
- Added Audit mode (was absent in v3).
- Script-writer handoff wired to pass the script in.
