# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this repository.

## Repository Overview

**This is a PUBLIC releases-only repository** for the Marlin World plugin suite. It contains:
- User-facing README.md describing the community policing simulator
- Compiled DLL files for distribution (in `latest/` directory)
- CHANGELOG.md for tracking version history
- No source code (source code is in separate private repositories)

## Repository Structure

```
marlin-world/ (public releases repo)
├── README.md              # User-facing documentation (community policing sim)
├── CHANGELOG.md           # Version history
├── CLAUDE.md             # This file
└── latest/               # Compiled DLLs for current release
    ├── Marlin-Logger.dll
    ├── Marlin-PedPsych.dll
    ├── Marlin-CLI.dll
    ├── Marlin-Ambient.dll
    ├── Marlin-YellatthePed.dll
    ├── Marlin-Callouts.dll
    ├── Marlin-Pursuit-Governor.dll
    └── Marlin-Booking.dll
```

## Key Concepts

### Community Policing Simulator
The README emphasizes Marlin World as a **community policing simulator** where:
- **Persistent residents**: Every interaction creates tracked individuals who return
- **Relationship building**: Residents remember you and react based on history
- **Community stress**: Main gameplay metric - reduce stress through professional policing
- **Criminals victimize community**: Crime drives stress up, good policing brings it down
- **Returning characters**: "That guy you arrested last week is back and angry"

### Core Systems
- **Marlin-PedPsych**: The brain - tracks residents, psychology states, community stress
- **Marlin-Logger**: The record keeper - unified logging for all plugins
- **Marlin-CLI**: Command interface - F5 commands, `pp` commands for managing community
- **Gameplay plugins**: Ambient (returning residents), YellatthePed (interactions), etc.

### Three-Tier System
- **Tier 1 (Civilians)**: Calm, Fear - cooperative or panicked
- **Tier 2 (Petty Criminals)**: Resist, Escape - defiant or fleeing
- **Tier 3 (Felons)**: Fight, Kill - violent confrontations

Goal: Keep everyone in Tier 1 through professional community policing.

## Updating This Repository

### Adding New Release

When compiled DLLs are ready (built on Windows PC):

1. **Copy DLLs to latest/ directory**
   ```bash
   # From Windows PC, copy DLLs here, then on Mac:
   cd /Users/jimbursch/projects/marlin-world/releases
   ```

2. **Update CHANGELOG.md**
   - Add new version entry with date
   - List changes for each plugin
   - Use format from template in CHANGELOG.md

3. **Commit and push**
   ```bash
   git add latest/ CHANGELOG.md
   git commit -m "Release: Marlin World v1.0 - Initial public release"
   git push origin main
   ```

### Updating Documentation

**README.md** is user-facing documentation:
- Focus on gameplay experience
- Emphasize community policing simulator aspect
- Explain persistent residents and relationship building
- Describe community stress as main mechanic
- Installation instructions for end users

**CHANGELOG.md** tracks version history:
- Date and version number
- Changes per plugin
- Keep format consistent

## Important Notes

- **This repo contains ONLY releases** - no source code
- **README is for players** - not developers
- **Source code is private** - in separate repos (marlin-logger, marlin-pedpsych, etc.)
- **Main branch only** - no development branches needed
- **SSH remote**: `git@github.com:jimbursch1/marlin-world.git`

## Relationship to Source Repositories

This releases repo is separate from the source code repositories:

**Private Source Repos** (in `/Users/jimbursch/projects/marlin-world/`):
- `marlin-logger/` - git@github.com:jimbursch1/marlin-logger.git
- `marlin-cli/` - git@github.com:jimbursch1/marlin-cli.git
- `marlin-pedpsych/` - git@github.com:jimbursch1/marlin-pedpsych.git
- `marlin-ambient/` - git@github.com:jimbursch1/marlin-ambient.git
- `marlin-yellattheped/` - git@github.com:jimbursch1/marlin-yellattheped.git
- `marlin-callouts/` - git@github.com:jimbursch1/marlin-callouts.git
- `marlin-pursuit-governor/` - git@github.com:jimbursch1/marlin-pursuit-governor.git
- `marlin-booking/` - git@github.com:jimbursch1/marlin-booking.git

**This Public Releases Repo** (in `/Users/jimbursch/projects/marlin-world/releases/`):
- `releases/` - git@github.com:jimbursch1/marlin-world.git

Workflow: Build in source repos → Copy DLLs to releases/latest/ → Commit and push

## GitHub Repository Details

- **URL**: https://github.com/jimbursch1/marlin-world
- **Visibility**: Public
- **Purpose**: Distribution of compiled plugins to LSPDFR community
- **Branch**: main only
- **Description**: "A community policing simulator for GTA V / LSPD First Response. Dynamic ped behavior, intelligent systems, and responsive gameplay. Boring, predictable, safe code beats clever code."

## Writing Style

When updating documentation:
- **User-focused**: Write for LSPDFR players, not developers
- **Narrative emphasis**: Highlight persistent community, relationships, stress reduction
- **Clear gameplay goals**: "Your mission: reduce community stress"
- **Concrete examples**: "That guy you arrested last week is back and angry"
- **No technical jargon**: Avoid API details, focus on gameplay experience
- **Emphasize immersion**: "Living neighborhood", "returning faces", "build relationships"
