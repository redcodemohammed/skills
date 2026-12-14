---
name: godot-systems
description: Godot version of the code-systems skill. Rules for designing and building reusable game systems in Godot 4 with GDScript. Use whenever creating, planning, refactoring or reviewing a Godot system, node, scene, component, script or Resource (health, inventory, movement, spawning, dialogue, and so on), even if the request only says "add a feature" to a Godot game.
---

# Building Godot game systems

This is the Godot version of the general [`code-systems`](../code-systems/SKILL.md) skill. It applies the same golden rule and five steps with Godot's own tools (scenes, signals, `@export`, `class_name`, Resources). Follow `code-systems` too, especially its clean code rules (clear names, one job per function, no over-engineering, errors handled instead of crashing, comments that explain why, tests for every system); where the two differ, this skill wins for Godot.

## The golden rule

**Build systems, not features.** A feature works in one particular game. A system works the same wherever you put it. Every rule below exists to serve this one. Before writing anything, ask: "If I dropped this scene into a different game, would it still work without edits?" If the answer is no, it is a feature. Rework it until the answer is yes.

Signs you are building a feature, not a system:

- It reaches into nodes it does not own (`get_parent().get_parent()`, `get_node("/root/Main/Player")`, `get_tree().get_first_node_in_group(...)` used to grab a specific object).
- It hard-codes numbers, names or paths that belong to one game.
- It only makes sense next to one specific other scene.
- Its name describes a game ("PlayerSwordAttack") rather than a job ("Hitbox", "Cooldown").

## The workflow

Follow these steps in order for every new system.

### 1. Write one sentence first

Before any code or scene, write one sentence that says what the system does. Put it at the top of the script as a `##` doc comment.

```gdscript
## Tracks a value between zero and a maximum, and reports when it changes or runs out.
class_name Health
extends Node
```

If the sentence keeps growing ("...and also plays the hurt sound, and shows the damage numbers, and..."), the system is too big. Split it: each "and" that adds a new job is usually a separate system. Write one sentence for each part and build them separately.

Good: "Counts down a duration and signals when it finishes."
Too big: "Handles the player's health, plays hurt effects, updates the HUD and respawns them at a checkpoint." That is four systems: `Health`, `HurtEffects`, a HUD widget, `Respawner`.

### 2. Build it from an empty scene

Start every system in a new, empty scene (Scene > New Scene), with a single root node of the most basic type that does the job. Build and test it there, in isolation, before it touches the game.

- The system must run with nothing else around it. If it needs something, that thing is passed in through an `@export` or a method call, not found by searching the tree.
- Make a small test scene that instances the system and pokes it, rather than testing it only inside the full game.
- Save it as its own `.tscn` (and `.gd`) in a folder named after the system, e.g. `systems/health/health.tscn`.

### 3. Call down, signal up

Communication follows the tree:

- **Down:** a node tells its **children** what to do by calling their methods directly. A parent may know its children.
- **Up:** a node tells its **parent** what happened by emitting a **signal**. A child never knows who its parent is.
- **Sideways:** siblings do not talk to each other directly. Their shared parent listens to one's signal and calls down into the other.

```gdscript
# Parent (knows its children, calls down)
@onready var health: Health = $Health
@onready var sprite: AnimatedSprite2D = $Sprite

func _ready() -> void:
	health.died.connect(_on_health_died)   # listen to the child's signal

func take_hit(amount: int) -> void:
	health.damage(amount)                  # call down

func _on_health_died() -> void:
	sprite.play("death")                   # call down into a sibling of Health
```

```gdscript
# Child (knows nothing about its parent, signals up)
signal died

func damage(amount: int) -> void:
	current -= amount
	if current <= 0:
		died.emit()                        # signal up; never get_parent().die()
```

Name signals in the past tense, for what happened (`died`, `value_changed`, `item_added`), not as commands (`kill_player`).

### 4. Settings: typed `@export`s and a `class_name`

- Every tunable value is an `@export` with an explicit type and a sensible default, so the system is configured in the Inspector, not by editing code. Group them with `@export_group` and constrain them with `@export_range` and friends.
- Every variable, parameter and return value has a static type (`var speed: float`, `func damage(amount: int) -> void`). Use `:=` only where the type is obvious from the right-hand side.
- Give the system a `class_name`, so other systems can ask for one by type: `@export var health: Health`. This gives Inspector drag-and-drop that only accepts the right node, autocompletion, and type checking.
- Dependencies come in through typed `@export`s, not through hard-coded node paths.

```gdscript
## Moves a body toward a target at a fixed speed.
class_name Chaser
extends Node

@export var body: CharacterBody2D
@export var target: Node2D
@export_range(0.0, 1000.0, 1.0, "suffix:px/s") var speed: float = 120.0
```

### 5. Resources for data, scenes and scripts for behaviour

- **Data** (numbers, names, icons, tables, stats, configs) goes in a custom `Resource` with a `class_name` and typed `@export`s. Save instances as `.tres` files and reuse them across scenes.
- **Behaviour** (anything that runs, reacts or changes over time) goes in nodes, scenes and scripts.
- A system takes its data as an exported Resource. Swapping the `.tres` changes what the system is, without touching its code.
- Resources are shared by default. If each instance needs its own mutable copy, call `duplicate()` at `_ready()` or enable "Local to Scene".

```gdscript
## The stats that define one kind of weapon.
class_name WeaponData
extends Resource

@export var display_name: String = ""
@export var icon: Texture2D
@export_range(0, 999) var damage: int = 10
@export_range(0.05, 10.0, 0.05, "suffix:s") var cooldown: float = 0.5
```

```gdscript
## Fires the weapon described by its data when asked, respecting the cooldown.
class_name Weapon
extends Node2D

signal fired(data: WeaponData)

@export var data: WeaponData
```

## Checklist before calling a system done

- [ ] One sentence describes it, at the top of the script, and it has no "and also".
- [ ] It was built and tested in its own empty scene.
- [ ] It never calls up the tree or reaches into nodes it does not own; it only calls down and signals up.
- [ ] Every setting is a typed `@export`; every variable and function is statically typed.
- [ ] It has a `class_name`.
- [ ] Its data lives in a `Resource`, and its behaviour lives in the scene and script.
- [ ] It would work unchanged if dropped into a different game.

For a complete worked example (breaking a big idea into systems and building one end to end), read `references/example-health.md`.
