# PE-R0-R02 — Comparative gameplay and knowledge-discovery research

**Research draft, 30 December 2026.** This compares Thor's four named
inspirations and additional knowledge-driven design references. It is
about design principles, not copying game code, assets, fiction, specific
recipes or proprietary mechanics. No game was installed or played during
this research. Store descriptions and developer documents establish
documented features, not comparative performance or project compatibility.

## The four original references

| Reference | Documented strengths | Project Evolution's distinct direction |
|---|---|---|
| ARK: Survival Evolved | [Studio Wildcard's game listing](https://store.steampowered.com/app/346110/ARK_Survival_Evolved/) describes survival in a hostile ecosystem, exploration, building and cooperative or solo play. The [original mobile announcement](https://survivetheark.com/index.php?%2Fforums%2Ftopic%2F336639-ark-survival-evolved-worldwide-release-for-ios-android%2F=&comment=1972704&do=findComment) describes adaptation of controls and gameplay for touch devices. | A changing environment makes knowledge useful, not merely collectible. Shelter and cooperation matter, but avoid survival timers and repetition that crowd out experimentation. Historical mobile features do not establish present cross-platform progression. |
| Skyrim | [Bethesda's official description](https://elderscrolls.bethesda.net/en-EU/skyrim/buy-now) emphasizes free exploration and character expression through the activities and abilities players choose. | Support multiple paths to become an explorer, creator or teacher. A character's capabilities should reflect what they have actually learned and practiced rather than a single level number. Original setting, story and characters remain necessary. |
| Minecraft | [Mojang's game overview](https://www.minecraft.net/en-us/article/what-minecraft) describes survival and creative play, resource collection, construction and crafting; its [crafting guide](https://www.minecraft.net/en-us/article/how-craft) describes an accessible recipe book and experimentation. | Simple world interactions should compose into personal creativity. A journal can record discovered relationships rather than provide every advanced recipe from the outset. Basic construction stays approachable even before specialized knowledge. |
| VRChat | [VRChat's introduction](https://hello.vrchat.com/welcome) describes shared worlds, social presence and desktop/VR/mobile access. The [cross-platform content guide](https://creators.vrchat.com/platforms/android/cross-platform-setup/) describes platform-specific representations of shared content. The [mobile experience guidance](https://creators.vrchat.com/platforms/android/android-best-practices/) recognizes different touch and VR inputs. | A world, character identity and committed progress can be shared while rendering and controls differ. Mobile and VR should have meaningful, accessible roles without hardware-exclusive progression. Do not assume that VRChat supplies a reusable game backend or that current console access is established. |

## Two useful knowledge-oriented references

[Outer Wilds' developer](https://www.mobiusdigitalgames.com/outer-wilds.html)
describes a world whose locations and mysteries change as time progresses.
Its [developer paper-prototype report](https://www.mobiusdigitalgames.com/news/demaking-outer-wilds)
explains testing whether players understand relationships between clues
before full visual implementation, and its
[journal design discussion](https://www.mobiusdigitalgames.com/news/planet-progress)
notes a move toward clearer visual organization of discoveries.

**Research implication:** Project Evolution should validate whether a
player can explain a newly discovered principle and use it again in a
different fictional situation, rather than only whether they clicked
the right interface. An original knowledge journal should identify
observations, relationships, unknowns, and learned explanations.
Do not reproduce the reference game's actual mystery, story or interface.

[Minecraft Education's Seymour Island lesson kit](https://education.minecraft.net/lessonsupportfiles/9724081487108682-Seymour-Island-Lesson-Kit.pdf)
is a published example of structured tasks designed around cooperative
learning within a sandbox. This supports examining learner roles and
guided collaboration. It does not validate Project Evolution's proposed
generational mechanic or imply educational outcomes from playing either
game.

## Observable feedback and operational lessons

- ARK's developer [2020 rate-change announcement](https://survivetheark.com/index.php?%2Fforums%2Ftopic%2F555584-community-crunch-231-an-update-on-genesis-pt-2-upcoming-balance-pass-and-official-rates%2F=&comment=2968193&do=findComment)
  records an adjustment to resource/progression rates after an extended
  event. **Lesson:** measure time to meaningful discovery and creation,
  not merely how many resources a player collects. Make balance adjustable
  without resetting existing progress.
- The ARK team's [official save announcement](https://survivetheark.com/index.php?%2Fforums%2Ftopic%2F706043-community-crunch-382-official-server-saves-and-community-corner%2F=&comment=3531398&do=findComment)
  describes distributing historical server saves with different hosting
  routes. In [public community discussion](https://survivetheark.com/index.php?%2Fforums%2Ftopic%2F685205-closed-ark-survival-evolved-official-servers%2F=&page=22),
  individual players asked about platform-specific access and locating
  their saves. **Lesson:** portable backups, documented data ownership
  and an independently verified restore experience matter; a download
  alone is not proof of playable continuity. Historical comments are
  individual experience, not representative survey data.
- Mobius Digital's [playtest reflection](https://www.mobiusdigitalgames.com/news/april-playtests-april-concept-art)
  records the challenge of testing exploration that depends on knowledge
  gained earlier. **Lesson:** independently measure beginner discovery,
  repeat-player proficiency and return after a gap. Do not use veteran
  players alone to test onboarding.
- VRChat's [official blocking and reporting guidance](https://help.vrchat.com/hc/en-us/articles/43880369459603-Blocking-Unblocking-and-Reporting-Users-in-VRChat)
  and [mobile optimization guidance](https://creators.vrchat.com/platforms/android/quest-content-optimization/)
  illustrate separate social controls and device constraints.
  **Lesson:** block/mute/report and consent-based learning are product
  boundaries before shared worlds, not an optional later polish step.
  Different device presentations require actual device measurements.

## Proposed original discovery journey for later scope review

A new character sees two abstract in-game materials with distinct
fictional properties. They examine a small shelf model, try arranging
the materials, and receive an understandable result. The character
records an observation (not a complete unlock), identifies the principle
with one optional clue, makes a useful decorative object, and
demonstrates the principle to a second willing fictional character.
The learner practices, then records their own understanding. Both
characters' fictional journals survive a local save/reopen, and the
community archive can be read by a later character.

This is deliberately safe and fictionalized. It uses everyday concepts
such as balance and observation, not real-world instructions for
hazardous construction, weapons, chemistry or manufacturing.
Player knowledge, fictional character knowledge, item possession and
proficiency remain distinct. An unavailable teacher cannot permanently
block a beginner: provide another discoverable in-game route.

The proposed later pilot measures time to first independent discovery,
how often hints are needed, whether a novice can transfer the idea
to a new comparable puzzle, whether the learner can complete the
later task, and whether save/reopen retains the committed world
and journal. Use opt-in test sessions with fictional data.
Compare the learning loop with a noninteractive recipe-list
baseline on paper before considering implementation.

## Boundaries and open questions

The first executable pilot remains locked to an owner-reviewed
small offline PC world. No large-scale multiplayer, cross-device account,
real player profiling, VR hardware purchase, paid asset, actual mod or
engine work is part of this research. The actual design, age/content
boundaries, target PC, physics fidelity, survival intensity, lineage rules
and device-specific capabilities remain decisions for the research and
planning review.

PE-R0-R02 evidence is prepared. PE-R0-R01, R03, R04 and R05 still need
separate research/owner review where applicable. Gates R, P and D are
not accepted.
