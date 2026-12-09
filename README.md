# Advanced Missile Weapons

**Version:** 1.1.0  
**Game:** openIG2  
**Author:** Tomi (confirm GitHub display name before publishing)  
**License:** CC-BY-4.0 (proposed; confirm before publishing)

## Overview

Adds six new torpedo variants in two weapon families and three research tiers:

- Ion Torpedo
- Proton Torpedo
- Advanced Ion Torpedo
- Advanced Proton Torpedo
- Heavy Ion Torpedo
- Heavy Proton Torpedo

The original vanilla Torpedo, Advanced Torpedo and Heavy Torpedo technologies and weapon records are not changed. Each new weapon inherits its base torpedo type through `like` and has its own technology and weapon configuration.

## Weapon characteristics

| Weapon | Firepower | Equipment cost | Speed | Reload | Range | Research cost / time |
|---|---:|---:|---:|---:|---:|---:|
| Ion Torpedo | 15 | 115 | 2.1 | 350 | 20,000 | 5,000 / 4,000 |
| Proton Torpedo | 40 | 140 | 0.7 | 500 | 20,000 | 5,000 / 4,000 |
| Advanced Ion Torpedo | 30 | 225 | 2.5 | 350 | 25,000 | 10,000 / 8,000 |
| Advanced Proton Torpedo | 80 | 250 | 0.7 | 500 | 20,000 | 10,000 / 8,000 |
| Heavy Ion Torpedo | 50 | 350 | 3.0 | 350 | 30,000 | 15,000 / 12,000 |
| Heavy Proton Torpedo | 120 | 400 | 1.0 | 500 | 30,000 | 15,000 / 12,000 |

All six weapons use accuracy 100 and spread 0.03.

## Research progression

- Ion and Proton Torpedoes require the vanilla Torpedo technology.
- Advanced Ion and Proton Torpedoes require the vanilla Advanced Torpedo technology and their corresponding basic variant.
- Heavy Ion and Proton Torpedoes require the vanilla Heavy Torpedo technology and their corresponding advanced variant.

## Installation

1. Download `advanced-missile-weapons-1.1.0.zip` from the GitHub Release.
2. In openIG2, open **Mods** from the main menu.
3. Choose **Open mods folder**.
4. Copy the ZIP into that `mods` folder without extracting it.
5. Return to **Mods**, enable **Advanced Missile Weapons**, and press **Apply**.

## Compatibility

- Designed for openIG2 0.7 and later (`requires = ">=0.7"`).
- Standalone: does not require Missile Fleet Expansion.
- Compatible missile-capable ships can equip these torpedoes where their equipment pods allow them.
- For multiplayer, every player must use the same enabled mod versions and order.

## Changelog

### 1.1.0
- Six new Ion and Proton torpedo variants across three research tiers.
- Original vanilla torpedo technologies and weapon records remain unchanged.
- Includes preview artwork.

## Reporting issues

Please include the openIG2 version, the enabled mod list, steps to reproduce, and any relevant screenshots or logs.
