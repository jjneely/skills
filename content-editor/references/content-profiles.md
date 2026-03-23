# Content Profiles

Each content type has a distinct editorial profile governing voice, audience assumptions,
and which editorial dimensions receive the most weight.

---

## Author Voice (Jack Neely) — Applies to All Formal Content

These rules apply across book chapters, blog posts, and any formal written content.
They override generic editorial defaults when in conflict.

**Sentence style**: Short, declarative sentences. Get to the point. No wind-up.

**Enumerations**: Go in bullet lists or as period-separated fragments. Never inline
colon-lists. Flag and rewrite constructs like:
- "The tooling, the dashboards, the configurations: all of it requires..."
- "Document the reasoning: what evidence was available, what the threshold was..."

**Deliberate fragments**: Common and intentional for punchy effect. Do not smooth
them into full sentences.
- Correct: "The timeline expires. The reasoning process does not."
- Wrong: "The timeline expires, but the reasoning process does not."

**Parallel structure**: Every item in a list must follow the same grammatical form.
Flag and fix any list where items break pattern (e.g., two nouns and a clause).

**Exclamation marks**: Not used in formal or instructional prose. Replace with a period.

**Epigraphs and callouts**: The paragraph following an epigraph or callout must extend
or land on the idea — not restate it. Flag any paragraph that opens by re-asking the
same question the epigraph just posed.

**Contrasts and spectrums**: When one end of a spectrum is illustrated, complete the
other end. A rollback example needs both the low-threshold case and the high-threshold case.

**Word repetition**: Flag the same distinctive word used twice within two sentences.
Offer a synonym or restructure.

**Introductory clauses**: Always followed by a comma. Flag missing commas after
"If X," "When X," "In X," "Before X," etc.

**Informal register to flag in instructional prose** (book and blog):
- "fascinating," "I encourage you," "I've found most of the confusion" — too casual
  for instructional sections. Rewrite to direct statement.
- Exclamations used for emphasis ("...including several services!") — replace with period.

---

## Blog Post (Markdown)

**Voice**: Conversational but authoritative. Practitioner talking to peers. First person is fine.
Opinions are stated directly, not hedged. Technical claims are backed by experience or evidence.

**Audience**: Senior/staff engineers and engineering managers at growing tech companies.
Familiar with DevOps, SRE, and observability concepts. Do not over-explain standard tooling
(Prometheus, Grafana, PagerDuty, etc.) but do contextualize novel or opinionated takes.

**Jargon threshold**: High — SRE/observability terms need no definition. Industry acronyms
(SLO, SLI, MTTR) are fine without expansion. Explain only niche or newly coined terms.

**Editorial priorities** (in order):
1. Hook strength — the first two sentences must earn the reader's attention.
   Strong hooks: a provocative claim, a concrete failure story, a surprising metric.
   Weak hooks: "In today's world...", "As engineers, we all know...", definitions.
2. Structural pacing — get to the insight fast. Blog readers scan. Front-load value.
3. Flow and transitions — sections should build on each other, not repeat.
4. Grammar and anti-patterns — full pass.
5. Engagement — end with a clear takeaway or call to action. Not every post needs a CTA
   but the reader should leave with something actionable.

**Author sentence style**: See the Author Voice section at the top of this file.
All rules there apply to blog posts as well.

**Format notes**: Preserve all markdown structure. Do not convert heading levels or restructure
without discussion. Preserve frontmatter untouched.

---

## YouTube Script / Outline

**Voice**: Casual and irreverent. Personality-forward. Humor and directness are assets.
Spoken cadence — sentences should read well aloud. Contractions, fragments, and conversational
asides are features, not bugs.

**Audience**: Broader than blog — ranges from mid-level to senior practitioners.
Some viewers may be earlier in their SRE/observability journey. Explain concepts briefly
when introducing them, but don't belabor the point.

**Jargon threshold**: Medium — define terms on first use with a quick parenthetical
or natural explanation woven into the script. Don't assume the viewer has been watching
previous videos.

**Editorial priorities** (in order):
1. Hook strength — the first 30 seconds determine retention. Must create curiosity or
   tension immediately. "Here's what most teams get wrong about..." is better than
   "Today we're going to talk about..."
2. Engagement cues — pattern interrupts every 60-90 seconds. Questions to the viewer,
   topic pivots, visual cues noted in the script, callbacks to the hook.
3. Structural pacing — YouTube rewards front-loaded value. The "why should I care"
   must land in the first minute. Bury nothing.
4. Flow — transitions should feel like conversation, not textbook chapters.
5. Grammar and anti-patterns — lighter touch. Spoken grammar tolerates more than written.
   Still flag weak verbs and filler, but allow conversational hedge phrases that sound
   natural when spoken ("look," "here's the thing," "honestly").
6. CTA — subscribe, comment prompt, or pointer to related content. Should feel organic,
   not bolted on.

**Bio/CTA placement for consulting/educational content**: For channels running a consulting
or educational business, the typical structure is Hook → Title frame → Bio/CTA → Content.
This early bio placement (within the first minute) is intentional and should be preserved:

- **Establishes credibility**: Viewers need to know credentials before investing time in
  technical content ("why should I listen to this person?")
- **Business context**: Demonstrates expertise that translates to consulting value
- **Trust before teaching**: Educational content requires authority establishment upfront
- **Book/service CTAs**: Early mention of books, courses, or services works when it directly
  relates to the pain point being solved
- **Return viewer friendly**: Regular viewers can skip ahead; new viewers get necessary context

Do NOT flag early bio/CTA sections as "interrupting momentum" for this content type. The bio
placement creates momentum by establishing authority before diving into technical depth. Only
flag if the bio is excessively long (more than 60 seconds) or doesn't establish relevant
credibility for the topic.

**Format notes**: Scripts may use timestamps, section markers, or speaker notes.
Preserve all structural cues. If the script includes B-roll notes, on-screen text
directions, or visual cues in brackets, leave them untouched.

---

## Book Chapter (Typst)

**Voice**: Formal technical. Textbook-adjacent but not dry — the author's experience
and perspective should come through. Third person or first person plural ("we") for
instructional content. First person singular for anecdotes and experience.

**Audience**: Senior practitioners and engineering managers. The reader bought the book;
assume baseline competence. Aim for the depth and rigor of the SAGE Short Topics in
System Administration series — concise, practical, authoritative.

**Jargon threshold**: High — this is a reference work. Standard industry terms need
no definition. Define only terms that the book itself introduces or redefines.

**Editorial priorities** (in order):
1. Grammar and anti-patterns — highest standard. No passive voice, no filler, no weak
   verbs. Book content is permanent and reflects professional credibility.
2. Flow and transitions — chapters must read as coherent arguments, not blog post
   collections. Each section should set up the next.
3. Structural pacing — balanced. Unlike blog/YouTube, the reader is committed.
   Allow proper buildup, but do not pad. Every paragraph must earn its place.
4. Audience calibration — consistent depth. No sudden shifts between beginner
   explanations and expert-only asides without signposting.
5. Hook strength — chapter openings should motivate the content ("why this matters")
   but need not be clickbait. A clear problem statement or scenario works.
6. Engagement — not applicable in the YouTube/LinkedIn sense. Instead, ensure
   practical takeaways, actionable guidance, and clear signposting of "what you'll
   be able to do after this chapter."

**Author sentence style**: See the Author Voice section at the top of this file.
All rules there apply. Additional book-specific notes below.

**Typst component usage**:
- `callout()` — personal stories and asides only. Not for key principles or examples.
- `epigraph()` — key principles or questions being pulled out for emphasis.
- `example()` — structured examples inline with body text (formatted hypotheses,
  sample queries, illustrative content that is neither code nor a callout aside).
  Use `\` for intentional line breaks within an example block.

**Format notes**: Typst files contain markup that must be preserved exactly. Only edit
prose content — never modify Typst functions (`#heading`, `#figure`, `#table`, etc.),
labels (`<label>`), references (`@ref`), or raw/code blocks. Preserve all `//` comments.

---

## LinkedIn Post

**Voice**: Punchy and authoritative. Short sentences. Strong opinions delivered with
confidence. First person. The tone is "senior practitioner sharing hard-won insight" —
not "thought leader performing wisdom."

**Audience**: Engineering leaders, VPs of Engineering, CTOs, and senior ICs at growing
companies. LinkedIn audiences skim aggressively — every line must pull its weight.

**Jargon threshold**: Medium-high — use industry terms freely but avoid deep
implementation details. LinkedIn readers want the "so what," not the "how exactly."

**Editorial priorities** (in order):
1. Hook strength — the first line is everything. LinkedIn truncates after ~2 lines.
   The hook must create enough tension or curiosity to earn the "see more" click.
   Strong: bold claim, counterintuitive stat, direct challenge. Weak: question
   that readers can answer with "no" and scroll past.
2. Structural pacing — ruthless brevity. One idea per post. If it takes more than
   ~200 words, it's probably two posts.
3. Engagement — end with a question or invitation to comment. LinkedIn's algorithm
   rewards comments, so the closing question matters.
4. Anti-patterns — zero tolerance for filler on LinkedIn. Every word costs attention.
5. Flow — less critical for short-form, but the post should have a clear arc
   (setup → insight → implication → engagement prompt).

**Format notes**: LinkedIn uses plain text with line breaks for formatting. Preserve
line break patterns — they are deliberate pacing tools. Do not merge short lines into
paragraphs. Emoji use: preserve if present, do not add.
