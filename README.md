# Marlin World

**A suite of immersive, stable plugins for GTA V / LSPD First Response**

Marlin World is a collection of interconnected plugins that enhance realism and immersion in LSPDFR through dynamic ped behavior, intelligent systems, and responsive gameplay. Built on a foundation of stability and predictability, these plugins work together to create a living, reactive world.

## Philosophy

> "Boring, predictable, safe code beats clever code."

Marlin World plugins prioritize:
- **Stability over novelty** - No crashes, no exceptions
- **Immersion over complexity** - Natural behavior that feels right
- **Safety over performance** - Aggressive cleanup and entity checking
- **Clarity over cleverness** - Readable, maintainable code

## The Marlin World Ecosystem

Marlin plugins are designed to work together as an interconnected system:

```
┌─────────────────────────────────────────────────────┐
│                  Marlin-Logger                      │
│         (Unified logging for all plugins)           │
└─────────────────────────────────────────────────────┘
                          ▲
                          │ (all plugins log here)
                          │
    ┌─────────────────────┴─────────────────────┐
    │                                             │
┌───▼──────────────────┐              ┌─────────▼────────────┐
│   Marlin-PedPsych    │              │    Marlin-CLI        │
│  (Behavior Engine)   │              │  (Command System)    │
│                      │              │                      │
│ • Ped psychology     │              │ • F5 command line    │
│ • State escalation   │              │ • Player/world ctrl  │
│ • Community stress   │              │ • TouchPortal ready  │
└───┬──────────────────┘              └──────────────────────┘
    │
    │ (query ped states, track profiles)
    │
    ├─────────────┬───────────────┬─────────────────┐
    │             │               │                 │
┌───▼────────┐  ┌─▼──────────┐  ┌─▼────────────┐  ┌─▼──────────────┐
│  Ambient   │  │  Callouts  │  │ YellatthePed │  │    Booking     │
│            │  │            │  │              │  │                │
│ • Dynamic  │  │ • Custom   │  │ • K to yell  │  │ • Track arrests│
│   encounters│  │   callouts │  │ • Ped reacts │  │ • Detect books │
│ • Returning│  │ • State    │  │   based on   │  │                │
│   characters│  │   machines │  │   psychology │  │                │
└────────────┘  └────────────┘  └──────────────┘  └────────────────┘

                    ┌──────────────────────┐
                    │  Pursuit-Governor    │
                    │                      │
                    │ • Intelligent pursuit│
                    │   endings            │
                    │ • Natural resolution │
                    └──────────────────────┘
```

### How Plugins Interact

**Marlin-Logger** is the foundation - all plugins use it to write to a single unified log file (`Marlin-Suite.log`), making debugging and monitoring trivial.

**Marlin-PedPsych** is the behavioral brain - it tracks every ped's psychological state, manages escalation from Calm to Fear to Resist to Fight, and provides a query API that other plugins use to understand how peds should behave. When Marlin-Ambient spawns an encounter, it queries PedPsych for appropriate peds. When Marlin-YellatthePed has the player yell at someone, PedPsych determines whether they comply, resist, or flee.

**Marlin-CLI** provides manual control - press F5 in-game for a command line that lets you spawn vehicles, control traffic, teleport, and more. It's TouchPortal-ready (control from a tablet) and serves as both a development tool and a gameplay enhancement.

**Integration plugins** (Ambient, YellatthePed, Callouts) leverage PedPsych to create dynamic, reactive experiences where peds don't just follow scripts - they respond based on their psychological state, criminal history, and the current community stress level.

## Core Infrastructure

### Marlin-Logger
**Unified logging system for the entire suite**

All Marlin plugins write to a single log file with timestamps and plugin identification. No more hunting through multiple log files - everything is in `Marlin-Suite.log`.

**Features:**
- Centralized logging to `plugins/Marlin-Suite.log`
- Timestamped entries with plugin identification
- Specialized methods for personas, interactions, behaviors, state transitions
- Dual logging (both RAGE log and Marlin-Suite log)

### Marlin-PedPsych
**Dynamic ped psychology and behavior engine**

The behavioral brain of Marlin World. Tracks every ped's psychological state through a 6-stage escalation ladder, integrates with LSPDFR Persona data, and provides a query API for other plugins.

**Features:**
- **6-State Escalation Ladder**: Calm → Fear → Resist → Escape → Fight → Kill
- **Flag System**: Point-based influence (Citation, Warrant, Armed, Criminal History)
- **LSPDFR Persona Integration**: Uses Persona as identity layer, no data duplication
- **Community Stress**: Global stress affects all peds (Low/Elevated/High)
- **Profile Persistence**: Tracks peds across encounters within a session
- **Public API**: 20+ methods for tracking, querying, and influencing ped behavior
- **Event System**: `OnPedStateChanged` for reactive plugins

**Why it matters:** Instead of each plugin implementing its own ped behavior logic, they query PedPsych. This creates consistent, believable behavior across all encounters.

## Command & Control

### Marlin-CLI
**Lightweight F5 command line for in-game control**

Press F5 to access a command line for player, vehicle, world, and traffic control. Perfect for testing, machinima, or just having fun.

**Features:**
- **Player Commands**: Teleport, god mode, wanted level control
- **Vehicle Commands**: Spawn, repair, customize
- **World Commands**: Time, weather, traffic density
- **Traffic Commands**: Stop all vehicles, clear area, freeze traffic
- **Custom Keybinds**: F13-F24 key support for TouchPortal integration
- **Clipboard Integration**: Paste coordinates from external tools

### Marlin-TouchPortal
**TouchPortal button layouts for tablet control**

Pre-configured TouchPortal pages that send F13-F24 key presses to trigger Marlin-CLI commands. Control the game from a secondary device.

**Features:**
- Emote buttons (F13-F23)
- Traffic control (Shift+F13-F17)
- Easy to customize for your workflow

## Gameplay Plugins

### Marlin-Ambient
**Dynamic ambient encounters based on community stress**

Spawns ambient ped encounters that respond to the psychological climate of the world. Returning characters from previous interactions may reappear, or new peds spawn when the profile pool is empty.

**Features:**
- **Two-Mode Spawn System**:
  - **Profile-Only Mode**: Spawns returning characters from PedPsych profiles
  - **Bootstrap Mode**: Spawns new peds with forced states when profile pool empty
- **5 Event Types**: Calm, Fear, Resist, Fight, Kill (driven by ped psychology)
- **Session Exhaustion**: Each profile spawns max once per session (reward engagement)
- **Community Stress Integration**: Event probabilities shift with stress level
- **State Machine**: Event lifecycle (Pending → Approaching → Interaction → Resolved/Failed)
- **Smart Spawning**: 20-30m behind player, out of camera view, ground positioning

### Marlin-YellatthePed
**Interactive ped behavior system**

Press K to yell at nearby peds. They'll stop and look, and the targeted ped will react based on their psychology - compliant, defiant, or fleeing.

**Features:**
- **Camera-Based Targeting**: Yell at who you're looking at
- **3-Phase Behavior**: Stop/Look → React → Resume
- **PedPsych Integration**: Reactions driven by psychological state
- **LSPDFR Pursuit Integration**: Fleeing peds trigger pursuits
- **Smart Activation**: Only works when on-duty

### Marlin-Callouts
**Framework for custom LSPDFR callouts**

State machine architecture for building stable, predictable callouts. Includes helper utilities for entity management and auto-registration system.

**Features:**
- **State Machine Base Class**: Enum-based states with logged transitions
- **Auto-Registration**: Reflection-based callout discovery
- **Entity Safety Helpers**: Comprehensive existence checking
- **Centralized Cleanup**: Single cleanup method called from all exit paths
- **Example Callouts**: Learn from working examples

### Marlin-Pursuit-Governor
**Intelligent foot pursuit intervention system**

Ends foot pursuits naturally based on real-time conditions - distance, timing, suspect exhaustion. No arbitrary timers - interventions happen when they make sense.

**Features:**
- **Condition-Based Interventions**: Distance, timing, exhaustion
- **3 Intervention Types**: Hide (>30m), Fight (close + 25%), Exhausted (60s hard limit)
- **Safe LSPDFR Integration**: Properly ends pursuits before applying tasks
- **Natural Resolution**: Pursuits end believably, not abruptly

### Marlin-Booking
**Minimal booking detection system**

Tracks arrested peds and detects when they are booked (transported then despawned) or lost before transport.

**Features:**
- **Booking Detection**: Tracks when arrested peds are properly booked
- **Lost Arrest Detection**: Detects when arrested peds escape or are lost
- **Minimal Overhead**: Lightweight tracking system

## Installation

1. **Requirements:**
   - GTA V (Steam version recommended)
   - [RagePluginHook](http://ragepluginhook.net/) v1.124.0+
   - [LSPD First Response](https://www.lcpdfr.com/downloads/gta5mods/g17media/7792-lspd-first-response/) (latest version)

2. **Install Core Infrastructure:**
   - Copy `Marlin-Logger.dll` to `[GTA V Root]/plugins/`

3. **Install Plugins:**
   - Copy `Marlin-PedPsych.dll` to `[GTA V Root]/plugins/LSPDFR/`
   - Copy `Marlin-CLI.dll` to `[GTA V Root]/plugins/`
   - Copy other plugin DLLs to `[GTA V Root]/plugins/LSPDFR/`

4. **Launch:**
   - Start GTA V via `RAGEPluginHook.exe` (not through Steam)
   - Check `RagePluginHook.log` for successful plugin loading
   - Check `plugins/Marlin-Suite.log` for Marlin-specific activity

## Logs

- **`RagePluginHook.log`** - Main RAGE/LSPDFR log (GTA V root)
- **`plugins/Marlin-Suite.log`** - Unified log for all Marlin plugins
  - Timestamped entries with plugin identification
  - Comprehensive event tracking
  - Session headers with start time

## Compatibility

- **Single-player only** - Never use in GTA Online
- **LSPDFR required** - Some plugins require on-duty status
- **RagePluginHook required** - All plugins require RAGE SDK
- **Other plugins** - Generally compatible, but test thoroughly

## Development

Built with:
- C# .NET Framework 4.8
- RagePluginHook SDK v1.124.0
- LSPD First Response API
- MSBuild (Visual Studio Build Tools 2022)

Development happens in separate private repositories. This public repository is for releases only.

## Support

For bug reports, feature requests, or questions:
- Open an issue on GitHub
- Include your `Marlin-Suite.log` file
- Describe steps to reproduce

## License

All rights reserved. See individual plugin documentation for details.

## Credits

Developed by Jim Bursch (jimbursch1)

Built for the LSPDFR community with love and discipline.
