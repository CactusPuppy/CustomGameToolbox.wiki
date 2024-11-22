This page of the menu allows certain config values to be altered on the fly.

Holding down Ability 1 (Shift on PC by default, L1/LB on console by default) sometimes activates "Faster Value Updates." The exact effect, if any, of Faster Value Updates is noted under each configurable value.

## HPS/DPS Meter Optimization
- `Normal`(default) - Tracks the amount of damage/healing over the last second. Ideal for dealing with burst damage effects (e.g. Cassidy's Peacekeeper, Sigma's Accretion, Soldier: 76's Helix Rocket).
- `Over Time` - Tracks damage/healing over the past 0.384 seconds. Ideal for dealing with over-time effects (e.g. Ana's Biotic Rifle, Ashe's Dynamite, Moira's Coalescence)  
(See also: [Why is Optimize for Over Time Effects a thing?](https://github.com/CactusPuppy/CustomGameToolbox/wiki/Information#show-dpshps-dealtreceived))

## Button Spam Period
This value controls the amount of time, in seconds, a bot will wait between activations of any buttons that it has been set to spam. Note that any changes to this value only apply once the next waiting period starts.

Faster Value Updating will step by 1 second instead of 0.1 seconds.

## Slow Motion Speed
This value controls the simulation speed of the game (in %) when the Slow Motion modification is active.

Faster Value Updating will increase the speed at which adjustment happens.

## Interact Destroys Deployables In Replay
Controls whether or not dummy bots will be prompted to actually destroy their deployable while replaying and being told to press Interact. This has the side-effect of possibly deploying a new turret during replays if the ability is not on cooldown.
