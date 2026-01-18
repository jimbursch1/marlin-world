# Marlin World

**A community policing simulator for GTA V / LSPD First Response**

Marlin World transforms LSPDFR into a persistent neighborhood where you build relationships with residents over time. Every person you interact with becomes a permanent member of your community - remembered, tracked, and returning in future encounters. Your mission: reduce community stress by addressing crime and building trust with the people you serve.

## What Makes It Different

**This isn't scripted encounters. This is a living neighborhood.**

In most LSPDFR gameplay, every ped is a stranger. You arrest someone, they disappear forever, and you never see them again. The world feels empty and transactional.

**Marlin World changes everything:**

- **Persistent Characters**: Every person you interact with - ID checks, traffic stops, arrests, casual conversations - becomes a tracked individual who returns
- **True Recognition**: Characters look identical every time using captured appearance data (clothing, hair, face, tattoos)
- **Building History**: Each interaction adds to their record - citations, arrests, warnings, business cards
- **Returning Faces**: The guy you arrested last month? He's back. The helpful witness from yesterday? She waves at you on patrol
- **Community Stress**: Your neighborhood has a psychological state that drives behavior. High stress = more crime and hostility. Your job: bring it down
- **Rogues Gallery**: Repeat offenders escalate over time. Serial criminals become increasingly dangerous if not dealt with
- **Earned Trust**: Positive interactions build goodwill. Some residents become allies who report crime and help you

## How It Works: The Psychology Engine

At the heart of Marlin World is **Marlin-PedPsych**, a behavioral psychology system that tracks every community member's mental state and criminal history.

### The Community Ladder

Every person exists somewhere on a six-stage ladder from cooperative citizen to violent felon:

```
┌─────────────────────────────────────────┐
│  TIER 1: CIVILIANS                      │
├─────────────────────────────────────────┤
│  Calm     → Compliant, follows commands │
│  Fear     → Nervous, panicked           │
├─────────────────────────────────────────┤
│  TIER 2: PETTY CRIMINALS                │
├─────────────────────────────────────────┤
│  Resist   → Defiant, non-compliant      │
│  Escape   → Fleeing from police         │
├─────────────────────────────────────────┤
│  TIER 3: FELONS                         │
├─────────────────────────────────────────┤
│  Fight    → Unarmed combat with police  │
│  Kill     → Armed, lethal violence      │
└─────────────────────────────────────────┘
```

**Your goal: Keep everyone in Tier 1.**

### How People Escalate

Characters move up the ladder based on flags (criminal record, warrants, armed status) and community stress:

**Individual Factors:**
- **Citations**: Minor legal trouble (+1-2 points per citation)
- **Warrants**: Active warrant for arrest (+5 points - guarantees Tier 2)
- **Criminal History**: Past arrests (+1-3 points depending on severity)
- **Armed Status**: Carrying weapon (+1-4 points)

**Environmental Factor:**
- **Community Stress**: The neighborhood's psychological state affects EVERYONE
  - **Low Stress** (+0 points): Peaceful area, residents relaxed
  - **Elevated Stress** (+2 points): Tensions rising, people on edge
  - **High Stress** (+4 points): Volatile area, violence likely

**Example:**
```
Clean citizen, no record, Low Stress:
  0 points → Calm (cooperative)

Same citizen, High Stress neighborhood:
  +4 points → Resist (defiant, won't follow orders)

Wanted felon with warrant, Low Stress:
  +5 points → Escape (will flee when spotted)

Wanted felon with warrant, High Stress:
  +9 points → Kill (armed confrontation likely)
```

**Key Insight:** Even good people become difficult in high-stress neighborhoods. A stressed community makes everyone harder to work with.

### Reducing Community Stress

Your mission is to restore order by resolving escalated situations:

**De-escalation Strategies:**
- **Calm Resolutions**: Resolve encounters without force
- **Successful Arrests**: Remove dangerous individuals
- **Citations Over Arrests**: Give warnings when appropriate
- **Building Trust**: Issue business cards, have positive interactions
- **Repeat Success**: Consistent professional behavior over time

**What Raises Stress:**
- Violent criminals at large
- Gang activity
- Officer misconduct (unnecessary force, harassment)
- Unresolved warrants
- High crime rates

## The Plugins: A Living Ecosystem

Marlin World is a suite of interconnected plugins that work together to create a persistent, reactive community:

```
                    ┌──────────────────┐
                    │  Marlin-Logger   │
                    │  (Unified Log)   │
                    └────────┬─────────┘
                             │
        ┌────────────────────┴────────────────────┐
        │                                         │
   ┌────▼─────────┐                     ┌────────▼────────┐
   │ Marlin-      │                     │  Marlin-CLI     │
   │ PedPsych     │◄────────────────────│  (Commands)     │
   │              │  query states       │                 │
   │ • Tracks all │  track peds         │ • F5 command    │
   │   residents  │  manage profiles    │   line          │
   │ • Psychology │                     │ • Manual control│
   │   states     │                     │ • TouchPortal   │
   │ • Community  │                     │   ready         │
   │   stress     │                     └─────────────────┘
   └───┬──────────┘
       │ (plugins query for character data)
       │
       ├───────────┬──────────────┬──────────────┐
       │           │              │              │
   ┌───▼────┐  ┌──▼──────┐  ┌────▼─────┐  ┌────▼─────────┐
   │Ambient │  │Yellatthe│  │ Booking  │  │   Callouts   │
   │        │  │Ped      │  │          │  │              │
   │Returning│  │        │  │Track     │  │Custom police │
   │residents│  │Press K │  │arrests   │  │scenarios with│
   │approach │  │to yell │  │and books │  │state machines│
   │you based│  │at peds │  │          │  │              │
   │on their │  │        │  │Detect    │  │Framework for │
   │history  │  │Reactions│  │when perps│  │building your │
   │with you │  │based on│  │escape    │  │own callouts  │
   └─────────┘  │psych   │  └──────────┘  └──────────────┘
              └─────────┘

              ┌────────────────┐
              │Pursuit-Governor│
              │                │
              │Intelligent foot│
              │pursuit endings │
              │Natural outcomes│
              └────────────────┘
```

### Core Infrastructure

**Marlin-PedPsych** - The Brain
- Tracks every person you interact with
- Captures appearance (face, clothing, tattoos) for recognition
- Maintains criminal records and interaction history
- Calculates psychological state based on flags + community stress
- Persists across game sessions (profiles saved to JSON)
- Provides API for other plugins to query and influence behavior

**Marlin-Logger** - The Record Keeper
- All plugins write to single unified log (`Marlin-Suite.log`)
- Timestamped entries with plugin identification
- Makes debugging and monitoring trivial
- Chronicles your entire community policing career

### Command & Control

**Marlin-CLI** - The Command Line
- Press F5 for in-game command interface
- `pp list` - View all tracked residents with current states
- `pp info` - Get details on person you're looking at
- `pp stress [level]` - Check/set community stress
- `pp spawn` - Summon returning characters from database
- Player/vehicle/world control for testing and machinima
- TouchPortal integration (control from tablet)

**Marlin-TouchPortal** - Tablet Control
- Pre-configured button layouts for TouchPortal
- Control game from secondary device
- Emotes, traffic control, commands
- Perfect for immersive streaming

### Gameplay Plugins

**Marlin-Ambient** - The Returning Faces
- Residents you've met return in dynamic encounters
- **Bootstrap Mode**: Seeds database with new faces when community is empty
- **Profile-Only Mode**: ONLY spawns returning characters (reward for engagement)
- **5 Event Types**:
  - **Calm**: Friendly resident waves, asks for help
  - **Fear**: Witness reports crime, points out suspect
  - **Resist**: Defiant resident challenges your authority
  - **Fight**: Aggressive approach, hostile confrontation
  - **Kill**: Armed ambush by known felon
- **Session Exhaustion**: Each resident appears max once per session (prevents spam)
- **Narrative Continuity**: "That's the guy you arrested last week - he's back and angry"

**Marlin-YellatthePed** - The Interaction Tool
- Press K to yell at nearby residents
- Camera-based targeting (yell at who you're looking at)
- **Reactions based on psychology**:
  - Calm residents: Stop, comply, cooperate
  - Fearful residents: Panic, hands up, terrified
  - Resistant residents: Ignore you, walk away defiantly
  - Dangerous residents: Flee or attack
- LSPDFR pursuit integration for runners
- Only works when on-duty

**Marlin-Callouts** - The Framework
- Build custom LSPDFR callouts with state machines
- Auto-registration system
- Entity safety helpers
- Example callouts included
- Designed for stability and predictability

**Marlin-Pursuit-Governor** - The Intelligent Endings
- Foot pursuits end naturally based on conditions
- **3 Intervention Types**:
  - **Hide** (>30m): Suspect breaks line of sight, hides
  - **Fight** (close quarters): Cornered suspect fights back
  - **Exhausted** (60s hard limit): Suspect can't run anymore
- No arbitrary timers - interventions happen when they make sense
- Safe LSPDFR integration

**Marlin-Booking** - The Paper Trail
- Tracks arrested residents through booking process
- Detects successful bookings (transported + processed)
- Detects lost arrests (escaped or killed)
- Minimal overhead, automatic tracking

## The Gameplay Loop: Neighborhood Restoration

```
┌─────────────────────────────────────────────────────────┐
│                   START OF SHIFT                        │
│              Check Community Stress Level               │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│                  PATROL YOUR BEAT                       │
│                                                          │
│  • Ambient encounters spawn returning residents         │
│  • Calm citizens wave, ask for help                    │
│  • Witnesses report crimes by other residents          │
│  • Hostile residents challenge you                     │
│  • Felons ambush you                                   │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│                 HANDLE ENCOUNTER                        │
│                                                          │
│  Professional Response:                                 │
│    • Calm resolution → Builds trust, lowers stress     │
│    • Successful arrest → Removes threat                │
│    • Citation instead of arrest → Shows restraint      │
│    • Business card → Builds relationship               │
│                                                          │
│  Poor Response:                                         │
│    • Excessive force → Raises stress                   │
│    • Harassment → Damages trust                        │
│    • Letting felons go → Emboldens criminals           │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│              RECORD UPDATED IN SYSTEM                   │
│                                                          │
│  Resident's profile now includes:                      │
│    • This interaction (citation, arrest, warning, etc.)│
│    • Updated flags (warrant cleared, citation added)   │
│    • Encounter timestamp                               │
│    • Your actions affect their future behavior         │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│           COMMUNITY STRESS ADJUSTS                      │
│                                                          │
│  Good policing over time:                              │
│    High Stress → Elevated Stress → Low Stress          │
│                                                          │
│  Poor policing or ignored crime:                       │
│    Low Stress → Elevated Stress → High Stress          │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│            NEXT ENCOUNTER INFLUENCED                    │
│                                                          │
│  Lower stress = More Tier 1 (Calm/Fear) encounters    │
│  Higher stress = More Tier 2/3 (Criminals) encounters │
│                                                          │
│  Residents you've met return with memories:            │
│    • Guy you cited is now wanted - will he flee?      │
│    • Woman you helped now waves when she sees you      │
│    • Felon you arrested is back - seeking revenge?    │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
         Return to PATROL YOUR BEAT

Goal: Restore order through consistent professional policing
Success: Community stress stays Low, residents trust you
Failure: Stress escalates, violence becomes common
```

## The Reward System

**Your engagement drives the experience.**

Marlin World rewards player interaction:

**More Interactions = More Returning Characters**
- Every ID check, traffic stop, arrest, or conversation adds someone to your community
- Larger community = more diverse ambient encounters
- Build a "rogues gallery" of repeat offenders
- Develop relationships with helpful residents

**Session Exhaustion Prevents Spam**
- Each resident appears max once per gameplay session
- When all residents have appeared, ambient events pause
- Incentivizes varied interactions across multiple sessions
- Prevents repetitive "same guy over and over" feeling

**Quality Over Quantity**
- Better to deeply engage with fewer people than spam interactions
- Thoughtful policing creates better narratives than arrest quotas
- The system rewards meaningful encounters, not grinding

## Installation

1. **Requirements:**
   - GTA V (Steam version recommended)
   - [RagePluginHook](http://ragepluginhook.net/) v1.124.0+
   - [LSPD First Response](https://www.lcpdfr.com/downloads/gta5mods/g17media/7792-lspd-first-response/) (latest version)

2. **Install Core Infrastructure:**
   - Copy `Marlin-Logger.dll` to `[GTA V Root]/plugins/`
   - Copy `Marlin-PedPsych.dll` to `[GTA V Root]/plugins/LSPDFR/`

3. **Install Gameplay Plugins** (install what you want):
   - Copy `Marlin-CLI.dll` to `[GTA V Root]/plugins/`
   - Copy `Marlin-Ambient.dll` to `[GTA V Root]/plugins/LSPDFR/`
   - Copy `Marlin-YellatthePed.dll` to `[GTA V Root]/plugins/LSPDFR/`
   - Copy `Marlin-Callouts.dll` to `[GTA V Root]/plugins/LSPDFR/`
   - Copy `Marlin-Pursuit-Governor.dll` to `[GTA V Root]/plugins/LSPDFR/`
   - Copy `Marlin-Booking.dll` to `[GTA V Root]/plugins/LSPDFR/`

4. **Launch:**
   - Start GTA V via `RAGEPluginHook.exe` (not through Steam)
   - Check `RagePluginHook.log` for successful plugin loading
   - Check `plugins/Marlin-Suite.log` for Marlin-specific activity

## Logs

- **`RagePluginHook.log`** - Main RAGE/LSPDFR log (GTA V root)
- **`plugins/Marlin-Suite.log`** - Unified log for all Marlin plugins
  - Every interaction chronicled
  - Character promotions (when residents are tracked)
  - State transitions (Calm → Fear → Resist, etc.)
  - Community stress changes
  - Ambient encounters
  - Your entire community policing story

## Philosophy

> "Boring, predictable, safe code beats clever code."

**Design Priorities:**
1. **Stability over novelty** - No crashes, no exceptions
2. **Determinism over randomness** - Same inputs = same outputs
3. **Immersion over complexity** - Natural behavior that feels right
4. **Relationships over transactions** - Remember people, build history
5. **Safety over performance** - Aggressive cleanup and entity checking

**Development Standards:**
- State machines with logged transitions
- Entity existence checks before every access
- Centralized cleanup methods
- Try/catch around risky operations
- Test for 20+ cycles without leaks
- Player can abandon any situation safely

## Compatibility

**Single-player only** - Never use in GTA Online

**Works With:**
- Other LSPDFR plugins (StopThePed, CompuLite, Ultimate Backup)
- Callout packs (686Callouts, etc.)
- Traffic plugins
- Most other mods that don't override ped AI globally

## Development

Built with:
- C# .NET Framework 4.8
- RagePluginHook SDK v1.124.0
- LSPD First Response API
- MSBuild (Visual Studio Build Tools 2022)

**Source code is private.** This repository is for releases only.

Each plugin has its own private repository with detailed documentation:
- Development standards
- API references
- Integration guides
- Testing procedures
- Architecture deep-dives

## Support

For bug reports, feature requests, or questions:
- **Open an issue** on GitHub
- **Include `Marlin-Suite.log`** file
- **Describe steps to reproduce**
- Be specific about which plugins you have installed

## Credits

**Developed by Jim Bursch** (jimbursch1)

Special thanks to the LSPDFR team for the framework and the community for inspiration.

---

**Experience community policing the way it should be: building relationships, restoring order, and making your neighborhood safer one interaction at a time.**
