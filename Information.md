This page of the menu contains toggles to enable/disable informational displays, such as the player’s current position and facing, damage/heal numbers, and whether the player is currently on the objective.

> [!NOTE]
> A maximum of 5 informational displays can be active at a time per player. 

## Exact Health
The exact current health of the player, including decimal places which are normally hidden from the player.
## Distance to Crosshair
Measures the distance from the player’s eye position to the first collision along the player’s facing direction. Includes all players and their player-owned objects (i.e. barriers, turrets, deployables)
## Is On Objective
Whether or not the player is currently within the bounds of the currently active objective.
## Position/Facing
The player’s current position and looking direction.
## Throttle
A vector representing the horizontal movement input of the player. This movement input is controlled by the WASD keys by default on PC and the Left Stick on console.

> [!CAUTION]
> Some abilities, such as Reinhardt’s Charge or Mauga’s Overrun, override the player’s input and force a specific value of throttle. Throttle inputs provided by the player in this state can influence the player’s movement, but are invisible to the Workshop.

## Move Speed
How fast the player is currently moving relative to the world in meters per second. Horizontal and vertical speeds are displayed separately.
## Altitude
Height in meters above the ground directly below the player’s current position.

> [!CAUTION]
> This does not measure the distance downwards the player can travel without colliding with the ground. A player can be standing on a ledge with their center over the edge, and their Altitude would read the distance from the center of their feet to the ground below, not 0.

## If On Ground
Whether the player is currently considered to be standing on solid ground.
## If On Wall
Whether the player is currently attached to a wall. 

> [!NOTE]
> As of time of writing, only Wall Climb and Wall Ride can cause this value to become true. Simply pressing against a wall as most heroes does not activate this value.

## Show DPS/HPS Dealt/Received
These 4 displays measure the damage/healing per second dealt/received by the player over the past second, or the past 0.384 seconds when the setting `5. Information > Optimize DPS/HPS Meters for Over Time Effects` is enabled.

> [!TIP]
> When measuring over-time effects, setting `HPS/DPS Meter Optimization` to `Over Time` (see [[Config]]) or enabling the `Optimize DPS/HPS Meters` setting will ensure that the display shows the most accurate number possible.

<details>
	<summary>FAQ: Why is Optimize for Over Time Effects a thing?</summary>

To avoid excessive server load, Overwatch currently processes over-time effects once every 12 game ticks. Without accounting for this when measuring over the course of one second (62.5 game ticks), DPS/HPS measurements will  always appear to show a slightly inaccurate value due to the fact that one second worth of game ticks does not divide evenly into a period of 12 game ticks.
</details>

## Status Effects
When any player acquires one of the status effects listed below, the toolbox begins timing how long the player has been under the influence of that status effect. Once the status effect wears off, a small message showing who experienced what status effect for how long will appear.

### Trackable Status Effects

| Status Effect | Description                                                                                                                                                                                                                                                                                |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Asleep        | Applied by Ana's Sleep Dart – a hard CC knockdown status effect which is ended early by the target taking any damage. This status effect prevents the player from performing any action or movement, including preventing camera rotation.                                                 |
| Burning       | Applied when a target is hit by Ashe's Dynamite, Torbjorn's Molten Core, or Mauga's Incendiary Chaingun. Being afflicted with this status effect makes the player vulnerable to forced critical hits by Mauga's Volatile Chaingun.                                                         |
| Frozen        | Applied when enough stacks of Mei's Blizzard accumulate. A hard CC status effect which locks the player in place, prevents all abilities and movement, including camera rotation, and visually freezes the player's model.                                                                 |
| Hacked        | Applied by Sombra's Hack and EMP abilities. Temporarily prevents the target from using abilities, and makes the target vulnerable to Sombra's Opportunist passive.                                                                                                                         |
| Invincible    | Applied by many abilities which grant the player invulnerability (e.g. Mei's Cryofreeze, Zarya's Bubbles). While a player has the Invincible status effect, they cannot receive any damage, though they can be afflicted with other negative status effects and receive knockback.         |
| Knocked Down  | Applied by abilities such as Reinhardt's Earthshatter or Mauga's Overrun. The player is visually knocked down, with their first person camera lowering in height, and all movement and abilities are locked out for the duration, including camera rotation.                               |
| Phased Out    | Applied as part of abilities such as Reaper's Wraith Form, Sombra's Translocator, and Tracer's Recall. While under the effects of this status effect, players cannot be hit with any attack, projectiles will pass through them, and LOS checks will not be blocked by their player model. |
| Rooted        | Applied by Junkrat's Steel Trap. Prevents the usage of movement abilities and movement input (WASD/Left Stick by default), though camera rotation is allowed.                                                                                                                              |
| Stunned       | Applied by abilities such as Orisa's Energy Javelin and Brigitte's Shield Bash (during Rally). Similar to Knocked Down or Frozen, prevents all abilities and movement, including camera rotation.                                                                                          |
| Unkillable    | Applied by Baptiste's Immortality Field. While under the influence of this status effect, a player's health cannot drop below a certain threshold.                                                                                                                                         |

## Damage/Heal Numbers
When a player receives any instance of damage or healing, two numbers will appear above the player's head, visible only to players who have this informational display enabled. The larger of the two numbers measures how much healing or damage the player has sustained cumulatively, while the smaller numbers shows only the last processed instance of damage or healing.

If no instances of damage or healing are processed for two seconds, the corresponding number will disappear.

> [!CAUTION]
> Due to Workshop limitations, damage or healing dealt by non-player entities (i.e. turrets) cannot be detected.