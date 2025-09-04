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

**Placeholders:**__

* `%communitygoals_bar_mine_stone%` → progress bar

* `%communitygoals_percent_mine_stone%` → percent complete

* `%communitygoals_current_mine_stone%` → current progress

* `%communitygoals_target_mine_stone%` → target value

* `%communitygoals_top_name_mine_stone_1%` → top contributor name

* `%communitygoals_top_amount_mine_stone_1%` → top contributor amount

* `%communitygoals_top_percent_mine_stone_1%` → top contributor percent

* `%communitygoals_player_contrib_mine_stone%` → player’s contribution

* `%communitygoals_player_contrib_percent_mine_stone%` → player’s contribution percent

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

**Placeholders:**

`%communitygoals_bar_place_bricks%` → progress bar

`%communitygoals_percent_place_bricks%` → percent complete

`%communitygoals_current_place_bricks%` → current progress

`%communitygoals_target_place_bricks%` → target value

`%communitygoals_top_name_place_bricks_1%` → top contributor name

`%communitygoals_top_amount_place_bricks_1%` → top contributor amount

`%communitygoals_top_percent_place_bricks_1%` → top contributor percent

`%communitygoals_player_contrib_place_bricks%` → player’s contribution

`%communitygoals_player_contrib_percent_place_bricks%` → player’s contribution percent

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

**Placeholders:**

* `%communitygoals_bar_craft_anvils%` → progress bar`

* `%communitygoals_percent_craft_anvils%` → percent complete`

* `%communitygoals_current_craft_anvils%` → current progress`

* `%communitygoals_target_craft_anvils%` → target value`

* `%communitygoals_top_name_craft_anvils_1%` → top contributor name`

* `%communitygoals_top_amount_craft_anvils_1%` → top contributor amount`

* `%communitygoals_top_percent_craft_anvils_1%` → top contributor percent`

* `%communitygoals_player_contrib_craft_anvils%` → player’s contribution`

* `%communitygoals_player_contrib_percent_craft_anvils%` → player’s contribution percent`

---

## 🎣 Fishing Example (`FISH_CAUGHT`)
```yaml
catch_cod:
  enabled: true
  label: 'Ocean Hunter'
  type: FISH_CAUGHT
  description: "Catch 5,000 cod!"
  target: 5000
  materials: [COD]
  reward-commands:
    - "broadcast &bThe seas provide! Everyone gets 2 Rare Keys."
    - "cgiveall key rare 2"
  reward-recipients: ONLINE
  reset-on-complete: true
```

**Placeholders:**

* `%communitygoals_bar_catch_cod%` → progress bar

* `%communitygoals_percent_catch_cod%` → percent complete

* `%communitygoals_current_catch_cod%` → current progress

* `%communitygoals_target_catch_cod%` → target value

* `%communitygoals_top_name_catch_cod_1%` → top contributor name

* `%communitygoals_top_amount_catch_cod_1%` → top contributor amount

* `%communitygoals_top_percent_catch_cod_1%` → top contributor percent

* `%communitygoals_player_contrib_catch_cod%` → player’s contribution

* `%communitygoals_player_contrib_percent_catch_cod%` → player’s contribution percent