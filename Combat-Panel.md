# Combat Panel Reference

The floating panel is the primary interface for running HERO combat. It is only visible to the GM by default but can be broadcast to players via the socket system.

---

## Navigation Bar

Located at the top of the panel.

| Control | Description |
|---------|-------------|
| **◀ Segment** | Step back one segment |
| **Segment ▶** | Advance to the next segment (warns if actors remain) |
| **◀ Token** | Move to the previous actor in this segment |
| **Token ▶** | Move to the next actor in this segment |
| **👁 Hide Non-Acting** | Toggle showing only tokens that can act this segment |
| **🎯 Highlight** | Re-trigger the acting token's canvas highlight |

---

## SPD Acting Bar

Displayed below the nav bar. Shows the SPD values of characters who act this segment, so the GM has an at-a-glance view of who is relevant.

---

## Combatant Rows

Each row represents one token in the combat order.

### Token Portrait
- Displays the token's image.
- **Right-click** → "My turn": immediately moves this character to the front of the current segment's acting order without disturbing anyone else's position.

### Status Text
Shows the character's current state: **Acting**, **Held**, **Aborted**, or blank if they don't act this segment.

### Stat Bars
Pip-style bars for **STUN**, **BODY**, **END**, and optionally **PRE**. Color-coded by health bucket (green → yellow → red → depleted).

### Combat Values (CV Stack)
Displays OCV, DCV, and MCV/DMCV/OMCV values. **Right-click** to apply temporary segment modifiers directly from the panel.

### Condition Badges
Quick-toggle status icons (Prone, Flashed-Sight, Flashed-Hearing, Entangled). Click to toggle; active conditions show amber. Adjustment badges (Drain/Aid) show as colored badges with a tooltip detailing the power name, level, affected characteristic, and fade rate. **Right-click** an adjustment badge to edit it.

### Per-Row Action Buttons

| Button | Description |
|--------|-------------|
| **End Turn** | Complete this token's action; advance to the next actor |
| **Hold** | Skip this turn and place the token in the held pool |
| **Release Hold** | (Held tokens only) Insert this token immediately after the current actor |
| **Abort** | Flag this token as Aborting; badge appears on their row |
| **Recovery** | Apply a standard HERO recovery to this actor |
| **Ping** | Ping the token's location on the canvas for all players |
| **Pan** | Pan the canvas to center on this token |
| **Remove** | Remove this token from the combat order |

---

## Bottom Controls

| Control | Description |
|---------|-------------|
| **Begin** | Build combat order from currently selected tokens |
| **Add Selected** | Add currently selected canvas tokens to an ongoing fight |
| **Remove Selected** | Remove currently selected canvas tokens from combat |
| **Refresh** | Re-sort the acting order after stat changes |
| **End** | Clear all combat state and close the panel |

---

## Token Highlighting

When a token's turn begins, the module:
1. Marks the token portrait with an orange border in the panel.
2. Plays a PIXI starburst burst effect on the canvas (local, no lag).
3. Creates an AmbientLight pulsing glow around the token (visible to all players).
