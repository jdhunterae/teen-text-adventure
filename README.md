Below is a clean **starter `README.md`** plus the **initial JSON data files** for your 4-room demo world.
This is designed to:

* Match the folder structure we discussed
* Be readable and easy to expand
* Stay engine-agnostic for now
* Avoid premature complexity

You can copy these directly into your repo.

---

# `README.md`

Create this at the root of the project.

````markdown
# Teen Text Adventure

A modern, dialogue-driven text adventure about navigating teenage life: school, friends, bullies, crushes, and small rebellions against authority.

The game combines:
- Keyword-based dialogue (inspired by Final Fantasy II)
- Skill- and knowledge-gated choices (inspired by Fallout: New Vegas)
- Classic adventure game verbs and items

---

## Project Goals

- Data-driven world design
- Dialogue and puzzle systems using conditions and effects
- Minimal external dependencies
- Runs in a terminal

---

## Current Status

Early prototype.

The first milestone is a small demo world with:
- 4 rooms
- 2–3 NPCs
- A simple social puzzle
- Multiple ways to solve the same objective

---

## Requirements

- Python 3.12+

---

## Setup

### 1. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
````

### 2. Run the game (once main loop exists)

```bash
python -m teen_text_adventure.main
```

Or:

```bash
./scripts/run_demo.sh
```

---

## Project Structure

```
teen-text-adventure/
  src/
    teen_text_adventure/
      main.py
      engine/
      ui/
  data/
    worlds/
      demo_world/
        world.json
        rooms.json
        items.json
        npcs.json
        dialogue.json
```

---

## Core Design Concepts

### Player State

The player tracks:

* Inventory
* Keywords (topics learned)
* Flags (world state changes)
* Skills (speech, confidence, etc.)

---

### Conditions

Used to determine if something is available.

Examples:

* Has an item
* Knows a keyword
* Skill above a value
* Flag is set

---

### Effects

What happens after an action or dialogue choice.

Examples:

* Gain item
* Learn keyword
* Set flag
* Unlock exit

---

## Demo Scenario: “Friday Night Problem”

You’re a teenager trying to get into a basement show at the mall.

You can:

* Learn the password
* Help a friend to gain trust
* Use social skills to talk your way in

Multiple solutions exist.

---

## Planned Milestones

### v0.1

* Load world data
* Move between rooms
* Basic commands: look, go

### v0.2

* Inventory system
* Item interactions

### v0.3

* Dialogue system
* Keywords and skill checks

### v0.4

* Multiple puzzle solutions
* Save/load system
