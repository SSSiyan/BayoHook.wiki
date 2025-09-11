# Installation

## Instructions

* Download the latest dll [here](https://github.com/SSSiyan/BayoHook/releases)

* Place dinput8.dll in the Bayonetta root folder, next to your exe. By default this is `C:\Program Files (x86)\Steam\steamapps\common\Bayonetta\`

* Run the game. Hit Delete on your keyboard to open the menu to change options.

## Virus protection

Due to the nature of this dll (editing a running exe), Windows might think BayoHook is a virus. This is a false positive. the source code is public and you can build it yourself.

If this happens, you will be unable to download the file. To get around this, I'd recommend you add an exclusion in Windows Defender for your Bayonetta folder specifically.

To do this:

* Hit start, type in Virus.

* Click the first result (should be "Virus & threat protection")

* Click "Manage settings", then scroll down and hit "Add or remove exclusions".

* Add `C:\Program Files (x86)\Steam\steamapps\common\Bayonetta\` then download the dll straight to that folder.

# Feature List:
`Save Config` Save your current checkbox/value configuration. This will be automatically loaded every time you open the game.

`Bayonetta 2 attachment points` Some costume mods required an alternate exe to function properly. That is unnecessary now this is built into BayoHook.

## General
`Deal No Damage` Deal no damage to enemies.

`Take No Damage` Take no damage from enemies.

`One Hit Kill` Kill enemies in one hit.

`Disable Slow Motion` Disables slow motion

`Disable Enemy Daze` Stop enemies from ever being dazed.

`Force Enemy Daze` Daze all enemies.

`More Enemy Attacks` Remove the timer that starts when an enemy attacks, allowing any enemy to attack at any time.

`Less Enemy Attacks` Freeze the timer that starts when an enemy attacks, disallowing attacks.

`FreezeMagic` Lock player magic to any value.

`Turbo` Multiply game speed.

`Damage Dealt Multiplier` Deal more damage while this is above 1.0. Deal less damage while this is below 1.0.

`Set Difficulty` Set difficulty on the fly.

`Character Select` Swap to Bayonetta/Jeanne without starting a new save. Set in the costume select screen to apply.

`Costume Select` Swap costumes. Set in mission select.

`Third Accessory Select` Select your third accessory.

`Set Angel Slayer Floor` Set your floor to skip to fights of your choice.

## Character
`Infinite Jumps` Infinite jumps.

`Disable After Burner Bounce` Disable the bounce that happens when you divekick into a wall, or into an enemy while not holding kick.

`Cancellable After Burner` Allow actions during After Burner such as dodge or jump.

`Cancellable Falling Kick` Allow actions during Falling Kick such as dodge or jump.

`Alt Teleport Input` Map Umbran Spear to lockon + L1. Move Taunt to dpad down.

`Disable Lockon Jump Dodge` Disable the alternate dodge input, allowing you to jump in different directions while locked on.

`Lower Divekick Requirement` Halve the height requirement for Divekick

`Dual Gun After Burner` Shoot with both legs during After Burner, like in Bayonetta 2.

`No Hold Dodge Offset` Dodge Offset without holding attack buttons.

`Jump Offset` Dodge Offset through jumps.

`Weapon Swap Offset` Offset through weapon swaps.

`Infinite Crow Within` Freeze the timer on Crow Within.

`Longer Pillow Talk Charge` Double the charge duration on Pillow Talk.

`Retain Pillow Talk Charge` Pillow Talk will retain charge through weapon swaps.

`Swap Mashes To Holds` Swap mash inputs like those on Odette to hold inputs.

`Always Walk On Walls` Walk on walls anywhere.

`Always Witch Time` Trigger Witch Time on any dodge, even without an enemy.

`Standardized Witch Time` Give Jeanne Bayonetta's Witch Time activation leniency.

`Infinite Divekicks` Remove the limit on how many divekicks you can do before enemy stepping or touching the floor.

`Witch Time Multiplier` Multiply how long Witch Time lasts.

## Stats
### General
`HUD Display` Set the HUD Display toggle in the ingame options menu easily here.

`Halos` View and edit your current Halo count.

`Chapters Played` View and edit your current Chapters Played count.

`Combo Points` View and edit your current Combo Points.

`Combo Multiplier` View your current Combo Multiplier.

`Weapon Set A,B` View and edit your current Weapon Sets.

### Player
`Position` View and edit your current position.

`HP` View and edit your current Health.

`MP` View and edit your current Magic.

`Remaining Witch Time Duration` View and edit your current remaining Witch Time duration.

`Remaining Invincibility` View and edit your current remaining frames of invincibility.

`Animation Frame` View and edit your current frame of animation.

`Move ID` View and edit your current move ID.

`Move Part` View and edit your current move part.

`String ID` View and edit your current string ID.

`Move Something` Not actually sure this does, but here you can view it.

`Attack Count` View and edit how many attacks into a string you are.

`Hair Colour` View and edit your current hair colour.

### Enemy
`Position` View and edit the locked on enemy's position.

`HP` View and edit the locked on enemy's Health.

`MoveID` View and edit the locked on enemy's Move ID.

`Daze Buildup` View and edit the locked on enemy's Daze Buildup.

`Daze Duration` View and edit the locked on enemy's Daze Duration.

`Save State` Save the locked on enemy's Move ID + Position

`Load State` Apply your saved state to the locked on enemy.

## System
`Show Hotkey Messages` Set whether messages should pop up in the top left of the screen when toggling a cheat via hotkey.

`Focus Patch` Set whether the game should pause or accept inputs while tabbed out.

`Enemy HP In Halo Display` Show the last hit enemy's HP in your Halo display. This only edits the display, your Halos are safe.

`NoClip` Allow every entity to ignore walls and floors.

`Freeze Timer` Freeze Alfheim timers.

`Easier Mashing` Make mashes more reasonable, similar to Bayonetta 2.

`Force Summoning Clothes` Force the summoning outfit that you usually get before a Wicked Weave.

`Save/Load Animation Hotkeys` Enable/Disable the enemy save state hotkeys.

`Easy Cutscene Skip` Move the skip cutscene shortcut (R2+X) to X.

`Get More Halos` Pick up Halos from further away.

`Skip Angel Attack` After a mission results screen, jump straight to mission select.

`60FPS Cutscenes` Cutscenes will play at 60FPS instead of 30.

`Pause When Opening BayoHook` The game will freeze whenever the hook's UI is opened.

`Force Input Type` Force the game to display either keyboard/mouse or gamepad input icons. Disallow certain inputs (such as mouse movement) when forcing gamepad.

`Show 9.9+ Combo Multiplier UI` Your Combo multiplier visually stops at 9.9, but isn't actually capped there. This will show you your true multiplier when you get above 9.9.

`Custom Camera Distance` Set a custom camera distance.

## Extra

`Move Swap Test` Test animation swaps.

`String Swap Test` Test String swaps.

`Combo Maker Test` Swap out a specific string in a combo to create a new combo route.

`Area Jump Test` Load and jump to other areas. Keep in mind other loaded areas might not spawn at your current location.