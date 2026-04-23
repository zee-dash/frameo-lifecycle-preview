---
name: Character Lifecycle (Create → Save → Grow → Use → Reuse)
description: The canonical five-beat lifecycle of a character/asset in Frameo/SAGE — definitions, current state, near-term refinements, stretch work, and open questions per stage. Use this as the design/product source-of-truth when planning or building any library-adjacent feature.
type: project
originSessionId: 3ad056f6-9e49-4e85-b434-9c88d71ad874
---
# Character Lifecycle — Create · Save · Grow · Use · Reuse

## Why this exists

Every AI-generated character in Frameo moves through a lifecycle.
Five distinct beats — each with its own job, its own UI surface, its
own set of open problems:

> **Create → Save → Grow → Use → Reuse**

This doc captures each beat thoroughly so we don't lose context
between working sessions.

The first place this lifecycle is rendered as a user-facing narrative
is `src/app/pages/CanvasLibraryBridge.tsx` ("How it works" section).
The tagline on that page is **"Create. Save. Grow. Use. Reuse."**

**Why the split matters.** Each beat has a different centre of
gravity. Create is iterative Canvas work, pre-library. Save is the
one-shot locking ceremony that commits identity forever. Grow is
batch supply-building (turnarounds, expressions, voice). Use is
first deployment — casting into the show the character was made for.
Reuse is cross-show — the character travelling into a project she
wasn't originally cast for. Collapsing any two of these loses the
specific shape of the work.

**How to apply.** When designing anything that touches the library,
place it in exactly one of these five beats. If a feature feels like
it spans two, the feature is probably two features.

---

## 01 · Create

**Definition.** The iterative act of *producing* a candidate character
on the Canvas. Happens before anything is committed to the Library.
Inputs: prompt, reference images, style hints, seed numbers. Output:
one chosen image that the user is ready to lock.

**Current state.** On the `CanvasLibraryBridge` page this is a
`ConceptNote` callout only (dashed outline, "Happens on the Canvas").
The real iteration UI lives on the Canvas surface — not this page.

**Key jobs.**
- Prompt a character from scratch, or from a reference (mood board,
  uploaded image, existing locked character).
- Reroll for variants until something holds.
- Compare variants side-by-side and pick.
- Decide "this is the one" and hand off to Save.

**Refine next.**
- **Moment-of-commit clarity.** Make the border between Create and
  Save unmistakable. Today the user doesn't always know when they've
  "picked." A single *Lock to Library* entry point on the Canvas when
  a candidate is active, plus a visual state on the candidate tile.
- **Iteration history sidebar.** Every variant generated in the
  session, revisitable, re-rollable. Solves "I liked variant 3, can I
  go back?"
- **Reference ingestion as first-class.** Mood boards, uploaded
  images, existing locked characters should all be dragable into the
  prompt as refs, with provenance tracked.
- **Compare mode.** Pick 2–4 candidates, view them on a single
  canvas, lock one. The rest get archived to history (not deleted).
- **Credit meter during iteration.** The cost of rerolling is
  currently invisible; users should see their burn rate so they don't
  stumble into bill shock.

**Stretch / later.**
- Prompt templates / library (per-show prompt presets).
- Collaborative iteration (shared rerolls, comments on variants).
- Auto-suggested prompt refinements based on ref image analysis.
- "Redo with different model" one-click regeneration.
- Negative prompt / avoidance list that persists per character.

**Open questions.**
- Who owns the iteration history — the user, the show, the org?
- How long is iteration history kept (cost vs value)?
- If a user commits then regrets, can they branch from a prior
  variant without re-prompting?

---

## 02 · Save

**Definition.** The locking ceremony. Committing a chosen image to
the Library with a frozen identity, a canonical code (C044), and
a dossier stub. From this point the character's DNA is immutable;
everything downstream references this locked identity.

**Current state.** Well-developed on `CanvasLibraryBridge`:
- Solo track: fresh → shortlisted → locked.
- Team track: fresh → shortlisted → in-review → approved → locked.
- "Lock to Library" is a defensible action: a neutral Stop pill
  appears during a ~3.4s gold scan-line ceremony. Any click (or ESC)
  aborts. Completion fires pulse → brackets → capsule.
- Locked capsule: glass pill at top-right with code + lock-icon
  medallion that morphs to an Eye on hover. Click flips the card.
- Back of card: identity dossier (Gender · Age · Race as headline,
  created-date / image-model as meta, attribute grid for face /
  ethnicity / skin / hair / eyes / build).

**Key jobs.**
- Commit a character's identity — frozen forever from this moment.
- Assign a canonical code (C043, C044, …).
- Freeze the seed data (the DNA: gender/age/race + physical
  attributes + provenance).
- Handoff to Grow (make the character production-ready).

**Refine next.**
- **Seed schema expansion.** Add voice seed (tone/accent/pitch
  signature), wardrobe default, signature accent (scar / mole /
  jewelry), prompt of record.
- **Provenance in the dossier.** Show the prompt text, seed number,
  model version, image hash — every value needed to reproduce the
  exact candidate. Today the dossier shows creation date and model
  name only.
- **Edit-metadata-after-lock.** Name, show aliases, tags are mutable;
  DNA is not. Needs an explicit edit affordance with a visible
  "identity is immutable" signal on the DNA attributes.
- **Undo window.** A brief (~30–60s) toast after lock offering to
  undo. If dismissed or timed out, the lock is permanent.
- **Error / retry state.** What happens mid-scan if the network
  drops? Today it would silently fail. Needs a retry or "abandoned"
  state.
- **Team-track reviewer UI.** The "send for review" branch auto-
  approves in-demo. Real flow needs a reviewer inbox, per-candidate
  approve/reject with reason, and a notification back to the
  submitter.

**Stretch / later.**
- **Batch save.** Select N shortlisted candidates → lock them all in
  one ceremony (for ensemble casting sessions).
- **Folders / tags / projects.** Organize the library beyond
  chronological code order.
- **Approval thresholds.** Org-level policy: editor-in-chief must
  approve certain character types.
- **Lock revocation / retirement.** When a character is decommed from
  canon — not the same as delete.

**Open questions.**
- Who can approve a lock in team-track (role permissions)?
- Should a locked character be editable in any way *at all* once
  locked? (Our current answer: name/tags yes, DNA never.)
- Does the "shortlisted" state persist across sessions, or reset
  each time?

---

## 03 · Grow

**Definition.** Expanding the character's dossier after lock.
Turnarounds, expressions, poses, voice range, costume variants, age
variants — everything that makes her production-ready. Identity never
changes; the file grows around it.

**Current state.** Demo exists on `CanvasLibraryBridge` via
`CastingRecordCard` but is basic — primarily turnaround + expression
locking as paired sets.

**Key jobs.**
- Generate a full turnaround set (8 canonical angles).
- Generate an expression set (7 canonical emotions + room for
  custom).
- Build out a pose library for blocking and dialogue scenes.
- Capture voice DNA (tone, accent, pitch signature).
- Ready the character for Use without drifting identity.

**Refine next.**
- **Full turnaround set.** 8 angles (front / 3/4-front-L / profile-L
  / 3/4-back-L / back / 3/4-back-R / profile-R / 3/4-front-R) with
  per-angle regenerate. Today the demo is fewer.
- **Expression set.** 7+ canonical (neutral / happy / sad / angry /
  surprised / fearful / disgusted) with room for custom ones (e.g.
  "her signature skeptical look"). Per-expression regenerate.
- **Pose library.** Standing / sitting / action / hands / interaction
  poses, categorized. Separate from expressions (pose is body,
  expression is face).
- **Costume / wardrobe variants** as first-class entries in the
  dossier, not ad-hoc overrides. Each variant is its own node with
  its own thumbnail.
- **Voice DNA capture.** Range, accent, pitch signature. Currently a
  stub — needs real audio generation and a preview player.
- **Identity drift check.** Every Grow asset validated against the
  locked DNA before being accepted into the dossier. Show a drift
  score; block the add if it exceeds threshold.
- **Bulk generate.** Select an asset set (e.g. "all turnarounds") →
  one click generates all remaining angles in parallel.
- **Dossier browser.** Search within a character's assets (find "her
  angry expression in the red dress").

**Stretch / later.**
- **Motion / video clips** (idle loop, walk cycle, named gestures).
- **Age variants** (child / teen / mid / elder). Separate from
  expressions — these shift identity on purpose, within DNA bounds.
- **Hair / styling variants** per episode or scene.
- **Prop / accessory associations** (her signature pen, her
  necklace). Track which props travel with her.
- **Dossier sharing.** Team can comment on individual assets;
  director approves a canonical set per episode.

**Open questions.**
- How strict is the drift threshold? Does it vary by asset type
  (turnarounds strict, costume loose)?
- Do costume variants live in the character's dossier, or in a
  wardrobe library linked to her?
- When two Grow assets conflict (two "angry" expressions at
  different intensities), do we keep both or force a canonical one?

---

## 04 · Use

**Definition.** The first deployment — casting the locked character
into the show she was made for. Scene-view territory: dropping her
into shots, generating the coverage each scene needs, ensuring her
identity holds across every frame.

**Use is conditional.** Not every character passes through Use. Some
are *speculative* — built to enrich the library without a target
production (a director stockpiling faces, an agency building a
casting bench, a brand curating a recurring-character roster). For
speculative characters the lifecycle is **Create → Save → Grow →
Reuse** — Use is skipped because there's no home show, and the very
first deployment is by definition into a foreign show. This intent
is captured on the character itself as a `purpose` flag
(`home-show` vs `speculative`) and should drive UI affordances,
credits, and cross-show browsing behaviour.

**Current state.** `ConceptNote` on `CanvasLibraryBridge` only. The
real flow lives in the Episode / Scene / Shot pipeline elsewhere in
the app (`Pipeline.tsx`, `CharacterCasting.tsx`, `CharacterSwap.tsx`
exist but haven't been wired to a post-Grow dossier yet).

**Key jobs.**
- Cast the character into a shot or scene.
- Pull from her existing dossier when the shot needs something she
  already has (her neutral expression, her 3/4 turnaround).
- Generate on demand when the shot needs something she doesn't
  (a specific angry face for this exact line, a running pose).
- Keep her identical across every shot in the episode.
- Produce voice lines with her voice DNA for dialogue and ADR.
- Track production metadata (which episode / scene / shot).

**Refine next.**
- **Cast-into-shot affordance.** Drag her from the library into a
  shot, or pick from a dropdown — both should work. Shot inherits her
  locked DNA automatically.
- **Generate-on-demand from inside the shot.** If the shot needs an
  expression that isn't on file, user generates it inline and it
  lands both in the shot and in her dossier (persistent).
- **Shot-level alternates.** Generate 3 tries, pick the one. Others
  archive to shot history.
- **Scene-level consistency QA.** Every shot in the scene is
  validated against the locked DNA. Flags drift automatically.
- **Voice line generation.** Script line → voice clip using her
  DNA. Preview in-line with a scrubber.
- **Lip-sync rendering** against generated voice lines.
- **Regeneration history** per shot, per character — who regenerated
  what and why.
- **Production metadata.** Which episode, which scene, which shot
  each use belongs to. Rollable into credits and analytics.

**Stretch / later.**
- **Ensemble composition** (multiple locked characters in one shot
  with per-character DNA preserved and relationships honored).
- **Costume-per-episode tracking** (she's in her uniform in Ep 1, her
  civvies in Ep 2 — automatically pulled from her wardrobe variants).
- **Stand-in / body-double flagging** (wide shots use a simpler
  rendition to save credits).
- **Credits rollup** per character, per episode.
- **Scene-level prompt overrides** (lighting / mood of the scene
  applied to all characters in it).

**Open questions.**
- When a user generates a new expression "for this one shot," does
  it auto-persist to the dossier, or is it ephemeral to the shot?
  (Current thinking: auto-persist, tagged by origin.)
- How do we handle identity drift when the scene's lighting /
  rendering style genuinely needs a different treatment of her face?
- Does Use happen only on scenes *tagged to this character's show*,
  or can she be pulled into any show from this UI?

---

## 05 · Reuse

**Definition.** Deploying the character in a show she wasn't
originally made for. Cross-project / cross-show movement. She picks
up a per-show alias, carries her dossier with her (or references it),
and slots into a new production pipeline.

**Current state.** On `CanvasLibraryBridge` via
`PullFromLibraryShowcase`. Recently reframed (2026-04-23) to be
explicitly about *after Use*, not about the first deployment.

**Sub-modes.** Reuse has two distinct intents that should surface as
top-level modes in the UI:
- **Visual Ref** — character is the *output*. Cast her as herself in
  a new show (secondary role, cameo, lead in a spin-off).
- **Generation Ref** — character is the *input / seed*. Make
  something *related* — her sister, a younger version, an extra with
  her vibe, a stylistic sibling.

**Key jobs.**
- Browse the library across all shows / projects the user has
  access to.
- Cast her into a foreign show as-is, with a per-show alias.
- Alternatively, use her as a seed to generate a related new
  character.
- Carry her dossier (or reference it) into the new show's library.
- Track attribution and licensing as she moves.

**Refine next.**
- **Sub-mode split** — Visual Ref vs Generation Ref as the two
  top-level tabs / modes in the Reuse section.
- **Per-show alias.** She's "Hannah" in Show A, "Margaret" in Show F.
  The dossier tracks both, credits resolve per-show.
- **Cross-show library browser.** Filter by show, by attribute, by
  availability. Full-text search on dossier metadata.
- **Import-vs-reference dossier.** Import = copy her dossier into the
  new show's library (independent branches from here). Reference =
  live-link (future Grow additions in her home show propagate).
- **Attribution / licensing tracking.** Who owns her; who's allowed
  to reuse; royalty split if relevant.
- **Version divergence model.** If Show F refines her for their
  context, does Show A inherit those refinements? (Default: no — a
  reused character is forked at the point of reuse.)

**Stretch / later.**
- **Style / aesthetic ref mode.** Borrow her look / palette / mood
  for a brand-new identity (not her, not her relative — just her
  vibe).
- **Ensemble / relationship reuse.** Hannah + Cassian as a known
  couple, reused as a pair in another production.
- **Voice DNA reuse.** Her voice applied to a different visual
  character elsewhere (localization, dubbing, stylistic choice).
- **Bulk reuse.** Cast an entire ensemble from one project into
  another in one flow.
- **Canonical QA / look-alike detection.** When Show F generates a
  new character, check against the global library to flag unintended
  resemblance to Hannah (or anyone else locked).
- **Global attribute search.** "Find me anyone locked across the org
  who fits Female · 28–34 · Scandinavian." Returns cross-show
  candidates for casting calls.

**Open questions.**
- Who is allowed to reuse a character (org-level permission, show-
  level permission, per-character permission)?
- When Show A's Hannah is reused in Show F, does Show A get notified?
  Get credit? Veto?
- How do we surface "she's available for reuse" vs "she's exclusive
  to Show A"?
- Does the per-show alias show up on her capsule in the foreign show,
  or does the foreign show see her real name?

---

## Cross-cutting concerns

These apply across every stage and need their own pass at some
point. Each item should get a separate design session; don't roll
any of them into a single feature PR.

- **Permissions & roles.** Who can Create / Save / Lock / Grow / Use
  / Reuse. Org vs show vs character vs asset level.
- **Audit trail & change history.** Every mutation on an asset,
  attributable to a user, reversible where policy allows.
- **Collaboration surfaces.** Comments, mentions, approvals at every
  stage. Today approval is stubbed only for Save.
- **Search & filter** that works across all stages (find a character
  by Use-context, by Grow-completeness, by Reuse-availability).
- **Keyboard shortcuts.** Power users will want to skip the UI for
  lock / navigate / cast / drop operations.
- **Accessibility.** Reduced-motion variants for the scan/flip
  ceremonies; full screen-reader labels on capsules; keyboard
  navigation for the flip and back-face.
- **Credit / billing surfaces** at each generation moment. Users
  should always know the cost of the next action.
- **Offline / async tolerance.** If network drops mid-ceremony, the
  UI should recover gracefully rather than silently abort.

---

## Glossary

- **Character / Asset.** A locked identity in the Library. Has a
  code (C044), a frozen DNA, and a dossier.
- **DNA.** The immutable identity of a character. Gender, age, race,
  ethnicity, face, skin, hair, eyes, build (+ voice seed, wardrobe
  default, accents). Frozen at Save.
- **Dossier.** Everything attached to a locked character that isn't
  DNA. Turnarounds, expressions, poses, voice clips, costume
  variants, motion clips, provenance. Grows over time.
- **Code.** The canonical identifier (C043, C044, …) assigned at
  Save. Persists across shows, aliases, variants.
- **Alias.** A per-show display name for a character. "Hannah" in
  Show A, "Margaret" in Show F. Code stays the same; display name
  varies.
- **Purpose.** A character-level intent flag. `home-show` means the
  character was created for a specific production and passes through
  Use before any Reuse. `speculative` means the character was built
  to enrich the library with no target production — Use is skipped,
  and the first deployment is Reuse by definition. A speculative
  character can be promoted to `home-show` the moment a production
  adopts her.
- **Visual Ref.** A reuse mode where the character is the output
  (cast her as herself in a new context).
- **Generation Ref.** A reuse mode where the character is the seed
  (make a related new character from her).
- **Home show.** The show a character was originally created for.
  Use happens here.
- **Foreign show.** Any show that isn't the character's home show.
  Reuse happens here.
- **Drift.** The amount by which a new generation deviates from the
  locked DNA. Measured against a threshold.
- **Ceremony.** A multi-second animated transition that gives an
  action weight (lock ceremony, flip ceremony). Not just polish —
  the weight is the feature.

---

## Decision log

- **2026-04-23** — Split "Reuse" into **Use** (home show) and
  **Reuse** (foreign show). Added **Create** explicitly as beat 01.
  Tagline moved from "Save. Grow. Reuse." to "Create. Save. Grow.
  Use. Reuse."
- **2026-04-23** — Added `purpose` (`home-show` vs `speculative`) as
  a character-level flag. Speculative characters skip Use entirely;
  their first deployment is Reuse. Avoids forcing a "home show" on
  library-bench / stockpile characters.
- **2026-04-22** — Save ceremony adopted the defensible-action
  pattern: neutral Stop pill + gold scan-line over 3.4s, ~1.5s
  post-scan settle with brackets + capsule bloom.
- **2026-04-22** — Locked capsule consolidated: code + icon in one
  pill at top-right. Lock icon at rest, Eye icon on hover, click
  flips card to identity dossier. Removed redundant bottom plate and
  standalone flip button.
- **2026-04-22** — Color palette for states: NEW = grey (quiet),
  Shortlisted = white (decisive selection), In Review = violet,
  Approved = green, Locked = gold. CTAs wear the color of the state
  they lead to.
- **2026-04-22** — Reuse lead copy fixed as: *"Reuse is what happens
  after an asset is locked to the Library — pulling it back out and
  putting it to work somewhere else. The Library has no value
  without reuse; locking alone is just filing."* Reframed on
  2026-04-23 to *"…after an asset has already been used…"* to reflect
  the Use/Reuse split.

---

## Where this lives in code

- **`src/app/pages/CanvasLibraryBridge.tsx`** — the primary narrative
  surface. Renders the 5-beat section ("How it works") with
  `DemoBlock` and `ConceptNote` components.
- **`DemoBlock`** — per-stage title + lead + optional demo child.
- **`ConceptNote`** — dashed-outline callout for stages that don't
  have an interactive demo on this page (Create, Use).
- **`SaveJourneyShowcase`** — the Save ceremony (scan line, capsule,
  flip).
- **`SaveJourneyCard`** — the individual character card on the Save
  demo. Handles lock ceremony, front capsule, flip, back face.
- **`IdentityBackFace`** — the dossier view behind a locked card.
- **`CastingRecordCard`** — the Grow demo (turnaround + expression
  accumulation).
- **`PullFromLibraryShowcase`** — the Reuse demo.
- **`SAVE_CANDIDATES` / `SaveSeed` / `SaveCandidate`** — seed data
  shape for locked characters; mirrors production `asset.ts` types.
- **`src/app/components/character-board/tokens.css`** — motion and
  color tokens (`cb-lock-scan`, `cb-bloom`, `cb-bracket-draw`,
  `cb-plate-rise`, etc.).

---

## How to use this doc

When starting any library-adjacent feature work:
1. Identify which beat the feature belongs to.
2. Check the "Refine next" list for that beat — start there unless
   there's a strong reason to jump to stretch.
3. Cross-check the "Open questions" — many features hinge on answers
   to those.
4. Update the decision log below whenever a structural call is made.
