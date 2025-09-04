# CommunityGoals Plugin Configuration

This document explains how to configure **CommunityGoals** using `config.yml` and `lang.yml`.

---

## `config.yml` – Main Configuration

This file controls goals, rewards, progress tracking, and broadcasts.

### **Storage**
```yaml
storage:
  save-interval-ticks: 600  # Auto-save every 30s (20 ticks = 1s)
```

### **Progress Bar**
```yaml
progress-bar:
  length: 10
  complete-char: "■"
  incomplete-char: "□"
  format: "&a{bar} &7{percent}% &f(&b{current}/{target}&f)"
```

* `length:` Number of characters in the progress bar.

* `complete-char:` Character representing completed progress.

* `incomplete-char:` Character representing incomplete progress.

* `format:` How the progress is displayed. {bar}, {percent}, {current}, {target} are placeholders.

### **Broadcasts**
```yaml
broadcasts:
  start: "&6[Goals]&7 Started goal &e{goal}&7: {desc}"
  progress: "&6[Goals]&7 {goal}: &e{percent}%&7 complete."
  complete: "&6[Goals]&a Goal complete! &e{goal}&7 — rewards delivered."
  expired: "&6[Goals]&c Times Up! &e{goal}&7."
  interval-percent: [10,25,50,75,90]
```

* Messages displayed when goals start, progress, complete, or expire.

* `interval-percent:` Broadcasts at specific completion percentages.

### **Settings**
```yaml
settings:
  creative-prevention: true
```

* Prevents creative-mode players from contributing to goals if set to true.

### **Goals**
```yaml
goals:
  ........
```

All Goals are examples in [Goal Types](./Goal-Types.md)