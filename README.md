# Indie Game Dev Toolkit — Claude Code Skills

A collection of Claude Code custom slash commands built for indie game developers.  
Drop any `.md` file into `~/.claude/commands/` and use it instantly in Claude Code.

---

## Skills

### `/game-design` — Game Design Document Generator

Input a one-line game idea, get a complete design kit.

**Output includes:**
- Game Design Document (GDD) — names, core loop, mechanics, USPs
- Core gameplay pseudocode — language-agnostic, readable logic
- Art style keywords — visual tone, reference works, AI image prompts
- Development Todo List — phased tasks with priority tags and time estimates

**Usage:**
```
/game-design 一个关于时间倒流机制的解谜平台游戏
```

---

### `/game-balance` — Balance Analyzer

Input a stat table in any format, get a full balance audit.

**Output includes:**
- Health score (0–100) with summary
- Issue diagnosis — outliers, dominant strategies, dead options, curve breaks
- Concrete adjustment table with before/after values
- Formula inference and reference game comparisons

**Usage:**
```
/game-balance
| 角色 | HP  | 攻击 | 防御 | 速度 |
|------|-----|------|------|------|
| 战士 | 500 | 80   | 60   | 30   |
| 法师 | 200 | 150  | 20   | 50   |
| 刺客 | 300 | 200  | 10   | 90   |
```

---

## Installation

**Global (available in all projects):**
```bash
cp game-design.md ~/.claude/commands/
cp game-balance.md ~/.claude/commands/
```

**Project-only:**
```bash
mkdir -p .claude/commands
cp game-design.md .claude/commands/
cp game-balance.md .claude/commands/
```

Restart Claude Code, then type `/game-design` or `/game-balance` to use.

---

## Requirements

- [Claude Code](https://claude.ai/code) CLI installed
- Any Claude plan (Pro / Max / API)
