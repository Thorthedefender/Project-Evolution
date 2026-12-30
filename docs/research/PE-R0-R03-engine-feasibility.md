# PE-R0-R03 — Engine and technology feasibility (research)

**Project Evolution · Round 0 · 30 December 2026 · prepared for Thor's review, not engine selection.** Companion to the approved research/planning/draft sequence and PE-R0-R02. This is a dated comparison of public vendor documentation, not a benchmark, a purchase recommendation, a license acceptance, or an executable pilot.

## Candidate baseline, date and limitations

| Candidate | Public release verified | Proposed pilot language/runtime | Principal concern |
|---|---|---|---|
| Godot | 4.8 stable, 10 Dec 2026 | GDScript with ordinary 3D compatibility renderer initially | Large-world and console-specific engineering |
| Unreal Engine | 5.9, 10 Dec 2026 | C++ game-domain layer and simple Blueprint presentation | Editor/compile footprint, EULA, platform-specific fidelity |
| Unity | 6.7 LTS, 6000.7.0f1, 9 Dec 2026 | C#, supported nonexperimental player target, basic render pipeline | Proprietary licensing, package and runtime migration |

These are identifiable released baselines, not assertions that they are the newest patch on any later date. Before installation, independently record the exact selected patch/build, installer digest, export templates/build modules, compiler/SDK/runtime, supported OS, GPU/driver, license and all third-party package versions. No prerelease, beta, experimental extension or unreviewed update is required for the pilot. No source archives or toolchain packages were acquired.

## Engine comparison

### Godot

- The MIT engine license allows modifiable, redistributable engine code, while our original game content can be separately licensed. Preserve required engine and third-party notices. Godot's public [4.8 archive](https://godotengine.org/download/archive/4.8-stable/) offers standard and C# editors and separate export templates. Start with GDScript to avoid making a separate .NET dependency mandatory; evaluate a portable domain layer only if the pilot warrants it.
- [4.8 requirements](https://docs.godotengine.org/en/4.8/about/system_requirements.html) and [feature inventory](https://docs.godotengine.org/en/4.8/about/list_of_features.html) establish desktop, mobile, input, headless and graphics options. The Windows [download page](https://godotengine.org/download/windows/) lists OpenGL 3.3 / OpenGL ES 3.0 minimum-compatible graphics and recommends Vulkan-capable hardware. Driver compatibility and actual performance are unmeasured. Export templates can add up to about 1.5 GB depending on target selection; not the total storage budget.
- Use standard collision, bounded rigid-body interaction and separate gameplay rules. The [3D optimization guidance](https://docs.godotengine.org/en/4.8/tutorials/performance/optimizing_3d_performance.html) treats large environments as a separate resource/precision problem. Small areas first; evaluate chunk loading, precision and memory later. [Saving games](https://docs.godotengine.org/en/4.8/tutorials/io/saving_games.html) describes local serialization choices; neither JSON nor binary serialization alone makes interrupted saves recoverable. [3D export](https://docs.godotengine.org/en/4.8/tutorials/assets_pipeline/exporting_3d_scenes.html) documents glTF interoperability. Keep original source assets and stable game identifiers rather than binding all domain records to scenes.
- Important new evidence: the Foundation [announced on 4 December 2026](https://godotengine.org/article/godot-foundation-receives-donation-of-console-porting-technology-from-w4-games/) that W4's console porting technology is being transferred. It expects rollout in 2027, with access limited to developers licensed by the relevant console manufacturer. PS5 and Xbox Series support are planned; Switch remains in progress. Current [console support](https://godotengine.org/consoles/index.html) lists middleware/porting alternatives. This improves future feasibility, not current access or cost certainty. Don't assume the old 2024 answer is current, or equate future availability with approved console SDKs.
- [License](https://godotengine.org/license/) and [release policy](https://docs.godotengine.org/en/stable/about/release_policy.html): plan reviewed maintenance patches; Godot does not provide the same long-term support promise as a Unity LTS.

### Unreal Engine

- [5.9 release](https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available) introduces new platform features, including web, and revised source-sharing terms; do not treat experimental features as shipping-ready. The [December 2026 EULA explanation](https://www.unrealengine.com/news/whats-changing-in-the-unreal-engine-eula-with-5-9) and [licensing page](https://www.unrealengine.com/license) distinguish royalty-bearing distributed games from seat-based non-game uses. The ordinary game royalty is described as 5% on applicable lifetime gross product revenue above USD 1 million, with exceptions including eligible store/program terms. Source sharing is easier under the new EULA, but the engine is not MIT-licensed. Final owner/legal review of the actual applicable terms, product model and reporting obligations is needed; no EULA accepted and no money committed.
- [5.9 hardware and software specifications](https://dev.epicgames.com/documentation/unreal-engine/hardware-and-software-specifications-for-unreal-engine?application_version=5.9) recommend 32 GB system RAM, 8 GB graphics RAM and DX12-class graphics for development, with Visual Studio 2026 for general Windows development. The guide advises substantially more cores for local compile workloads; this is not a minimum game-player requirement. Verify the real development laptop, not the separate Unraid server. High-end lighting/ray-tracing options have additional GPU requirements; disable them for a comparable baseline.
- Chaos physics is documented in the [migration guide](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-migration-guide?application_version=5.9); [World Partition](https://dev.epicgames.com/documentation/unreal-engine/world-settings-in-unreal-engine?application_version=5.9) supplies distance-oriented streaming for large maps. These are credible tools, not proof of desired fidelity or concurrency. Use a tiny original map first, preserve authored interchange assets, and separate save schema from actors. [SaveGame](https://dev.epicgames.com/documentation/unreal-engine/saving-and-loading-your-game-in-unreal-engine?application_version=5.9) supports synchronous/asynchronous save slots; test consistency and recovery separately. [Networking overview](https://dev.epicgames.com/documentation/unreal-engine/networking-overview-for-unreal-engine) supports later multiplayer architecture research only.
- [Games and platforms](https://www.unrealengine.com/uses/games) describes console export requiring platform-holder approval. Mobile and XR rendering will require separate profile/device tests. Do not install all SDKs in the initial desktop pilot.

### Unity

- [6.7 LTS announcement](https://unity.com/blog/unity-6.7-lts-is-now-available) promises a two-year maintenance period and provides migration preparation for Unity 7. [Exact 6000.7.0f1 release](https://unity.com/releases/editor/whats-new/6000.7.0f1) lists Windows/Linux/macOS editors, mobile modules and conventional dedicated-server builds; some CoreCLR target modules remain experimental. Avoid those in a first comparison, and record the precise supported scripting backend and dependencies. Release notes also list outstanding platform issues; do not infer device suitability from module availability.
- [Plans](https://unity.com/products) identify Personal eligibility generally below USD 200,000 revenue/funding under their applicable rules. Confirm eligible entity and actual current terms before any activation. [Console page](https://unity.com/solutions/console) requires platform-holder approval and Pro or an eligible preferred-platform license; this is an independent budget and entitlement gate, not a free console export promise.
- Unity's [multi-scene physics documentation](https://docs.unity3d.com/es/current/Manual/physics-multi-scene.html) describes independent simulation scenes; compare a small scene and later test additive loading, object identity and resource lifetimes. Separate plain game-domain data and versioned save records from engine serialization, and preserve original authoring assets in neutral formats. A dedicated-server build module is not proof of an account backend or a scalable shared world. Exact 6.7 editor hardware requirements and target-specific SDK/package compatibility were not independently retrieved here; leave them unresolved instead of treating older manual requirements as current.

## Equal pilot protocol — proposed after Gates R, P and D

Use one reviewed development PC, same display resolution, comparable simple lighting, common original geometry/textures and the same fictional scenario. Input actions and semantic outcomes are identical; implementation APIs may legitimately differ. Use one bounded terrain area, two fictional resources, one small building interaction, one learner character, a journal and a local save. No network services, procedural continent, online accounts or VR hardware needed.

| Experiment | Evidence to retain |
|---|---|
| Clean local edit/build/export | Exact inputs, installed modules, execution time, artifact size, dependency and notice list |
| Movement, collision and interaction | Repeatable scripted or manually documented route; identical expected outcomes; keyboard and controller usability |
| Discovery, creation and teaching | Missing prerequisite rejected; learned concept distinct from possession; one creation/teaching event recorded exactly once |
| Save/reopen and interruption | Before/after semantic state, unknown save-version refusal, previously committed state preserved, no duplicate inventory or knowledge |
| Performance | Same PC, warmed and cold runs separately, frame-time median/95th percentile, CPU/GPU/RAM/VRAM use, loading and save time; several repeat runs |
| Ownership and portability | Original asset source, license manifest, engine-independent state export, rebuild instructions; actual target SDKs and license status recorded separately |

No arbitrary performance targets are asserted before hardware evidence. Measure each candidate fairly with minimal rendering features; record defects and limitations rather than normalizing away failures. A paper score is not an actual result.

## Decision and blockers

Godot is the first **evaluation candidate** for low-cost ownership and a bounded prototype. Unreal is the strongest alternative to evaluate if advanced 3D physics/rendering and built-in large-world tools become a demonstrated need. Unity remains a credible comparator for the multi-device C# workflow. Do not select the final engine before comparable evidence and explicit owner review.

- PE-R0-R03 research prepared; exact patch/toolchain inventory, development PC CPU/GPU/VRAM/RAM/free storage, OS and driver details remain unknown. Existing server specs are not editor specs.
- Actual SDKs, supported XR hardware, console developer entitlements and licensing/renewal costs need independent approval later. Mobile builds require real device and platform toolchain checks; iOS, console and VR cannot be accepted by desktop results.
- No engine installed or operated, no code/test executable created, no performance measured, no accounts opened, no payment, no vendor outreach, no CI/deployment. All research sources are public first-party documentation checked on 30 December 2026.
- Gate R remains unaccepted; R01 original vision recovery and R04/R05 research remain separate. Gates P/D still required before implementation. This research transaction provides a feasibility comparison and a repeatable future comparison design without pretending that the game exists.
