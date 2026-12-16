# EVOGEN — Preliminary technical research
2026-12-17. Companion to DESIGN_DECISIONS.md (32 approved decisions). Research only; no gameplay implemented. Architecture and roadmap are proposals, not final approvals. No experiments or device benchmarks executed. Source links below are reference entry points; exact current limits and permissions must be rechecked before implementation.

## 1. Creature editor
EditableMesh enables runtime geometry editing in principle, subject to device memory budgets, API enablement and asset permissions. EditableImage enables runtime painting, subject to memory and resolution limits (1024×1024 reported; recheck). Use modular anatomy graph, mesh deformation for proportions, mirrored transforms for symmetry, constrained sculpting, material/texture skin, internal organ data, joint configuration, modular cybernetics, rule-based generation and compatible hybridization. Separate authoritative creature blueprint (species, genetics, anatomy, organs, attachments, cybernetics) from visual mesh, rig, biological simulation, stats, locomotion and abilities. Avoid retaining editable objects for every creature. Fallback: modular parts and constrained deformation. Arbitrary anatomy, sculpting and painting are high-risk.

## 2. Rigging and locomotion
Automatic rig generation and IKControl for procedural limb posing and terrain foot placement; IK alone does not generate gait. Custom gait controller uses limb placement, joint limits, length, speed and terrain. Injuries disable limbs and trigger alternative gaits. Proposed movement order: biped/quadruped; multilegged/crawl/hop; slither/swim; climb/glide/fly; burrow/swing/roll/tentacles; jet/mechanical/hover/exotic. All 18 remain planned. Use selective physics and hybrid animation. Test arbitrary rigs and replication; no guarantees.

## 3. Multiplayer and persistence
Public lobby 20–50 players votes on world settings; private solo/invite worlds free to players using developer-created reserved servers. TeleportAsync group limit reported as 50; verify current limits and do not confuse teleport capacity with simulation capacity. DataStoreService for durable saves, MemoryStoreService for temporary matchmaking/votes/session coordination, TeleportService for routing, server memory for active simulation. Save seed, modified chunks, blueprints and meaningful simulation state, not every generated object. Restore world and calculate offline progression as configured; do not assume empty servers run forever. Respect storage/request budgets, design session ownership and recovery. 50-player performance unverified.

## 4. NPCs and ecosystem
Three simulation tiers: near detailed individual senses, combat, injuries, movement and decisions; medium simplified behavior and reduced update rates; distant statistical populations, migration, extinction, resources and evolution. State machines for simple actions, utility AI for competing needs, behavior trees for complex hunting/combat, goal-oriented planning for crafting/construction/research, bounded learning for adaptation. No LLM dependency. Autonomous civilizations very challenging; benchmark populations and transitions.

## 5. World generation
Seeded terrain/biomes, chunk manager, streaming, persistent modifications, regional weather/resources, underground/aquatic/aerial environments, later planetary regions. Instance streaming helps client memory/networking but does not replace world generation, persistence or simulation scheduling. Virtually infinite worlds experimental.

## 6. Biology and genetics
Functional abstraction rather than molecular simulation. Respiratory organs influence oxygen, metabolism and energy, then movement/regeneration/survival. All 13 approved systems remain planned. Genes affect anatomy, organ efficiency, resistance, traits, mutation, appearance and limits. Cybernetics use energy, durability and maintenance. Preserve all exclusions and deferred decisions in DESIGN_DECISIONS.md.

## 7. Performance
Physical target device Tecno Spark 10 Pro; proposed sustained 30 FPS (33.33 ms/frame) low preset, 60 FPS (16.67 ms) higher target, not measured. Low/Medium/High/Ultra/Maximum/Custom settings for creature detail, vegetation, shadows, animation, effects, view distance, textures. Quality must not change authoritative outcomes or confer unfair advantages. MicroProfiler and real-device tests. Stress test 1, 5, 10, 20, 35, 50 players progressively; measure frame times, memory growth, server time, network, saves and NPC performance. No fixed safe NPC count established.

## 8. Design references
Spore: modular creator, evolutionary freedom and procedural animation. RimWorld: injuries, organs, bionics, autonomy and emergent stories. The Isle: predator/prey, growth and immersive survival. Creatures of Sonaria: creature diversity and accessible Roblox survival. ARK: breeding, domestication, crafting and technology. Rain World: independent ecosystems and environmental storytelling. Path of Titans: multiplayer creature progression, abilities and exploration. These are design observations, not verified internal implementation details.

## 9. Security and moderation
Server authority for anatomy/genetics, stats, combat, inventory, progression, permissions and trade. Validate and rate-limit client requests; filter user text. Workshop needs reporting, moderation, bounded blueprint complexity and attribution. Investigate inappropriate shapes/textures and freeform geometry moderation before unrestricted publishing.

## 10. Preliminary feasibility
Feasible in principle: modular editor, abstract biology, genetics/evolution, classes/skills/perks, cybernetics, procedural terrain within limits, private saves within quotas, public voting. Custom engineering: procedural IK, automatic rigs, autonomous ecosystem. Experimental/high risk: arbitrary anatomy, runtime sculpting/painting budgets, virtually infinite worlds, autonomous civilizations. Unverified: complex 50-player simulation and low-end mobile performance. Interplanetary gameplay long-term.

## 11. Proposed roadmap (34 phases)
- 0 Technical experiments and benchmarks
- 1 Architecture and testing framework
- 2 Creature blueprint/anatomy data
- 3 Modular editor
- 4 Automatic rig generation
- 5 Procedural locomotion and IK
- 6 Basic survival and biology
- 7 Starter world and exploration
- 8 Integrated MVP and mobile testing
- 9 Advanced sculpting and painting
- 10 Complete locomotion expansion
- 11 Advanced biology and injuries
- 12 Genetics and reproduction
- 13 Evolution and adaptation
- 14 Classes, skills, perks and progression
- 15 Combat and senses
- 16 Inventory, resources and crafting
- 17 NPC intelligence
- 18 Dynamic ecosystems
- 19 Procedural world expansion
- 20 Objectives, events and storytelling
- 21 Multiplayer synchronization and security expansion
- 22 Persistent world storage expansion
- 23 Public lobbies and voting
- 24 Private worlds and administration
- 25 Workshop and social systems
- 26 Cybernetics and artificial evolution
- 27 Building and automation
- 28 Civilizations and research
- 29 Economy and diplomacy
- 30 Space and planetary expansion
- 31 Complete customization and accessibility
- 32 Large-scale testing and optimization
- 33 Polish, balancing and release

Basic networking, persistence interfaces, security and mobile tests start in foundation phases, not deferred until 21–22. MVP H+3+D+D: advanced creatures, editor + survival/exploration + locomotion, functionality before content quotas, incremental tested foundations.

## 12. Phase 0 validation gates (all pending)
T01 Runtime mesh: modify geometry in published test experience.
T02 Automatic rigs: functional 2-, 4-, 6-legged rigs.
T03 IK: walk, turn and traverse slopes without persistent foot sliding or joint instability.
T04 Anatomy changes: add/remove/resize limbs without corruption.
T05 Multiplayer: two clients observe equivalent anatomy and movement.
T06 Persistence: save and accurately reconstruct creature.
T07 Mobile: measure sustained performance over 15 minutes.
T08 NPCs: benchmark increasing populations and determine safe budgets.
Further quantify acceptance thresholds before execution. Experiments require approval.

## Reference entry points
- https://create.roblox.com/docs/reference/engine/classes/EditableMesh
- https://create.roblox.com/docs/reference/engine/classes/EditableImage
- https://create.roblox.com/docs/reference/engine/classes/IKControl
- https://create.roblox.com/docs/reference/engine/classes/TeleportService
- https://create.roblox.com/docs/cloud-services/data-stores
- https://create.roblox.com/docs/cloud-services/memory-stores
- https://create.roblox.com/docs/workspace/streaming
- https://create.roblox.com/docs/performance-optimization/microprofiler
- https://create.roblox.com/docs/scripting/security/server-side-detection
- https://create.roblox.com/docs/ui/text-filtering

## Status
Initial research, preliminary architecture, risk identification, proposed roadmap and experiment requirements documented. Detailed API/replication experiments, physical benchmarks, full 32-decision traceability and final roadmap pending. Next research priority: creature editor, automatic rigging and procedural IK. Existing RESEARCH.md, ROADMAP.md and MEMO.md require synchronization; this document does not silently overwrite them. No gameplay code changes.
