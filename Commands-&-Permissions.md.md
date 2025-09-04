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