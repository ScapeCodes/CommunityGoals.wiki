# ⚙️ Commands & Permissions

CommunityGoals provides several commands for players and administrators.  
Below you’ll find all commands, their usage, and required permissions.

---

## 📖 General Commands

### `/goals help`
- **Description:** Shows the help menu.
- **Permission:** `communitygoals.use` *(default: everyone)*
- **Usage:**  

### `/goals list`
- **Description:** Lists all active goals.
- **Permission:** `communitygoals.use` *(default: everyone)*
- **Usage:**  

### `/goals donate <amount>`
- **Description:** Donate money to an active `MONEY_DONATED` goal. Requires Vault economy.
- **Permission:** `communitygoals.donate`
- **Usage:**  

---

## 🔧 Admin Commands

### `/goals reload`
- **Description:** Reloads the config and messages.
- **Permission:** `communitygoals.admin`
- **Usage:**  

### `/goals add <id> <amount>`
- **Description:** Adds progress to a goal manually.
- **Permission:** `communitygoals.admin`
- **Usage:**  

### `/goals set <id> <amount>`
- **Description:** Sets the exact progress of a goal.
- **Permission:** `communitygoals.admin`
- **Usage:**  

### `/goals complete <id>`
- **Description:** Force-completes a goal.
- **Permission:** `communitygoals.admin`
- **Usage:**  

---

## 📜 Permission Overview

| Permission               | Description                                  | Default   |
|---------------------------|----------------------------------------------|-----------|
| `communitygoals.use`     | Access to basic commands (`help`, `list`, `progress`) | ✅ Everyone |
| `communitygoals.donate`  | Allows donating money to `MONEY_DONATED` goals | ❌ None |
| `communitygoals.admin`   | Full admin control (reload, add, set, complete, test) | ❌ None |

---

## ⚡ Quick Reference Table

| Command                       | Permission             | Usage Example                     |
|-------------------------------|------------------------|-----------------------------------|
| `/goals help`                 | `communitygoals.use`   | `/goals help`                     |
| `/goals list`                 | `communitygoals.use`   | `/goals list`                     |
| `/goals progress <id>`        | `communitygoals.use`   | `/goals progress mine_stone`      |
| `/goals donate <amount>`      | `communitygoals.donate`| `/goals donate 1000`              |
| `/goals reload`               | `communitygoals.admin` | `/goals reload`                   |
| `/goals add <id> <amount>`    | `communitygoals.admin` | `/goals add mine_stone 500`       |
| `/goals set <id> <amount>`    | `communitygoals.admin` | `/goals set mine_stone 10000`     |
| `/goals complete <id>`        | `communitygoals.admin` | `/goals complete mine_stone`      |
| `/goals test`                 | `communitygoals.admin` | `/goals test`                     |

