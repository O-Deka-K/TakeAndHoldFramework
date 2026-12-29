## [0.1.0] - 2024-07-04

- First release, based on devyndamonster-TakeAndHoldTweaker 1.7.9.
- Removed requirements for Deli and Magazine Patcher, now just optional.
- Swapped plugin from loading via Deli to loading via Stratum.
- Added support for loading custom characters via Stratum. Documentation is TBD.
- YAML support added for character, sosig and vault files. Field format for characters has been overhauled, so they're not the same as the fields in character.json.
- Added support for V2 vault files. Support is only available for Stratum-based custom characters.
- Support is now included for Institution. Plugin checks if the current character is a vanilla character and will try to replicate Institution's changes if it is. If it's a custom character, it tries to be more faithful.
- Added a Disabler feature. This is designed to allow for installing the original version alongside this custom fork - old custom characters require the original to function, but having both installed at the same time will conflict, thus, this renames the TakeAndHoldTweaker.deli file to prevent it from loading. It's not great, but it works.
- Improved non-Magazine Patcher functionality. Had issues with Magazine Patcher not being present. This issue hasn't been reported, so it might've merely been an individual issue. Nonetheless, this should be better.
- Removed HasPrimaryWeapon, HasSecondaryWeapon, booleans and just enable the pools based on whether they have been populated or not.
- Removed "RequiredQuest", as it was an unfinished feature that didn't do anything.
- Stratum only: Added "DespawnBetweenWaves" and "UsesVFX" booleans.
  - DespawnBetweeenWaves (default=true): Causes any remaining sosigs to explode when the encryption phase in a Hold is completed.
  - UsesVFX (default=true): Plays the "Encryption neutralized" announcer line when the encryption phase in a Hold is completed.
- Prevent round types that cost tokens from being chosen when purchasing a firearm from the object constructor. Ammo that is spawned with the firearm is chosen from the list of "free" ones.
- Expanded the character selection UI to allow more characters per category.
- Fixed the bug where selecting past the 6th character wouldn't work.

## [0.1.1] - 2024-07-04

- Changed manifest to say TNHFramework instead of TNHTweaker. 

## [0.1.2] - 2024-07-05

- Added EnableScoring boolean to config in order to allow uploading of scores to custom TNH Dashboard.
- Fixed character loader to load one character at a time.

## [0.1.3] - 2024-09-03

- EDIT: Forgot to push changes, so 0.1.3 is no different from 0.1.2.

## [0.1.4] - 2024-09-05

- Updated logger to say TNHFramework instead of TNHTweaker.
- Fixed sosig item drops (e.g. PMC Pete, PorkUnknown).
- Fixed patrol cadence. Patrols were always spawning immediately.

## [0.1.5] - 2024-10-31

### Features

- Implemented sentry patrols (used in Institution) with loot and custom configs.
- Added scanbox effect to all new panels when you place a valid item in the scan area.
- Show total tokens and token cost on new panels when possible.
- Added config file option to always change Mag Duplicator panel to Mag Upgrade panel, which was the default behavior in TNHTweaker.
  - When option is disabled, "MagDuplicator" will be the old panel (with 2 options), while "MagUpgrader" will be the new one (with 3 options).
- Added appropriate text title to each new panel.
- Spawn each type of patrol before the same type is allowed to spawn again.
- Added GlobalObjectBlacklist to character JSON.
- Copy new vault files to output directory when using BuildCharacterFiles option.
- Added "DisplayName" and "IsModdedContent" columns to Objects.csv when using BuildCharacterFiles option.
- Show SosigEnemyIDs instead of numbers for custom sosigs in SosigIDs.txt when using BuildCharacterFiles option.
- Filter out uninitialized data in internal mag patcher.
- Added option to disable internal mag patcher even if MagazinePatcher is not detected.
- Track all objects so they can be cleaned up quicker in order to save memory.
- Vanilla characters use original behavior for supply boxes and token spawns, but custom characters use custom behavior.

### Fixes

- Fixed sosig item drops not working in Institution.
- Fixed MagazinePatcher not being detected correctly.
- Fixed random loot calls to use correct weights when subgroups are present.
- Fixed random loot calls to be more robust.
- Fixed scoring stats not being reset after Hold phase.
- Fixed check that all components exist in vault guns.
- Fixed logging not working when loading through Deli.
- Fixed max number of sentry patrols.
- Fixed loading of custom characters by validating JSON input.
- Fixed tag handling for character and sosig JSON deserialization.
- Fixed BespokeAttachmentChance not being checked when spawning a weapon case.
- Fixed large cases being allowed to be purchased multiple times, causing clipping issues. Cases can only be purchased once per object constructor.
- Fixed grenade spawn errors during Hold phase if GrenadeVectors do not exist.
- Fixed sosigs being alerted when alert system is not enabled (vanilla bug).
- Fixed GenerateSentryPatrol being called with incorrect parameters (vanilla bug).
- Fixed wrong table being used in GetRandomSafeSupplyIndexFromHoldPoint (vanilla bug).
- Fixed error sound being played when spawning a clip at the ammo reloader (vanilla bug).
- Fixed vault pump action shotguns not spawning with the correct safety and chamber states (vanilla bug).
- Fixed vault open bolt guns not spawning with the correct safety and chamber states (vanilla bug).
- Fixed objects like loot drops failing to spawn sometimes.

### Miscellaneous

- Removed JSONBuilder because it wasn't being used and doesn't do anything anymore.
- Removed high score submission because custom TNH Dashboard is permanently offline. This has been offline since before TNHFramework was created.
- Internal mag patcher waits until OtherLoader finishes loading before running.
- Internal mag patcher loads GameObjects when necessary to obtain metadata, unlike MagazinePatcher which loads ALL objects.
- Remove dead sosigs BEFORE checking squads, instead of during the check itself.
- Changed spawning method of vault guns to hopefully load them a little quicker.

## [0.2.1] - 2025-03-07

- Fixed missing equipment pools in vanilla characters.
- Fixed patrol algorithm from skipping patrol types occassionally.
- Fixed the case where the ammo blacklist removes all compatible rounds. It will now leave at least one type of round for each gun at the ammo spawner.
- Fixed panels (ammo reloader, etc.) sometimes breaking when being used a lot.
- Fixed the case where the secondary or tertiary starting item spawn point is missing from the map. This caused some characters to not work on certain maps (e.g. Aporkalypse Now).
- Fixed compatibility with Ammo Pouch mod.
- Respect the HasPrimaryWeapon, HasSecondaryWeapon, etc. booleans. Some mod characters have an equipment pool populated, but disabled via boolean. This makes it consistent with old behavior.
- Don't play the announcer line to advance to the next node after finishing the last hold (vanilla bug).

## [0.2.2] - 2025-04-04

- Fixed unlock button on constructor panel so that it unlocks that category on every constructor in the level immediately (vanilla bug).
- Fix mod attachment tags for some known mods. This should allow some untagged attachments to appear in auto-populated equipment pools.
- For vanilla characters, restore the default behavior where the number of patrol guards is slightly randomized.
- When using the BuildCharacterFiles option, write out both .json and .yaml files.
- Slightly improved TNHTweaker patcher so that you can always re-enable TNH Tweaker in r2modman if needed.
- Optimized code by compiling in release mode.

## [0.2.3] - 2025-12-06

### Features

- Backported from build 120: Mag Upgrade panel chooses next highest magazine above a given threshold. Threshold is configurable in options.
- Backported from build 120: Text shows current magazine capacity vs. upgraded capacity on Mag Upgrade panel.
- Backported from build 120: Spawn supply guards in a coroutine to reduce hitching.
- Revamped character selection UI to make it easier to choose between many characters.
- Character selection UI now restores the last played character.
- Only throw grenades between Hold waves for custom characters. This feature was removed entirely in the vanilla game.
- Implemented "HeadUsesTorsoIndex", "PantsUsesTorsoIndex" and "PantsLowerUsesPantsIndex" options for sosig outfits.
- Spawn sosig drops in a coroutine to prevent hitching.
- Added haptic buzz when a sosig drops an item (not health). This can be disabled in options.
- Added a small force to make sosig item drops pop upwards when spawned.
- Added IDOverrideBackup for each equipment pool within an equipment group.

### Fixes

- Fixed Hold Seed "Random" option so that it allows for more variability as intended (specifying a numbered seed makes play more consistent for competition).
- Fixed "PowerupTypes" tags not working.
- Prevent invalid sosig IDs from making the character not appear in the list.
- Fixed sosigs not wearing torso decorations and belts.
- Fixed sosig item drop positioning so that large items don't clip into the ground.
- Fixed vault gun spawning method to be closer to vanilla version. It should be able to handle attachable firearms now.
- Fixed equipment pool selection so that repeats don't happen as often.
- Prevent Mag Upgrade panel from deselecting the firearm when buying a new mag. This was causing a glitch in the button icons.
- Fixed the case where specifying no patrols during a Take phase would break the game.
- Added missing entry in safe hold index table for Northeast Dakota.
- Added fix for mod attachment tags so that they can spawn in TNH. This affects specific older mods, like ones by Meats_banano. This fix can be disabled in options.
- Added fix for premade guns with incorrect attachment physics. This fix is disabled by default because it doesn't work properly with FTW_Arms_Modular_Vector, but it can be enabled in options.
- Added fix for WurstMod. It has patched methods that were broken due to changes in H3VR. This fix can be disabled in options.
- Applied global blacklist to mag upgrades.
- Check for round in magazine tube before putting one in extractor for tube-fed shotguns (vault gun fix).
- Check for no valid rounds when purchasing ammo.
- Limit cases where more objects (items, sosigs, encryptions) are requested than there are spawn points for.
- Added many more checks to prevent null/invalid object errors.
- Fixed icon not appearing in mod options panel.

### Miscellaneous

- Removed "DespawnBetweenWaves" and "UsesVFX" options.
- Number of turrets can now spawn +/-1 like in vanilla.
- Changed Ammo Reloader clip spawn audio fix from Harmony transpiler patch into Harmony replacement patch.
- Changed many replaced methods back into Harmony patches.
- Changed Harmony replacement patches into prefix or postfix patches whereever possible.
- Removed debug log messages that weren't very useful.

## [0.2.4] - 2025-12-13

- Added "InjectModBackpacks" option. This will add mod backpacks to any equipment pools that contain only the vanilla backpack. Does not add backpacks to starting equipment.
- Accept new and old styles of tags in JSON files. This fixes the powerup spawns in IndyBender-IbericoJones-1.0.1.
- Accept new and old styles of CategoryData/CharacterGroup in JSON files. This changes the category of ShermanJumbo-Pixel_Gun_Preston-1.2.0 to Memetastic Meats as intended. 
- Adjusted number of guards spawned at supply points.
- Added ODekaK-MagazinePatcher as a dependency.

## [0.119.0] - 2026-08-23

- Changed version to 0.119.0 to make it easy to associate with the H3VR build.
- Changed log message when the wrong version of the game is started.
- Added main menu message when the wrong version of the game is started.
- Added fix for internal mag patcher.

## [0.120.0] - 2026-08-23

- Changed version to 0.120.0 to make it easy to associate with the H3VR build.
- Lots of fixes for underlying code changes between Update 119 and Update 120 (H3VR 1.0).
  - Supports Classic, Blitz and Rampart modes.
  - Supports Steam Workshop characters.
  - Supports loot boxes from sosigs and supply crates.
  - Supports new icon IDs for constructor panels.
  - Supports new firearm tags, including country of origin.
  - Supports new TNH character UI features like scrolling.
- Added config options to make Regenerative, Cascading and Orthogonal encryptions easier in Spawnlocking mode.
- Changed Hold enemy spawning and encryption spawning to more closely follow vanilla behavior.
- Changed behavior of secondary panel spawning in Supply points for custom characters. Mostly affects Institution.
- Changed TNH character UI to show original character icon for non-Workshop characters (Workshop characters show the "holo" character instead).
- Changed TNH character UI to scroll up/down by a whole page instead of by one entry at a time.
- Only loads "Encryptions" and "Institution Constructs" config values at the start of a TNH match, so that changing them during gameplay doesn't do anything.
- Fixed supply reinforcements in big levels (Northest Dakota).
- Fixed grapple gun not spawning correctly from loot boxes.
- Fixed boss loot spawning during Hold phase.
- Fixed "Encryptions neutralized" announcement playing twice in some cases.
- Fixed typo "Encyption" in description for Blitz mode.
- Removed support for YAML. No characters on Thunderstore currently use it.

## [0.120.1] - 2026-08-24

- Fixed crash due to Steam Workshop characters with null values.
- Fixed vault guns not spawning with ammo at constructor panel.
- Fixed description in manifest.

## [0.120.2] - 2026-08-29

- Added TNHFramework Options menu board in TNH lobby.
- Fixed spawning .22 LR ammo in cases when inappropriate for item (vanilla bug).

## [0.120.3] - 2026-08-29

- Moved character holo so it doesn't clip into the new menu.
- Reverted boss fixes due to being fixed in H3VR 120p3.

## [0.121.0] - 2026-12-29

- Compiled under H3VR Update 121. No changes to TNHFramework were needed.
- Fixed bug equipping sosig clothing, which could cause brainless sosigs to spawn endlessly.
