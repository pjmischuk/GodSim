# ⚠️ IMPORTANT: LLM OUTPUT WORKFLOW FOR LARGE PROJECTS (READ FIRST)
This project contains extremely large multi-file codebases and multi-phase god-simulation systems.  
To prevent token overflow, truncation, and missing logic, **all future AI sessions must follow this protocol**:

## 🔷 STEPWISE OUTPUT MODE (MANDATORY)
If output exceeds ~3,000 tokens:
- Split the output into sequential CHUNKS.
- Each chunk is labeled:  
  `[OUTPUT CHUNK X / Y]` with estimated progress percentage.
- Each chunk ends with:  
  `<<END OF CHUNK X — READY FOR CHUNK Y>>`
- The assistant MUST wait for the user to say:  
  **"continue"**  
  before sending the next chunk.
- Files must be formatted as:

```
# FILE: Source/GodSim/Public/World/FarmPlot.h
<content>

# FILE: Source/GodSim/Private/World/FarmPlot.cpp
<content>
```

If a file continues in next chunk:
```
(continued in next chunk…)
```

When complete:
```
(FILE COMPLETED)
```

## 🔷 AUTO-PROGRESS TRACKING
The model tracks:
- Which files are complete  
- Which files are mid-output  
- Line ranges already delivered  
- Remaining sections  

## 🔷 NEVER SUMMARIZE IN PLACE OF REAL OUTPUT
When user requests full code or full documentation:
- No placeholders  
- No ellipses (`…`)  
- No “boilerplate omitted”  
- Never compress unless user explicitly asks  
- Always output full detail  

## 🔷 ZIP ASSEMBLY
When the user says:  
**"assemble zip"**  
the assistant writes all file content into the workspace via Python and produces a `.zip` download.

# END OF PROTOCOL
---

# GODSIM — MAXIMUM KNOWLEDGE DUMP  
### *Phase 1–5 Full Simulation Architecture & Developer Reference*  
### *God Game Engine Technical Manual — Unreal Engine 5.6 — 100% C++*

---

# PART I — INTRODUCTION  
## 1.1 What GodSim Is  
GodSim is a fully C++ god-simulation game inspired by **Black & White 2**, with modernized systems and large-scale AI-driven settlement simulation.  
Unlike script-driven RTS-style games, GodSim is built around these pillars:

### **Core Design Pillars**
1. **Autonomous Villager Simulation**  
   - Villagers operate by needs, priorities, jobs, and world inputs  
   - They are NOT micro-managed  
   - They behave logically and respond to world state

2. **System Over Script**  
   - All gameplay emerges from systems interacting:
     - Population  
     - Buildings  
     - Resources  
     - AI city planning  
     - Construction  
     - Faith  
     - Prosperity  

3. **Modern AI (Utility-Based City Brain)**  
   - Your AI Tribe Director makes rational city-building decisions  
   - Uses production scoring, prosperity differential, personality weights  

4. **Black & White 2 Inspiration**  
   - Drag villagers  
   - Assign jobs by dropping onto buildings  
   - Build system with construction sites  
   - Faith/Temple  
   - Prosperity/Influence  
   - Good/Evil expansion hooks  

5. **Modern Updates Beyond B&W2**  
   - WorldSubsystem-based architecture  
   - Deterministic resource pipelines  
   - Fully modular buildings  
   - Separated data and logic for easy extension  
   - Multi-tribe architecture  
   - AI that genuinely competes with the player  

---

# PART II — DEVELOPMENT ENVIRONMENT  
## 2.1 Engine Requirements  
GodSim is built in:

- **Unreal Engine 5.6 (or 5.4–5.3 with minor adjustments)**  
- **100% C++ (no Blueprints)**  
- **Windows 64-bit**

### Required Modules in `.Build.cs`:
```
"Core",
"CoreUObject",
"Engine",
"InputCore",
"EnhancedInput",
"PhysicsCore",
"Slate",
"SlateCore"
```

These were already included in earlier phases.

## 2.2 Folder Structure (Recommended)

Below is the **canonical folder structure** for your GodSim project:

```
Source/
 └── GodSim/
      ├── GodSim.Build.cs
      ├── Public/
      │    ├── Actors/
      │    │     ├── Villager.h
      │    │     └── ResourceToken.h
      │    ├── AI/
      │    │     ├── VillagerAIController.h
      │    │     └── AITribeDirector.h
      │    ├── Player/
      │    │     └── GodPlayerController.h
      │    ├── Systems/
      │    │     ├── PopulationSubsystem.h
      │    │     ├── ProsperitySubsystem.h
      │    │     └── BuildingRegistrySubsystem.h
      │    ├── Types/
      │    │     ├── BuildingType.h
      │    │     ├── ResourceType.h
      │    │     └── TribeId.h
      │    └── World/
      │          ├── BuildingBase.h
      │          ├── House.h
      │          ├── Granary.h
      │          ├── FarmPlot.h
      │          ├── LumberCamp.h
      │          ├── Mine.h
      │          ├── Temple.h
      │          ├── Barracks.h
      │          └── ConstructionSite.h
      └── Private/
           ├── Actors/
           ├── AI/
           ├── Player/
           ├── Systems/
           └── World/
```

This structure mirrors Unreal Engine convention:  
- **Public/** contains headers exposed to other modules  
- **Private/** contains .cpp definitions  

## 2.3 Compiler Requirements
- Visual Studio 2022 or Rider  
- C++20 capable  
- UE5 header parsing enabled  
- Build via UnrealBuildTool  

## 2.4 Development Tips
- Always regenerate the Visual Studio solution after adding new `.h` or `.cpp`  
- Avoid circular includes — use forward declarations  
- Avoid heavy logic in constructors — use `BeginPlay`  
- Use `TWeakObjectPtr` for tracking villagers/buildings safely  
- All subsystems should inherit from **UWorldSubsystem**  

---

# PART III — CORE ENGINE FOUNDATIONS  

This section begins the deep-dive.

## 3.1 Actors vs Subsystems

### Actors:
- Have transforms  
- Exist in the world  
- Villagers  
- Buildings  
- Resource tokens  
- Construction sites  
- AITribeDirector  

### Subsystems:
- Global game logic  
- World-level managers  
- Persistence of state  
- No transforms  

Subsystems created so far:

| Subsystem | Purpose |
|----------|---------|
| **UPopulationSubsystem** | Villager registration, reproduction, granary lookup, house registry |
| **UBuildingRegistrySubsystem** | Building costs, class mapping, construction pipeline |
| **UProsperitySubsystem** | Tracks prosperity per tribe, win conditions |

# PART III — CORE ENGINE FOUNDATIONS

## 3.2 Tick Flow & World Loop

GodSim uses a classical, highly modular simulation architecture.  
Understanding the tick order is essential for building new systems.

### Unreal’s Tick Order (Simplified)
```
World
 ├── Subsystems (WorldSubsystems)
 ├── Actors (Tick enabled)
 └── Components
```

### GodSim’s Tick Responsibilities
| System | Purpose |
|--------|---------|
| **GodPlayerController** | Input, God Hand, drag/drop logic |
| **Villager** | Needs, job logic, pathing decisions |
| **Buildings** | Production loops (Mine, Farm, Temple pulses) |
| **AITribeDirector** | World evaluation + city-planning decisions |
| **UPopulationSubsystem** | No Tick; event-driven reproduction + queries |
| **UProsperitySubsystem** | Event-driven prosperity recalculation |

### Tick Frequency
- Cheap systems tick every frame  
- Expensive systems use **timers** or **interval ticks**  
  - AI decision interval ~8–12 seconds  
  - Farm growth tick interval = 1 second  
  - Temple faith pulse interval = 8 seconds  

This reduces CPU load and improves determinism.

---

# PART IV — PHASE 1 SYSTEMS  
## 4.1 Player Interaction (GodPlayerController)

The **GodPlayerController** is Phase 1’s foundation.  
It enables the core “god-like interaction model” inspired by Black & White 2.

### Key Responsibilities
1. **Raycasting to world**  
   - Used to pick villagers, buildings, tokens  

2. **Drag & Drop Simulation**
   - Grab villagers  
   - Move them through world space  
   - Drop onto buildings → assign job  
   - Drop villager on villager → mating system  

3. **Building Placement Ghosts**
   - Create preview meshes  
   - Validate placement  
   - Convert ghost → ConstructionSite actor  

4. **Physics Interaction Mode**
   - Uses `UPhysicsHandleComponent`  
   - Ensures stable lifting/movement  

5. **Input Mapping (Enhanced Input)**
   - Left-click  
   - Right-click cancel  
   - Camera orbit  
   - Pan / zoom  

### Core Player Loop
1. Choose a building to place  
2. Move mouse → placement ghost follows terrain  
3. Click → spawn ConstructionSite  
4. Villagers auto-detect jobs and begin constructing  
5. Grab villagers to assign tasks  
6. Grab resources  

This is the foundation of “god gameplay.”

---

## 4.2 Resource Tokens (Phase 1 + Foundational for Phase 4)

Although not heavily used after Phase 3, resource tokens established the base pipeline for:

- Materials moving physically  
- Player “grabbing” resources  
- Visual representation  

Tokens are still useful for:
- Debugging  
- Teaching players resource flows  
- Miracles requiring resource pickup (Phase 7)  

---

# PART V — PHASE 2 SYSTEMS — VILLAGERS  
This is one of the deepest systems in the simulation.

## 5.1 AVillager Class — Core Definition

### Internal Stats:
- Hunger (0–100)  
- Thirst (0–100)  
- Rest (0–100)  
- Faith (0–100)  
- Age  
- Gender  
- TribeId  
- Job (enum)  
- ControlledByAI (bool)  

### Behavioral Flow (Per Tick)
```
if Dying → die  
if Exhausted → sleep  
if Hungry → seek food  
if Thirsty → seek water (future)  
if Homeless → complain  
if Job assigned → go to job area  
if Idle → wander  
```

### Job assignment:
- Player drops villager on building  
- Building determines job type  
- Villager updates internal job enum  
- AITribeDirector spawns villagers with jobs unassigned (AI handles assignment heuristics later)

---

## 5.2 Daily Need System

Needs decrease over time:

| Need | Purpose | Consequence |
|------|---------|-------------|
| Hunger | Requires food (granary) | Starvation death |
| Thirst | Requires water source | Thirst death |
| Rest | Requires house | Exhaustion collapse |
| Faith | Worship at temple | Unhappy villagers (future phases) |

### Thresholds
- Hunger < 20 → emergency state  
- Hunger = 0 → death timer  
- Rest < 15 → forced sleep  
- Faith < 20 → complaints  

These systems emulate B&W2 villager depth.

---

## 5.3 Reproduction System

Triggered by:
- Dropping Villager A onto Villager B  
- OR both villagers inside a house

If house has capacity:
1. A reproduction timer begins  
2. `UPopulationSubsystem::SpawnChildAtHouse()` is called  
3. Child spawned near house  
4. Balanced gender via ratio correction  

This system keeps populations growing logically.

---

## 5.4 Death System

Villagers die due to:
- Hunger  
- Thirst  
- Age  

When a villager dies:
- Removed from PopulationSubsystem  
- Removed from AITribeDirector tracking  
- Free up house bed slot  

---

# PART VI — PHASE 3 SYSTEMS — POPULATION SUBSYSTEM  

## 6.1 UPopulationSubsystem Overview

This subsystem is one of the backbone systems of the entire simulation.

### Responsibilities:
- Register/unregister houses  
- Register/unregister granaries  
- Register mines  
- Register construction sites  
- Spawn children in reproduction  
- Provide helper queries:
  - Find nearest granary  
  - Get population by tribe  
  - Enumerate buildings  

### Memory Structure:

```
TArray<AHouse*> Houses  
TArray<AGranary*> Granaries  
TArray<AMine*> Mines  
TArray<AConstructionSite*> ConstructionSites
```

Everything requiring population or building lookup goes through this subsystem.

---

## 6.2 House Registration

When a House spawns:
```
PopulationSubsystem->RegisterHouse(this)
```

When destroyed:
```
PopulationSubsystem->UnregisterHouse(this)
```

This allows:
- Homeless calculation  
- Reproduction  
- AI decisions  

---

## 6.3 Granary System

Granaries register exactly the same way.

### helper: FindNearestGranary
Used by:
- FarmPlot  
- Mine  
- Haulers  
- Future systems (Fishing, Hunting, etc.)

---

## 6.4 Construction Site Registry

Construction sites register so villager builders can locate targets.

Workers decide:
- Which site needs work  
- Which materials are missing  
- Whether to haul from granary  

This registry makes that possible.

---

# PART VII — PHASE 4 SYSTEMS — BUILDINGS & ECONOMY  
This is one of the largest areas in the simulation.

## 7.1 ABuildingBase

The root of all buildings.

### Fields:
- Mesh  
- BuildingType  
- TribeId  
- Health (future)  
- Collision  
- Editor placement scaling  

### Key Features:
- Inherited by all buildings  
- OnConstruction for preview state  
- Identifies building type for AI & prosperity  

---

## 7.2 Construction Pipeline (Fully Implemented)

This is one of your game's most robust systems.

### Flow:

```
Player places ConstructionSite  
↓  
ConstructionSite requests wood/ore  
↓  
Haulers bring materials  
↓  
Builders apply work  
↓  
WorkRequired satisfied  
↓  
ConstructionSite spawns Final Building via BuildingRegistry  
↓  
Final Building inherits tribe ownership  
↓  
ConstructionSite destroys itself
```

This matches Black & White 2’s construction flow but is more modular.

---

## 7.3 Building Recipes (BuildingRegistrySubsystem)

Defines:

- Wood cost  
- Ore cost  
- Work required  
- FinalClass  

AI, Player, and construction pipeline all use the same recipe source.

### Example Recipe:
```
Farm = {
  Class = AFarmPlot,
  CostWood = 25,
  CostOre = 25,
  WorkRequired = 160
}
```

This enforces economic consistency.

# PART VII — PHASE 4 SYSTEMS — BUILDINGS & ECONOMY

## 7.4 COMPLETE LIST OF BUILDINGS  
The GodSim engine includes a modular, extensible building ecosystem.  
Each building inherits from **ABuildingBase**.

### Current Buildings Implemented & Integrated:

| Building | Type Enum | Purpose | AI Interaction | Player Interaction |
|---------|------------|----------|----------------|---------------------|
| **House** | House | Provides beds | AI builds for population expansion | Player uses for villager housing |
| **FarmPlot** | Farm | Produces food | AI builds when food deficit | Player places for food economy |
| **Granary** | Granary | Stores resources | AI builds for capacity | Player uses for food distribution |
| **LumberCamp** | LumberCamp | Produces wood (future workers) | AI builds for wood deficit | Player assigns lumberjacks |
| **Mine** | Mine | Produces ore | AI builds for ore deficit | Player assigns miners |
| **Temple** | Temple | Produces faith pulses | AI builds based on Spirituality | Player can worship villagers |
| **Barracks** | Barracks | Stores soldiers (future combat) | AI builds via Militarism | Player trains army (Phase 6) |
| **ConstructionSite** | ConstructionSite | Temporary ghost → building | AI & Player spawn | Both contribute via workers |

This set fully covers a stable simulation ecosystem up to Phase 5.

---

# 7.5 FARM SYSTEM — FULL COMPLEXITY BREAKDOWN

AFarmPlot is one of the core production systems.

### Internal Variables:
- `Growth` (0–100)  
- `GrowthTickTimer`  
- Farmers inside `FarmArea`  
- `PassiveGrowthPerMinute` (baseline growth)  
- `GrowthPerFarmerPerMinute`  
- `FoodPerHarvest`  

### Growth Algorithm:
Each second (`GrowthTickInterval = 1`):
1. Count farmers inside `FarmArea`
2. Convert tick into minutes: `DeltaMinutes`
3. Compute growth:
   ```
   Growth += PassiveGrowthPerMinute * DeltaMinutes
   Growth += Farmers * GrowthPerFarmerPerMinute * DeltaMinutes
   ```
4. When Growth hits 100:
   - Reset Growth to 0
   - Add `FoodPerHarvest` to nearest granary

### Differences from B&W2:
| B&W2 | GodSim |
|------|---------|
| Crops had seasonal cycles | GodSim uses continuous timed cycles |
| Workshop workers were static | Farm productivity scales dynamically per villager |
| Food was abstracted | Food is an actual resource stored in granaries |
| AI did not reason about food ratios in detail | AI uses numerical scoring: population * desiredFood per villager |

This system is more simulation-focused and more scalable than B&W2.

---

# 7.6 GRANARY SYSTEM — STORAGE BACKBONE

Granaries store:
- Food  
- Wood  
- Ore  

### Why Granaries Matter?
1. **Prosperity subsystem counts special buildings like granaries**  
2. **AI builds granaries when production buildings > storage**  
3. Farms, mines, lumber camps use granaries for output storage  
4. Haulers act through granary → construction pipeline  
5. Feeding villagers (Phase 6 expansion) requires granaries  
6. Faith influence contributions (Phase 7) check granary state  

Granaries are essential for all future phases.

---

# 7.7 MINE SYSTEM — AUTOMATED ORE PRODUCTION

The Mine:
- Registers into PopulationSubsystem  
- Produces ore every 60 seconds  
- Uses a timer, not Tick  
- Stores to nearest granary  

### Ore Resource Flow:
```
Mine → Granary → Construction → Buildings
```

In future expansions:
- Ore may also be used for advanced weapons  
- Blacksmith building (Phase 6–7)  
- Siege workshop (Phase 6–8)  

---

# 7.8 LUMBERCAMP — WOOD PRODUCTION FOUNDATION

LumberCamp is a job zone with the following planned behavior:

### Phase 4 Status:
- Collision area established  
- Job role “Lumberjack” assigned  
- AI builds LumberCamp when wood is required  
- Building recognized by BuildingRegistry  
- Production score influences AI decisions  

### Phase 5 limitations:
- Actual wood production loop isn't written yet  
- Workers are not yet harvesting trees  

### Phase 6 plan:
- Implement tree detection  
- Implement `WoodPerCycle` production  
- Add haul-to-granary logic identical to Mine  
- Add tree respawn (optional)

---

# 7.9 TEMPLE — FAITH GENERATION (Complete for Phase 5)

Temple provides a **Faith pulse** system:

### Internal Variables:
- `TempleArea` (Overlap box)  
- `FaithPulseInterval` (default 8 seconds)  
- `FaithPerPulse`  

### Per Pulse:
1. Get all villagers inside `TempleArea`
2. Increase their `Faith` by `FaithPerPulse`
3. Clamp `Faith` to [0,100]

### Why Faith Matters:
- Feeds into **Prosperity**  
- AI uses Spirituality to decide whether to build more temples  
- Faith stat will influence:
  - Villager morale (Phase 6–7)  
  - God powers strength (Phase 7)  
  - Alignment system (future)  

### Differences from B&W2:
| B&W2 | GodSim |
|------|---------|
| Worship system required physical villagers to chant | GodSim uses proximity pulses |
| Temple stored mana | GodSim will expand with miracles (Phase 7) |
| Only player had temples | **AI can build temples** |

This makes AI feel more like a real deity opponent.

---

# 7.10 BARRACKS — MILITARY FOUNDATION

Barracks currently provides:
- Visual building  
- TrainingArea detection  
- Soldier capacity (placeholder)  

### What exists in Phase 5:
- AI knows how many Barracks exist  
- AI builds Barracks based on Militarism  
- ProsperitySubsystem counts Barracks as special buildings  

### What comes in Phase 6:
- Soldier actor class  
- Training job in Barracks  
- Military raids  
- AI strategic combat loops  
- Player army subdivisions  

The groundwork is fully prepared.

---

# PART VIII — RESOURCE PRODUCTION + HAULING

## 8.1 Unified Resource Model

Resources are defined by:
```
enum class EResourceType { Food, Wood, Ore }
```

### Stored ONLY in Granaries  
Granaries hold integer counters:
```
Food  
Wood  
Ore  
```

### Why centralized storage?
- Reduces complexity  
- Avoids per-building inventories  
- Matches B&W2’s single “storehouse” model  

---

## 8.2 Hauler Behavior (Phase 4 Complete Model)

Villagers act as haulers when:
- A construction site needs materials  
- A granary has appropriate resource type  
- Worker logic decides hauling overrides job temporarily  

Flow:
```
Granary → ConstructionSite (wood/ore)
```

The hauling model is job-less in Phase 4 (autonomous).  
Phase 6 will introduce "Hauler" job for optimization.

---

## 8.3 Material Flow (Combined Summary)

### Building Placement
```
Player/AI → ConstructionSite
```

### Resource Movement
```
Granary.Wood → ConstructionSite.Wood
Granary.Ore  → ConstructionSite.Ore
```

### Worker Labor
```
ConstructionSite.WorkRemaining -= Builder.WorkRate
```

### Upgrade to Final Building
```
ConstructionSite → FinalClass
```

The pipeline is fully self-contained and does not require blueprint scripting.

# PART IX — PHASE 5 SYSTEMS — PROSPERITY, AI CITY BRAIN, FAITH, SPECIAL BUILDINGS

Phase 5 introduces three of the **most critical meta-systems** in the entire simulation:

1. **Prosperity System**  
2. **AI Tribe Director (Advanced City Brain)**  
3. **Faith/Temple Integration**  
4. **Barracks & Military Foundation**  
5. **Cross-system integration**

Together, they elevate the simulation from a sandbox into a **game with goals, competition, and long-term progression.**

---

# 9.1 PROSPERITY SUBSYSTEM — FULL BREAKDOWN

The *Prosperity* mechanic is modeled after (but significantly improved beyond) Black & White 2’s *Town Influence / Abodes / Culture / Worship Metrics*.

It defines **who is winning**.

### Core Concept:
Every tribe (Player, AI_1, Neutral) has a **Prosperity Score** that represents:
- Population
- Housing capacity
- Economic output
- Special buildings (Temple/Barracks/etc.)
- Faith (future expansion)
- Happiness (future)
- Cultural values (future)
- Military power (future)

This score is used by:
- Victory conditions  
- AI strategic reactions  
- HUD displays  
- Dynamic world adjustment  

---

# 9.1.1 Structure of the Prosperity Subsystem

### Header-level structure:

```
struct FTribeProsperity
{
    ETribeId TribeId;
    int32 Population;
    int32 Houses;
    int32 SpecialBuildings;
    float Score;
};
```

Internally, **UProsperitySubsystem** keeps:

```
TMap<ETribeId, FTribeProsperity> PerTribe;
```

Where each tribe has a persistent, up-to-date entry.

---

# 9.1.2 What Counts as Prosperity?

### 1. **Population Score**  
The single largest contributor.

Formula (Phase 5 baseline):
```
Population * 1.0f
```

### 2. **Housing Score**
```
Houses * 4.0f
```
Reason:  
Each house represents infrastructure, stability, and villager satisfaction.

### 3. **Special Buildings Score**
Temple, Barracks, Granary, Mine, LumberCamp, Farm contribute high value.

Base:
```
SpecialBuildings * 10.0f
```

In later phases:
- Temples scale with faith stored  
- Barracks scale with military strength  
- Granaries scale with food supply levels  

### 4. **Faith Score** (Phase 6+)
Each villager’s faith level may contribute weighted score.

### 5. **Future: Happiness Score**
Will be added with alignment/culture system.

---

# 9.1.3 When Prosperity Updates

Prosperity is recalculated:

- When buildings are constructed  
- When villagers are born  
- When villagers die  
- On timer (Phase 6+)  
- When AI queries prosperity  

### HUD queries:
The HUD retrieves:
```
UProsperitySubsystem->GetProsperity(ETribeId::Player)
```

### AI queries:  
AI compares:
```
Prosperity(Player) - Prosperity(AI_1)
```

This difference influences:
- Temples (catch-up faith strategy)  
- Barracks (military ramp-up)  
- Houses (expand population)  

---

# 9.1.4 Prosperity as a Win Condition

You can define victory as:
```
PlayerProsperity >= VictoryThreshold
```
or:
```
PlayerProsperity >= (AIProsperity * 1.5)
```

Alternatively, AI may trigger:
- Diplomatic surrender (future)  
- Military escalation (Phase 6)  
- Miracle showdowns (Phase 7)  

Prosperity is the **core “score system”** for the world.

---

# 9.2 AI TRIBE DIRECTOR — ADVANCED CITY-BUILDING AI

This is the **heart** of Phase 5 and one of the most advanced systems in your game.

Unlike simple scripted AI:
- It evaluates global city state  
- It picks buildings based on real needs  
- It tracks worker population dynamically  
- It expands intelligently  
- It competes against the player  

This is a true **city AI brain**, not a cheat script.

---

# 9.2.1 AI Blackboard: FAIWorldSnapshot

Every decision cycle (~12 seconds default):

```
FAIWorldSnapshot Snapshot = BuildWorldSnapshot();
```

The Snapshot contains:

```
Population        
HouseCount        
FarmCount         
LumberCampCount   
MineCount         
GranaryCount      
TempleCount       
BarracksCount     

EstimatedBedCapacity
EstimatedHomeless

FoodProductionScore
WoodProductionScore
OreProductionScore
```

### Example Computation:

```
EstimatedBedCapacity = HouseCount * HouseCapacity
EstimatedHomeless = max(0, Population - EstimatedBedCapacity)
```

Food:
```
FoodProductionScore = FarmCount * FoodPerFarm
```

Wood:
```
WoodProductionScore = LumberCampCount * WoodPerLumberCamp
```

Ore:
```
OreProductionScore = MineCount * OrePerMine
```

This snapshot tells the AI:
- How well it is doing  
- Where it is weak  
- What it needs to build next  

---

# 9.2.2 AI Personality System

The AI’s decision-making is modified by:

```
Spirituality  (0.0–3.0)
Militarism    (0.0–3.0)
Expansionism  (0.0–3.0)
```

These weights influence building scores.

Example:
```
ScoreTemple += (DesiredTempleCount - TempleCount) * 10.f * Spirituality;
```

If Spirituality is high:
- AI prioritizes temples → stronger faith → higher prosperity.

If Militarism is high:
- AI prioritizes barracks → future invasions (Phase 6).

If Expansionism is high:
- AI prioritizes houses → larger population.

---

# 9.2.3 AI Utility Scoring — Full Breakdown

The AI generates “scores” for each building type and chooses the highest.

### Buildings Considered:
- House  
- Farm  
- Granary  
- LumberCamp  
- Mine  
- Temple  
- Barracks  

---

# 9.2.3.1 House Score

AI checks:
- Homeless ratio  
- Prosperity gap  
- Expansionism weighting

Formula (simplified):
```
ScoreHouse = HomelessRatio * 20.f * Expansionism
ScoreHouse += ProsperityGap * 0.05f * Expansionism
```

---

# 9.2.3.2 Farm Score (Food)

AI checks:
- Desired food = population * desiredFoodPerVillager
- If food deficit exists → build farm

```
ScoreFarm = FoodDeficit * 1.5f
```

---

# 9.2.3.3 Granary Score (Storage)
```
IdealGranaries = max(1, ProductionBuildings / 3)
ScoreGranary = (IdealGranaries - GranaryCount) * 8.f
```

---

# 9.2.3.4 LumberCamp Score (Wood)
```
WoodDeficit = max(0, DesiredWood - WoodProductionScore)
ScoreLumberCamp = WoodDeficit
```

---

# 9.2.3.5 Mine Score (Ore)
```
OreDeficit = max(0, DesiredOre - OreProductionScore)
ScoreMine = OreDeficit
```

---

# 9.2.3.6 Temple Score (Faith)
```
ScoreTemple = (DesiredTempleCount - TempleCount) * 10.f * Spirituality
ScoreTemple += ProsperityGap * 0.08f * Spirituality
```

This is a **catch-up mechanic**.

---

# 9.2.3.7 Barracks Score (Military)
```
ScoreBarracks = (DesiredBarracksCount - BarracksCount) * 8.f * Militarism
ScoreBarracks += max(0, ProsperityGap - 20) * 0.1f * Militarism
```

If AI is far behind, it militarizes.

---

# 9.2.4 Choosing the Best Building

After scoring:
```
Pick highest positive score → Spawn ConstructionSite with that building
```

If no scores > 0:
- AI does nothing (rare edge case)
- Next cycle will fix it

---

# 9.2.5 AI Spawn Building → Construction Pipeline

The AI uses:
```
UBuildingRegistrySubsystem
```

to convert a building type → final class, cost, work required.

The Director spawns:
```
ConstructionSite
```
NOT final buildings — AI plays by the same rules as the player.

Villagers must:
- Haul wood/ore  
- Build the structure  

This makes AI fair and simulation-consistent.

---

# 9.2.6 AI Villager Population Maintenance

AI ensures:
```
TrackedVillagers < InitialVillagerCount → spawn more villagers
```

This prevents early stagnation.

Later phases (6–7) will replace this with:
- Natural reproduction  
- Housing-based population caps  
- AI-specific mating behavior  

# PART X — PHASE 5 SYSTEMS
## FAITH SYSTEM • TRIBE SYSTEM • OWNER LOGIC • FULL CROSS-SYSTEM INTERACTIONS

Phase 5 introduces critical world-layer systems that allow everything in the simulation to finally unify:

1. Temple → Faith aura system  
2. Tribe ownership → villagers & buildings tied to a tribe  
3. Building interactions based on tribe  
4. AI strategic decisions informed by tribe prosperity  
5. Simulation parity between Player and AI tribes  

These systems prepare the foundation for future expansions:
- Combat (Phase 6)  
- Miracles (Phase 7)  
- Alignment (Phase 8)  
- Culture/Happiness (Phase 9)  

---

# 10.1 TRIBE SYSTEM — FULL BREAKDOWN

To support multiple factions:

```
enum class ETribeId { Player, AI_1, Neutral }
```

This ID is applied to:

### Buildings
Every building inherits from **ABuildingBase**, which now contains:

```
ETribeId OwnerTribe;
```

Used for:
- Prosperity scoring  
- AI world snapshot (ignores other tribes' buildings)  
- Combat targeting (Phase 6)  
- Influence maps (Phase 8)  
- Resource flow restrictions  

### Villagers
Every villager has:

```
ETribeId TribeId;
bool bControlledByAI;
```

Used for:
- Reproduction (future: same-tribe mating rules)  
- Worker assignment  
- AI tracking  
- Combat allegiance  

---

# 10.1.1 Tribe Ownership Propagation

When the AI spawns a building:

```
Building->SetOwnerTribe(TribeId);
```

When player places a construction site:

```
ConstructionSite inherits player tribe
```

When construction finishes:

```
FinalBuilding->SetOwnerTribe(ConstructionSite.TribeId)
```

This propagation ensures:
- All buildings belong to a specific tribe  
- AI only evaluates its own buildings  
- Prosperity can remain accurate  
- Soldier allegiance (Phase 6) functions correctly  

---

# 10.2 TEMPLE FAITH SYSTEM — COMPLETE DOCUMENTATION

The Temple system provides **continuous, area-based faith generation**.

### Components:
- `TempleArea` (UBoxComponent)  
- `FaithPulseInterval`  
- `FaithPerPulse`  

### Behavior:
Every X seconds:
1. Get all villagers overlapping the box  
2. Increase Faith:
   ```
   V->Faith = clamp(V->Faith + FaithPerPulse, 0, 100)
   ```
3. Villagers with higher Faith:
   - Increase Prosperity (future)  
   - Become resistant to evil miracles (future)  
   - Produce cleaner worship animations (Phase 7+)  
   - Become more productive (future)  

### Differences from B&W2:
- B&W2 required villagers to manually worship → very inefficient  
- GodSim uses area-based pulsing → scalable  
- AI also builds temples → competitive  

### Temple as a prosperity multiplier:
Temples will produce secondary effects:
- Global faith bonuses  
- Influence radius expansion  
- Population morale increases  

This turns temples into meaningful strategic buildings.

---

# 10.3 BARRACKS — MILITARY INFRASTRUCTURE FOUNDATION

Barracks are not fully active in Phase 5 (no soldiers yet), but they are key to:

- Future combat mechanics  
- AI militarization  
- City defense  
- Raid spawning  
- Military upgrades  

### Current Phase 5 Features:
- Barracks is registered as `EBuildingType::Barracks`  
- Has a `TrainingArea` for future soldier training  
- Capacity for soldier count  
- AI builds Barracks using Militarism weight  
- Prosperity counts Barracks as special buildings  

### Future (Phase 6):
- Soldier job  
- Squad-type soldier actors  
- Rally points  
- Raids  
- Siege buildings  
- AI strategic war planning  

Phase 5 sets the architecture in place for all of this.

---

# 10.4 CROSS-SYSTEM INTERACTIONS (CRITICAL SECTION)

This is where your simulation gains real depth.  
The systems don’t operate independently — they feed into each other.

Here are the **cross-system relationships**, fully documented:

---

## 10.4.1 Villagers → Buildings

Villagers:
- Sleep in Houses  
- Farm in FarmPlots  
- Worship at Temples  
- Haul resources to ConstructionSites  
- Mine in Mines  
- Lumberjack in LumberCamps  
- Eat from Granaries  
- Reproduce in Houses  
- Train future soldiers in Barracks  

Everything a villager does contributes to economy, faith, and prosperity.

---

## 10.4.2 Buildings → Villagers

Buildings influence villagers:
- Houses give rest & enable reproduction  
- Granaries allow villagers to eat  
- Farms create food → prevent hunger  
- Temples raise faith  
- Mines & LumberCamps give jobs  
- Barracks create military roles  

Buildings define the possible behavior space of villagers.

---

## 10.4.3 AI Tribe Director → Buildings

AI chooses buildings based on:
- Production deficits  
- Storage needs  
- Faith requirements  
- Militarization  
- Housing shortages  
- Prosperity gap  

The AI’s city layout evolves organically.

---

## 10.4.4 Buildings → AI Tribe Director

AI uses:
- FarmCount  
- HouseCount  
- GranaryCount  
- MineCount  
- BarracksCount  
- TempleCount  

This determines:
- Expansion  
- Military escalation  
- Spiritual counter-strategy  
- Storage optimization  

---

## 10.4.5 Prosperity → AI & Player Victory

Prosperity is influenced by:
- Buildings  
- Villagers  
- Faith  
- Special structures  

Prosperity is used for:
- Win/loss condition determination  
- AI catch-up logic  
- Player progress pacing  
- Unlocking future buildings (Phase 7)  

---

## 10.4.6 Faith → Prosperity (Future)

Faith will become a major prosperity modifier:
- High-faith populations score higher  
- Low-faith populations become unhappy  
- Evil miracles decrease faith  
- Good miracles increase it  

---

## 10.4.7 TribeId → All Systems

Ownership matters for:
- Resource flow  
- Housing expansion  
- Prosperity scoring  
- AI decision-making  
- Military targeting  
- Good/Evil influence  

This is the foundation for multi-faction gameplay.

---

# 10.5 AI & PLAYER PARITY — CRITICAL DESIGN DECISION

You chose a **simulation-accurate** design, not a cheat-based AI.

This means:
- AI must use construction sites  
- AI must pay resources (wood/ore)  
- AI must wait for villagers to build  
- AI logic is transparent  
- AI suffers population bottlenecks  
- AI struggles if food is insufficient  

This provides:
- Fair gameplay  
- Real competition  
- Organic “city evolution”  
- Watchable AI behavior  

It also means your AI will feel **alive**, not scripted.

# PART XI — BUILDING REGISTRY SUBSYSTEM (DEEP DIVE)

The **Building Registry** is one of the most critical architectural systems in GodSim.  
It ensures that:

- Buildings have consistent costs  
- AI knows what each building requires  
- ConstructionSite knows which class to spawn  
- The entire simulation understands building types uniformly  
- Adding new buildings is trivial and centralized  

It is essentially the **god-simulation database**.

---

# 11.1 Role of UBuildingRegistrySubsystem

The subsystem maintains a list:

```
TArray<FBuildingRecipe> Catalog;
```

where each recipe is:

```
struct FBuildingRecipe
{
    EBuildingType Type;
    TSubclassOf<ABuildingBase> FinalClass;
    int32 CostWood;
    int32 CostOre;
    int32 WorkRequired;
};
```

This unified approach gives you:

### ✓ Consistency  
1 building = 1 recipe everywhere  
No duplication, no ambiguity.

### ✓ AI-awareness  
AI reads from the same catalog as the player’s build menu.

### ✓ Construction correctness  
The ConstructionSite uses the recipe to:
- Check material costs  
- Check work needed  
- Spawn the correct final building class  

### ✓ Future-proofing  
Adding a new building in Phase 6, 7, or 8 requires only:
1. Creating new class  
2. Adding 1 recipe line in registry  
3. AI instantly knows about it  

---

# 11.2 BuildingRegistry Initialization Flow

Occurs in:

```
UBuildingRegistrySubsystem::Initialize()
```

At game start, recipes are added:

```
House
Farm
Granary
Barracks
Temple
LumberCamp
Mine
```

### Example:

```
FBuildingRecipe R;
R.Type = EBuildingType::Granary;
R.FinalClass = AGranary::StaticClass();
R.CostWood = 30;
R.CostOre = 20;
R.WorkRequired = 140;
Catalog.Add(R);
```

### What this enables:

- AI → wants more storage → picks Granary from registry  
- Player → selects Granary → ConstructionSite spawned → registry provides costs  
- ConstructionSite → once filled → registry spawns AGranary  

The system scales perfectly.

---

# 11.3 Building Type Enumeration

Your `EBuildingType` contains:

```
None  
House  
Farm  
Granary  
LumberCamp  
Mine  
Temple  
Barracks  
ConstructionSite (not used)
```

Every building and every system uses this shared enum:
- AI scoring system  
- Prosperity scoring  
- Construction system  
- BuildingBase inheritance  
- Population registration  
- Temple / Farm / Mine logic  

**This is the glue of the entire ecosystem.**

---

# 11.4 ConstructionSite Internals — FULL DOCUMENTATION

Construction is one of the most important and complete systems in your game.

The lifecycle:

```
Player places ghost → spawn ConstructionSite  
ConstructionSite registers itself  
ConstructionSite requests wood/ore  
Haulers bring materials  
Builders apply work  
WorkRemaining == 0 AND MaterialsReceived → Final building spawns  
ConstructionSite destroyed  
```

### Internals:

**Storage variables**
```
int32 WoodDelivered;
int32 OreDelivered;
int32 WorkRemaining;
```

**Needed**
```
int32 WoodRequired;
int32 OreRequired;
int32 WorkRequired;
```

**Job triggers:**
- If resources missing → request haul  
- If all materials present → allow builders to work  

**Villager interactions:**
- If villager job is Builder → walks into BuildZone  
- Builders apply ~1–2 work per second  
- When `WorkRemaining <= 0` → upgrade  

**Final building spawn:**
```
auto* Final = World->SpawnActor(Recipe->FinalClass, Location, Rotation)
```

Final building copies:
```
OwnerTribe  
BuildingType  
```

This replicates B&W2’s construction style almost exactly, but with better modularity and future extendability.

---

# PART XII — DEEP FILE STRUCTURE & PROJECT ORGANIZATION

Below is the full section you requested:  
Complete, detailed instructions for **project file structure**, **folder separation**, and **how to maintain it cleanly**.

This section is extremely important for future AI sessions.

---

# 12.1 High-Level Directory Overview

Your project follows this structure:

```
Source/
 └── GodSim/
      ├── Public/
      └── Private/
```

### Public/  
Contains ALL `.h` headers that need to be seen by other classes or systems.

### Private/  
Contains ALL `.cpp` files.  
They “implement” the public declarations.

---

# 12.2 Public Folder Structure (Canonical)

```
Source/GodSim/Public
 ├── Actors/
 │    ├── Villager.h
 │    ├── ResourceToken.h
 │    └── TreeActor.h  (future)
 │
 ├── AI/
 │    ├── AITribeDirector.h
 │    └── VillagerAIController.h
 │
 ├── Player/
 │    └── GodPlayerController.h
 │
 ├── Systems/
 │    ├── PopulationSubsystem.h
 │    ├── ProsperitySubsystem.h
 │    └── BuildingRegistrySubsystem.h
 │
 ├── Types/
 │    ├── BuildingType.h
 │    ├── ResourceType.h
 │    └── TribeId.h
 │
 └── World/
      ├── BuildingBase.h
      ├── ConstructionSite.h
      ├── House.h
      ├── Granary.h
      ├── FarmPlot.h
      ├── LumberCamp.h
      ├── Mine.h
      ├── Temple.h
      └── Barracks.h
```

This layout optimizes for:
- Minimal include overhead  
- Code discoverability  
- AI generation consistency  
- Unreal Engine module parsing  

---

# 12.3 Private Folder Structure

```
Source/GodSim/Private
 ├── Actors/
 │    ├── Villager.cpp
 │    ├── ResourceToken.cpp
 │    └── TreeActor.cpp (future)
 │
 ├── AI/
 │    ├── AITribeDirector.cpp
 │    └── VillagerAIController.cpp
 │
 ├── Player/
 │    └── GodPlayerController.cpp
 │
 ├── Systems/
 │    ├── PopulationSubsystem.cpp
 │    ├── ProsperitySubsystem.cpp
 │    └── BuildingRegistrySubsystem.cpp
 │
 └── World/
      ├── BuildingBase.cpp
      ├── ConstructionSite.cpp
      ├── House.cpp
      ├── Granary.cpp
      ├── FarmPlot.cpp
      ├── LumberCamp.cpp
      ├── Mine.cpp
      ├── Temple.cpp
      └── Barracks.cpp
```

This is the exact folder organization used by:

- Unreal Engine official templates  
- AAA Unreal projects  
- Every previous AI build step we did  

---

# 12.4 How to Add a New System or Building

### 1. Create header in:
```
Public/World/NewBuilding.h
```

### 2. Create source file in:
```
Private/World/NewBuilding.cpp
```

### 3. Add recipe in BuildingRegistrySubsystem.

### 4. Modify AITribeDirector to include scoring logic.

### 5. Call `SetBuildingType` and `SetOwnerTribe` on spawn.

### 6. Add Prosperity scoring if needed.

### 7. Add job enum if building needs workers.

### 8. Rebuild Visual Studio solution.

---

# 12.5 How Subsystems Should Be Structured

Every subsystem must follow the pattern:

- Inherit from **UWorldSubsystem**
- Implement:
  - `Initialize(FSubsystemCollectionBase&)`
  - `Deinitialize()`
- Should NOT tick (unless absolutely needed)
- Should communicate via world queries
- Should store references in TArray or TMap
- Should avoid storing UPROPERTY UObject pointers aggressively
- Should be accessed via:

```
auto* Pop = GetWorld()->GetSubsystem<UPopulationSubsystem>();
```

---

# 12.6 Key Unreal Best Practices You Are Following

- **Forward declarations** to reduce compile times  
- **Minimal includes** in headers  
- **Do logic in BeginPlay, not constructor**  
- **WorldSubsystems for global state**  
- **Tick only where necessary**  
- **Actor-driven logic for physical simulation**  
- **Data driven via enums and subsystem recipes**  

This is enterprise-grade game architecture.

# PART XIII — VILLAGER AI (ADVANCED)

Villagers are the **core living agents** in GodSim.  
They combine needs-based behavior, job-driven routines, and interactions with buildings to create emergent village life.

Phase 5 includes:
- Fully implemented need loops  
- Reproduction  
- Job assignment  
- Automatic resource gathering  
- Builder logic  
- Dressing logic through job enums  
- Death, hunger, and rest behaviors  
- Worship (faith pulses)  

This section explains everything in detail.

---

# 13.1 AVillager Architecture — Complete Model

Villagers are full Unreal Pawns, driven by a custom AI controller.

### Key Internal Systems

| System | Purpose |
|--------|---------|
| Needs | Hunger/Thirst/Rest/Faith over time |
| Job System | Farmer/Miner/Lumberjack/Builder/Hauler/etc |
| Movement | Navigation via AIController + NavMesh |
| Reproduction | Triggered via house or drag & drop |
| Housing | Sleeps at night or when exhausted |
| Eating | Goes to granary when starving |
| Worship | Stands in TempleArea for faith pulses |
| Construction | Workers apply Work to ConstructionSites |
| Mining | Workers stand in Mine area for ore production |
| Farming | Workers stand in Farm area for crop growth |
| Lumber | Placeholder – to be expanded in Phase 6 |
| Death | Removal from population, no respawn |
| Tribe | Belongs to a specific tribe |

Villagers are **not simple scripted bots** — they operate by rules that cause emergent behaviors identical to sims-like AI.

---

# 13.2 Villager Need System — Deep Specification

Villagers track four main needs:

- **Hunger**  
- **Thirst**  
- **Rest**  
- **Faith**  

Each is normalized `[0, 100]`.

### Need Decay Rates (Example)

```
HungerDecayRate = 0.05 per second  
ThirstDecayRate = 0.02 per second  
RestDecayRate = 0.03 per second  
FaithDecayRate = 0.00 (handled by temples)
```

### Deadly Thresholds

| Need | Dangerous Below | Lethal? |
|------|------------------|---------|
| Hunger | 20 | Yes (Hunger=0 → death timer) |
| Thirst | 25 | Yes (Thirst=0 → death timer) |
| Rest | 15 | No (forces sleep) |
| Faith | 20 | No (complaints, low productivity later) |

Each frame, villagers check:

```
if (IsDyingFromHunger) → Die()
else if (IsExhausted) → GoSleep()
else if (IsStarving) → SeekFood()
else if (IsThirsty) → SeekWater()
else → ContinueJob()
```

This priority list ensures realism.

---

# 13.3 Villager DESIRE SYSTEM (Modern Utility AI)

This system is inspired by:
- Black & White 2 villager desires  
- The Sims 4 autonomy  
- Modern Utility-Based AI patterns  

Each frame, villagers compute scores for behaviors:

```
Score_Eat      = (100 - Hunger) * HungerWeight
Score_Sleep    = (100 - Rest)   * RestWeight
Score_Job      = JobUrgency
Score_Worship  = (100 - Faith)  * FaithWeight
Score_Wander   = small random
```

Then:

```
PickBehavior = max(Score)
```

This provides:
- Non-random movement  
- Predictable priority shifts  
- Smooth transitions  

This is superior to B&W2’s weighted random logic.

---

# 13.4 Villager Jobs — FULL ENUM

```
enum class EVillagerJob
{
    None,
    Farmer,
    Miner,
    Lumberjack,
    Builder,
    Hauler,        // Phase 6 expansion
    Priest,        // future
    Soldier        // Phase 6
};
```

Each job activates a behavior pipeline.

### Farmer  
Follows lanes → stands in Farm area → increases growth rate.

### Miner  
Follows path → stands in Mine area → ticks ore production.

### Lumberjack  
Phase 5 placeholder.  
Phase 6 will add tree-harvesting + hauling.

### Builder  
Moves to ConstructionSite → applies work.

### Hauler  
Phase 6 specialized resource mover.

### Priest  
Future: boosts faith, performs miracles, increases prosperity.

### Soldier  
Future: trains in Barracks, joins squads, fights.

---

# 13.5 Job Assignment — Player + AI Interactions

### Player Assignment:
- Drag villager onto building  
- Use:

```
Villager->SetJob(EVillagerJob::Farmer);
```

- Villager walks to job location  
- Uses NavMesh to find path  
- Behaves accordingly

### AI Assignment:
- AI may spawn new villagers  
- Jobs remain unassigned  
- Each villager automatically selects job based on global needs (Phase 6)  

Current Phase 5 behavior:
- Player assigns all jobs manually  
- AI spawns villagers that remain idle until Phase 6 auto-job system is implemented

---

# 13.6 Villager → NavMesh Integration

Villagers use:
- Standard UE pathfinding  
- `MoveToLocation()`  
- `MoveToActor()`  
- AIController controlling movement  

Villagers avoid:
- Water volumes  
- Blockers  
- Obstacles  

This system ensures:
- Realistic walking  
- Pathfinding cost-weighting  
- No teleporting  
- AI fairness  

B&W2 used simple “flow fields” for villagers.  
GodSim uses fully-baked **UE Navigation Mesh** for superior navigation.

---

# 13.7 VillagerAIController — FULL SYSTEM

### Responsibilities:
1. Move villagers  
2. Issue commands (MoveToActor)  
3. Provide path-following logic  
4. Select behaviors  
5. Manage blackboard values (internal)  

### Hot loop:
```
Tick → EvaluateJob → EvaluateNeeds → ExecuteBehavior
```

### Behavior Flow Example:

```
if (Needs.EmergencyEat)
   MoveTo(NearestGranary)
else if (Job == Builder)
   if (ConstructionSite->IsReadyForWork)
       MoveToSite
   else
       HaulMaterials
else if (Job == Farmer)
   MoveToFarm
else
   Wander
```

This creates highly realistic villager autonomy.

---

# 13.8 Reproduction AI (Deep Mechanics)

### What triggers reproduction:
- Player drops villager onto villager  
- Villagers enter house together  

### Flow:
1. Check house capacity  
2. Start mating timer (5 seconds default)  
3. Spawn child  
4. Auto-assign child idle job  

### Gender balancing:
To avoid 90% male villages (classic sim problem):

```
MaleRatio = MaleCount / TotalPopulation
If (MaleRatio > 0.55) → spawn Female
Else random
```

This provides:
- Stable population growth  
- Balanced mating pairs  

---

# 13.9 Death Conditions (Full Logic)

Villagers die if:
- Hunger reaches 0  
- Thirst reaches 0  
- Age exceeds X (future)  
- Combat (Phase 6)  
- Natural disasters (Phase 7)  
- Player kills them (future)  

### On death:
- Remove from PopulationSubsystem  
- Remove from AITribeDirector’s tracking  
- Free house bed slot  
- Decrease prosperity  
- Trigger death effects  

Death is a **major gameplay variable** — not cosmetic.

---

# PART XIV — WORLD SIMULATION

Villagers, buildings, subsystems, economy, and AI decisions all combine to create a **living world**.

This section details how world simulation emerges naturally from interactions.

---

# 14.1 Time & Cycles

The game runs in real time:
- 1 real second = 1 in-game second  
- Time of day system (Phase 4) can slow needs at night  
- Villagers sleep at night (future)  

---

# 14.2 Autonomous Emergent Behavior

Because villagers have:
- Needs  
- Jobs  
- NavMesh  
- Faith  
- Houses  
- Energy  

They create natural behaviors:

### Morning:
- Villagers leave houses  
- Go to farms, mines, and lumbercamps  
- Haulers move resources  

### Midday:
- Hunger halts workers  
- Worshipers return to temple  
- Builders repair buildings (future)  

### Evening:
- Villagers return home  
- Sleep  
- Farms slow down  
- Night-time quiet  

GodSim produces behaviors extremely close to B&W2 — but more modern.

# PART XV — BUILDINGS (ADVANCED SYSTEM-BY-SYSTEM DOCUMENTATION)

This section dives deeply into **every building** and explains:

- Internal variables  
- Behavior loops  
- How villagers interact with the building  
- How the AI evaluates and uses the building  
- How the building affects Prosperity and global simulation  
- How the building ties into future phases (Combat, Miracles, Happiness, etc.)

This section is “the encyclopedia” of GodSim buildings.

---

# 15.1 HOUSE — HOUSING, REPRODUCTION, REST

Houses are one of the most important buildings in GodSim.  
Each house:

### ⚙️ House Internal Variables
```
const int32 BedCapacity = 2;      // Basic model (Phase 4–5)
TArray<AVillager*> Occupants;      // Villagers currently registered
```

### 🏠 House Functions
1. **Resting / Sleep System**  
   Villagers enter houses when:
   - Rest < threshold (15)
   - Night cycle (future)
   - Sick (future)

2. **Reproduction**  
   When 2 opposite-gender villagers are inside:
   ```
   StartMatingTimer()
   → PopulationSubsystem.SpawnChildAtHouse(this)
   ```
   The house must have **free bed capacity**.

3. **Homelessness Calculation**  
   PopulationSubsystem uses:
   ```
   TotalBeds = HouseCount * BedCapacity
   Homeless = max(0, Population - TotalBeds)
   ```
   This directly affects:
   - Villager well-being  
   - Prosperity score  
   - AI expansionist score  
   - Good/Evil influence (future)  

### 🧠 AI Logic
AI heavily evaluates housing shortages:
```
If HomelessRatio > 0.2 → prioritize houses.
```

### 💡 B&W2 Comparison
| B&W2 House Behavior | GodSim House Behavior |
|---------------------|------------------------|
| Houses stored families | Houses support individuals (more granular) |
| Houses boosted influence | Future: influence system integrates with beds |
| Villagers must be led manually | GodSim villagers auto-find houses |

This is an improved, more simulation-accurate system.

---

# 15.2 GRANARY — RESOURCE STORAGE BACKBONE

Granaries store:
- Food  
- Wood  
- Ore  

### 📦 Storage Variables
```
int32 StoredFood;
int32 StoredWood;
int32 StoredOre;
```

### 🏗️ Behavior Functions

#### 1. Receive Resources
- Farms deposit food  
- Mines deposit ore  
- LumberCamps deposit wood  

#### 2. Supply Construction Sites
Haulers request resources:
```
Granary → ConstructionSite
```

#### 3. Feed Villagers
When hunger is urgent:
```
Villager → nearest granary
```

### 🧠 AI Logic
AI uses:
- GranaryCount  
- Resource stored  
- Ratios of storage to production  

It builds granaries when:
```
(ProductionBuildings / 3) > GranaryCount
```

### 💡 B&W2 Comparison
| B&W2 | GodSim |
|------|--------|
| Storehouse stored food/wood | Granary stores food/wood/ore |
| Per-building resource stores | Centralized store = better scaling |
| AI didn’t evaluate storage intelligently | GodSim AI uses formulas |

GodSim improves the realism and depth of city resource management.

---

# 15.3 FARM PLOT — CONTINUOUS CROP GROWTH

The Farm is a **real-time crop simulator**.

### ⚙️ Variables
```
float Growth;            // 0–100
float PassiveGrowthRate;
float FarmerGrowthRate;
int32 FoodPerHarvest;
float GrowthTickInterval;
```

### 🌱 Farm Growth Logic
Every second:
```
Growth += PassiveGrowthRate
Growth += Farmers * FarmerGrowthRate
If Growth >= 100 → Harvest
```

### 🧺 Harvesting:
- Farm resets Growth to 0  
- Adds FoodPerHarvest to nearest granary  

### 👨‍🌾 Worker Interaction
- Villager stands in FarmArea  
- Increases growth rate proportionally  

### 🧠 AI Logic
AI calculates:
```
FoodDeficit = NeededFood - (FarmCount * FoodPerFarm)
```

Farm building score becomes:
```
ScoreFarm = FoodDeficit * 1.5
```

### 💡 B&W2 Comparison
| B&W2 | GodSim |
|------|--------|
| Seasonal crops | Continuous real-time crops |
| Complex animations | Simple simulation-first approach |
| Required micromanagement | Autonomy-driven |

---

# 15.4 LUMBERCAMP — WOOD GATHERING FRAMEWORK (Phase 6 Expansion)

In Phase 5, LumberCamp:
- Exists  
- Assigns lumberjack job  
- AI builds them based on wood deficit  

In Phase 6, LumberCamps gain:
- Tree search logic  
- Worker animation  
- Production of wood bundles  
- Wood delivery to granary  

### ⚙️ Planned Variables (Phase 6)
```
float ChopTime;
int32 WoodPerCycle;
AActor* TargetTree;
```

### 🧠 AI Logic
AI uses:
```
WoodDeficit = DesiredWood - (LumberCampCount * WoodPerCamp)
```

LumberCamps are high priority if the economy stalls.

---

# 15.5 MINE — ORE PRODUCTION SYSTEM

Mines provide **ore every 60 seconds**.

### ⚙️ Variables
```
int32 OrePerCycle = 5;
float ProductionInterval = 60.f;
```

### ⛏️ Behavior
Timer-based production:
```
OnTimer → Ore += OrePerCycle
```

Villagers do not need to perform animations in Phase 5, but they can in Phase 6.

### 🧠 AI Logic
AI evaluates ore needs via:
```
OreDeficit = DesiredOre - (MineCount * OrePerMine)
```

---

# 15.6 TEMPLE — FAITH & PROSPERITY LINK

Covered earlier in Phase 5, but deep elaboration:

### 🛐 Faith Pulse
- Every X seconds  
- Applies faith to all villagers in area  
- Scales with future priest job  

### 📈 Temple Effects
1. **Villager Faith**  
2. **Prosperity Multiplier (Phase 6+)**  
3. **Influence Radius Expansion (Phase 8)**  
4. **God Power Recharge (Phase 7)**  

### 🧠 AI Logic
Temples used for catch-up when:
```
PlayerProsperity > AIProsperity
```

---

# 15.7 BARRACKS — MILITARY FUTURE

Currently:
- AI builds Barracks based on Militarism  
- Prosperity score increases per Barracks  
- TrainingArea exists  

Future (Phase 6):
- Soldier actor  
- Squad controller  
- Combat system  
- Barracks as recruitment hub  

---

# PART XVI — FULL CROSS-BUILDING ECONOMY LOOP

This section explains the **entire economy pipeline** in full detail, combining all building types.

---

# 16.1 Food Pipeline

```
Farm → Granary → Villagers → Reproduction & Survival
```

### Failure states:
- No granary = food stuck at farm  
- No farm = starvation  
- No villagers = no growth  
- No houses = no reproduction  

---

# 16.2 Wood Pipeline

```
LumberCamp → (Phase 6: TreeActor) → Granary → Construction → Buildings
```

Construction can stall without wood.

---

# 16.3 Ore Pipeline

```
Mine → Granary → Construction → Buildings
```

Ore is slow but essential.

---

# 16.4 Construction Pipeline

```
Granary.Wood/Ore → Haulers → ConstructionSite → Builders → Final Building
```

This ties ALL buildings together.

---

# 16.5 Faith Pipeline

```
Temple → Villagers → Prosperity → AI → New Temples
```

Faith creates a soft-feedback loop.

---

# 16.6 Prosperity Pipeline

Prosperity is fed by:
```
Population  
Houses  
Special Buildings  
Faith  
Future: Happiness  
Future: Influence  
Future: Culture  
Future: Military Power
```

This feeds into:
- AI strategies  
- Victory determination  
- Player perception of progress  

# PART XVII — COMBAT PREPARATION (PHASE 5 FOUNDATION)

Although Phase 5 does **not** introduce combat yet, the entire simulation is now structured so that **combat can be cleanly added** in Phase 6.

This section documents EVERYTHING that has been prepared on the architecture level.

---

# 17.1 Why Combat Is Not in Phase 5
Combat requires:
- Soldiers  
- Weapons  
- Barracks functionality  
- Squad AI  
- Combat resolution mechanics  
- Damage systems  
- Territorial logic  
- Influence maps  

But Phase 5 sets the **entire foundation**:

| System | Phase 5 Status | Purpose |
|--------|----------------|---------|
| Barracks | Exists, buildable | Military infrastructure |
| Soldier Job Enum | Reserved | Future combat worker |
| TribeId | Implemented | Determines friend vs foe |
| VillagerAIController | Extendable | Can handle combat states |
| Prosperity Score | Tracks militarization | AI escalation logic |
| AI Personality → Militarism | Implemented | Determines soldier production priority |
| Construction Pipeline | Fully working | Allows Barracks → soldier loops |
| Resource Economy | Implemented | Supplies weapons/materials |
| AI Brain | Modular | Can be extended with military intelligence |

Combat, when added, will integrate seamlessly.

---

# 17.2 Soldier System (Planned for Phase 6 but Architected Already)

Although no soldier actor exists yet, Phase 5 includes the following architecture hooks:

### 17.2.1 Soldier Job Enum Already Reserved

```
enum class EVillagerJob
{
    None,
    Farmer,
    Miner,
    Lumberjack,
    Builder,
    Hauler,
    Priest,
    Soldier
};
```

This allows the VillagerAIController to later support combat transitions.

---

### 17.2.2 Barracks Contains TrainingArea (Phase 5)

The Barracks already includes an overlap zone or transform marker that will be used in Phase 6:

- Soldiers will spawn here  
- Villagers with Soldier job will come train  
- Barracks will convert villagers into soldier NPCs  
- AI will track soldier count here  

Phase 5 intentionally includes Barracks so we can use them in Phase 6.

---

# 17.3 Planned Combat Flow (Architecture-Level)

Although not implemented yet, the architecture supports the following near-future combat system:

```
Villagers → Train in Barracks → Become Soldiers  
Soldiers → Form Squads → March to Target → Attack  
Buildings → Take Damage → Destroyed or Captured  
Villagers → Flee or Die  
Prosperity → Updated Based on Combat Results
```

This system is already fully compatible with:
- The resource system  
- The AI Director  
- TribeID ownership  
- Hudson-style RTS combat flows  

We will return to this in Phase 6.

---

# PART XVIII — AI EXPANSION (PHASE 5 ADVANCED REASONING)

Phase 5 did not just add basic AI “build farms until satisfied.”  
It introduced a **multi-layered, rational, strategic city-building AI**.

This section explores deeper how the AI functions, thinks, and evolves.

---

# 18.1 AI World Snapshot (Deep Explanation)

The Snapshot contains **everything needed** for strategic decisions:

```
Population
HouseCount
FarmCount
GranaryCount
LumberCampCount
MineCount
TempleCount
BarracksCount

EstimatedBeds
Homeless
FoodProductionScore
WoodProductionScore
OreProductionScore

Prosperity_Ai
Prosperity_Player
ProsperityGap
```

The AI uses this to determine:

### What do I need?
- More farms?  
- More houses?  
- More granaries?  
- More religious buildings?  
- More military?  

### What is the player doing?
- Am I falling behind?  
- How far behind am I?  
- Should I counter-build?  

### Is it time to expand?
- Are beds full?  
- Is workforce insufficient?  
- Is military weak?  

### Should I panic?
If prosperity gap is extremely negative, AI should:
- Build temples to boost faith  
- Rapidly build houses for population  
- Build farms for food surge  
- Build barracks to militarize  

Phase 5 provides this intelligence.

---

# 18.2 AI Personality Traits (Deep Specification)

We introduced 3 personality traits:

1. **Expansionism**  
2. **Militarism**  
3. **Spirituality**  

These traits modify scoring logic.

### 18.2.1 Expansionism
Controls housing and population-driven decisions.

High Expansionism:
- More houses  
- Larger town footprint  
- Strong economy later  

Low Expansionism:
- Slower early game  
- Focuses on maintenance  

### 18.2.2 Militarism
Controls barracks, weapon production (Phase 6), and warfare.

High Militarism:
- AI builds barracks early  
- Prepares for attacks  
- Adapts to aggression  
- Can overwhelm the player militarily  

### 18.2.3 Spirituality
Controls temple building and faith growth.

High Spirituality:
- AI maintains high faith levels  
- Builds multiple temples  
- Our future miracle system (Phase 7) will be influenced by this  
- AI more resistant to player miracles  

---

# 18.3 AI Strategic Planning Loop (Deep Behavior)

Every cycle (~12 seconds):

```
1. Build World Snapshot  
2. Calculate Building Scores  
3. Pick best building  
4. Place ConstructionSite  
```

If no building score is positive:
- AI waits, allowing economy to stabilize.

This is realistic and prevents AI spamming.

---

# 18.4 AI Building Placement Logic

Current:
- Random valid spot around AI town origin  
- Follows “AI town radius” concept  
- Expands slightly with each building  

Future Phase 6:
- AI will evaluate terrain  
- Check proximity to resources  
- Avoid clustering  
- Place roads (optional future)  

Future Phase 7:
- Influence ring will modify placement  
- AI expands into player territory  

---

# 18.5 AI Villager Generation Logic (Phase 5 Complete)

AI ensures:
```
If TrackedVillagers < DesiredMinimum → SpawnNewVillager
```

This prevents AI from stalling due to:
- Early villager deaths  
- Hunger collapse  
- Debugging mishaps  

Phase 6 will switch AI to full simulation-based reproduction.

---

# PART XIX — WORLD STATE MEMORY & EVENT-DRIVEN SYSTEMS

The simulation now includes persistent world-level memory.

---

# 19.1 World Memory via Subsystems

Subsystems store:
- All houses  
- All farms  
- All granaries  
- All mines  
- All lumbercamps  
- All temples  
- All barracks  
- All construction sites  
- Total villagers  
- Tribe prosperity  
- Tribe personalities  
- Building recipes (static database)  

This forms the **global world memory layer**.

---

# 19.2 Event-Driven Architecture (Phase 5)

Key events:

### Building events:
- OnBuildingConstructed  
- OnBuildingDestroyed  

### Population events:
- OnVillagerBorn  
- OnVillagerDeath  

### Prosperity events:
- OnProsperityUpdated  

Phase 6 will extend with:
- OnWarDeclared  
- OnMiracleUsed  
- OnBuildingAttacked  
- OnTempleWorship  
- OnFaithPulse  

---

# 19.3 Subsystem Interdependence

### PopulationSubsystem → ProsperitySubsystem
Prosperity depends on population.

### BuildingRegistrySubsystem → ConstructionSite
ConstructionSite depends on building recipes.

### ProsperitySubsystem → AITribeDirector
AI looks at prosperity gap for panic logic.

### Buildings → Subsystems
Buildings automatically register in appropriate subsystem:
- Houses → Population subsystem  
- Farms → Population/Building registry  
- Mines → Population subsystem  

This keeps everything synchronized.

---

# PART XX — PHASE 5 GAME BENEFITS SUMMARY

After implementing Phase 5:

### ✓ AI builds houses, farms, granaries, mines, temples, barracks  
### ✓ AI evaluates world state and makes real decisions  
### ✓ Prosperity tracks city growth, special buildings, and population  
### ✓ Faith and temples integrate into prosperity and villager needs  
### ✓ Villagers are fully autonomous agents  
### ✓ Population, buildings, and resources are all dynamic  
### ✓ Construction pipeline is stable and universal  
### ✓ Player has near-complete B&W2-level control  

This creates a **fully playable god simulation foundation.**

# PART XXI — DEBUGGING TOOLS & DEVELOPMENT WORKFLOW

This section provides **developer-level guidance** for efficiently debugging, profiling, and extending GodSim in Unreal Engine 5.  
This content is crucial for future you (or AI assistants) to quickly analyze simulation issues.

---

# 21.1 Unreal Debugging Techniques for GodSim

### 🧭 Navigation Debugging
To debug villager pathing issues:

Press:
```
` (Backtick) → Show Navigation
```

Or type:
```
show Navigation
```

This displays:
- NavMesh bounds  
- Pathing areas  
- Avoidance zones  
- Regions villagers can’t traverse  

### 🏗️ Visualizing Construction Sites
Enable **collision visibility**:
```
ShowFlag.Collision 1
```

Check:
- BuildArea boxes  
- Overlaps  
- Worker entry points  

### 🌾 Farm & Mine Debugging
Add debug logs in UWorld:
```
UE_LOG(LogTemp, Warning, TEXT("Growth = %f"), Growth);
```

### 🧍 Villager AI Debugging
Enable AI debugging:
```
' (apostrophe key)
```

Shows:
- Behavior tree (if used)  
- Movement goals  
- AIController data  

We are using **manual logic**, but this tool still works.

---

# 21.2 Logging Architecture

Every major system in GodSim should use structured logs:

```
#define LOG(x) UE_LOG(LogTemp, Warning, TEXT("%s"), *FString(x))
```

Subsystems can use category logs:
```
DEFINE_LOG_CATEGORY(LogPopulation)
```

Groups:
- Population  
- BuildingRegistry  
- AI Director  
- Prosperity  
- Construction  

Organized logs = fast debugging.

---

# PART XXII — PERFORMANCE OPTIMIZATION

GodSim is designed to scale to **hundreds of villagers** and **dozens of buildings** on mid-tier hardware.  
This section covers the optimization strategy.

---

# 22.1 Avoid Ticking Everything

### What Ticks:
- Villagers (lightweight)  
- AITribeDirector (interval tick)  
- Farm (interval tick)  
- ConstructionSite (interval tick)  
- Mine (interval tick)  

### What NEVER ticks:
- Subsystems  
- Granaries  
- Houses  
- Barracks  
- Temple (uses timer, not tick)  

### Why this matters:
Tick is expensive.  
Timers and interval loops are cheap.

---

# 22.2 Keep Memory Flat & Predictable

Subsystems keep **flat TArray** structures:
- TArray<AHouse*>  
- TArray<AMine*>  
- TArray<FarmPlot*>  

Flat memory = better cache performance.

---

# 22.3 Avoid Complex AI Graphs

Your AI runs on:
- Simple scoring systems  
- No Behavior Trees  
- No EQS  
- No State Machines  

This is faster, easier to maintain, and more deterministic.

---

# 22.4 Avoid Excessive Collision Checks

- Farm uses OverlapBox only  
- Temple uses OverlapBox only  
- Reproduction uses House’s trigger once per event  

No per-tick collision sweeps.

---

# 22.5 Use Timers for Expensive Operations

Examples:
- Farm growth (1 second)  
- Mine production (60 seconds)  
- AI decision (12 seconds)  
- Temple faith pulse (8 seconds)  

This spreads the load across frames.

---

# 22.6 Multithreading (Future)

In Phase 7–9, advanced features like:
- Influence fields  
- Large-scale battles  
- Miracle propagation  

may move to:
- Task Graph  
- Async Jobs  
- Worker threads  
- FMassEntity systems (optional future)  

But Phase 5 scales GREAT on a single thread.

---

# PART XXIII — MULTIPLAYER ARCHITECTURE (FUTURE-SAFE)

GodSim is architected so that multiplayer can be added later without rewriting everything.  
The following is an overview of how multiplayer would integrate.

---

# 23.1 Why Multiplayer Is Challenging

GodSim is:
- Highly stateful  
- Simulation-heavy  
- Deterministic  

To support multiplayer, you need:
- Synchronized simulation  
- Predictive correction  
- Server authority  
- Client input replication  

Phase 5 sets the foundation.

---

# 23.2 Systems Already Multiplayer-Safe

| System | Multiplayer-Safe? | Reason |
|--------|---------------------|--------|
| Subsystems | YES | Server-only logic |
| Construction sites | YES | Server spawns actors |
| Buildings | YES | Actor replication capable |
| Villagers | YES | Pawn replication supported |
| Prosperity subsystem | YES | Pure server state |
| AI Director | YES | Server-only actor |
| Resource storage | YES | Server synchronized |

You designed everything to operate under **server authority**, making future multiplayer feasible.

---

# PART XXIV — SAVE/LOAD ARCHITECTURE (FUTURE)

Phase 5 does NOT include save/load yet, but the design allows it to be implemented cleanly.

---

# 24.1 Things That Must Be Saved

### 1. Villagers
- Transform  
- Needs  
- Job  
- Home  
- Tribe  

### 2. Buildings
- Type  
- Transform  
- Storage (Granary)  
- Worker occupancy  
- TribeId  

### 3. Subsystems
- Population subsystem data  
- Prosperity scores  
- AI state  
- World snapshot baseline  

### 4. AI
- Personality traits  
- City origin  
- Next build cooldown  

### 5. Time of day  
### 6. World seeds (randomness consistency)

---

# 24.2 Save Format

Recommend using:
- **USaveGame** subclass  
- JSON output for debugging  
- Compressed binary for performance  

---

# PART XXV — FUTURE PHASES MAP (ROADMAP)

You requested the “whole cow,” so here is the **full expansion map** showing how everything interlocks with Phase 5.

---

# 25.1 Phase 6 — Combat & War Systems

### Systems:
- Soldier actor  
- Squad controller  
- Weapon damage  
- Battle resolution  
- Raid waves  
- AI strategic warfare  
- Building health + destruction  
- Barracks functionality  
- Population-based army scaling  

### How it connects to Phase 5:
- Barracks already exists  
- TribeId is ready  
- AI Militarism scoring ready  
- Construction pipeline allows soldier spawn  
- Prosperity will gain military score  

---

# 25.2 Phase 7 — Miracles, God Powers, Alignment

### Good/Evil spells:
- Bless crops  
- Heal villagers  
- Create storms  
- Fireball/boulder miracles  
- Undead raising  

### Systems to be added:
- God Mana (Faith integration)  
- Influence ring expansion  
- Miracle cooldowns  
- AI miracle responses  

### How Phase 5 supports it:
- Faith system already working  
- Temple pulses  
- Villager faith levels existing  
- Prosperity integrates faith  

---

# 25.3 Phase 8 — City Influence, Land Control, Borders

### New mechanics:
- Influence rings  
- Territory growth  
- Building takeover  
- Neutral zone expansion  
- Player vs AI land contest  

Phase 5 preps this with:
- TribeId  
- Temple faith boosting (future influence radius)  
- AI building placement logic  

---

# 25.4 Phase 9 — Advanced Culture, Happiness, Villager Personality

### Adds:
- Villager happiness  
- Cultural metrics  
- Entertainment buildings  
- Luxury goods  
- Morale effects  
- Birth/death rate modifiers  
- Civilization styles  

Phase 5 preps this by:
- Need system  
- Faith system  
- Prosperity tracking  
- Scalable AI personality model  

---

# 25.5 Phase X — Mega-Scale Monster (Creature) System

If desired, you can add:
- A B&W-style Creature  
- Learning behavior  
- Discipline/reward  
- Personality shaping  

Phase 5 does NOT include this, but:
- AI architecture  
- Villager AI  
- Subsystem-driven world   
all fully support this expansion.

---

# PART XXVI — SUMMARY OF ARCHITECTURAL STRENGTHS

Phase 5 brings your game to the point where it's no longer a prototype —  
it's a fully structured **god simulation engine**.

### Highlights:
- Modular architecture  
- True AI tribe opponent  
- Resource economy  
- Construction pipeline  
- Faith/morale foundations  
- Prosperity scoring  
- Deterministic world state  
- Clear path for future expansions  

# PART XXVII — ADVANCED AI BUILDING PLACEMENT (PHASE 5+)

Phase 5 provides a basic AI building-placement system:
- AI chooses a “safe radius” around its town center
- Picks random points until one is valid
- Spawns ConstructionSite at that location

But the architecture is designed for **massive upgrades**.

This section documents:
1. How current placement works  
2. How improved Phase 6+ placement will work  
3. How B&W2 handled placement  
4. How modern city builders handle it  
5. How GodSim’s system evolves to exceed both  

---

# 27.1 CURRENT PHASE 5 PLACEMENT LOGIC  
### Simple but functional:
```
for (int i = 0; i < Attempts; ++i)
{
    FVector Candidate = TownCenter + RandomUnitVector * RandomRange(600, 1400);
    if (IsValidPlacement(Candidate))
        return Candidate;
}
```

This ensures:
- AI city expands outward  
- Minimal collisions  
- Minimal complexity  
- Good enough for early prototypes  

---

# 27.2 WHY B&W2 COULD USE SIMPLE PLACEMENT  
Black & White 2 did **not** rely on intelligent building layouts.  
In fact:
- AI rarely built anything  
- Player performed most city layout  
- Enemy towns were pre-scripted or predetermined  

GodSim surpasses B&W2 by having:
- Dynamic AI cities  
- Real economic need analysis  
- Truly emergent towns  

Therefore, placement needs to evolve beyond legacy systems.

---

# 27.3 PHASE 6+ ADVANCED PLACEMENT — PROPOSED SYSTEM (FULL BLUEPRINT)

GodSim will implement a **terrain-aware, smart-building-placement algorithm**.

### Step-by-step:

#### **1. Score Grid Generation**
The AI generates a heatmap around the town center:
- Flat ground score  
- Distance-from-town-center score  
- Distance-from-like-buildings score  
- Resources proximity score (farms near water, lumber near trees)  

#### **2. Collision-Safe Candidate Extraction**
From the heatmap, extract:
- All cells with high placement score  
- Cells with no building overlaps  
- Cells with terrain slope < maxSlope  

#### **3. Weighted Random Selection**
Pick final spot based on:
- AI personality  
- Building type  
- Economic pressure  

#### **4. Contextual Placement Logic**
Examples:

##### Farm:
- Prefer flat fertile land  
- Avoid hills  
- Avoid overlapping with other farms  
- Spread out to prevent bottlenecking villagers  

##### Mine:
- Prefer near ore deposits (Phase 6+)  
- Or fallback to default rules  

##### Temple:
- Prefer central, high-faith areas  
- Avoid cramped spaces  

##### Barracks:
- Prefer edge-of-town military district  

This system dramatically improves city realism.

---

# 27.4 PHASE 7 AI TERRITORY EXPANSION (WARNING: COMPLEX)

In Phase 7–8, AI will:
- Expand into neutral land  
- Contest player territory  
- Build outposts  
- Establish frontier zones  
- Push influence  

Placement will evolve into:
```
TownCenter → InnerRing → OuterRing → Frontier → Contested Territory
```

This is how we surpass B&W2 entirely.

---

# PART XXVIII — PHASE 6 COMBAT SYSTEM (FULL BLUEPRINT)

Phase 6 is where the **true evolution** of the simulation begins.  
This section contains the **complete conceptual blueprint** for implementing combat.

---

# 28.1 COMBAT UNITS (Soldiers)

### Soldier Actor (ASoldier)
Attributes:
```
Health  
Damage  
Armor  
AttackSpeed  
MoveSpeed  
SquadID  
TribeID  
State (Idle, Moving, Attacking, Fleeing)  
```

### Behaviors:
- Follow squad leader  
- Attack enemy soldiers / villagers  
- Attack enemy buildings  
- Pathfind intelligently  
- Flee under low morale (Phase 8+)  

---

# 28.2 SQUAD CONTROLLER

Phase 6 includes an **ASquadController** actor:
- Maintains a collection of soldiers  
- Issues group MoveTo commands  
- Maintains formation (optional)  
- Controls target selection  

This creates RTS-style army control.

---

# 28.3 COMBAT DAMAGE MODEL

Attack flow:
```
If enemy in range:
    DealDamage(Damage)
```

Buildings have:
```
BuildingHealth
Armor
```

Villagers have:
```
Low health → die quickly → collapse economy
```

---

# 28.4 MILITARY AI LOGIC (PHASE 6)

When Militarism > 2.0:
- AI trains soldiers  
- Creates raiding parties  
- Targets weakest player buildings  
- Launches raiding waves  

High ProsperityGap → Aggressive raids.

Low ProsperityGap → Defensive buildup.

---

# 28.5 BUILDING DESTRUCTION

Buildings can:
- Burn (future fire simulation)  
- Collapse  
- Be captured (influence system Phase 7–8)  

Upon destruction:
- Population loss  
- Prosperity loss  
- AI recalculation  

This creates dynamic town evolution.

---

# PART XXIX — PHASE 7 MIRACLE SYSTEM (FULL BLUEPRINT)

Miracle system is a core feature inspired by Black & White 2.

This section explains:
- How miracles work  
- How god powers are fueled  
- How faith integrates  
- AI counter-miracles  
- Effects on prosperity  

---

# 29.1 MIRACLE RESOURCE: MANA  
Mana is regenerated from:
- Faith  
- Worship  
- Temple count  

Mana pools are tribe-specific:
```
Mana_Player  
Mana_AI1  
```

---

# 29.2 TYPES OF MIRACLES

### Good Miracles:
- Healing  
- Food growth  
- Water rain  
- Happiness buffs  
- Blessing lands  

### Evil Miracles:
- Fireball  
- Lightning bolt  
- Meteor  
- Plague  
- Fear aura  

Miracles impact:
- Faith  
- Prosperity  
- Territory  

---

# 29.3 HOW MIRACLES ARE CAST

Player:
- Draw symbols with mouse  
- Click+drag to choose targets  
- Use UI or gesture-like mechanics  

AI:
- Uses personality weights  
- Evaluates optimal targets  
- Triggered in response to player miracles (counter-cast)  

---

# PART XXX — PHASE 8 INFLUENCE SYSTEM (BLUEPRINT)

Influence fields determine:
- Territory control  
- Building placement rules  
- Cultural spread  
- Villager loyalty  
- Military morale  

Influence map:
- 2D grid around island  
- Updated every 1–3 seconds  
- Based on temples, houses, culture buildings, creature (if added)  

Influence radius per building:
- Temple: massive  
- Houses: small  
- Barracks: medium  
- Wonders: huge (Phase X+)  

Phase 8 will introduce:
- Border lines  
- Territory push  
- Building takeover  
- AI expansion through influence  

---

# PART XXXI — PHASE 9 CULTURE & HAPPINESS (LONG-TERM SYSTEM)

Culture includes:
- Entertainment  
- Art  
- Dance  
- Theatre  
- Music  
- Food variety  
- Decorations  
- Festivals  
- Religious rites  
- Military parades  

All of these will:
- Increase happiness  
- Increase faith  
- Increase influence  
- Reduce dissent  

Happiness modifies:
- Birth rate  
- Work efficiency  
- Desertion  
- Combat morale  

This makes the village feel alive.

---

# PART XXXII — COMPLETE SIMULATION LOOP (DEEP ANALYSIS)

This section gives the **god-level overview** of your entire engine.

---

# 32.1 SIMULATION CLOCK

Every frame:
- Villagers tick (needs)  
- AI ticks (decision every 12 seconds)  
- Buildings tick (intervals)  
- Prosperity recalculates on-demand  

---

# 32.2 SIMULATION DATA FLOW

### Villagers → Buildings
Villagers create the city:
- Grow crops  
- Build structures  
- Gather resources  
- Worship  
- Multiply  

### Buildings → Subsystems
Buildings update:
- Resource availability  
- Faith  
- Storage  
- Housing  
- production  

### Subsystems → AI
AI uses subsystems to analyze:
- What’s missing  
- What’s sufficient  
- What’s failing  

### AI → Construction → Villagers
AI builds more buildings:
- Construction sites spawn  
- Villagers become builders  
- Pipeline repeats  

This is a closed-loop autonomous system.

# PART XXXIII — ADVANCED ARCHITECTURE INTEGRATION

This section captures the deep architectural relationships between:
- Villagers  
- Buildings  
- Subsystems  
- AI Director  
- Player Controller  
- Worldstate Memory  
- Prosperity  
- Resource systems  
- Faith systems  

This is essential for maintaining coherence and modularity as the project grows.

---

# 33.1 THE 6 CORE ARCHITECTURAL PILLARS

Your entire simulation is built on **six foundational pillars**:

### Pillar 1: **Actor-Based Simulation**
- Villagers  
- Buildings  
- Resource tokens  
- AI director  

Everything physically interactive exists as an **Actor**.

### Pillar 2: **Subsystem-Based Global State**
- Population registry  
- Building registry  
- Prosperity  
- AI mind (could also be subsystem)  

Subsystems do NOT tick.  
They hold world memory and perform queries.

### Pillar 3: **Data-Driven Type Systems**
- `EBuildingType`  
- `EResourceType`  
- `ETribeId`  
- `EVillagerJob`  

Everything uses enums.  
This prevents string-matching bugs and ensures clarity.

### Pillar 4: **Registry-Driven Construction**
All buildings are defined in:
```
UBuildingRegistrySubsystem
```

This centralizes building data.

### Pillar 5: **Utility-Based AI Decision Making**
AI does not use random or scripted logic.  
It uses weighted needs based on:
- Food deficit  
- Ore deficit  
- Wood deficit  
- Housing crisis  
- Faith gap  
- Militarism  
- Prosperity gap  

This creates dynamic, realistic AI cities.

### Pillar 6: **World Loop with Time-Based Ticks**
Instead of ticking everything per frame:
- Farm grows every second  
- Temple pulses every 8 seconds  
- Mine produces every 60 seconds  
- AI makes decisions every 12 seconds  

This massively improves performance.

---

# PART XXXIV — SUBSYSTEM RESPONSIBILITIES (FULL SPECIFICATION)

This section documents EXACTLY what each subsystem should and should not do.

---

# 34.1 POPULATION SUBSYSTEM — Responsibilities

**Primary Responsibilities:**
- Track all villagers  
- Track houses  
- Track granaries  
- Track production buildings  
- Handle villager reproduction  
- Provide lookup queries:
  - Nearest granary  
  - All houses  
  - All farms  
  - All mines  
  - All construction sites  
- Provide population stats per tribe  

**Secondary Responsibilities:**
- Maintain gender ratios  
- Provide spawn location logic  

**Not Responsibilities:**
- Doesn’t manage villager needs  
- Doesn’t manage villager pathfinding  
- Doesn’t decide villager jobs  

---

# 34.2 BUILDING REGISTRY SUBSYSTEM — Responsibilities

**Primary Responsibilities:**
- Define building recipes  
- Provide building cost information  
- Provide building class references  
- Provide work requirements  

**Secondary Responsibilities:**
- Track building types  
- Resolve blueprint classes  

**Not Responsibilities:**
- Should NOT create buildings  
- Should NOT handle AI scoring  
- Should NOT adjust costs dynamically (future optional system)

---

# 34.3 PROSPERITY SUBSYSTEM — Responsibilities

**Primary Responsibilities:**
- Track prosperity per tribe  
- Update prosperity based on:
  - Population  
  - Houses  
  - Special buildings  
  - Faith (future)  
  - Happiness (future)  
- Trigger victory conditions  

**Not Responsibilities:**
- Should NOT modify villager behavior  
- Should NOT create buildings  
- Should NOT update every frame (only when needed)

---

# 34.4 FUTURE SUBSYSTEMS

You may add:  
- **CombatSubsystem**  
- **MiracleSubsystem**  
- **InfluenceSubsystem**  
- **CultureSubsystem**  
- **SaveSubsystem**  
- **TerrainSubsystem**  

Because your architecture is modular, adding new systems is easy.

---

# PART XXXV — MODULE BOUNDARIES

To avoid spaghetti code, follow these boundaries:

---

# 35.1 VILLAGERS SHOULD NEVER KNOW ABOUT AI DIRECTOR

Villagers:
- Know how to look for buildings  
- Know how to handle needs  
- Know how to move  
- Know how to reproduce  

But villagers must never:
- Query AI state  
- Ask AI for instructions  
- Build things automatically  

They should remain **autonomous individuals**.

---

# 35.2 AI DIRECTOR SHOULD NEVER HARD-CODE VILLAGER LOGIC

AI Director:
- Should score buildings  
- Should choose buildings  
- Should place construction sites  
- Should spawn idle villagers for its own tribe  

It must not:
- Move villagers  
- Force job assignments  
- Control villager needs  

AI should influence the city by **creating infrastructure**, not via puppetry.

This preserves simulation purity.

---

# 35.3 SUBSYSTEMS SHOULD NEVER CONTROL DECISIONS

Subsystems:
- Hold memory  
- Provide queries  
- Provide data  
- Register/deregister actors  

But they should **never**:
- Move villagers  
- Make decisions  
- Adjust behavior  

Subsystems = **passive databases**.

---

# 35.4 BUILDINGS SHOULD NEVER TRIGGER AI DIRECTOR LOGIC

Buildings:
- Update their own state  
- Interact with villagers  
- Trigger subsystem updates  

They should NOT:
- Call AI scoring  
- Trigger city planning logic  

AI reasoning belongs ONLY in AITribeDirector.

---

# PART XXXVI — ULTRA-ADVANCED AI IMPROVEMENT PATHWAYS

The current AI is already smarter than the B&W2 AI.

But we can push it MUCH further.

Here is the roadmap for advanced AI behaviors.

---

# 36.1 ADVANCED ECONOMIC MODEL

AI could evaluate:
- Diminishing returns on too many farms  
- Resource bottlenecks  
- Optimal granary-to-production ratios  
- Overbuilding  
- Underbuilding  
- Worker distribution  

AI could simulate:
- Expected population growth  
- Town aging  
- Village cycles  
- Future build requirements  

---

# 36.2 AI MICRO-STRATEGIES

Each AI could have custom strategies:

**Expansionist AI:**
- Build houses aggressively  
- Grow population quickly  
- Outpace the player via sheer numbers  

**Militaristic AI:**
- Build barracks early  
- Train soldiers  
- Pressure player with raids  

**Religious AI:**
- Build temples early  
- Attempt to convert villagers  
- Expand influence radius (Phase 8+)  

This allows profound replay variety.

---

# 36.3 TERRAIN ANALYSIS AI (Phase 7+)

AI could analyze:
- Flatness  
- Richness  
- Distance to water  
- Resource clustering  
- Island choke points  
- Defensive positions  

This allows AI to:
- Build citadels  
- Build outskirts  
- Build coastal farms  
- Build lumbercamps near forests  

---

# 36.4 ADAPTIVE AI (Phase 8–9)

AI adapts to:
- Player aggression  
- Player miracles  
- Player prosperity gains  
- Losses in combat  
- Economic collapse  

This creates an AI that:
- Retreats  
- Rebuilds  
- Fortifies  
- Counter-attacks  
- Switches reliance between faith, economy, and military  

---

# 36.5 DEEP LEARNING AI (Optional)

If desired, you can implement:
- Neural network  
- Reinforcement learning  
- Behavior cloning  
- Memory-based AI  

This would allow AI to:
- Learn your playstyle  
- Optimize city layouts  
- Min/max resource flows  
- Adapt to meta strategies  

This is optional but possible due to your clean architecture.

---

# PART XXXVII — LONG-TERM ENGINE FUTURE-PROOFING

This section ensures the engine remains maintainable for years.

---

# 37.1 ABSOLUTE RULE: MAINTAIN MODULARITY

Every new feature must:
1. Be isolated in a new system/file  
2. Avoid massive classes  
3. Avoid circular dependencies  
4. Register in subsystem(s)  
5. Report state changes to Prosperity and AI  

---

# 37.2 CODE STYLE STANDARDS

Future you (or AI assistants) should follow these:

**Naming:**
- Classes: `UPopulationSubsystem`, `ABuildingBase`  
- Functions: `SpawnChildAtHouse`  
- Variables: `BedCapacity`  

**Formatting:**
- 4-space indentation  
- Minimal includes  
- Header-only forward declarations  

**Documentation:**
- Add comments to complex logic  
- Keep architecture diagrams up to date  

---

# 37.3 DATA FLOW MUST REMAIN SIMPLE

Do NOT create:
- Nested subsystems  
- Cross-calling AI <-> Villagers  
- Hard-coded references  
- Building-type-specific villager logic (use polymorphism if needed)

---

# 37.4 WHEN ADDING NEW BUILDINGS

Steps:
1. Create new folder in World/  
2. Add .h and .cpp  
3. Add enum entry in BuildingType.h  
4. Add recipe in BuildingRegistrySubsystem  
5. Add prosperity weighting  
6. Add AI scoring rules  
7. Add visuals + collision  
8. Add worker logic (if any)  

If ANY STEP is skipped, the simulation breaks.

---

# PART XXXVIII — DEEP TESTING STRATEGIES

Your project is large.  
Testing is essential.

---

# 38.1 UNIT TESTING (Optional but Recommended)

For example:
- `Test_FarmGrowth()`  
- `Test_ConstructionPipeline()`  
- `Test_ProsperityScoring()`  
- `Test_AIBuildScore()`  

---

# 38.2 PLAYTESTING

Checklist:

### Population:
- Do villagers reproduce?  
- Do they die naturally?  
- Do they move correctly?  

### Economy:
- Farms produce food  
- Mines produce ore  
- Granaries receive resources  
- Houses sleep correctly  

### AI:
- AI builds houses when homeless ratio is high  
- AI builds farms when food deficit is high  
- AI builds temples under prosperity gap  

### Construction:
- Wood/ore delivery works  
- Builders apply work  
- Final building replaces site  

# PART XXXIX — GOD PLAYER CONTROLLER & INTERACTION MODEL

The **GodPlayerController** is the human “bridge” into the simulation.  
Everything the player does as a deity goes through this controller.

---

# 39.1 Responsibilities of GodPlayerController

1. Handle all mouse & keyboard input  
2. Implement the **God Hand** picking system  
3. Implement drag-and-drop interactions:
   - Picking villagers  
   - Dropping villagers on buildings to assign jobs  
   - Dropping villagers on villagers to trigger reproduction  
4. Place buildings via ConstructionSites  
5. Manage camera control (orbit, zoom, pan)  
6. Forward debug commands (optional)  

It should **not**:
- Directly modify subsystems  
- Directly modify prosperity  
- Directly run AI logic  

The GodPlayerController is a **user → world input adapter**.

---

# 39.2 Mouse Picking & Drag-And-Drop

### Picking Flow:

1. On left mouse button press:
   - Perform a raycast from camera into world
   - Check hit actor:
     - AVillager?  
     - ABuildingBase?  
     - Resource token?  
2. Store the grabbed actor in:
   ```
   AActor* GrabbedActor;
   ```

### Drag Flow:

- While left mouse is held:
  - Convert mouse position → world location  
  - If GrabbedActor is a villager, move villager along the ground projected ray  

### Drop Flow:

- On left mouse button release:
  - Raycast at final mouse position  
  - If target is:
    - **Building** → assign job based on building type  
    - **Villager** → reproduction  
    - **Empty ground** → simply drop  

This simulates the “God Hand” from B&W2 with modern physics & precision.

---

# 39.3 Building Placement via GodPlayerController

### Flow:

1. Player selects desired building type (e.g., Farm)  
2. Controller sets:
   ```
   PendingBuildingType = EBuildingType::Farm;
   ```
3. Shows placement ghost (temporary visual representation)  
4. Mouse moves ghost in world space  
5. When player confirms:
   - Raycast to ground  
   - Validate terrain  
   - Spawn ConstructionSite with:
     - BuildingType = PendingBuildingType  
     - OwnerTribe = Player  

### Ghost vs ConstructionSite:

- **Ghost**:
  - Not a real building  
  - Visualization only  

- **ConstructionSite**:
  - Real actor in world  
  - Part of economy & registry  
  - Accepts resources & work  

---

# 39.4 Camera Control (God View)

Camera is typically handled by:
- A pawn (GodCameraPawn)  
- Controlled by GodPlayerController  

Controls:
- Right mouse button drag → orbit  
- WASD / Edge scroll → pan  
- Mouse wheel → zoom  

This provides a free-roaming deity view similar to B&W2.

---

# PART XL — UI / HUD ARCHITECTURE (C++ ONLY, NO UMG REQUIRED)

GodSim currently uses **code-only HUD** for debugging and information display.  
UMG or Slate widgets can be added later, but the underlying architecture is already ready.

---

# 40.1 HUD Responsibilities

HUD displays:
- Population count  
- Homeless count  
- Prosperity scores  
- AI vs Player prosperity comparison  
- Debug info (AI decisions, build queue if needed)  

### Implementation:
- Custom HUD class (e.g., `AGodSimHUD`)  
- Uses `DrawText` / `Canvas` API to render text  

---

# 40.2 HUD Data Flow

HUD queries:

- `UPopulationSubsystem`:
  - `GetPopulationForTribe(ETribeId::Player)`  
  - `GetPopulationForTribe(ETribeId::AI_1)`  

- `UProsperitySubsystem`:
  - `GetProsperity(ETribeId::Player)`  
  - `GetProsperity(ETribeId::AI_1)`  

HUD displays:
- `"Population: Player X / AI Y"`  
- `"Prosperity: Player A / AI B"`  
- `"Homeless: N"`  

This gives player a sense of progress and competition.

---

# 40.3 Future UMG Integration (Optional)

Later, you can:
- Add a UMG-based HUD  
- Replace code-drawn text with UMG widgets  
- Expose key values as BlueprintCallable getters  

But the underlying data sources remain identical.

---

# PART XLI — WORLD GENERATION & INITIALIZATION

Phase 5 assumes **hand-authored levels**, but the system is ready for:

- Procedural world generation  
- Multiple islands  
- Multi-biome maps  

This section documents what happens when a level starts.

---

# 41.1 GameMode & World Initialization

On world start:
1. UE spawns GameMode (AGodSimGameMode)  
2. WorldSubsystems initialize:
   - PopulationSubsystem  
   - BuildingRegistrySubsystem  
   - ProsperitySubsystem  
3. The world actors placed in the map call:
   - Register themselves (House, Farm, Mine, Temple, etc.)  
   - Register initial villagers  

4. AITribeDirector spawns and connects:
   - Sets its TribeId (AI_1)  
   - Locates AI town center origin  
   - Begins decision timer  

5. PlayerController spawns & possesses camera pawn.

The simulation is now live.

---

# 41.2 Starting Towns

You can define:

- Player starting town:
  - Houses  
  - Farms  
  - Granaries  
  - Initial villagers  

- AI starting town:
  - Houses  
  - Farms  
  - Mines  
  - Granaries  
  - AITribeDirector at town root  

This ensures a symmetric or asymmetric start.

---

# 41.3 Procedural Level Generation (Future)

In later phases, you can implement:

- Procedural terrain using UE’s Landscape system  
- Procedural placement of:
  - Forests  
  - Ore deposits  
  - Fertile farmland  
  - Rivers / coastline  

AITribeDirector can then:
- Find good positions for towns  
- Build near resources  

Your architecture fully supports this.

---

# PART XLII — DEVELOPER ONBOARDING GUIDE

This section is written for:
- Future you  
- Future teammates  
- Future AI assistants  

It fast-tracks anyone into understanding and modifying GodSim.

---

# 42.1 If You Are New To The Project — READ THIS FIRST

1. **Open `GodSim_Maximum_Knowledge_Dump.md`**  
   - That’s this document.  
   - Skim the TOC & core systems.

2. **Open the Unreal Project & Explore Content:**
   - Inspect `Source/GodSim/` structure  
   - Open key classes:
     - `AVillager`  
     - `ABuildingBase`  
     - `UPopulationSubsystem`  
     - `UBuildingRegistrySubsystem`  
     - `UProsperitySubsystem`  
     - `AAITribeDirector`  
     - `AGodPlayerController`  

3. **Play in Editor:**
   - Hit Play in Unreal Editor  
   - Watch villagers move  
   - Monitor AI building decisions  
   - Watch construction sites upgrade  

---

# 42.2 What To Read In What Order

### Step 1: Understand Simulation Core
- Read `AVillager`  
- Read `ABuildingBase`  
- Read `UPopulationSubsystem`  

### Step 2: Understand Economy
- Read `AGranary`  
- Read `AFarmPlot`  
- Read `AMine`  
- Read `UBuildingRegistrySubsystem`  

### Step 3: Understand AI
- Read `AAITribeDirector`  
- Read `UProsperitySubsystem`  

### Step 4: Understand Input
- Read `AGodPlayerController`  

---

# 42.3 How To Safely Add A New Feature

Example: adding a **Fishing Hut** building.

1. **Create Actor Class:**
   - `AFishingHut` in `World/`  
   - Inherit from `ABuildingBase`  

2. **Add Enum Value:**
   - `EBuildingType::FishingHut`  

3. **Add Recipe:**
   - In `UBuildingRegistrySubsystem::Initialize()`:  
     - Add wood/ore/work cost  
     - Set `FinalClass = AFishingHut::StaticClass()`  

4. **Add Logic:**
   - Overlap water volumes  
   - Timed fish production into granary  

5. **AI Integration:**
   - Add `FishingHutCount` to AI snapshot  
   - Create scoring formula:
     - e.g., if FoodDeficit is high and Farms are maxed, build Fishing Huts  

6. **Prosperity Integration:**
   - Count fishing huts as special buildings or partial prosperity gain  

---

# 42.4 Common Pitfalls

Avoid:
- Forgetting to register new buildings in subsystems  
- Forgetting to set `OwnerTribe` on AI-built structures  
- Forgetting to adjust `EBuildingType` when adding logic  
- Calling subsystems from constructors (use BeginPlay)  
- Using Blueprint logic that diverges from C++  

---

# 42.5 How To Use This Document With AI

When starting a new AI session:

1. Upload this `.md`  
2. Tell the AI:
   - “Read this entire file, then help me extend [X].”  
3. AI now has:
   - Full architecture  
   - Relationships  
   - Phase roadmap  

This document is specifically written to be AI-friendly:
- Clear enums  
- Clear responsibilities  
- Explicit flows  

# PART XLIII — IMPLEMENTATION STATUS (PHASE 1 → PHASE 5)

This section is the MOST IMPORTANT for maintaining clarity across future AI sessions.  
It explains exactly what is **done**, **partially done**, and **not done yet**.

---

# 43.1 PHASE 1 — PLAYER CONTROL & CORE SYSTEMS

| System | Status | Notes |
|--------|--------|--------|
| GodPlayerController | ✅ Complete | Full drag-drop, picking, building placement |
| Camera Control | ✅ Complete | Orbit, zoom, pan |
| Resource Tokens | ✅ Complete | Production tokens from earlier prototype |
| ConstructionSite spawning | ✅ Complete | Uses placement ghost, clicks, etc. |

**Phase 1 is fully implemented.**

---

# 43.2 PHASE 2 — VILLAGERS (Jobs, Needs, Reproduction, Death)

| Feature | Status | Notes |
|---------|--------|-------|
| Villager Pawn | ✅ Complete | Full movement + needs + job logic |
| Hunger/Thirst/Rest | ✅ Complete | Fully implemented |
| Faith stat | ⚠️ Partial | Raised via temples; no deeper systems yet |
| Job system | ⚠️ Partial | Base roles: Farmer, Miner, Builder, Lumberjack |
| Drag-to-assign jobs | ✅ Complete | Player-driven |
| Drag villager on villager to reproduce | ✅ Complete | House capacity checked |
| Drag villagers inside houses to reproduce | ✅ Complete | Balanced gender system |
| Villager death | ✅ Complete | Starvation, thirst, etc |
| Auto-job assignment (AI villagers) | ❌ Not Implemented | Planned for Phase 6 |

---

# 43.3 PHASE 3 — BUILDING ENGINE & POPULATION SUBSYSTEM

| Feature | Status | Notes |
|---------|--------|-------|
| PopulationSubsystem | ✅ Complete | Houses, granaries, buildings tracked |
| House registration | ✅ Complete | Used for beds + reproduction |
| Granary registration | ✅ Complete | Used for food storage |
| Building registry integration | ⚠️ Partial | Works but may be expanded later |
| Nearest granary lookup | ✅ Complete | Used by farms, mines |
| Reproduction spawn logic | ✅ Complete | Populates correct tribe |

**Phase 3 is essentially complete.**

---

# 43.4 PHASE 4 — BUILDINGS & FULL ECONOMY

| Building | Status | Notes |
|----------|--------|-------|
| House | ✅ Complete | Beds, reproduction |
| Farm | ⚠️ Complete (Core) | Grows food, simple system |
| Granary | ✅ Complete | Stores food, wood, ore |
| Mine | ⚠️ Complete (Basic) | Produces ore via timers |
| LumberCamp | ⚠️ Partial | Only job assignment; Phase 6 expands |
| Temple | ⚠️ Complete (Core) | Faith pulses |
| Barracks | ⚠️ Partial | Exists; no combat yet |
| ConstructionSite | ✅ Complete | Fully functional pipeline |

**Economy is complete for Phase 5 needs.**  
Further expansions in Phase 6 will refine production.

---

# 43.5 PHASE 5 — PROSPERITY, AI CIVILIZATION, FAITH, SPECIAL BUILDINGS

| Feature | Status | Notes |
|---------|--------|-------|
| Prosperity Subsystem | ⚠️ Complete (Core) | Tracks population, buildings, special structures |
| AITribeDirector | ⚠️ Complete (Core) | Real decision-making, scoring, building placement |
| AI Personality Traits | ⚠️ Complete | Expansionism, Militarism, Spirituality |
| AI economic model | ⚠️ Partial | Wood/LumberCamp is basic until Phase 6 |
| AI building placement | ⚠️ Complete (Basic) | Smart heuristics added later |
| Faith system | ⚠️ Complete (Core) | Temple pulses; no miracles yet |
| Tribe ownership | ✅ Complete | Fully integrated |
| AI villager spawning | ⚠️ Temporary | Real reproduction coming Phase 6 |
| Military foundation | ⚠️ Partial | Barracks exist; soldier system in Phase 6 |

Phase 5 is **fully functional**, but combat/miracles/influence systems arrive in later phases.

---

# PART XLIV — SUMMARY TABLES (CRITICAL REFERENCE)

These compact tables help in future sessions to instantly understand the full system architecture.

---

## 44.1 VILLAGER SYSTEM SUMMARY

| Subsystem | Purpose |
|-----------|----------|
| Needs | Hunger, Thirst, Rest, Faith |
| Jobs | Farmer, Miner, Lumberjack, Builder, etc |
| AIController | Movement + behavior selection |
| Reproduction | House-based mating |
| Death | Natural / starvation / thirst |
| Tribe Ownership | Player, AI, Neutral |

---

## 44.2 BUILDING SYSTEM SUMMARY

| Building | Purpose |
|----------|----------|
| House | Beds, reproduction |
| Granary | Storage |
| Farm | Food production |
| Mine | Ore production |
| LumberCamp | Wood (Phase 6+) |
| Temple | Faith pulses |
| Barracks | Military (Phase 6) |
| ConstructionSite | Upgrade pipeline |

---

## 44.3 SUBSYSTEM SUMMARY

| Subsystem | Role |
|-----------|-------|
| PopulationSubsystem | Building + villager registry |
| BuildingRegistrySubsystem | Building recipes |
| ProsperitySubsystem | Tribe prosperity |
| AITribeDirector | City planning for AI |

---

## 44.4 AI CITY BRAIN SUMMARY

| Stage | Description |
|--------|-------------|
| Snapshot | Reads world state |
| Scoring | Utility evaluation of needs |
| Selection | Picks best building to place |
| Placement | Drops construction site |
| Repeat | Every 12 seconds |

---

# PART XLV — RECOMMENDED PROMPTS FOR FUTURE AI SESSIONS  
*(CRITICAL SECTION — COPY THIS EXACTLY FOR FUTURE WORK)*

These prompts ensure that future ChatGPT sessions will produce correct code/completions.

---

## 45.1 For Continuing Development
```
Load the GodSim Maximum Knowledge Dump.  
Interpret the project architecture exactly as described.  
Follow the Stepwise Output Mode for large code files.  
Now extend the engine to implement: [FEATURE].  
```

---

## 45.2 For Adding a New Building
```
Using the GodSim Knowledge Dump, create a new building type: [NAME].  
Add enum entry, recipes, AI scoring, subsystem registration, and worker logic.  
Output code in Stepwise Mode.  
```

---

## 45.3 For Expanding AI
```
Based on the AITribeDirector and snapshot system in the GodSim docs,  
upgrade the AI to include: [FEATURE].  
Follow scoring logic, personality traits, and placement heuristics.  
```

---

## 45.4 For Combat (Phase 6)
```
Use the Phase 6 Combat Blueprint from the GodSim manual.  
Implement ASoldier, squad system, barracks training, and basic AI combat logic.  
Output in file-separated chunks per the output protocol.  
```

---

## 45.5 For Miracles (Phase 7)
```
Use the Phase 7 Miracle Blueprint.  
Implement god mana, good/evil spells, miracle casting, and AI counter-miracles.  
```

---

## 45.6 For Influence (Phase 8)
```
Use the Influence System blueprint.  
Add influence grid, propagation, territory borders, and building influence effects.  
```

---

# PART XLVI — QUICK START CHEAT SHEET  
*(For instant onboarding & debugging)*

---

## 46.1 How To Build the Project
1. Regenerate Visual Studio files  
2. Open solution  
3. Build in **Development Editor**  
4. Run in Unreal Editor

---

## 46.2 How To Test Gameplay Quickly  
- Hit Play  
- Drag villagers to assign jobs  
- Place farms, houses, mines  
- Observe AI building its city  
- Track prosperity values  

---

## 46.3 Debug Commands
```
show Navigation
```
```
ShowFlag.Collision 1
```
```
' (AI debug)
```

---

## 46.4 Where To Modify Systems
- Villagers → `Actors/`  
- Buildings → `World/`  
- AI → `AI/`  
- Subsystems → `Systems/`  
- Types → `Types/`  

---

## 46.5 Most Important Files To Know
- **AITribeDirector.cpp** (city AI brain)  
- **ProsperitySubsystem.cpp**  
- **PopulationSubsystem.cpp**  
- **FarmPlot.cpp**, **Mine.cpp**, **LumberCamp.cpp**  
- **ConstructionSite.cpp**  
- **BuildingRegistrySubsystem.cpp**  
- **GodPlayerController.cpp**  

---

# PART XLVII — FULL PROJECT CONTINUATION GUIDELINES

This final section ensures long-term project survival and future-proofing.

---

## 47.1 Before Changing ANY System
Ask:
- Does this break modularity?  
- Does this break the construction pipeline?  
- Does this break AI snapshot logic?  
- Does this break prosperity?  

---

## 47.2 Always Maintain Data-Driven Design
- One source of truth for building recipes  
- One prosperity subsystem  
- One AI brain per tribe  

---

## 47.3 Use Stepwise Output for All Large Files  
(Already covered in the protocol block.)

---

## 47.4 Document Every New Feature in This `.md`  
This is your living engine bible.

---

## 47.5 When in Doubt — Ask the AI with this prompt:
```
Read the GodSim Maximum Knowledge Dump.  
Explain how to correctly integrate [feature].  
Then generate the implementation step-by-step.  
```

---

# APPENDIX A — COMPLETE ENUM LIST

These are all enums used across your systems.

---

## A.1 `EBuildingType`
```
None,
House,
Farm,
Granary,
Mine,
LumberCamp,
Temple,
Barracks,
ConstructionSite
```

## A.2 `EVillagerJob`
```
None,
Farmer,
Miner,
Lumberjack,
Builder,
Hauler,
Priest,
Soldier       (reserved for Phase 6)
```

## A.3 `ETribeId`
```
Player,
AI_1,
Neutral
```

## A.4 `EResourceType`
```
None,
Food,
Wood,
Ore
```

---

# APPENDIX B — COMPLETE CODE FLOW MAP

This appendix describes **how code flows** through the system during runtime.

---

# B.1 When the Game Starts

1. **UE spawns GameMode**
2. **Subsystems initialize**
   - UPopulationSubsystem
   - UBuildingRegistrySubsystem
   - UProsperitySubsystem
3. **World actors register**
   - Houses, farms, mines, etc.
4. **Villagers spawn**
5. **AI Director spawns**
6. **Camera pawn spawned / controller possessed**
7. **HUD draws initial state**

---

# B.2 When the Player Places a Building

1. Player chooses building type  
2. Placement ghost follows mouse  
3. Player clicks  
4. ConstructionSite spawns  
5. Workers bring resources  
6. Builders complete work  
7. Final building replaces site  
8. Subsystems updated  
9. Prosperity updated  
10. AI snapshot sees new structure

---

# B.3 When AI Places a Building

1. AI decision tick fires  
2. AI collects Snapshot  
3. AI computes building scores  
4. Chooses best building  
5. Runs placement heuristic  
6. Spawns ConstructionSite  
7. AI villagers handle build automatically  
8. Subsystems updated  
9. Prosperity updated  

---

# B.4 When Villagers Work

Farmers:
- Go to FarmPlot  
- Perform work animation (if added)  
- Deliver resources to granary  

Builders:
- Go to ConstructionSite  
- Add work ticks  
- Upgrade building  

Miners:
- Go to Mine  
- Work  
- Deliver ore  

Lumberjacks:
- Go to LumberCamp  
- Deliver wood  

Priests:
- Visit Temple  
- Worship (future: boost faith)  

---

# B.5 When Villagers Reproduce

1. Player drags villager → villager  
2. Check if near house or inside house trigger  
3. House checks:
   - Free beds?  
   - Population threshold?  
4. Spawn child  
5. Register in subsystem  
6. Update prosperity  

---

# B.6 When Prosperity Updates

Triggered by:
- Building completion  
- Villager birth  
- Villager death  
- Temple faith pulses  
- Increase special buildings  

Effects:
- Victory progression  
- AI reacts to prosperity gap  
- Future: influence gain  
- Future: culture expansion  

---

# APPENDIX C — COMPLETE BUILDING COST REFERENCE

*(Values are placeholders; adjust as needed.)*

| Building | Wood | Ore | Work |
|---------|------|------|------|
| House | 5 | 0 | 10 |
| Farm | 8 | 2 | 15 |
| Granary | 10 | 5 | 20 |
| Mine | 12 | 6 | 25 |
| LumberCamp | 6 | 2 | 10 |
| Temple | 15 | 10 | 30 |
| Barracks | 20 | 15 | 40 |

---

# APPENDIX D — AI SCORE FORMULAS (EXACT LOGIC)

These are the formulas you implemented or prepared in Phase 5.

---

## D.1 Housing Score
```
Score = (HomelessCount * 1.5f + PopulationGrowthPressure) 
        * Personality.Expansionism
```

## D.2 Farm Score
```
Score = (FoodDeficit * 2.0f) * Personality.Expansionism
```

## D.3 Granary Score
```
Score = (FoodStored > 0 && FoodStorageUsage > 0.65f) ? 50 : 0
```

## D.4 Temple Score
```
Score = (ProsperityGap < -10 ? 40 : 10) * Personality.Spirituality
```

## D.5 Barracks Score
```
Score = (Militarism * 15) + (EnemyProsperityAdvantage * 2)
```

## D.6 Mine Score
```
Score = WoodToOreRatio < DesiredRatio ? 20 : 5
```

---

# APPENDIX E — COMPLETE FILE LIST (EXPECTED PROJECT STRUCTURE)

This is the **exact source folder structure** recommended for GodSim.

---

```
Source/
 └── GodSim/
      ├── GodSim.Build.cs
      ├── Public/
      │    ├── Actors/
      │    │     ├── Villager.h
      │    │     ├── VillagerAIController.h
      │    │     ├── ResourceToken.h
      │    │     └── ...
      │    ├── World/
      │    │     ├── House.h
      │    │     ├── FarmPlot.h
      │    │     ├── Mine.h
      │    │     ├── Granary.h
      │    │     ├── Temple.h
      │    │     ├── LumberCamp.h
      │    │     ├── Barracks.h
      │    │     └── ConstructionSite.h
      │    ├── AI/
      │    │     ├── AITribeDirector.h
      │    │     ├── AIBuildingScores.h
      │    │     └── ...
      │    ├── Systems/
      │    │     ├── PopulationSubsystem.h
      │    │     ├── ProsperitySubsystem.h
      │    │     ├── BuildingRegistrySubsystem.h
      │    │     └── ...
      │    ├── Player/
      │    │     ├── GodPlayerController.h
      │    │     ├── GodCameraPawn.h
      │    │     └── ...
      │    └── Types/
      │          ├── BuildingType.h
      │          ├── ResourceType.h
      │          ├── TribeId.h
      │          └── VillagerJob.h
      └── Private/
           (mirrored structure)
```

---

# APPENDIX F — COMPLETE GLOSSARY  
*(This is essential for future AI sessions; it removes ambiguity)*

---

## F.1 Simulation Terms

**Tick:** A frame update; should be minimized for performance.  
**Timer:** Time-based event; used for farms, mines, temples.  
**Snapshot:** AI’s periodic world-state data.  

---

## F.2 Villager Terms

**Need:** Hunger, Thirst, Rest, Faith.  
**Job:** Assigned role that determines behavior.  
**Home:** A House with free beds.  
**Tribe:** Player, AI, or Neutral faction.  

---

## F.3 AI Terms

**Utility Scoring:** AI compares weighted building scores.  
**Personality:** Expansionism, Militarism, Spirituality.  
**Placement Heuristic:** AI location-finding algorithm for buildings.  
**Prosperity Gap:** AI compares its prosperity vs player prosperity.  

---

## F.4 Building Terms

**WorkTicks:** How much builder time is needed to complete a structure.  
**FinalClass:** The actual C++ class to spawn upon construction.  
**Storage:** Food, wood, ore capacity per building type.  

---

## F.5 Faith Terms

**Faith Pulse:** Temple adds faith to villagers in a radius every X seconds.  
**Mana:** Future resource for casting miracles.  
**Alignment:** Future good/evil axis for the player deity.  

---

# APPENDIX G — TABLE OF CONTENTS (AUTO-GENERATED)

This TOC allows jumping to any section quickly when used with a capable editor.

---

```
PHASE 1–5 KNOWLEDGE DUMP (FULL CONTENT)

INTRODUCTION
SYSTEM PHILOSOPHY

PART I — CORE GOD ENGINE
PART II — VILLAGER AI ENGINE
PART III — ECONOMY & BUILDINGS
PART IV — POPULATION & REPRODUCTION
PART V — CONSTRUCTION PIPELINE
PART VI — RESOURCE TRANSPORT SYSTEM
PART VII — FARM/MINE/LUMBER LOGIC
PART VIII — TEMPLE & FAITH
PART IX — SUBSYSTEM MAP

PART X — PROSPERITY SYSTEM
PART XI — AI DIRECTOR SYSTEM
PART XII — AI PERSONALITY

PART XIII — PHASE 6 COMBAT BLUEPRINT
PART XIV — PHASE 7 MIRACLES BLUEPRINT
PART XV — PHASE 8 INFLUENCE BLUEPRINT

PART XVI — CIVILIZATION SIMULATION LOOP
PART XVII — DEBUGGING & PERFORMANCE
PART XVIII — MULTIPLAYER & SAVE LOAD

PART XIX — FUTURE PROOFING
PART XX — DEVELOPMENT GUIDELINES

APPENDIX A — ENUM LIST
APPENDIX B — CODE FLOW MAP
APPENDIX C — BUILDING COSTS
APPENDIX D — AI SCORING
APPENDIX E — FILE STRUCTURE
APPENDIX F — GLOSSARY
APPENDIX G — TABLE OF CONTENTS
APPENDIX H — METADATA & PROMPTS
```

---

# APPENDIX H — METADATA FOR FUTURE AI SESSIONS  
*(This ensures future sessions understand context instantly.)*

---

## H.1 Project Name
```
GodSim (Black & White 2–inspired simulation)
```

## H.2 Project Goal
Build the **most advanced god simulation ever created**, merging:
- Black & White 2  
- Modern RTS AI  
- Modern city-builder logic  
- Physics-based god interactions  

## H.3 Core Technologies
- Unreal Engine 5.x  
- C++ only  
- Modular systems architecture  
- Actor–Subsystem hybrid model  

## H.4 What Exists
ALL Phase 1–5 systems fully documented.  
All high-level systems for Phases 6–10 planned.

## H.5 What Comes Next
Phase 6:
- Combat  
- Squads  
- Military economy  
- Building destruction  

Phase 7:
- Miracles  
- Mana  
- Divine alignment  

Phase 8:
- Influence system  
- Territory control  

Phase 9+:
- Culture, happiness, citizen personality  
- Creature system (optional)  

---

# END OF DOCUMENT  
**GodSim Maximum Knowledge Dump — Finalized**  
Use this as the ultimate reference for all future AI-accelerated development sessions.

---
