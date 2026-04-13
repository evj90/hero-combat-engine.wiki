# Getting Started

This page walks through running your first HERO System combat encounter with the module.

---

## 1. Place Tokens on the Scene

Make sure all combatants have tokens on the current scene. Each token must be linked to an actor with a valid **SPD** value — this determines which segments they act on.

---

## 2. Open the HERO Combat Panel

Click the **HERO Combat Engine** button in the left scene controls bar (the shield/d6 icon). The floating panel will appear.

---

## 3. Select Tokens and Begin Combat

1. Select all tokens that will participate in combat on the canvas.
2. In the panel, click **Begin** — this builds the acting order sorted by DEX, with SPD determining which segments each character acts on.

The panel now shows the full combat order grouped by acting state.

---

## 4. Run the Encounter

The panel shows who is currently acting (highlighted with an orange border and glow on the canvas).

| Control | What It Does |
|---------|-------------|
| **End Turn** (per-token) | Marks the token's turn done; advances to the next actor |
| **Next Token** (nav bar) | Manual advance to the next actor |
| **Next Segment** (nav bar) | Advance to the next segment (skips remaining actors) |
| **Hold** | Removes the token from the current segment; they can release later |
| **Abort** | Flags the token as having declared an Abort action |
| **Take Recovery** | Applies a standard HERO recovery to the token's actor |

---

## 5. Mid-Combat Adjustments

- **Add tokens:** Select new tokens on canvas and click **Add Selected** in the panel.
- **Remove tokens:** Select tokens on canvas and click **Remove Selected**, or use the per-row remove button.
- **Refresh order:** Click **Refresh** after any stat changes (e.g., SPD or DEX drained) to re-sort the order.
- **My turn:** Right-click any token portrait in the panel to immediately move that character to the front of the current segment's order.

---

## 6. End Combat

Click **End** in the panel. This clears all combat state flags and closes the tracker.

---

## Tips

- Tokens without a valid SPD simply won't appear in segments where they can't act — this is correct HERO behavior.
- The **Hide Non-Acting** toggle (eye icon in the nav bar) filters the list to only show tokens acting this segment, keeping the panel compact during large combats.
- The SPD bar at the top of the panel shows which SPD values have characters acting this segment.
