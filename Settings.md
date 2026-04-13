# Settings

Access module settings via **Game Settings → Configure Settings → HERO Combat Engine**.

---

## Combat Behavior

| Setting | Default | Description |
|---------|---------|-------------|
| **DEX Tie-Break** | DEX | Stat used to break ties when two characters share the same DEX. Options: DEX, END, EGO. |
| **Auto-Skip Incapacitated** | Off | Automatically skips actors whose STUN is ≤ 0 when determining who can act. |
| **Warn Before Skipping Actors** | On | Shows a confirmation dialog when advancing the segment while actors still have turns remaining. |
| **Player Self-Advance** | Off | Allows non-GM players to click **End Turn** for tokens they own without GM intervention. |

---

## Chat Messages

| Setting | Default | Description |
|---------|---------|-------------|
| **Announce Token Turns** | On | Posts a chat message each time a new token becomes the active actor. |
| **Post Segment 12 Recovery** | On | Posts a summary of CV modifier expirations at the end of each turn (segment 12). |

---

## Stat Bars

| Setting | Default | Description |
|---------|---------|-------------|
| **Show PRE Bar** | Off | Adds a pip bar for the PRE characteristic alongside STUN, BODY, and END. |

---

## Highlight Appearance

| Setting | Default | Description |
|---------|---------|-------------|
| **Glow Bright Radius** | 1 | Radius of the bright inner glow on the acting token's AmbientLight. |
| **Glow Dim Radius** | 3 | Radius of the dim outer glow. |
| **Glow Intensity** | 1 | Brightness intensity of the AmbientLight effect. |

---

## Notes

- Settings are stored per-world (not per-user), so all clients in a session share the same configuration.
- Changes to highlight appearance take effect on the next token's turn.
