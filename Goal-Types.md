# 🎯 Goal Types

Each goal type defines what players must do to contribute progress.  
All goals share common fields:
- `enabled` → true/false
- `label` → display name
- `description` → description text
- `target` → total amount needed
- `reward-commands` → console commands run on completion
- `reward-recipients` → ONLINE | ALL | CONTRIBUTORS
- `reset-on-complete` → reset after finishing
- `timed` → optional section for start/end times

---

## Available Types
- **BLOCK_BREAK** → Mine specific blocks  
  - Config: `materials: [STONE]`  
- **BLOCK_PLACE** → Place specific blocks  
- **ITEM_CRAFT** → Craft item(s)  
- **FISH_CATCH** → Catch fish  
- **MOB_KILL** → Kill mobs (`entities: [ZOMBIE]`)  
- **PLAYER_KILL** → Kill other players  
- **PLAYTIME_MINUTES** → Minutes spent online  
- **DISTANCE_TRAVELED** → Blocks walked/ran/swum  
- **MONEY_DONATED** → Donate via `/goals donate`. Needs Vault.  
- **DONATION_STORE** → Donations through CraftingStore  
- **MYTHIC_MOB_KILL** → kill mobs from mythicmobs.
- **MYTHIC_MOB_DAMAGE** → damage mobs from mythicmobs.

See [Examples](./Examples.md) for sample configurations.
