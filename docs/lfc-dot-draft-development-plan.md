# Project Evolution — draft development plan

**Priority 5 · Owner approved pre-development gate sequence · December 25, 2026**

## Vision

A persistent survival/RPG/sandbox/social world combining discovery, player-built environments, social interaction and generational transfer of knowledge. A player must learn, discover or be taught skills and crafting concepts instead of always starting with a complete recipe list. Later, one account may connect PC, mobile, console and VR experiences with intentional device-specific capabilities. References to other games describe inspiration only; all implementation and assets should be original or properly licensed. See [original concept](planning).

## Current state

Baseline `80ac33df8bc7c9c814688b77aa9daada0fd5e7a0` contains only a planning concept. No engine, client, server, assets, multiplayer system or performance baseline is present. Work exclusively on `lfc-dot-evolution-dev`; preserve main.

## Mandatory pre-development gates

**Research, planning, and draft are distinct sequential phases; no implementation begins before each is documented and owner-reviewed.** The existing concept remains the vision, not a fixed engine choice or an approved build.

### R — Research phase (OPEN — owner approved to proceed)

Owner approval recorded December 25, 2026. Research only; later phase gates remain locked. No research deliverable is implied complete.

- Recover the original concept discussions and clarify the desired experience, audience, gameplay loop and cross-device ambition. Examine public official docs, gameplay descriptions and community feedback for survival, RPG, sandbox, social and educational game systems, including the named inspirations.
- Compare feasible engine/toolchain options, platform and input constraints, physics/world simulation, accessibility, persistence, networking, moderation and licensing. Identify performance/hardware requirements and tradeoffs; distinguish aspirations from currently available capabilities. Do not copy protected code/assets or design unsafe real-world crafting instruction.
- Research ways to represent fictional discovery, learning, knowledge transfer and generational persistence while preserving enjoyable play. Compare failures players dislike (grind, inaccessible mechanics, loss of progress, unfair progression) and strengths worth adapting.
- Deliver: cited research dossier, engine/platform comparison, gameplay comparison, technical/creative risks, owner questions and recommended minimum pilot. Owner review unlocks planning only.

### P — Planning phase (LOCKED pending R)

Turn approved research into a versioned game design and project plan: genre balance, intended player loop, target platform and audience, scope of the first pilot, engine decision, map/physics constraints, knowledge rules, accessibility, moderation/privacy requirements, asset and build strategy, phase/slice order, acceptance measures and realistic non-goals. Record what is deferred; compare alternatives and present decision points to the owner. Owner approval unlocks draft only.

### D — Draft phase (LOCKED pending P)

Create the draft design specification before coding: original setting and design sketches, flow diagrams, player/onboarding/UI mockups, conceptual data and knowledge graphs, fictional resource/crafting examples, safe persistence and progression rules, test scenarios, performance measurement plan, rollback/recovery approach and implementation slice breakdown. Review the draft against the user experience and research evidence. Explicit owner draft approval is required before the first executable pilot or external service/toolchain commitment.

## Candidate implementation sequence (LOCKED pending draft approval)

1. **Design and feasibility.** Define the intended game loop, theme, target audience and age rating, procedural vs designed world, generational timescale, permanence of learned skills, player death/rebirth, teaching and consensual social mechanics, device capability matrix, accessibility and moderation needs. Compare engine options based on skill, hardware, licensing, physics, build/export pipeline and networking feasibility. Do not select a technology solely because it claims realistic physics.
2. **Offline PC vertical slice v0.1.0.** Build one small original world, movement, terrain, fictional resource collection, inventory, a simple shelter/creation loop and save/load. Use safe fictionalized crafting and educational abstractions, not real hazardous manufacturing instructions. Set explicit frame rate and latency targets only after measuring the chosen prototype.
3. **Discovery and learning.** Implement one small knowledge graph with prerequisites, observation, experimentation, discovery and consensual teaching. Preserve skill/knowledge progression through save/load; test locked prerequisites, repeated discovery and transfer across generations. Separate knowledge from item ownership; do not model private real-world personal records.
4. **World simulation.** Incrementally test bounded physics, survival needs, day/night, nonhazardous fictional crafting, construction and environmental consequences. Use deterministic fixtures and performance budgets; distinguish realism from gameplay abstraction.
5. **Multiplayer and social prototype.** Design authoritative game state, consent and reporting controls, scoped accounts and safe interaction; first use local/synthetic players. Test concurrent changes, reconnect, save integrity, moderation and privacy. No public launch or real user collection until approved.
6. **Device expansion.** Once PC loop, networking and identity model are independently validated, prototype mobile companion capabilities, accessible input and console/VR based on confirmed platform/toolchain access. Synchronize only necessary game state; separate device-specific interaction from shared progression. No promise of simultaneous cross-platform release.
7. **Release readiness.** Original/authorized assets, accessibility, documented build, performance, backup/recovery, privacy, moderation and capacity tests. Explicit owner release gate.

## Vertical-slice acceptance

A player can enter one offline scene, explore, obtain safe fictional resources, discover one crafting concept, create one object, teach a second fictional character and save/reopen progress. Tests demonstrate locked prerequisites, recoverable invalid actions and persistence. No online accounts, production infrastructure, monetization or VR required at this gate.

## Decisions and non-goals

Confirm engine, genre balance, scale of the pilot, knowledge transfer mechanics, target audience, hardware budget and what “real world physics” means in practical gameplay. Defer MMO-scale networking, full cross-device parity, massive asset production and commercial release until the small loop is fun and measurable. This plan is a preliminary outline, not an approved draft specification; the three pre-development gates are required. It is not authorization for toolchain purchases, GitHub Actions, deployment or production services.
