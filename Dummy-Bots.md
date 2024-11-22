Dummy bot management within CactusPuppy's Toolbox can be roughly divided into four categories:
1. [Creation](#creation)
2. [Placement and Orientation](#placement-and-orientation)
3. [Simple Control](#simple-control)
4. [Replays](#replays)
## Creation
There are two options for creating a bot:
- Create Dummy Bot
- Create Punching Bag

> [!WARNING]
> Bots are summoned into the first available player slot, and are deleted if an actual player joins into the slot the bot is currently occupying. Therefore, it is highly recommended that all players be present when the lobby starts.
> 
> In addition, dummy bot creation can fail if there are too many players or bots in the lobby.

A dummy bot is, for the most part, indistinguishable from a normal player who is AFK. A punching bag, meanwhile, is similar to a dummy bot, but with 1250 additional health added to it. Punching bags also try to maintain a certain proportion of their HP (default 80%, configurable in Workshop Settings).

> [!TIP]
> Bots are summoned in up to 5 meters in front of you, facing towards you. Therefore, to get a bot roughly placed and oriented how you want, point your crosshair at the ground where you want the bot to stand while putting your back towards the direction you want the bot to face.

## Placement and Orientation
To fine-tune a bot's placement and orientation, select "Edit Dummy Bots." Once in Bot Editing mode, nodes which control the bot's position and facing direction become visible in the form of small translucent spheres. Press and hold Primary Fire (default Left Click on PC and RT/R2 on console) while your crosshair is over a positioning node to move the node around.

> [!NOTE]
> Upon entering Dummy Bot Editing mode, the player will automatically be put into free-flight/NoClip mode as well. 

Moving a yellow node will change which way the associated bot is facing, while moving a blue node will move the bot itself.
## Simple Control
While in Bot Editing mode, players can press Secondary Fire while hovering over a bot to open the editing menu for that bot.
### Respawn Point
Just as players can have custom respawn points, bots too can have custom respawn points. When the bot dies, it will return to its respawn point.
### Pin Bot
When a bot is pinned, it cannot be moved from its current location. The bot will need to be unpinned before it can be moved again.
### Change Hero/Switch Team
Largely self-explanatory options – the bot's team and hero can be changed via these options. Change Hero puts the player into hero select, with the chosen hero becoming the bot's hero, and the player's original hero choice being restored.

> [!TIP]
> Created bots are summoned in on the same hero as the hero of the person who summoned them. Therefore, being on the hero you would like a bot to be can potentially save time over changing the bot's hero.

### Buttons
Selecting this option will open a submenu with all the controllable buttons the bot can press. Pressing Primary Fire while selecting a button will cycle between three control modes:
- NONE – no input provided for this button
- HOLDING – the bot will hold this button down
- SPAMMING – the bot will periodically press this button for 4 game ticks
	- By default, the period between presses is 1 second. This can be configured in the Workshop Settings

In addition, pressing Reload while in this submenu will cause the dummy bot to hold down the selected button until Reload is released. This can be useful for abilities such as Sigma's Experimental Barrier which are sensitive to the duration for which a button is held down.

### Reset Bot Positions
When selected from the Dummy Bots page, every bot will be moved to the first valid position in this list:
1. The start position of their recorded replay (see [Replays](#replays))
2. Their designated custom respawn location
3. The position of the player initiating the reset request

> [!TIP]
> If you want to keep a bot where it currently is while resetting bot positions, simply set a new respawn position for the bot.

This reset will set all bots' facing directions as well as their positions.

### Delete Bot/Delete All Bots
Self-explanatory.

## Replays
### What is a Replay?
A replay is a recording of a series of actions a player performed. Replays can only be replayed via a bot – a player cannot be induced to replay actions another player performed in the past.

Replays record the following information every tick:
- Whether the following buttons are being held down
	- Primary Fire
	- Secondary Fire
	- Ability 1
	- Ability 2
	- Ultimate
	- Crouch
	- Jump
	- Melee
	- Reload
- Throttle (aka horizontal movement input)
- Facing Direction
- Currently Equipped Weapon

### Recording a Replay
To record a set of actions for a replay, open the Edit Bot menu for the bot for whom you would like to record a replay by pressing Secondary Fire while placing your crosshair over the bot in Bot Editing Mode, then select `Record Replay`. After a brief countdown, the recording will begin, and any actions performed by the player will be recorded.

Hold Interact to end the recording, save the replay, and return to Bot Editing mode. The recording will also automatically end if:
- The player recording the replay dies
- The replay exceeds the size limit for replays

<details>
    <summary>Q: What determines the maximum size of a replay?</summary>

The maximum size of a replay is determined by the maximum length of an array in the Workshop – 1000. Each button or other type of information is recorded to a separate array, or what you might think of as a "track" in audio/video terms. Only changes in values are recorded to the "track." As a result, only 1000 changes of any given value can be recorded, and this is ultimately what determines the maximum size of a replay.

Facing directions are stored using an experimental technique which raises the maximum number of elements to 1,000,000 at the cost of extra server load.
</details>

Once a bot has a replay recorded, the replay will need to be deleted before a new replay can be recorded. See [Deleting a Replay](#deleting-a-replay).

If there are any other bots with saved replays when starting a recording, those bots will play their replays back simultaneously as the new replay is recorded. This behavior makes it possible to record replays which interact with each other, but if needed, this behavior can be disabled via the Workshop Settings.

### Playing Back a Replay
Once a bot has a recorded replay, within a bot's Edit menu, the option "Play Replay" will replace "Record Replay." Alternatively, from within the Dummy Bots page of the main menu, pressing "Play All Replays" will play all recorded replays simultaneously.

When a bot is playing back a replay, it cannot be edited any way, meaning its Edit menu cannot be opened. Therefore, to stop playback of replays, the `Stop All Replays` option under `Dummy Bots` can be used. Replay playback will also stop if the bot dies during playback.

Once all bots have reached the end of their replays, by default, all replays will loop. This can be changed via the Workshop setting `Loop Replay Playback` in the Workshop Settings.

#### Adjusting Playback Delay
It may be desirable to fine tune the timing of a replay without needing to re-record it, or to adjust for netcode. Therefore, in the bot Edit menu, under `Edit Replay`, the delay in frames can be adjusted before a replay begins.

#### Replay Playback Limitations

Due to Workshop bugs and limitations, bots playing back player actions are not 100% accurate. See below for a partial list of snags which may arise when recording and playing back replays.

- Abilities such as Reinhardt's Charge and Mauga's Overrun which have forced movement do not record turns.
- Certain heroes who utilize Interact to destroy deployables (such as Illari, Torbjorn) do not do so as Dummy Bots. Instead, pressing the corresponding button again as a Dummy Bot is how the deployable is destroyed.
  - The toolbox will not attempt to compensate for this behavior by default, since if the ability is not on cooldown, a new instance of the deployable would be created. However, if this behavior is desired, a configuration option to enable deployable destruction compensation (making the bot press the button required to destroy its own deployable if the recording pressed Interact) is provided under `Interact Destroys Deployables In Replay`.
- Dummy bots have all hero-specific options set to "Off" (or the first available option). This means that replays recorded with hero-specific options set to other options will not play back accurately. This typically affects the following heroes (list is non-exhaustive):
	- D.Va - Hold Boosters
	- Mercy - Toggle Beam, Guardian Angel Target Priority, Toggle Angelic Descent, Caduceus Blaster Input
	- Lucio - Hold to Crossfade, Wall Jump on Release
- Replays are not perfectly precise, and may exhibit compounding errors as playback progresses. In addition, two loops of the same set of replays may not result in the same outcome for unknown reasons.

### Deleting a Replay
From within a bot's Edit menu, the `Delete Replay` button will immediately erase the bot's currently saved replay. To quickly clear all replays from all bots, the `Dummy Bots` page also has a `Delete All Replays` button.

> [!CAUTION]
> `Delete All Replays` does NOT have a confirmation screen.

