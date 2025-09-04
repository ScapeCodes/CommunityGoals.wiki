# 📘 Goal Examples

This page provides **ready-to-use examples** for all goal types.  
Copy these into your `config.yml` under the `goals:` section.

---

## ⛏️ Mining Example (`BLOCK_BREAK`)
```yaml
mine_stone:
  enabled: true
  label: 'Mine Stone'
  type: BLOCK_BREAK
  description: "Mine 100,000 stone blocks together!"
  target: 100000
  materials: [STONE]
  reward-commands:
    - "broadcast &aEveryone receives 3 Vote Keys for completing &e{goal}"
    - "cgiveall key vote 3"
  reward-recipients: ONLINE
  reset-on-complete: true
```
---

## 🧱 Building Example (`BLOCK_PLACE`)
```yaml
place_bricks:
  enabled: true
  label: 'Master Builder'
  type: BLOCK_PLACE
  description: "Place 50,000 bricks!"
  target: 50000
  materials: [BRICKS]
  reward-commands:
    - "broadcast &6Builders unite! Everyone gets 5 Tokens."
    - "token giveall 5"
  reward-recipients: ONLINE
  reset-on-complete: true
```
---

## ⚒️ Crafting Example (`ITEM_CRAFT`)
```yaml
craft_anvils:
  enabled: true
  label: 'Smith Mastery'
  type: ITEM_CRAFT
  description: "Craft 10,000 anvils!"
  target: 10000
  materials: [ANVIL]
  reward-commands:
    - "broadcast &dThe forge sings! +10% bonus drops for 24h."
  reward-recipients: ALL
  reset-on-complete: true
```