# Project Evolution — Round 0 scope and development plan (draft)

**Round 0 — Scope and development plan · DRAFT FOR THOR'S REVIEW · 27 December 2026 · Priority 5**

Project Evolution is a persistent survival, role-playing, creative sandbox and social world in which advancement comes from learning, inventing, teaching and preserving knowledge across generations. A single player account will eventually connect PC, mobile, console and VR, with meaningful device-specific abilities. Round 0 defines that vision, tests its feasibility on paper and produces a sequenced implementation specification. It does not authorize development, engine installation or deployment.

# 1. Original vision and current baseline

Thor's [original concept](https://github.com/Thorthedefender/Project-Evolution/blob/80ac33df8bc7c9c814688b77aa9daada0fd5e7a0/docs/planning) combines inspiration from ARK: Survival Evolved, Skyrim, Minecraft and VRChat: survival, RPG exploration, building, social presence, real-world-inspired physics, generational teaching, and discovery instead of an automatically unlocked recipe list.

The defining product promise is **human knowledge matters more than a conventional level grind**. Learning should feel like understanding a material, structure or relationship between objects, then sharing that understanding with other characters. Use original fictionalized content and safe educational concepts, not copies of reference games or operational instructions for hazardous real-world processes.

The [previous development plan](https://github.com/Thorthedefender/Project-Evolution/blob/lfc-dot-evolution-dev/docs/lfc-dot-draft-development-plan.md) establishes the owner-approved research, planning and draft sequence. Main is `80ac33d`; our dedicated branch is `6ca226d` (`lfc-dot-evolution-dev`). The repository contains only the original concept and draft development plan. No engine, executable, built game, assets, tests, server, account backend or performance measurements exist yet. All future authorized work stays on that branch.

# 2. Product pillars

## A world worth living in

- Original geography, terrain, ecosystems, weather and day/night rhythms. Geography and resource availability create tradeoffs, migration and exploration rather than arbitrary obstacles.

- Survival needs, meaningful environmental interactions, player-built shelters and evolving settlements. Realistic-feeling material behavior, weight, force, balance, movement and structures are prioritized where understandable and fun. Numerical accuracy and simulation detail are explicit design choices, not blanket promises.

- World history: player inventions, construction, social and settlement milestones leave persistent traces as characters and communities change.

## Knowledge as progression

- Knowledge is a separate game-state layer from possession of items, character skill proficiency or account progression. A character who has never learned a concept cannot use that concept's advanced function by default, even if they own an example object.

- Understand a principle by observing, exploring, combining safe fictional resources or testing hypotheses in game. Prior knowledge may unlock new branches; wrong or incomplete attempts yield meaningful feedback rather than mindless grind.

- Fictional teaching sessions let a knowledgeable character share a concept with a willing learner. Demonstration, practice and comprehension are distinct from simply transferring items. Make a novice route available even when no teacher is online.

- Generational continuity: journals, libraries, artifacts and community knowledge can persist after a character's lifetime, while selected skills or proficiency may require renewed practice. Rules for inheritance, death, reincarnation or lineage depend on owner review.

- Example: a character observes two differently shaped fictional blocks and learns a simple balance principle; they make a game-world shelf, demonstrate it to another character, and that character records the learned concept. This tests the mechanic without recreating a real manufacturing procedure.

## One account, different device abilities

- PC is the initial full gameplay reference: exploration, building, research, inventory, character interaction.

- Console later receives controller-appropriate gameplay, navigation and interaction, not a second independent progression system.

- Mobile later has an intentionally chosen experience: low-cost exploration or settlement, journal, teaching/learning and management activities as performance and controls allow. A companion-only mode is an option, not yet a decision.

- VR later focuses on presence, embodied interaction and creative collaboration, with comfort settings and accessible alternatives. A player without VR must not be systematically locked out of essential progression.

- Share only necessary account, character and world state across devices. Define device-specific abilities and limits explicitly so a hardware advantage does not become an unfair economic or progression advantage.

## Social world

- Cooperation, teaching, trade, settlement building, exploration parties and community-created stories. Character identity and social choices are player-controlled.

- Design moderation, privacy, consent, blocking, reporting and accessibility before public multiplayer; no collection of real-world personal information for character knowledge or skill profiling. Choose target age range and content boundaries before open social features.

- PvP, conflict, economy rules and community governance are owner decisions. Do not assume destructive interactions or mandatory competition.

# 3. Round 0 research transactions

**PE-R0-R01 — Vision recovery.** Consolidate original concept, available owner discussions and references. Define intended players, gameplay pillars, what counts as learning and the device-specific vision. Deliver confirmed/unknown requirements and source provenance.

**PE-R0-R02 — Comparative game research.** Study the four named inspirations and relevant original educational/sandbox games: exploration loops, building, survival, skill acquisition, social play, persistence, onboarding and community feedback. Separate confirmed documented mechanics from reported opinions. Record what to borrow as principles, what to avoid and what must be original.

**PE-R0-R03 — Engine and technology feasibility.** Compare Unreal Engine, Godot and Unity with version-pinned engine/toolchain, licensing, asset pipeline, local developer hardware, physics, world streaming, save formats, multiplayer and platform export constraints. Separate desktop feasibility from SDK-gated platforms. No downloads or paid commitments as part of this draft.

**PE-R0-R04 — Learning, generational and world simulation research.** Investigate safe educational game mechanics, knowledge graphs, prerequisite reasoning, player-authored journals, transfer and retention, character succession, material properties and simulation abstraction. Identify how to keep discovery enjoyable and accessible without hazardous how-to content.

**PE-R0-R05 — Interaction and operations research.** Survey input/accessibility expectations, multiplayer trust, moderation, privacy, performance and scale, asset ownership and cross-platform entitlement constraints. Deliver a cited research dossier, compatibility matrix, risk register and recommended minimum pilot. **Gate R: owner reviews research before planning.**

# 4. Round 0 planning transactions

**PE-R0-P01 — Core loop and world scope.** Choose initial perspective, visual style, setting, survival pressure, map scale, character goals and progression model. Document a complete first-session journey from discovery to creation to sharing knowledge. Reserve large-world and long-term content for later.

**PE-R0-P02 — Knowledge, invention and generation architecture.** Define conceptual states (unknown, observed, understood, practiced, teachable), prerequisites, progression evidence, safe feedback, teacher/learner consent, retention and inherited records. Specify how player knowledge, fictional character knowledge, proficiency and item ownership differ. Define character death and succession options rather than assuming permanent loss.

**PE-R0-P03 — World, physics and data architecture.** Define units, tick/time model, game-scale collision and material abstractions, ownership and persistence of world objects, versioned local saves, recoverable operations and deterministic tests for the selected scope. Separate game rules from engine rendering and device input. No claim of complete physical realism.

**PE-R0-P04 — Identity, devices and social architecture.** Define a future common account model, character/session identity, device capabilities, input methods, UI scaling, fairness, local-first state, shared-world ownership and the proposed multiplayer trust boundary. Plan privacy, reporting, consent and safety controls. Keep live accounts, external network access and monetization locked pending later approvals.

**PE-R0-P05 — Feasibility, delivery and acceptance.** Select an initial engine only after comparing actual constraints. Define pilot map, original asset manifest, development environment, build/export strategy, feature dependency order, independent tests, performance measurement plan, data recovery and target hardware. Deliver versioned project plan with estimates where evidence supports them and explicit non-goals. **Gate P: owner approves before detailed design.**

# 5. Round 0 draft transactions

**PE-R0-D01 — Original creative design.** Prepare playable-setting sketches, entity and world concepts, player experience storyboard, proposed menu/inventory/journal layouts and the PC reference input scheme. Include accessibility and later device mockups. All visual concepts remain original or properly licensed.

**PE-R0-D02 — Domain interfaces and simulation rules.** Draft conceptual schemas and state diagrams for worlds, entities, characters, safe fictional materials, learned concepts, skills, recipes, discovery, teaching, generations and historical archives. Include state constraints and expected outcomes for interrupted actions. Do not implement production code.

**PE-R0-D03 — Pilot acceptance and risk register.** Specify actual playable scenarios, expected outcomes, failure and recovery tests, save/reopen validation, learning prerequisite tests, fairness, beginner usability, performance measurement and rollback. Record what must be tested on actual devices later.

**PE-R0-D04 — Development queue and review package.** Produce original transaction identifiers, deliverables, dependencies, tests, owner gates, blocked-item disposition and artifact expectations. Identify the minimum first release candidate and explicit requirements for expanding its scope. **Gate D: explicit owner approval before any executable pilot.**

# 6. Proposed implementation rounds (locked)

**R1 — Offline PC foundation and first playable world.** Small original bounded scene, movement/camera, terrain, collisions, inventory, a few fictional resources and shelter/creation interaction. Versioned local saves, settings, input accessibility, failure handling and repeatable build. First playable v0.1.0 candidate; no online account required.

**R2 — Discovery, learning and teaching.** A minimal knowledge graph with observable prerequisites, practice, a safe fictional creation task, learner consent, teaching and persistence. A second fictional character learns the concept. Test missing knowledge, repeated discovery, successful teaching and resumed progress. Expand to further disciplines only after this distinctive loop proves enjoyable.

**R3 — Living world and deeper simulation.** Incremental weather, day/night, survival, terrain/material behavior, construction, resources and environment consequences. Tune complexity using measured frame/tick performance. Add world history and generation/succession mechanics in bounded, tested stages.

**R4 — Shared-world and social foundation.** Begin with isolated local multiplayer and synthetic accounts; establish authoritative game state, character ownership, concurrent changes, reconnect, safe consensual teaching/trade/community interaction and moderation. Explicit gate before external access or real accounts.

**R5 — Device-specific clients and connected progression.** Prototype mobile and controller/console capability from the confirmed PC loop. Develop VR interaction and comfort only after its hardware/toolchain prerequisites are confirmed. Prove one consistent progression record and fairness across supported devices. Each device has its own acceptance and release gate.

**R6 — Integrated alpha and readiness.** Combine survival, discovery, creativity, generational knowledge and social interaction; repeat persistence, migration, recovery, accessibility, load, moderation and device checks. Deliver original assets, manuals, signed build/release provenance where appropriate, and a separately approved release plan.

Round labels are candidate sequencing, not committed product versions or promises. Each round's actual transactions and deliverables are defined and reviewed before implementation.

# 7. Engine shortlist and initial evidence

**Godot** is a promising first-pilot candidate if low-cost, modifiable infrastructure is the leading constraint. Its MIT-licensed core and documented headless server exports align with an ownership-first workflow. Closed console SDKs require separate arrangements, so validate that path before committing to the final engine. [Godot FAQ](https://docs.godotengine.org/en/stable/about/faq.html) · [Dedicated server export](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_dedicated_servers.html) · [Console support](https://docs.godotengine.org/en/4.5/tutorials/platform/consoles.html).

**Unreal Engine** is a strong technical candidate if the eventual physics-heavy, visually complex world is the decisive requirement. Its documented physics and network replication systems provide credible options. Verify actual development hardware, implementation effort, target device costs, and current license before choosing. [Unreal physics](https://dev.epicgames.com/documentation/unreal-engine/physics-in-unreal-engine) · [Networking overview](https://dev.epicgames.com/documentation/unreal-engine/networking-overview-for-unreal-engine).

**Unity** is a credible alternative for diverse desktop/mobile/VR/console targets and a C# workflow. Its official console information notes platform-holder and licensing prerequisites. Compare ownership/control, maintenance and commercial terms against the other engines, without assuming console access. [Unity engine](https://unity.com/products/unity-engine) · [Console requirements](https://unity.com/solutions/console).

**Recommendation:** Evaluate Godot and Unreal first for the offline PC scene, keep Unity as a comparison, and score all candidates against the exact same small scene specification. Do not select an engine based on marketing or theoretical MMO capability. VRChat's own mobile optimization documentation illustrates why different hardware needs distinct content/performance constraints, rather than simply identical assets everywhere. [VRChat mobile performance guidance](https://creators.vrchat.com/platforms/android/quest-content-optimization/).

This is a shortlist for the approved research phase, not a completed evaluation. No engine was installed, tested or selected.

# 8. First playable acceptance target

A new character starts in a small isolated world. They explore, collect two safe fictional resources, discover a simple principle, create a useful object and teach a second fictional character. The learner stores the knowledge; a save/reopen preserves world objects, inventory and both characters' knowledge. Missing prerequisites prevent premature use; an interrupted operation preserves prior committed state; repeating the action does not duplicate items. UI makes the next step understandable without giving all knowledge away. The pilot is considered complete only when the actual playable path succeeds, not when menus or design documents exist.

Where fidelity is important, measure world response and performance on the selected development PC before setting a hard budget. Record frame-time distribution, load/save latency, memory and scene size under repeatable fixtures. Later multiplayer and devices have separate acceptance measures. No large map, real accounts, live payment, cross-platform release or hazardous manufacturing recipes are prerequisites for the first pilot.

# 9. Open owner decisions and risk register

- **Target experience:** realistic survival difficulty vs approachable creative sandbox; first- or third-person; visual style, accessibility and intended age range.

- **Knowledge realism:** how much genuine safe scientific/technical understanding versus game abstraction; what must be discovered, what can be taught, what remains accessible to new players. Do not turn the game into an unsafe instructional manual.

- **Generations:** character lifetime, inheritance and progression retention; is a new generation voluntary or an unavoidable game event? Avoid unreviewed loss of player progress.

- **World structure:** single persistent world, regional shards or separate private worlds; multiplayer scale target and host hardware. Do not promise an MMO before measuring a small shared-world pilot.

- **Devices:** which abilities specifically belong to mobile, console, PC and VR, how same-account progression is shared, and whether mobile is a companion or an active game client. Platform SDK/license/hardware access is unverified.

- **Engine and budget:** exact target PC hardware, performance targets and acceptable external engine/platform dependencies. No subscriptions, development kits, assets or hosting purchases approved by this draft.

## R0 closure

R0 is complete only when evidence, scope, platform choice, knowledge/generation rules, first pilot, design specification, acceptance tests, risk register and ordered implementation transactions have been reviewed and approved. Work one original transaction at a time; record real functional verification and do not substitute documentation or mockups for completed implementation. Any blocker is recorded with evidence and the prerequisite needed to resume. No CI, source publication, live player data, deployment, production accounts, purchases or other project work is authorized by this draft.
