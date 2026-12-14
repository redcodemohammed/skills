# Worked example: from an idea to systems

## The idea

"The enemy should lose health when hit, flash red, show damage numbers, and drop loot when it dies."

## Step 1: one sentence, then break it down

Trying to write one sentence for this keeps growing, so it is several systems. Each gets its own sentence:

| System | Sentence |
| --- | --- |
| `Health` | Tracks a value between zero and a maximum, and reports when it changes or runs out. |
| `Hurtbox` | Detects incoming hits and reports how much damage they carry. |
| `FlashEffect` | Briefly tints a target CanvasItem a colour when asked. |
| `LootDropper` | Spawns items from a loot table at its position when asked. |

The enemy scene is not a system. It is the parent that wires these together: it listens to their signals and calls down into them.

## Step 2: build `Health` from an empty scene

New scene, root node `Node` named `Health`, script `systems/health/health.gd`.

### Data: `HealthData` (Resource)

```gdscript
## The starting values for a Health component.
class_name HealthData
extends Resource

@export_range(1, 100000) var max_health: int = 100
@export var invulnerable: bool = false
```

Saved as, for example, `data/health/goblin_health.tres` and `data/health/boss_health.tres`.

### Behaviour: `Health` (Node)

```gdscript
## Tracks a value between zero and a maximum, and reports when it changes or runs out.
class_name Health
extends Node

signal changed(current: int, maximum: int)
signal died

@export var data: HealthData

var current: int
var maximum: int


func _ready() -> void:
	assert(data != null, "Health needs a HealthData resource.")
	maximum = data.max_health
	current = maximum


func damage(amount: int) -> void:
	if data.invulnerable or current <= 0:
		return
	_set_current(current - amount)


func heal(amount: int) -> void:
	if current <= 0:
		return
	_set_current(current + amount)


func is_dead() -> bool:
	return current <= 0


func _set_current(value: int) -> void:
	var previous := current
	current = clampi(value, 0, maximum)
	if current == previous:
		return
	changed.emit(current, maximum)
	if current == 0:
		died.emit()
```

Note what is missing: no reference to an enemy, a player, a sprite, a HUD or a scene tree path. It works for a goblin, a crate, a shield or a castle wall.

### Test it in isolation

A throwaway `health_test.tscn` with a `Health` child and a script that calls `damage()` and prints the signals is enough to prove it works before it goes near the game.

## Step 3: wire it up in the parent (call down, signal up)

```gdscript
## A basic enemy assembled from reusable systems.
class_name Enemy
extends CharacterBody2D

@onready var health: Health = $Health
@onready var hurtbox: Hurtbox = $Hurtbox
@onready var flash: FlashEffect = $FlashEffect
@onready var loot: LootDropper = $LootDropper


func _ready() -> void:
	hurtbox.hit.connect(_on_hurtbox_hit)
	health.died.connect(_on_health_died)


func _on_hurtbox_hit(amount: int) -> void:
	health.damage(amount)    # call down
	flash.play()             # call down


func _on_health_died() -> void:
	loot.drop()              # call down
	queue_free()
```

`Hurtbox` and `Health` never talk to each other. The `Enemy` hears `Hurtbox` say what happened and tells `Health` what to do.

## Step 4: other systems ask for one by type

Because `Health` has a `class_name`, a health bar can request one and work with any of them:

```gdscript
## Shows a Health value as a bar.
class_name HealthBar
extends ProgressBar

@export var health: Health


func _ready() -> void:
	if not health.is_node_ready():
		await health.ready
	health.changed.connect(_on_health_changed)
	max_value = health.maximum
	value = health.current


func _on_health_changed(current: int, maximum: int) -> void:
	max_value = maximum
	value = current
```

In the Inspector, the `health` slot only accepts a `Health` node.
