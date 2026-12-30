# PE-R0-R04 — Learning, generational continuity and simulation research

**Project Evolution · Round 0 · 30 December 2026 · research prepared for owner review.** Companion to R02 comparative gameplay and R03 engine feasibility. This research identifies possible design directions and evidence questions, not a final knowledge architecture or an implementation authorization.

## 1. What research supports, and what it cannot establish

| Primary evidence | Finding and context | Design inference to test, not a proven game outcome |
|---|---|---|
| [Roediger and Karpicke, 2006, Psychological Science](https://doi.org/10.1111/j.1467-9280.2006.01693.x) | Two experiments with prose recall found benefits of repeated study after five minutes but stronger later retention after retrieval practice. | Offer a voluntary later recall or reuse opportunity. Don't equate immediate success or a confidence rating with lasting mastery. |
| [Chi and Wylie, 2014, Educational Psychologist](https://doi.org/10.1080/00461520.2014.965823) | The ICAP framework relates different kinds of engagement to learning; discusses empirical work on note-taking, concept maps and learners explaining ideas. | Let players explain, compare, record and collaborate, rather than merely clicking through a lesson. Avoid assuming all interactions are meaningful engagement. |
| [Dean et al., 2012, Science](https://doi.org/10.1126/science.1213969), [open author manuscript](https://pmc.ncbi.nlm.nih.gov/articles/PMC4676561/) | In a comparative staged puzzle task, children's progress was associated with instruction, imitation and cooperative behavior. | Make a predecessor's demonstration and helpful notes meaningful, not an automatic inheritance of every ability. This is a narrow experimental comparison, not a full model of society or generations. |
| [Physics Playground study, 2020](https://doi.org/10.1111/jcal.12473) | In a randomized educational-game study of 263 secondary students, level-delivery approaches did not significantly differ in learning; animated supports were predictive of better outcomes. | Provide optional short visual explanations and allow reasonable player choice. Don't assume an adaptive sequence is automatically better. |
| [Does embedding learning supports enhance transfer?, 2022](https://www.sciencedirect.com/science/article/pii/S0959475221001067) | 96 students played variants over four days. The supported version yielded a larger improvement on the farther-transfer measure, not the nearer-transfer measure. | A familiar solution and a novel but related challenge should be separate checks; retain null findings and evaluate real players only after scope and ethics review. |
| [Timing of learning supports, 2022](https://www.sciencedirect.com/science/article/pii/S0360131522001713) | Randomized support timing study found tradeoffs: support after a challenge could improve transfer measures despite poorer immediate game performance. | Compare optional hint before, reflection after, and unguided exploration in future pilot; balance enjoyment, frustration and discovery separately from puzzle completion. |
| [CAST UDL Guidelines 3.0](https://udlguidelines.cast.org/action-expression/) | Recommends alternative modes of expression, navigation and communication. | Allow a visual, text or interaction-based route to the same fictional concept, rather than compulsory speech or timed fine-motor input. |

The cited studies involve particular settings, tasks and populations; none evaluates Project Evolution. These are evidence for design hypotheses, not proof that the game's player understands real physics, makes a better inventor, or should be psychologically profiled. The initial pilot can validate game rules and usability only. Any later real-world educational research would need a separate informed-consent design, appropriate participants and privacy review.

## 2. Proposed distinction between knowledge and possession

Use one original curated concept vocabulary with stable independent references and explicit revision history. The [W3C SKOS recommendation](https://www.w3.org/TR/skos-reference/) provides a useful example of separating concept identity, labels and semantic relations; it is not a game prerequisite engine. A general related-concept link is not an unlocking rule. The [W3C PROV-O recommendation](https://www.w3.org/TR/prov-o/) illustrates how evidence, activities and responsible participants can be related. Neither standard is required as a software dependency by this research.

Candidate semantic layers for later evaluation:

- **Concept definition:** fictional concept, version, discoverable evidence types, optional explanatory text and language variants.
- **Required versus related:** directed required relationships are explicitly defined for a game action. Other encyclopedia relationships can link across subjects without granting knowledge. Test for impossible cycles, missing references and unreachable starting concepts before authoring larger catalogs.
- **Character understanding:** observations and demonstrated fictional mastery are separate from character skill fluency, which may improve through practice. Avoid one numerical score standing for everything. A player can remember what their former character learned without the new character automatically having performed the same actions.
- **Object or journal ownership:** the item may be acquired before understanding. Reading a relevant journal provides an accessible route to learning, not automatic access to every advanced action. If knowledge is unavailable, show the closest safe learning opportunity rather than an empty failure screen.
- **Evidence:** independent and progressive discoveries remain distinguishable. Repeated events do not grant endless experience; a new concept version need not invalidate all old knowledge.

Not a finalized schema. The R0-P02 and D02 decisions will choose precise structures, state transitions and retention policy.

## 3. Original paper scenario: the colored-block workshop

A bounded, clearly fictional world setting: a cartographer visits a workshop, finds two colored blocks representing imaginary materials, and sees a platform tilt when the blocks are arranged unevenly. The player explores a gentle toy-scale puzzle by moving blocks among three marked spots. The objective is visual balance in a fictional scene. No real material ratios, fabrication measurements, chemical transformations, weapons or other hazardous procedures are provided.

1. **Observe:** the scene supplies an understandable cue, such as a tilt indicator paired with an accessible text description. The journal records an optional observation; an observed clue is not yet demonstrated mastery.
2. **Predict and try:** choose an arrangement, view the game feedback, and revise. Failure resets only the toy-scale trial, not previously collected possessions. The player can request an illustration or low-pressure hint.
3. **Apply:** in a different layout, reach the same balance goal. The game records that the fictional action succeeded under the relevant game constraints. The result is not a real-world certification.
4. **Create:** a simple in-world display stand is unlocked and built from fictional components. Ownership of a completed stand alone would not demonstrate the prerequisite.
5. **Teach:** a consenting fictional learner requests help, sees a demonstration, then completes a fresh toy-scale variant. Lesson acceptance and successful application remain separate outcomes. The first pilot uses scripted fictional characters, not real player communications.
6. **Preserve:** record the discovery or lesson in a local journal and revisit it in another session. A successor can consult that record through an accessible retrieval route. Narration, labels and hints are optional; no compulsory typing, audio or fixed reflex timer.

The later design should examine whether this loop is fun enough to repeat voluntarily. It is not a proposal for a grinding task or an all-knowing automated tutoring model. A creator-authored fallback must allow a solo new player to progress when nobody else is present.

## 4. Generational continuity without arbitrary loss

Consider three mutually distinguishable policies for Thor's later review:

| Layer | Candidate behavior | Reason to test |
|---|---|---|
| World record | Preserve published in-game discoveries, locations and creator-attributed publications with revisions. | Communities can build upon earlier work. |
| Character record | Preserve a character's lived history and knowledge evidence when archived; successor consults records and practices selected skills. | Character identity has meaning without deleting the player's historical contributions. |
| Account convenience | Retain accessibility settings, control preferences and a discoverable timeline; avoid granting all character abilities through account identity. | The common account remains useful across devices, not an unexplained mastery shortcut. |

Do not choose mortality, mandatory succession, inheritance rights, decay schedules or economic transfer rules in this research. Compare voluntary succession, continuing one character and optional alternate character after the learning loop is verified. The user must be able to understand consequences before a later irreversible action. No actual time-dependent skill penalty while a player is away, and no requirement that a player find another real person to progress.

A journal can contain authored observation, explanation, illustrative artifact reference and source/revision. Preserve distinct fictional author and learner attribution. Shared records must not silently turn into verified truth; distinguish inventor claims from defined game-world evidence, and support correction and provenance. Private journal content remains private by default. Public sharing, social moderation and retention of actual account data belong to R05 and later gated design.

## 5. Bounded world simulation and safe educational fidelity

The desired world should feel consistent, but engine physics and safe fictional rules are separate. R03 identified candidate physics systems; no simulation has run. For the paper prototype, start with harmless abstract attributes: relative weight class, visual shape, flexibility category, stability response and a coarse condition state. These describe gameplay feedback, not material specifications or real manufacturing recipes. Use a small finite collection of objects, a constrained contact scene and clearly bounded outcomes. Measure conservation of virtual inventory and repeatability of semantic outcomes separately from numerical physics precision. Do not assume identical floating-point trajectories across engines or devices.

For later incremental research, add low-risk daytime lighting, weather cues, stylized plant growth, wear, resource availability and environmental consequences one at a time. A game rule may intentionally simplify reality for accessibility or performance. Record each abstraction, its expected observable effect, and what it omits. Explicitly exclude operational real-world hazardous instruction and any claim of validated engineering simulation. Keep real-world-inspired content safe and fictionalized.

## 6. Proposed evaluation matrix (not executed)

| Question | Later evidence |
|---|---|
| Can a novice reach the concept? | Complete the same safe toy puzzle through independently accessible cue, hint and alternate input routes. |
| Is observation different from understanding? | Before demonstration, a newly obtained artifact or read-only clue leaves the advanced action unavailable; after the required fictional activity, the specified action is available. |
| Is one mastered layout overfit? | Apply the same fictional rule to a changed, understandable layout; record unfamiliar and familiar performance separately. |
| Can teaching work without coercion? | Learner can decline or stop; accepted completed lesson is preserved only after the expected fictional demonstration. Solo fallback remains available. |
| Does journal succession preserve identity? | Record original author, version and learner; reopen in later session, consult with a successor; keep archived character history and independent successor progress. |
| Does persistence preserve consistency? | Resume a prior committed state after interruption. No duplicate fictional objects or repeated knowledge credit. Unknown records are explicitly unsupported, not silently discarded. |
| Can players enjoy it without real educational testing? | Voluntary approachable feedback, understandable clues, no forced quizzes, no surprise progression loss, accessible alternatives. Actual educational benefit would be a separate consented study. |

## Status and open questions

R04 research prepared for review with distinct hypotheses, a safe illustrative scenario and candidate later evaluations. No graph implemented, no world simulation, actual game testing, account development or player data collection. Player audience, fictional realism vs abstraction, character lifetime, inheritance and narrative-world choice remain owner decisions. Exact engine/toolchain and development hardware remain R03 blockers. R01 original vision recovery and R05 operations research remain separate; Gate R owner acceptance, then Gate P planning and Gate D design approval are still required. No code, SDK acquisition, CI, purchases or deployment.
