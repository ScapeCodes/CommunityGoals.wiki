# 🔑 Placeholders (PlaceholderAPI)

CommunityGoals integrates with **PlaceholderAPI** to display progress, contributions, and rankings anywhere (chat, scoreboard, holograms, GUIs, etc).

All placeholders follow the format:


- `<type>` → the placeholder type (e.g. `percent`, `bar`, `top_name`)  
- `<goalid>` → the goal identifier from `config.yml` (e.g. `mine_stone`)  
- `<rank>` → only used in ranking placeholders (1 = top player)

---

## 📊 Global Counts
| Placeholder | Example | Output |
|-------------|---------|--------|
| `%communitygoals_active_count%` | `3` | Number of active goals |
| `%communitygoals_completed_count%` | `12` | Number of completed goals |

---

## 🎯 Goal Progress & Info
| Placeholder | Example | Output |
|-------------|---------|--------|
| `%communitygoals_description_<id>%` | `"Mine 100,000 stone blocks together!"` | Goal description |
| `%communitygoals_percent_<id>%` | `42.5` | Progress percent |
| `%communitygoals_current_<id>%` | `42500` | Current progress |
| `%communitygoals_target_<id>%` | `100000` | Target value |
| `%communitygoals_bar_<id>%` | `■■■■□□□` | Progress bar (configurable) |
| `%communitygoals_progress_<id>%` | `42500/100000` | Current / Target |
| `%communitygoals_status_<id>%` | `active`, `complete`, `disabled` | Goal state |

---

## ⏳ Timed Placeholders
| Placeholder | Example | Output |
|-------------|---------|--------|
| `%communitygoals_time_remaining_<id>%` | `86400000` | Milliseconds remaining |
| `%communitygoals_time_remaining_seconds_<id>%` | `86400` | Seconds remaining |
| `%communitygoals_time_remaining_formatted_<id>%` | `1d 0h 0m` | Human-readable |
| `%communitygoals_time_start_<id>%` | `1735689600000` | Start time (epoch ms) |
| `%communitygoals_time_end_<id>%` | `1735948800000` | End time (epoch ms) |
| `%communitygoals_time_active_<id>%` | `true` | Whether the goal is currently active |

---

## 👤 Player-Specific
These placeholders require a **player context** (e.g. in scoreboard, chat, hologram).

| Placeholder | Example | Output |
|-------------|---------|--------|
| `%communitygoals_player_contrib_<id>%` | `128` | Player's contribution amount |
| `%communitygoals_player_contrib_percent_<id>%` | `12.80` | Player's contribution % of total |

---

## 🏆 Ranking Placeholders
Show the **top contributors** for a specific goal.  

| Placeholder | Example | Output |
|-------------|---------|--------|
| `%communitygoals_top_name_<id>_1%` | `Steve` | Player name at rank #1 |
| `%communitygoals_top_amount_<id>_1%` | `12345` | Contribution amount at rank #1 |
| `%communitygoals_top_percent_<id>_1%` | `15.3` | Percent contribution at rank #1 |
| `%communitygoals_top_name_<id>_5%` | `Alex` | Player name at rank #5 |
| `%communitygoals_top_amount_<id>_5%` | `325` | Contribution amount at rank #5 |
