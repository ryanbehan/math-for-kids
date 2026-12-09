# Math Adventure

**Product and technical design · Phase 2 · December 8, 2026 · Approved**

[Approved requirements](requirements.md) · [Child experience](#1-the-first-five-minutes) · [Games](#3-game-and-curriculum-design) · [Learning rules](#4-lesson-selection-and-mastery) · [Decision Mode](#5-decision-mode) · [Parent dashboard](#6-parent-dashboard) · [Architecture](#7-system-architecture) · [Verification](#11-acceptance-and-validation)

## 1. The first five minutes

A child opens a picture book map, taps a waving rabbit, and hears “Can you give Bunny five carrots?” The child can move the carrots, change their mind, ask for help, or finish. The parent later sees exactly where assistance made a difference. The central question throughout the design is **can the child use this idea again without a prompt?**

### First visit

A parent sets up a household passphrase, chooses a generic avatar or local nickname, and pairs the current device. The game opens on a meadow. The first tap enables audio and shows how to move one practice carrot and undo the move. No score is recorded. A child can replay the animation or skip it.

The first mission has eight carrots, an empty basket, and a large checkmark. Narration repeats on demand. Nothing stops the child at five. The rabbit reacts only after submission.

| Moment | What the child experiences | What the parent can see |
|---|---|---|
| Six carrots submitted | “Let’s see if each carrot has a home.” Five spaces appear on request. | Independent first try, six given, five requested. |
| One carrot returned | “You found the extra carrot!” The rabbit eats and the path lights up. | Corrected with a visual cue. The original result remains. |
| Next problem | “Give Bunny four carrots.” The spaces disappear. | A separate first attempt with a new target. |
| Later visit | “Give each picnic guest a cup.” The child matches cups to guests. | A different task checking one-to-one matching. |
| Delayed check | “Put five shells in the boat.” No slots or automatic count. | Delayed set building if the time rule is met. A new illustration alone earns no transfer label. |

A child who finishes here can leave with a star. The game resumes at the next unfinished activity. No countdown, lost streak, or forced correction loop.

### Main screens

| Screen | Primary action | Secondary actions |
|---|---|---|
| Adventure map | Tap the large illustrated next stop or resume marker | Explore any available game, visit the companion, replay the introduction, open the parent lock |
| Play scene | Manipulate the scene, then press Done | Hear again, undo, ask for help, pause |
| Reflection | Show how the answer was found with objects, a drawing or a familiar strategy icon | Skip, see another way, continue |
| Rest stop | Choose another short activity or finish | See earned stars and a specific encouraging message |
| Companion’s workshop | Try on a costume or spend earned stars on decorations | Preview before buying, restore a previous outfit |
| Parent area | See what to practice tonight | Review evidence, assign practice, manage access, data and Decision Mode |

## 2. Visual language, controls and audio

**Art direction.** Use a hand-illustrated landscape with a winding path from the meadow to a pond, village and hilltop. The rabbit carries a satchel and changes pose to demonstrate a move, wait, or celebrate. Each stop has a distinct silhouette and a familiar prop. A sign, a sound and a shape identify the active stop. Decorative detail stays outside the work surface. The map is playful and the counting area is still.

Use warm ivory (#FFF8E8) for the play surface, dark navy (#18354B) for numerals, deep teal (#00685E) for primary actions, and apricot and gold for highlights. Use rounded, clearly differentiated numerals with a visible baseline for six and nine. Check contrast on the actual art. Use dark text on pale fills and white on dark teal. Give the adult dashboard a quieter version of the same palette.

**Layout.** In landscape, the companion and audio control sit to the left, the work surface takes the center, and the target basket or answer area sits to the right. In portrait, stack the prompt and work surface above a bottom action strip. Reserve room for browser controls and safe areas. On a small phone, group large quantities into tens and ones when the skill permits it. Never shrink individual touch targets to fit 120 loose objects.

- Child actions have at least 44 × 44 CSS pixels of hit area, with a larger Done button. Separate adjacent controls. Every drag also works by tapping a source and destination. Support mouse, keyboard, visible focus, screen reader descriptions, and undo before submission.
- Use static dots, frames and outlines while counting. Move only the selected object. With reduced motion, replace travel and confetti with a state change and a short sound. Never convey a correct answer through color, alternative text or audio before submission.
- Deliver locally hosted spoken phrases and number clips ordered from the same structured prompt as the picture. Use complete clips where joining words would sound unnatural. No microphone or cloud speech service. Independent checks replay the instruction verbatim. A narrated running count is instructional support.
- First tap unlocks audio. On a missing clip, offer replay and a silent demonstration using a different example. If sound is essential to the assessed task, offer another activity and record an unscored interruption. Pause background music during speech.
- Source original illustrations and free, redistribution-compatible art, sound and fonts. Keep a manifest with source URL, author, license, required credit, modifications and local filename. Reject missing rights or remote tracking. Put credits in the adult area. No external links in play.

Stars, badges, daily challenges, outfits and newly decorated regions acknowledge effort, return visits and completed activities. A correction can earn the same cosmetic reward as a first-try success. Each award has a unique event ID. No purchase, public ranking or learning prerequisite depends on rewards.

## 3. Game and curriculum design

The [R4 map](requirements.md#r4--cover-the-school-year) supplies the exact standards. A curriculum registry breaks each target into independently observable skills. Each entry records its grade band, prerequisites, supported representations, templates, difficulty dimensions, hints, home activities and evidence limits. A game is a setting for several skills. Only the skill directly elicited by an item receives primary evidence.

| Game | Play and teaching move | Independent check and standards |
|---|---|---|
| Feed the Animals | Move a requested subset, then use matching spaces if needed. | Give a quantity from a larger pile, including zero. K.CC.A–B |
| Underwater Adventure | Tap still fish in rows, circles or scattered groups. See small groups within larger ones. | Recount after rearrangement, compare groups or enter the total. K.CC.B–C |
| Balloon Pop | Pop numerals in order from different starting points. | Cross a decade, read a numeral, or produce the next number through 120. K.CC.A, 1.NBT.A.1 |
| Missing Number Mystery | Repair number sequences, true or false balances and equations with empty boxes. | Vary the missing position, including 7 = 4 + □ and □ − 3 = 5. 1.OA.B.4, D.7–8 |
| Block Workshop | Make bundles, trade ten ones, compare towers and join solids. | Build a teen, compare two digits, add within 100, find ten more or less, or subtract whole tens. K.NBT.A.1, 1.NBT.B–C, 1.G.A.2 |
| Math Garden | Plant, remove and rearrange flowers. Measure paths with identical tiles. | Solve a change story, order three lengths, compare indirectly, or find a gap or overlap. 1.OA.A, 1.MD.A |
| Treasure Hunt | Find hidden parts and sort finds into up to three groups. | Build or interpret a chart, compare categories, or complete a missing-addend story. 1.MD.C.4, 1.OA.A–B |
| Number Line Jump | Take equal jumps on a straight path. Count landing positions, excluding the start. | Choose a start, direction and distance or find the difference. 1.OA.B–C |
| Shape Detective | Sort by defining properties, rotate, draw, combine and recombine shapes. | Identify a rotated figure, construct a target, or share a whole equally. 1.G.A.1–3 |
| Bakery | Act out orders, read analog and digital clocks, and share cakes. | Solve stories with three addends, set hour or half-hour times, make halves or quarters. 1.OA.A.1–2, 1.MD.B.3, 1.G.A.3 |

The registry covers all 21 grade-one standards, including each subpart of place value. Kindergarten prerequisites and enrichment have separate reporting. Counting by tens is a prerequisite. Backward counting is support. Twos and fives are optional. Arithmetic within ten and solving within twenty have distinct evidence. Correct numeral selection cannot certify handwriting or spoken counting. Offer a parent-observed writing or speaking prompt, without storing voice or handwriting images.

### Finding the missing skill

Use short probes across visits. Begin with sets of one to five, then vary one feature at a time. Contrast ordering symbols with producing a set, recounting with stating the total, and matching the same number arranged differently with a genuinely changed group. Include zero, different sizes, one more and one less. For very small dot groups, allow another look. For larger groups ask the child to show parts. Never infer instant recognition from speed.

Record only observable patterns. Two similar misses on different items trigger a contrasting probe, such as a row after a scattered set. If the child struggled to move items in the rehearsal, repeat the controls lesson first. A single error produces help without a persistent label. A child can practice shapes or clocks while working on counting.

### Strategy library

Each strategy has a spoken demonstration, manipulable example, picture, symbolic connection when appropriate and home prompt. Introduce one unfamiliar strategy at a time. The following examples describe teaching interactions, never required solution paths.

| Strategy | Show the relationship | Try away from the screen |
|---|---|---|
| Touch, move, count | Move each shell once. The last number gives the total. | Move spoons between two piles. |
| See little groups | Outline three dots and two dots within five. | Find groups on a die. |
| Use a hand | Five fingers and two more make seven. | Show seven two ways. |
| Find empty spaces | Eight occupied places leave two to make ten. | Fill a drawn ten-frame with buttons. |
| Count on | Keep seven, then jump to eight and nine for 2 + 7. | Add two blocks to seven. |
| Find the hidden part | Seven bears in all, four outside, three hidden. | Hide counters under a cup. |
| Make ten | Move two from five to eight, leaving 10 + 3. | Fill a row of ten with extra counters. |
| Use doubles and near doubles | Pair 6 + 6 and find the extra one in 6 + 7. | Compare two rows of spoons. |
| Add nine using ten | Compute 10 + 4, then remove the extra one. | Add a temporary tenth block. |
| Step back through ten | Split five into three and two for 13 − 5. | Remove three objects, then two. |
| Count up for difference | Mark three landings from nine to twelve. | Count steps between two marked spots. |
| Turn it around | Check 13 − 8 with 8 + 5. | Rejoin two groups to verify the whole. |
| Bundle a ten | Add a bundle to fourteen and notice the unchanged ones. | Tie sticks in tens. |

**Instruction sequence.** Model 8 + 5 by sliding two berries into a ten-frame. Pause before showing 8 + 5 = 10 + 3 = 13. Guide 8 + 4. Offer 7 + 5 independently, then a later bus story with seven riders and five boarding. Once both methods are familiar, compare counting on for 9 + 2 with making ten for 9 + 8. Ask which felt easier. Accept any valid method. A correct result with no explanation leaves strategy unknown.

Hints progress from a noticing question to highlighting a group, modeling one move, then showing the complete solution. Store the highest level and the steps actually shown. Follow a modeled solution with a fresh item. A puppet occasionally double-counts an object or counts the starting square. Let the child repair the demonstration and finish with a correct model.

## 4. Lesson selection and mastery

### Building today’s adventure

A session aims for 10–15 minutes. The planner selects one item at a time, starting with a familiar success, then a focused lesson, a short mix of known skills and a new application. Resume the same session after a pause. A device reconnect or page reload does not create another session for mastery.

1. Respect the parent’s assignment and range, the child’s chosen accessible activity and the current lesson phase. If an assignment needs a prerequisite, offer a related scaffold and explain the conflict to the parent.
2. Form eligible choices from the skill graph. Exclude inaccessible interactions, invalid ranges, repeated items, premature strategy comparisons and cues that would spoil an independent check.
3. Within that set, prioritize a promised recheck, due review, a focused difficulty or an underrepresented domain as appropriate to the phase. Break ties by oldest exposure, then stable skill ID. Offer a harder application after independent success without waiting for formal mastery.
4. Save the local default. If Decision Mode applies, consider its choice only among equally eligible alternatives. Generate and validate the resulting item locally. Recompute after each submitted item.
5. After difficulty, simplify one dimension, such as layout, number range or unknown position. Return to the original skill in a fresh check. Pull a bounded selection of due work into each visit. Missed days never generate a compulsory backlog.

### Evidence and state transitions

An **item** is one issued problem. An **attempt** is one submitted response to it. First submission fixes the original result. A pre-answer coaching hint makes that start guided. Replay, undo before submission, larger controls and a blank drawing tool do not. An error followed by help remains an independent miss with a guided correction. Track assistance separately on each attempt.

| Display | Default transition |
|---|---|
| Not checked yet | No eligible observation. Parent-only skills retain their source label. |
| Learning | Some evidence exists. Show missing checks, successful representations and the number of distinct items. |
| Ready for a later check | Accuracy and representation criteria are met, with a fresh delayed success still needed. |
| Mastery demonstrated | At least four correct in the latest five distinct independent first submissions for the skill and band. Successful items span two sessions and two representations. The newest is a fresh success at least 48 hours after an earlier independent success in that band. |
| Review suggested | After mastery, one independent miss schedules a check. Two consecutive independent misses trigger renewed practice. Keep the original milestone visible. |

Use server timestamps for elapsed hours. Include earlier qualifying successes outside the five-item window when measuring the delay. Count intervening practice visibly. A different task or representation without a method cue can establish new application. Store this flag independently from delayed review. Cosmetic changes do not qualify. A guided item can be scheduled for review but cannot count as independent retention.

Use review intervals of 2, 4 and 8 days, then propose 16 and 30 days with a 30-day ceiling. Move one step after independent success on a due check. After difficulty, offer a fresh check next visit and restart the interval sequence on success. Store due dates across rule revisions. Parents can preview changes to thresholds and intervals before saving. Enforce at least two successful sessions, two representations and a positive delay. Recompute current status separately from dated historical decisions. No timing, attendance, badges or coins enter the calculation.

## 5. Decision Mode

**The council advises on teaching choices. The household server makes the decision.** A parent can refresh a library of advice about fictional classroom situations. During play, the local planner matches an observed need to that library. Every game, question, hint, score and report works with Decision Mode off.

### Two separate flows

```text
Parent refresh
  Approved fictional catalog → cost and permission checks → three independent requests per case
  Validated votes → versioned recommendation library in the household database

Child practice
  Local attempts → eligible activities and local default → optional library lookup
  Eligibility recheck → local problem generator → child response → local scoring
```

There is no provider request in the second flow. A mistake, a login, a due date or a change in mastery cannot trigger a refresh. The outbound component accepts a release catalog identifier and a provider ID. It has no interface for loading learner records or accepting text from the child or parent.

### Models and contract

All three receive the same teaching question, evidence invented for that case and identical ordered choices. Each has one vote. No fourth model synthesizes the result.

| Requested model | Function | Version handling |
|---|---|---|
| [openai/gpt-6-luna-decisions](https://openrouter.ai/openai/gpt-6-luna-decisions) | Select one permitted teaching action | Record the returned model identity and version when supplied. |
| [google/gemini-decision-1](https://openrouter.ai/google/gemini-decision-1) | Independently select from the same actions | Include explicit instructions with each question. |
| [~typesafe/jev-latest](https://openrouter.ai/~typesafe/jev-latest) | Independently select from the same actions | Preserve the tilde. This alias can move. Display the resolved revision or “Unknown.” |

Use the [OpenRouter Decisions API](https://openrouter.ai/blog/insights/what-is-jev/) at `POST https://openrouter.ai/api/alpha/decisions` with a structured `choice` question, as described in the [provider tutorial](https://openrouter.ai/blog/tutorials/how-to-use-jev/). The adapter translates the internal case into the provider’s current state and questions format. Confirm the alpha contract and pricing before enabling live dispatch. No conversational endpoint, fallback model, media attachment, external URL in the prompt or tool invocation is needed.

### Example case in the release catalog

The following is an internal record, independent of any household history.

```json
{
  "caseId": "count-once-scattered-v1",
  "standard": "K.CC.B.4",
  "goal": "Track each object exactly once",
  "fictionalSituation": "A fictional learner can move objects reliably and counts a row accurately but repeatedly skips scattered objects.",
  "question": "Which teaching activity makes it easiest to see what has already been counted?",
  "choices": [
    {"id": "row", "action": "Arrange objects in a row and touch each once"},
    {"id": "basket", "action": "Move each counted object into a basket"},
    {"id": "spaces", "action": "Match each object to one empty space"}
  ]
}
```

**Worked example, using simulated votes.** The local default is a row. Luna and Jev choose the basket. Gemini chooses the row. If the basket remains eligible, the child moves objects into it during teaching and then receives a fresh check without prompts. If a parent assigned a different exercise or the basket interaction cannot be used, retain the local selection. The dashboard shows the 2–1 vote and what actually happened. Nothing in the example is a claim about real model responses.

### Decisions the council may influence

| Local situation | Catalog alternatives | Constraint enforced locally |
|---|---|---|
| Loses place in scattered sets | Row, basket, matching spaces | Check controls first. A single slip is insufficient. |
| Counts a set but cannot produce a requested number | Make a subset, set a place per guest, answer how many | Keep each skill’s evidence separate. |
| Addition crosses ten | Ten-frame, familiar near double, number path | Check the operands and prior teaching. Teach only one new idea. |
| Needs help | Select a cue, demonstration or smaller step | Only the current hint level is eligible. Never leak the answer into an independent check. |
| Several reviews are equally due | Choose a skill, visual format or story problem | Preserve the due window, parent range and representation needed for evidence. |
| Ready to apply an idea | Choose a new task, hands-on model or home activity | A change of scenery alone cannot qualify as transfer. |

A council choice points to a locally authored activity ID. No model writes child-facing words or produces a scored answer. It cannot change assessment mode, prerequisites, difficulty bounds, mastery, correctness, review deadlines, rewards, settings or access rights.

### Vote processing and expiration

Normalize each result to requested model, reported revision, case ID, option ID, optional provider confidence, status and timestamp. Validate question identity, single-choice type, allowed option, response size and any supplied probability bounds. Ignore malformed replies, unexpected model substitutions, duplicate responses and unsupported options. Track unavailable, invalid and dissenting votes separately. Never treat provider confidence as evidence about a learner.

| Valid responses | Outcome |
|---|---|
| Three agree | Use the winner when eligible. |
| Two agree and one dissents | Use the winner and show the dissent. |
| Two agree with one missing or invalid | Mark partial agreement and use the eligible winner. |
| Three different choices, two different choices, or fewer than two valid votes | Keep the local default. |
| Catalog, curriculum or option definitions changed, or winner is no longer eligible | Ignore the recommendation and explain why. |

A refresh creates a new immutable batch. Never combine votes from separate batches to manufacture a majority. Validate all cases before activating the batch in one transaction. Cases without agreement use local rules. Show the refresh date and revision. A proposed 30-day expiry limits drift. Expiry never schedules another request. Turning the feature off invalidates pending dispatch permission, discards late results and immediately removes advice from selection. Removing the library deletes saved votes and leaves a local “recommendation removed” marker in past lesson history.

### Parent controls and spending

1. **Off by default.** The parent unlocks Settings → Decision Mode. Show the three providers, the exact fictional payload preview, ordinary connection metadata, remaining limits, and [OpenRouter’s privacy terms](https://openrouter.ai/privacy). A configured secret alone grants no spending permission.
2. **Preview.** Use a fixed catalog for each release. With N cases and one request per model per case, the maximum is 3N requests. For example, six cases mean 18 calls. The server calculates an upper cost bound for every request, including billable input, questions, output, fees and rounding. Display the total, currency, pricing source and timestamp. A typical-price estimate is insufficient for authorization.
3. **Authorize.** Require positive parent-set request and monetary caps per refresh and a remaining household budget. Bind confirmation to the catalog hash, prices, limits and expiring quote. If pricing, version risk, available credit controls or usage cannot support a reliable maximum, disable dispatch and explain why. A model listing alone cannot prove this condition.
4. **Reserve and run.** Reserve the entire worst case atomically in integer monetary units. A unique refresh ID prevents double spending from retries or simultaneous tabs. Recheck permission before every call. Use fixed HTTPS host and path, no redirects, bounded response sizes, a short timeout and zero automatic retries. A request already sent may still be billed after cancellation.
5. **Reconcile.** Record reported costs separately from estimates. Retain the reservation for unknown charges until reconciled. Do not resend an uncertain request after a restart. Release only verified unused amounts. If a new quote is required, wait for a new parent action. Never make a paid request for a health check.

The household server reads the credential from a runtime secret or an untracked local environment file. The cloud development environment can use its domain-restricted HTTP secret for separately authorized synthetic checks. The development secret does not provision a household deployment. Never give the browser a credential, proxy arbitrary requests, include a secret in an image, or send real attempts, identifiers, summaries, notes, recordings, profile data or device details in the educational payload. Default development and verification use simulated responses.

## 6. Parent dashboard

The first screen answers **“What should we practice tonight?”** It shows one recommendation, the observed evidence behind it, and a two-minute activity. Below it are independent starts, help used, later checks and new applications. Every percentage includes counts. Small samples show a limited-evidence note. A blank period shows “Not checked yet.”

**Example home card.** “Put six spoons on the table. Ask ‘How many?’ Spread them out. Ask ‘How many now? How do you know?’” Watch for recognition that the total stayed the same. Make it easier with three spoons and matching napkins. For a challenge, hide two of six and ask how many are missing. A parent can record “same total,” “recounted,” “needed help” or “not observed.” Home observations never change app scores.

| View | What it shows |
|---|---|
| Today and trends | Day, week and month filters using household time. Show submitted items, active minutes, first tries, hint use and comparable skill bands. |
| Skills | Curriculum coverage down to individual targets, untouched skills, current status, historical milestones, evidence still needed and due dates. Separate prerequisites and enrichment. |
| Session replay | Reconstruct a problem, reveal the submitted answer, attempts, hints, demonstrated steps, representation and source of any strategy claim. |
| Decision history | Local need, eligible options, default, votes or missing results, selection, override reason and later outcomes. Use local explanation templates. Do not claim causation. |
| Practice settings | Assign a topic, range and daily goal, adjust review settings with a preview, or enable accessible controls. No setting silently erases evidence. |
| Data and access | Lock, pair or revoke devices, export CSV, manage retention, back up, restore or delete. Separate model usage, limits and library removal. |

For independent accuracy divide correct independent starts by all independent starts. Apply the same formula to guided starts. Overall first-try accuracy counts all submitted items once. Hint use counts distinct items with any coaching hint, including after a miss. A miss corrected with help, an independent success and a pre-hinted success yield **1/2 independent, 1/1 guided, 2/3 overall and 2/3 with hints**. Report the correction separately. Delayed and new-application subsets may overlap, so never sum them as disjoint totals. Show observations, self-reports and unknown strategies distinctly.

## 7. System architecture

Use a single deployable TypeScript application. React and Tailwind render the child and adult interfaces. A Node.js service hosts the compiled assets and same-origin JSON API. SQLite resides on a persistent local volume. Docker Compose runs one application instance behind the household HTTPS endpoint. This keeps one authority for scores across tablets and computers without requiring an external account.

| Component | Responsibility and boundary |
|---|---|
| Child client | Render the public problem, manage local interaction, narration and pending submissions. No scoring authority or provider access. |
| Parent client | Present authenticated reports and controls. Clear protected state on lock, timeout or navigation back to play. |
| Curriculum and item engine | Own versioned skills, templates, strategy prerequisites, validators, solution rules and compatible presentation modes. |
| Lesson planner | Select the next eligible item from local evidence. Consult only locally cached advice. Record the decision. |
| Evidence service | Validate submissions, commit attempts, update mastery and due dates, and award cosmetics exactly once. |
| Reporting service | Derive comparable summaries from recorded events, preserve historical settings and produce protected exports. |
| Council adapter | Accept only approved fictional catalog entries. Validate votes, enforce reservations and handle provider failures. No dependence from scoring to this adapter. |
| Storage and operations | Apply schema migrations, transactions, device authorization, retention, consistent backups and restore verification. |

### API contract

All routes live under `/api/v1`. Validate request size, shape, role, profile ownership, state revision and allowed actions on the server. Opaque identifiers never substitute for authorization.

| Method and path | Result |
|---|---|
| POST /parent/unlock, /parent/lock | Issue or revoke a short-lived parent session. Lock also clears the local protected view. |
| POST /parent/devices, DELETE /parent/devices/{id} | Pair a device to an allowed profile with a single-use code, or revoke it. |
| POST /sessions, GET /sessions/{id} | Start or resume an authorized session with its active item and saved progress. |
| POST /sessions/{id}/next | Return the existing unfinished item or issue one new validated item. Repeated calls cannot skip a question. |
| POST /items/{id}/help | Persist the next hint before returning it. A plain replay is available from the original prompt. |
| POST /items/{id}/attempts | Accept an idempotency key, revision, response and bounded action evidence. Return the recorded outcome, accessible feedback and committed reward delta. |
| POST /sessions/{id}/pause, /sessions/{id}/finish | Save progress, pause the clock or close the session. Unsubmitted work is unscored. |
| GET /parent/reports, /parent/sessions/{id}, /parent/export | Return scoped aggregates, reconstructed history or CSV with defined columns and source labels. |
| PUT /parent/settings, POST /parent/assignments, /parent/observations | Save a versioned rule set, assignment or separate home observation. Reject conflicting revisions. |
| POST /parent/council/preview, /parent/council/refresh | Return an expiring bounded quote or reserve an approved refresh. Never accept an arbitrary model prompt. |
| GET /parent/council, DELETE /parent/council/library | Inspect usage and recommendations, or remove cached advice. |
| POST /parent/backups, /parent/restore, /parent/delete | Require recent authentication. Preview destructive scope and require a matching confirmation before replacement or deletion. |

Reject unauthorized requests without disclosing another profile’s existence. Return a conflict for stale state with an authorized reload option. A validation failure is distinct from a wrong math answer. A service outage returns a retryable status and never fabricates success.

## 8. Problem generation and validation

Each versioned template declares its skill, permissible bands, constraints, representation, narrative grammar, interaction, answer predicate, help ladder and independent verifier. A seeded generator chooses the mathematical structure before artwork. The server stores the resolved item as well as the seed so a later template update cannot change the historical question.

1. Select an eligible skill, representation and range. Sample valid number relationships before assigning the unknown. For a take-away story choose a whole and a removable part that cannot exceed it. For an unknown start, derive the start from the other terms.
2. Build the spoken prompt, visual arrangement, input affordances and scoring rule from the same facts. Deliver only the public projection to the child. Keep the answer predicate, distractor labels and unrevealed hints server-side.
3. Validate arithmetic, units, geometry, story consistency, audio availability and layout capacity. Use distinct plausible distractors such as the start square counted as a jump. A distractor is evidence for a follow-up question, never proof of a thinking error.
4. Compare a canonical fingerprint with recent exposure. Include the mathematical relation, target role and interaction, excluding names, colors and art. Treat swapped addends as equivalent unless order itself is being taught. Sample without replacement where practical. After bounded rejection, use a verified alternative or label an intentional review. Never silently expand a range.
5. Recheck visible layout on resize. If valid presentation is impossible, preserve the activity or replace it without scoring. Log a template error code only. A proven defect retires the affected revision and allows correction of derived scores with an audit record.

| Response type | Validity rule |
|---|---|
| Set construction | Compare the number of distinct selected objects with the target. An explicit empty set is valid for zero. An untouched unanswered field is absent. |
| Equation or partition | Evaluate both sides or compare conserved totals. For an open split of seven, accept all permitted pairs summing to seven, including reversed order unless positions matter. |
| Number path | Count signed unit moves from the origin. Assess the route only when the task explicitly asks for a route. |
| Time and measurement | Normalize clock positions to the requested hour or half-hour, including the hour hand’s movement. For measurement require equal aligned units without gaps or overlaps. |
| Geometry | Use snapping, grid coordinates, defining properties and equal areas for constrained tasks. Permit rotations where valid. Unconstrained drawings support explanation and remain ungraded unless a reliable validator exists. |
| Stories and data | Validate actor roles, totals, category counts, unknown position and units. Accept equivalent valid models. No automated interpretation of free speech. |

## 9. Persistence, concurrency and recovery

### Durable records

| Records | Essential fields and invariants |
|---|---|
| Household, profiles, devices and sessions | Opaque IDs, local nickname, avatar, preferences, role, authorized profile, hashed credential or session token, expiry and revocation. Never store the parent passphrase in plaintext. |
| Practice sessions and items | Profile, start and finish, active duration, phase, template and curriculum versions, seed, fingerprint, skill, standard, band, representation, resolved prompt, layout, answer criteria and due/application flags. |
| Attempts and support events | Item, submission ID, attempt number, server time, normalized response, correctness, first-result classification, disclosed hints, action evidence and source. Unique submission ID and unique item/attempt number. |
| Skill history and current summaries | Skill and band, evidence IDs, rule version, previous and resulting status, last independent success, next due time and reason. Summaries can be rebuilt. |
| Assignments, settings and observations | Versioned parent choices, effective time, supervised scope, structured home observation and evidence source. |
| Rewards and inventory | Unique earning event, cosmetic item, balance adjustment and purchase confirmation. No link from balance to score. |
| Council and local choices | Synthetic case revisions, refresh and quote IDs, votes, availability, reservations, reported charges and expiry. Store the learner-specific selection and overrides separately on the household side. |

**Write path.** Persist a pending response in a profile-scoped IndexedDB queue before posting. Use one random submission ID for all retries. Inside a single SQLite transaction, check authorization, return any existing receipt for that ID and identical body, validate item revision, append the attempt, update summaries, apply the unique reward and commit. Return the receipt only after commit. Reusing an ID with a different body is a conflict.

**Interrupted play.** An offline banner and a spoken cue explain that work is waiting to save. Preserve the pending item through reload and retry on reconnect. Do not offer a second scored item against an unconfirmed first result. Let the child exit or use explicitly unscored practice. If local storage is unavailable, warn before continuing and require a connection for scored play. Remove queued data after acknowledgment. Revoked devices cannot replay stale work.

**Concurrent devices.** Separate sessions can contribute independent items. For the same open item, the first valid transition wins. A second device receives the accepted state and a fresh item when appropriate. Its stale submission never becomes a retry, duplicate reward or silent overwrite. Use short transactions, foreign keys, write-ahead logging, bounded lock waits and one serialized writer. Pause active-time measurement on inactivity, page hiding and explicit pause.

**Compatibility.** There is no legacy application database. Create a versioned schema on first start. Before an upgrade, take a consistent snapshot, validate the migration on a copy and preserve previous item readers. Refuse write access from incompatible older software. Roll back with the matching application image and pre-upgrade snapshot. Never reinterpret an old answer with a new rubric silently.

## 10. Privacy, deployment and operation

**Household access.** Bind initial setup to a one-time local bootstrap credential. Store a salted Argon2id passphrase hash. Use secure, HTTP-only, same-site cookies, session rotation, rate-limited unlock, origin checks and anti-forgery tokens for writes. Use a short parent inactivity timeout, proposed at ten minutes, plus an immediate Lock control. Require fresh authentication for destructive actions. Clear reports on lock and prevent protected responses from entering shared browser or service-worker caches.

**Data minimization.** Keep only learning evidence needed for reports. Do not save voice, unstructured personal notes, full touch traces, advertising identifiers or real family examples. Keep logs to operation, status, duration and non-sensitive error codes. Exclude payloads, request headers, query values and secrets. Disable third-party analytics. Set a restrictive content security policy with same-origin browser connections. Render user-entered labels as text. Escape formula-like fields in CSV exports.

**Deployment.** Build a pinned production image from source with a narrow build context excluding environment files, private assets, data and backups. Run as a non-root user. Mount the database on local persistent storage and place encrypted backups outside the served directory. Terminate HTTPS on a household-controlled endpoint. Keep the service private to the household network. Expose only the web entry point. A readiness check verifies schema and database access without querying a provider. Network loss outside the household does not interrupt core play.

**Installable experience.** Offer a manifest, app icons and an offline shell on supported secure browsers. Cache only versioned static resources and licensed audio. Never cache reports, credentials, attempt responses or answer keys. Keep the current asset revision until the active item finishes. A home-screen installation does not promise full offline synchronization.

**Retention and recovery.** Keep the school year by default and present a parent review before pruning. Show retained categories, date ranges, storage locations and backup expiry. A parent can export, remove a profile or clear selected history after a preview and confirmation. Recompute summaries, clear associated pending work, revoke sessions and explain which older backups still contain records. Backups do not include runtime keys or live sessions.

Use SQLite’s consistent backup facility, with a checksum, schema version and content manifest. Verify integrity in an isolated directory before replacing live data. Freeze writes, take a recovery copy, restore atomically and check record counts and representative reports. Revoke old sessions and invalidate pre-restore queues. Keep Decision Mode off after restoration until spending history is reconciled so restoring an old balance cannot restart paid calls. On failure, restore the recovery copy and report the failure to the parent.

**Boundaries.** The source repository is public. Only synthetic examples, licensed assets and reviewed source belong there. Keep personal information out of file paths, commits, screenshots, issue reports and example exports. Cloud development, the household deployment and provider access have separate credentials and data. Reassess the [FTC’s COPPA guidance](https://www.ftc.gov/business-guidance/resources/complying-coppa-frequently-asked-questions) and applicable jurisdictional obligations before changing the audience or hosting model. This design makes no compliance certification.

## 11. Acceptance and validation

This section defines the evidence needed to validate the design. It reports no implementation or live model results.

| Requirement | Design sections | Evidence for acceptance |
|---|---|---|
| R1 · Starting point | 1, 3 | Order numerals correctly, oversupply a set, and receive a set-building probe. Verify spoken counting remains unchecked. |
| R2 · Strategies | 3 | Exercise all thirteen strategies with a model, action, picture and home use. Accept alternative solutions to 9 + 2 and 9 + 8. |
| R3 · Independence | 1, 3, 4 | Run the berry and bus sequence. Verify replay is neutral, modeled work stays guided and a changed illustration alone does not qualify as transfer. |
| R4 · Curriculum | 3, 6 | Check the registry against all 21 grade-one standards and their subparts, including untouched targets. Confirm enrichment never gates progress. |
| R5 · Adaptation | 4 | Replay histories with controlled timestamps at 47 and 48 hours, a single sitting, repeated representations, guided retries, post-mastery misses and changed settings. |
| R6 · Generation | 3, 8 | Validate at least 10,000 seeded items across every template against independent arithmetic, geometry and content checks. Include empty sets, narrow ranges, decade crossings, unknown positions, half-hours, rotated figures and equivalent partitions. Report coverage and failing seeds. |
| R7 · Persistence | 6, 9 | Reproduce the three-item scoring example, drop the acknowledgment, resend, restart and resume on a second device. Verify one award and one record per submission. |
| R8 · Parent guidance | 6 | Trace each metric to attempts. Verify home observations do not affect scores and the spoon activity includes easier and harder variants. |
| R9 · Accessibility | 1, 2 | Complete a session without reading or dragging. Check muted music, reduced motion, unavailable narration, focus, contrast and portrait/landscape changes. |
| R10 · Privacy | 7, 10 | Deny direct report and export access from play. Inspect network traffic and logs, verify lock and revocation, then exercise export and deletion with synthetic records. |
| R11 · Delivery | 7–10 | Install on a clean host, upgrade, restore into a clean instance, compare reports and complete the opening week scenario across devices. Supply deployment and parent guides. |
| R12 · Decision Mode | 5, 6 | Verify a 2–1 vote changes the actual activity. Compare equal response histories with mode on and off. Test partial agreement, splits, malformed votes, stale choices, overrides, missing credentials, exhausted limits, concurrent refresh, cancellation and uncertain charges. |

**Decision Mode release evidence.** Capture simulated outbound bodies for two unrelated synthetic histories and compare them for identical educational content. Confirm zero provider calls during play and while disabled. Compare each catalog choice with R1–R6, including ambiguous evidence and accessibility conflicts. Report ineligible choices, disagreements, local overrides and whether the final activity matched the teaching goal. A vote count alone cannot establish that a strategy helps children. Verify the current API contract and a reliable charge ceiling separately before any authorized paid evaluation.

**Experience evidence.** Distinguish browser emulation, physical iPad and phone use, desktop browser results, adult walkthroughs and a family playtest. Record which were actually completed. During a family playtest observe whether the child can start, recover from a mistake, request a hint, finish and return without reading help. Keep observations private. The most meaningful follow-up is an independent solution in a different setting days later.
