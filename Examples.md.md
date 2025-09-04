# 📌 Example Goals

---

## Mining Goal
```yaml
mine_stone:
  enabled: true
  label: "Mine Stone"
  type: BLOCK_BREAK
  description: "Mine 100,000 stone blocks together!"
  target: 100000
  materials: [STONE]
  reward-commands:
    - "broadcast &aEveryone gets 3 Vote Keys for completing {goal}"
    - "cgiveall key vote 3"
  reward-recipients: ONLINE
  reset-on-complete: true
