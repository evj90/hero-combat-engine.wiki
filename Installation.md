# Installation

**Requirements:** Foundry VTT v11 or later, running a world with HERO System actor data (characteristics like SPD, DEX, STUN, BODY, END).

---

## Foundry VTT (self-hosted)

1. Open **Configuration → Add-on Modules → Install Module**.
2. Paste a manifest URL from the table below and click **Install**.
3. After installation, open your world and enable the module in **Game Settings → Manage Modules**.

| Channel | Manifest URL |
|---------|-------------|
| Stable (`main`) | `https://raw.githubusercontent.com/evj90/hero-combat-engine/main/module.json` |
| Development (`develop`) | `https://raw.githubusercontent.com/evj90/hero-combat-engine/develop/module.json` |

---

## The Forge

1. Open your game's **Module Management** page from the Forge dashboard.
2. Click **Install Module (from Manifest URL)**.
3. Paste the stable manifest URL and confirm.

---

## Manual Install

1. Download the latest ZIP from the [Releases page](https://github.com/evj90/hero-combat-engine/releases).
2. Unzip it into your Foundry `Data/modules/` directory.
3. The resulting folder **must** be named `hero-combat-engine`.
4. Restart Foundry and enable the module in your world.

---

## Updating

Use the same manifest URL to update via **Configuration → Add-on Modules → Check Updates**, or repeat the manual install steps and overwrite the existing folder.

---

## Uninstalling

Disable the module in **Manage Modules**, then delete the `hero-combat-engine` folder from `Data/modules/`. Combat state stored on scene flags will remain inert and won't affect other modules.
