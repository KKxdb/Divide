# DIVINE — Godot 4.x Project Architecture
> Hunter Academy RPG | Visual Novel | Dungeon Crawler | Relationship RPG

---

## CORE GAME LOOPS

```
DAILY LOOP (Academy Phase)
  Wake up → Check calendar → Attend classes → Free time
  → Social interactions → Evening activity → Sleep → Day advances

WEEKLY LOOP
  Mon-Fri: Academy schedule
  Weekend: Free roam / optional dungeons / bonding events
  Monthly: Exams / Tournaments / Rank assessments

PROGRESSION LOOP
  XP gain → Level up → Skill points → New skills
  → Rank assessment → Rank up → New dungeons unlocked

RELATIONSHIP LOOP
  Interact with NPC → Affinity +/- → Unlock bonding event
  → Bonding scene plays → Trust increases → Combo unlocked

DUNGEON LOOP
  Enter dungeon → Explore rooms → Fight monsters
  → Find secrets → Boss fight → Loot → Escape → Debrief

TEAM SYNERGY LOOP
  Party enters combat → Sync meter fills on combos
  → Combo threshold reached → Special team skill activates
  → Post-battle relationship shift
```

---

## PROJECT STRUCTURE

```
res://Divine/
│
├── autoload/                          ← Godot Autoloads (Singletons)
│   ├── EventBus.gd                    ← Central signal hub
│   ├── GameState.gd                   ← Global game state machine
│   ├── SaveManager.gd                 ← Save/Load controller
│   ├── TimeManager.gd                 ← In-game calendar & clock
│   ├── RelationshipManager.gd         ← All character relationships
│   ├── FactionManager.gd              ← Faction reputation tracker
│   ├── QuestManager.gd                ← Active/completed quests
│   ├── AudioManager.gd                ← BGM/SFX controller
│   ├── SceneTransition.gd             ← Fade/transition controller
│   ├── DialogueManager.gd             ← VN dialogue controller
│   ├── PartyManager.gd                ← Active party composition
│   ├── AcademySchedule.gd             ← Class/event scheduler
│   └── NotificationSystem.gd          ← In-game popups/alerts
│
├── systems/                           ← Reusable core systems
│   ├── event_bus/
│   │   └── EventBus.gd                ← All game signals defined here
│   ├── save/
│   │   ├── SaveSlot.gd
│   │   ├── SaveSerializer.gd
│   │   └── WorldState.gd
│   ├── time/
│   │   ├── Calendar.gd
│   │   ├── DayNightCycle.gd
│   │   └── ScheduleBlock.gd
│   ├── state_machine/
│   │   ├── StateMachine.gd            ← Generic FSM base
│   │   └── State.gd                   ← Base State class
│   ├── faction/
│   │   ├── FactionData.gd
│   │   └── FactionReputation.gd
│   ├── quest/
│   │   ├── Quest.gd
│   │   ├── QuestStep.gd
│   │   └── QuestTracker.gd
│   ├── notification/
│   │   └── NotificationQueue.gd
│   ├── camera/
│   │   └── CameraController.gd
│   ├── audio/
│   │   ├── MusicPlayer.gd
│   │   └── SFXPool.gd
│   ├── localization/
│   │   └── LocalizationHelper.gd
│   ├── input/
│   │   └── InputMapper.gd
│   └── pool/
│       └── ObjectPool.gd              ← Generic object pooling
│
├── characters/                        ← Character scenes & scripts
│   ├── player/
│   │   ├── Player.tscn                ← Root player scene
│   │   ├── Player.gd
│   │   └── PlayerController.gd
│   ├── npc/
│   │   ├── party_members/             ← Recruitable characters
│   │   │   ├── CharacterBase.tscn
│   │   │   ├── CharacterBase.gd
│   │   │   └── [character_name]/
│   │   │       ├── Kira.tscn
│   │   │       └── Kira.gd
│   │   ├── students/
│   │   ├── teachers/
│   │   ├── rivals/
│   │   └── antagonists/
│   ├── components/                    ← Reusable character components
│   │   ├── StatsComponent.gd          ← HP/MP/ATK/DEF etc.
│   │   ├── SkillComponent.gd          ← Active/passive skill handler
│   │   ├── StatusEffectComponent.gd   ← Buffs/debuffs
│   │   ├── RelationshipComponent.gd   ← Per-character affinity data
│   │   ├── EmotionalStateComponent.gd ← Fear/rage/joy states
│   │   ├── ConstellationComponent.gd  ← Patron star blessing
│   │   ├── RankComponent.gd           ← Hunter rank & XP
│   │   ├── InventoryComponent.gd
│   │   └── AwakenComponent.gd         ← Awakening events/stages
│   ├── portraits/                     ← Expression sprites
│   └── animations/                    ← AnimationPlayer configs
│
├── data/                              ← All game data (JSON + .tres)
│   ├── characters/
│   │   └── [character_id].json        ← Base stats, backstory, flags
│   ├── classes/
│   │   └── [class_id].json            ← Warrior/Mage/Assassin etc.
│   ├── ranks/
│   │   └── ranks.json                 ← F→SSS rank thresholds
│   ├── skills/
│   │   ├── active/
│   │   │   └── [skill_id].json
│   │   ├── passive/
│   │   │   └── [skill_id].json
│   │   ├── combo/
│   │   │   └── [combo_id].json        ← Requirements, animations, dmg
│   │   └── ultimate/
│   │       └── [skill_id].json
│   ├── constellations/
│   │   └── [constellation_id].json    ← Patron blessings & resonances
│   ├── traits/
│   │   └── [trait_id].json            ← Personality traits
│   ├── items/
│   │   ├── weapons/
│   │   ├── armor/
│   │   ├── consumables/
│   │   └── artifacts/
│   ├── monsters/
│   │   └── [monster_id].json
│   ├── dungeons/
│   │   ├── rooms/                     ← Room templates & configs
│   │   ├── bosses/
│   │   └── events/                    ← Hidden dungeon event triggers
│   ├── academy/
│   │   ├── courses/
│   │   ├── exams/
│   │   ├── clubs/
│   │   ├── events/
│   │   └── schedule/
│   ├── factions/
│   │   └── [faction_id].json
│   ├── quests/
│   │   └── [quest_id].json
│   ├── dialogues/
│   │   └── [dialogue_id].json         ← Branching dialogue trees
│   ├── relationships/
│   │   └── relationship_events.json   ← Bonding event triggers
│   ├── status_effects/
│   │   └── [effect_id].json
│   ├── loot_tables/
│   │   └── [table_id].json
│   └── balance/
│       └── balance.json               ← Tuning values (no hardcoding)
│
├── combat/                            ← Combat system
│   ├── core/
│   │   ├── CombatManager.gd           ← Turn/initiative/flow controller
│   │   ├── CombatResolver.gd          ← Damage calc, hit/miss
│   │   └── CombatLog.gd
│   ├── skills/
│   │   ├── SkillExecutor.gd
│   │   ├── SkillFactory.gd
│   │   └── SkillBase.gd
│   ├── combo/
│   │   ├── ComboSystem.gd             ← Sync meter, combo triggers
│   │   ├── ComboValidator.gd          ← Trust/emotion checks
│   │   └── ComboAnimator.gd           ← Cinematic combo handler
│   ├── status_effects/
│   │   ├── StatusEffectManager.gd
│   │   └── StatusEffectBase.gd
│   ├── ai/
│   │   ├── CombatAIBase.gd
│   │   ├── AggressiveAI.gd
│   │   ├── SupportAI.gd
│   │   └── BossAI.gd
│   ├── targeting/
│   │   └── TargetingSystem.gd
│   ├── aggro/
│   │   └── AggroTable.gd
│   ├── hitbox/
│   │   ├── Hurtbox.gd
│   │   └── Hitbox.gd
│   ├── vfx_triggers/
│   │   └── CombatVFXController.gd
│   └── arena/
│       ├── CombatArena.tscn
│       └── ArenaSetup.gd
│
├── dungeon/                           ← Dungeon system
│   ├── generator/
│   │   ├── DungeonGenerator.gd        ← Procedural layout engine
│   │   ├── RoomPlacer.gd
│   │   └── CorridorBuilder.gd
│   ├── rooms/
│   │   ├── RoomBase.tscn
│   │   ├── RoomBase.gd
│   │   └── templates/                 ← Handcrafted room prefabs
│   │       ├── room_combat.tscn
│   │       ├── room_treasure.tscn
│   │       ├── room_event.tscn
│   │       ├── room_elite.tscn
│   │       └── room_boss.tscn
│   ├── corridors/
│   │   └── Corridor.tscn
│   ├── entities/
│   │   ├── monsters/
│   │   │   ├── MonsterBase.tscn
│   │   │   └── MonsterBase.gd
│   │   ├── elites/
│   │   ├── bosses/
│   │   │   ├── BossBase.tscn
│   │   │   └── BossBase.gd
│   │   ├── traps/
│   │   └── interactables/
│   ├── events/
│   │   ├── DungeonEventManager.gd
│   │   └── DungeonEventBase.gd
│   ├── corruption/
│   │   └── CorruptionLevel.gd         ← Dungeon difficulty scaler
│   ├── minimap/
│   │   └── DungeonMinimap.gd
│   └── loot/
│       └── LootManager.gd
│
├── academy/                           ← Academy world system
│   ├── world/
│   │   └── AcademyWorld.tscn          ← Root academy scene
│   ├── classrooms/
│   │   └── Classroom.tscn
│   ├── training_grounds/
│   │   └── TrainingGrounds.tscn
│   ├── dormitory/
│   │   └── Dormitory.tscn
│   ├── cafeteria/
│   │   └── Cafeteria.tscn
│   ├── library/
│   │   └── Library.tscn
│   ├── arena/
│   │   └── AcademyArena.tscn
│   ├── clubs/
│   │   └── ClubRoom.tscn
│   ├── events/
│   │   ├── AcademyEventManager.gd
│   │   └── EventBase.gd
│   ├── schedule/
│   │   └── ScheduleManager.gd
│   ├── exam/
│   │   └── ExamSystem.gd
│   └── npc_routines/
│       └── NPCRoutineController.gd    ← Daily NPC behavior
│
├── relationship/                      ← Relationship system
│   ├── core/
│   │   ├── RelationshipCore.gd
│   │   └── AffinityLevel.gd
│   ├── events/
│   │   ├── BondingEventTrigger.gd
│   │   └── RelationshipEventBase.gd
│   ├── memory/
│   │   └── NPCMemory.gd               ← NPC remembers past interactions
│   ├── affinity/
│   │   └── AffinityCalculator.gd
│   ├── bonding_scenes/
│   │   └── BondingScenePlayer.gd
│   ├── emotional_states/
│   │   └── EmotionalStateTracker.gd
│   ├── social_links/
│   │   └── SocialLinkSystem.gd        ← Persona-style social links
│   └── jealousy/
│       └── JealousySystem.gd
│
├── dialogue/                          ← Visual novel dialogue engine
│   ├── engine/
│   │   ├── DialogueParser.gd          ← Parses JSON dialogue trees
│   │   ├── DialogueRunner.gd          ← Executes dialogue flow
│   │   └── DialogueConditionChecker.gd
│   ├── scripts/
│   │   ├── story/                     ← Main story chapters
│   │   ├── academy/                   ← Academy day dialogues
│   │   ├── dungeon/                   ← In-dungeon conversations
│   │   ├── relationship/              ← Bonding/romance scenes
│   │   └── combat_barks/              ← Combat voice lines (JSON)
│   ├── portraits/                     ← Portrait emotion sets
│   ├── conditions/
│   │   └── DialogueConditions.gd      ← All dialogue condition checks
│   └── branches/
│       └── BranchResolver.gd
│
├── ui/                                ← All UI scenes & scripts
│   ├── hud/
│   │   ├── HUD.tscn
│   │   ├── HUD.gd
│   │   ├── SyncMeter.tscn             ← Team sync bar
│   │   └── DungeonTimer.tscn
│   ├── dialogue_box/
│   │   ├── DialogueBox.tscn
│   │   └── DialogueBox.gd
│   ├── menus/
│   │   ├── main_menu/
│   │   │   └── MainMenu.tscn
│   │   ├── pause/
│   │   │   └── PauseMenu.tscn
│   │   └── settings/
│   │       └── SettingsMenu.tscn
│   ├── screens/
│   │   ├── academy/
│   │   │   └── AcademyScreen.tscn     ← Calendar + map view
│   │   ├── dungeon/
│   │   │   └── DungeonScreen.tscn
│   │   ├── combat/
│   │   │   ├── CombatUI.tscn
│   │   │   └── SkillBar.tscn
│   │   ├── relationship/
│   │   │   └── RelationshipScreen.tscn
│   │   ├── inventory/
│   │   │   └── InventoryScreen.tscn
│   │   ├── quest_log/
│   │   │   └── QuestLog.tscn
│   │   ├── skill_tree/
│   │   │   └── SkillTreeScreen.tscn
│   │   ├── constellation/
│   │   │   └── ConstellationMap.tscn
│   │   ├── party/
│   │   │   └── PartyScreen.tscn
│   │   ├── calendar/
│   │   │   └── CalendarScreen.tscn
│   │   ├── affinity_chart/
│   │   │   └── AffinityChart.tscn     ← Web of relationships visual
│   │   └── rank_up/
│   │       └── RankUpScreen.tscn
│   ├── widgets/                       ← Reusable UI components
│   │   ├── PortraitWidget.tscn
│   │   ├── StatBar.tscn
│   │   ├── TooltipWidget.tscn
│   │   ├── NotificationWidget.tscn
│   │   └── AffinityBar.tscn
│   ├── animations/
│   │   └── UIAnimations.gd
│   └── themes/
│       ├── divine_theme.tres          ← Global UI theme resource
│       └── combat_theme.tres
│
├── scenes/                            ← Top-level game scenes
│   ├── main/
│   │   └── Main.tscn                  ← Root scene
│   ├── boot/
│   │   └── Boot.tscn                  ← Preloader / splash
│   ├── world/
│   │   ├── academy_map/
│   │   │   └── AcademyMap.tscn        ← Overworld academy view
│   │   ├── overworld/
│   │   │   └── Overworld.tscn
│   │   └── locations/                 ← Individual location scenes
│   ├── transitions/
│   │   └── FadeTransition.tscn
│   ├── cutscenes/
│   │   └── CutscenePlayer.tscn
│   ├── bonding/
│   │   └── BondingScene.tscn
│   ├── combat/
│   │   └── CombatScene.tscn
│   ├── dungeon/
│   │   └── DungeonScene.tscn
│   └── academy/
│       └── AcademyScene.tscn
│
├── resources/                         ← Godot .tres resource files
│   ├── character_stats/               ← CharacterStats.tres per character
│   ├── skill_data/                    ← SkillData.tres per skill
│   ├── combo_data/                    ← ComboData.tres per combo
│   ├── constellation_data/
│   ├── item_data/
│   ├── monster_data/
│   ├── dungeon_data/
│   ├── relationship_data/
│   ├── faction_data/
│   ├── quest_data/
│   ├── class_data/
│   ├── trait_data/
│   ├── status_effect_data/
│   ├── dialogue_data/
│   └── academy_data/
│
├── effects/                           ← Visual effects
│   ├── vfx/                           ← Sprite-based VFX scenes
│   ├── particles/                     ← GPUParticles2D configs
│   ├── shaders/                       ← .gdshader files
│   ├── screen/                        ← Full-screen effects (flash, blur)
│   ├── combat/                        ← Hit sparks, explosions
│   ├── environment/                   ← Dungeon atmosphere
│   └── ui_fx/                         ← UI glow, transitions
│
├── audio/
│   ├── music/
│   │   ├── academy/
│   │   ├── dungeon/
│   │   ├── combat/
│   │   ├── cutscene/
│   │   └── menu/
│   ├── sfx/
│   │   ├── combat/
│   │   ├── ui/
│   │   ├── dungeon/
│   │   ├── academy/
│   │   └── ambient/
│   └── voice/                         ← Voice clips (if any)
│
├── assets/
│   ├── sprites/
│   │   ├── characters/                ← Sprite sheets per character
│   │   ├── monsters/
│   │   ├── environment/
│   │   ├── ui/
│   │   ├── items/
│   │   └── effects/
│   ├── tilesets/
│   │   ├── academy/
│   │   ├── dungeon/
│   │   └── overworld/
│   ├── fonts/
│   ├── icons/
│   ├── backgrounds/                   ← VN backgrounds
│   └── cutscene_art/
│
├── save/
│   ├── slots/                         ← save_slot_1.json etc.
│   ├── global/                        ← Global persistent flags
│   └── schema/
│       └── save_schema.json           ← Versioned save format
│
├── mods/                              ← Modding support
│   ├── _base/                         ← Base mod class & API
│   └── _examples/                     ← Example mod structure
│
├── tools/                             ← Godot EditorPlugins
│   ├── character_editor/              ← Visual character data editor
│   ├── dungeon_editor/                ← Room template editor
│   ├── dialogue_editor/               ← Dialogue tree visual editor
│   └── balance_sheet/                 ← Live balance tuner
│
├── tests/
│   ├── unit/                          ← GDUnit4 unit tests
│   ├── integration/
│   └── mocks/
│
└── docs/
    ├── architecture/
    │   └── ARCHITECTURE.md
    ├── systems/
    │   └── SYSTEMS.md
    ├── content_pipeline/
    │   └── CONTENT_PIPELINE.md        ← How to add new content
    └── modding_guide/
        └── MODDING.md
```

---

## SINGLETON (AUTOLOAD) MAP

| Singleton | Responsibility |
|---|---|
| `EventBus` | All game-wide signals live here. No direct node refs. |
| `GameState` | Current phase: ACADEMY / DUNGEON / COMBAT / CUTSCENE |
| `SaveManager` | Serialize/deserialize full game state |
| `TimeManager` | Calendar days, hours, schedule ticks |
| `RelationshipManager` | All affinity values between all characters |
| `FactionManager` | Faction rep per player/party |
| `QuestManager` | Active quests, flags, completion |
| `AudioManager` | BGM crossfade, SFX pool |
| `SceneTransition` | Fade/load between scenes |
| `DialogueManager` | Active dialogue, branching, portrait control |
| `PartyManager` | Current party composition, order, formation |
| `AcademySchedule` | Which class/event is active for each time block |
| `NotificationSystem` | UI notification queue |

---

## COMPONENT PATTERN (Character Node Structure)

```
Character (Node2D)
├── Sprite2D
├── AnimationPlayer
├── CollisionShape2D
├── StatsComponent          ← HP, MP, ATK, DEF, SPD, CRIT
├── SkillComponent          ← Active/Passive/Ultimate slots
├── StatusEffectComponent   ← Active buff/debuff stack
├── RelationshipComponent   ← Affinity dict {char_id: value}
├── EmotionalStateComponent ← Current emotion enum
├── ConstellationComponent  ← Patron star + resonance data
├── RankComponent           ← Hunter rank + XP
├── InventoryComponent      ← Equipment slots + bag
└── AwakenComponent         ← Awakening stage + hidden skills
```

---

## EVENT BUS — KEY SIGNALS

```
# Academy Phase
signal day_started(day_number)
signal class_started(course_id)
signal free_time_started()
signal exam_started(exam_id)
signal club_event_triggered(club_id)

# Relationship
signal affinity_changed(char_a, char_b, delta, new_value)
signal bonding_event_triggered(char_id, event_id)
signal combo_unlocked(char_a, char_b, combo_id)
signal emotional_state_changed(char_id, old_state, new_state)

# Combat
signal combat_started(enemy_group_id)
signal combat_ended(result)
signal skill_used(caster_id, skill_id, targets)
signal combo_activated(char_a, char_b, combo_id)
signal sync_meter_changed(value)
signal character_downed(char_id)

# Dungeon
signal room_entered(room_id, room_type)
signal room_cleared(room_id)
signal boss_appeared(boss_id)
signal dungeon_collapsed()
signal corruption_increased(level)
signal loot_dropped(item_list)

# Progression
signal rank_up(char_id, old_rank, new_rank)
signal skill_learned(char_id, skill_id)
signal awakening_triggered(char_id, stage)
signal quest_completed(quest_id)
signal faction_rep_changed(faction_id, delta)

# Save
signal save_requested()
signal save_completed()
signal load_completed()
```

---

## RELATIONSHIP SYSTEM — AFFINITY LEVELS

```
LEVEL 0  → Stranger       | No special interactions
LEVEL 1  → Acquaintance   | Basic dialogue options
LEVEL 2  → Friend         | Bonding events available
LEVEL 3  → Close Friend   | Combo Attack unlocked (Level 1)
LEVEL 4  → Trusted Ally   | AI assists in combat proactively
LEVEL 5  → Soulbound      | Ultimate Combo unlocked, romance route open
```

**Relationship Types:**
- `FRIENDSHIP` — general bond
- `RIVALRY` — competitive dynamic (can be positive or negative)
- `ROMANCE` — requires specific choices + high affinity
- `MENTOR` — teacher/student bond (stat bonuses)
- `TRAUMA_BOND` — forged through surviving near-death together
- `HATRED` — negative relationship (debuffs in combat)

---

## COMBO ATTACK — UNLOCK REQUIREMENTS

```
ComboData.tres
  combo_id: String
  char_a: String              ← character_id
  char_b: String              ← character_id
  min_affinity: int           ← minimum RelationshipLevel
  required_relationship_type: String
  min_dungeons_together: int  ← shared dungeon count
  emotion_requirements: Array ← both must NOT be FEARFUL etc.
  sync_cost: float            ← how much sync meter it consumes
  damage_multiplier: float
  animation_key: String
  description: String
```

---

## DUNGEON GENERATION FLOW

```
DungeonGenerator
  1. Load DungeonData.tres → get config (size, corruption, theme)
  2. Generate grid layout
  3. RoomPlacer → assign room types (start, combat, elite, boss, treasure, event)
  4. CorridorBuilder → connect rooms
  5. Spawn entities per room template
  6. Apply CorruptionLevel modifiers
  7. Set collapse timer (if dungeon has time limit)
  8. Reveal only visited rooms on minimap
```

---

## ACADEMY SCHEDULE BLOCK STRUCTURE

```
ScheduleBlock
  day: int                    ← 1-7 (Mon-Sun)
  time_slot: String           ← "morning" / "afternoon" / "evening"
  event_type: String          ← "class" / "free" / "exam" / "event"
  event_id: String            ← references data/academy/...
  is_mandatory: bool
  social_weight: float        ← how much affinity gain is possible
```

---

## SAVE SYSTEM — WHAT IS SAVED

```json
{
  "version": "1.0.0",
  "player": { "id": "mc", "name": "...", "rank": "B", "class": "..." },
  "party": [ "char_001", "char_003" ],
  "stats": { "char_id": { "level": 12, "xp": 4500 } },
  "relationships": { "char_001-char_002": { "affinity": 3, "type": "FRIENDSHIP" } },
  "quests": { "quest_001": "COMPLETED", "quest_004": "ACTIVE" },
  "flags": { "met_kira": true, "beat_dungeon_2": true },
  "calendar": { "day": 14, "week": 3 },
  "inventory": { "items": [...], "equipment": {...} },
  "faction_rep": { "iron_veil": 120, "dawn_order": -40 },
  "dungeon_state": null,
  "unlocked_combos": [ "combo_001", "combo_003" ],
  "emotional_memories": { "char_001": ["event_trauma_001"] }
}
```

---

## DATA-DRIVEN CONTENT PIPELINE

### Adding a new character:
1. Create `data/characters/char_new.json`
2. Create `resources/character_stats/CharNew.tres`
3. Add portrait sprites to `assets/sprites/characters/char_new/`
4. Add dialogue scripts to `dialogue/scripts/relationship/char_new/`
5. Register in `data/relationships/relationship_events.json`
6. Done — no code changes needed

### Adding a new combo attack:
1. Create `data/skills/combo/combo_new.json` with requirements
2. Create `resources/combo_data/ComboNew.tres`
3. Add animation to `characters/animations/`
4. Add VFX to `effects/combat/`
5. ComboSystem auto-registers from data folder

### Adding a new dungeon:
1. Create `data/dungeons/rooms/dungeon_new_config.json`
2. Add room templates to `dungeon/rooms/templates/`
3. DungeonGenerator reads config automatically

---

## MVP VERTICAL SLICE — BUILD ORDER

```
PHASE 1 — Foundation (Weeks 1-4)
  ✓ EventBus + GameState autoloads
  ✓ FSM base classes
  ✓ SceneTransition
  ✓ Basic StatsComponent
  ✓ DialogueEngine + DialogueBox UI
  ✓ SaveManager (basic)

PHASE 2 — Academy Shell (Weeks 5-8)
  ✓ TimeManager + Calendar
  ✓ AcademySchedule
  ✓ 1 classroom scene
  ✓ 3 NPC characters with dialogue
  ✓ RelationshipManager (basic affinity)
  ✓ CalendarScreen UI

PHASE 3 — Combat Core (Weeks 9-13)
  ✓ CombatManager (turn-based hybrid)
  ✓ SkillSystem (2-3 skills per character)
  ✓ StatusEffects (3-4 effects)
  ✓ CombatUI
  ✓ Basic monster AI

PHASE 4 — Dungeon (Weeks 14-18)
  ✓ DungeonGenerator (5-room procedural)
  ✓ Room templates (combat/treasure/boss)
  ✓ 1 Boss encounter
  ✓ DungeonMinimap
  ✓ Loot system

PHASE 5 — Relationships + Combos (Weeks 19-23)
  ✓ Full RelationshipSystem
  ✓ 2 Bonding events per character
  ✓ ComboSystem + 2 combo attacks
  ✓ AffinityChart UI
  ✓ SyncMeter in combat

PHASE 6 — Polish + Moddability (Weeks 24-28)
  ✓ Full save/load
  ✓ Mod loader base
  ✓ Content pipeline docs
  ✓ Performance pass
  ✓ Vertical slice complete
```

---

## GODOT 4.x BEST PRACTICES USED

- **Autoloads** only for truly global state (max 12, listed above)
- **Resources** for all data that doesn't need to run code
- **Signals** over direct node calls — always through EventBus
- **Components** as child nodes, not inheritance chains
- **FSM** for all AI and character states
- **Object Pooling** for bullets, particles, damage numbers
- **Scene-based** dungeon rooms (instanced, not built in code)
- **JSON** for all designer-editable data (no hardcoding in scripts)
- **SubViewport** for minimap rendering
- **CanvasLayer** for all UI (never inside game world)
