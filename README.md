# Sly-4-Manual-AP
This is a work-in-progress Manual Archipelago World for the game "Sly 4: Thieves in Time". It is currently not in any usable state at the moment (*done intentionally so that I would know where to pick back up from later*), but I'd say that about 90% of the logic is complete on it. Everything in Episode 1 is finished, along with anything related to the game's story in the rest of the Episodes. This mainly leaves figuring out the logic for the rest of the collectables in the remaining 4 Episodes, but there are also some locations that need to be cut; namely, most of the Goals/Tasks (*They're called Goals in the game, but AP tends to refer to Goals as your win condition(s), but  for now I'll continue to use the term Goal as it is used in this game and to instead call this AP World's final "goal" as its Victory Condition/Location*). 

## Fresh Save File or 100% Save File?
Short answer: a 100% or near complete save file will be required for this AP World's logic to function properly.

I did originally try to make the logic work with a fresh save file in mind, but the design didn't really match what I would think people would expect a "randomizer" would be. As such, the current region connections are a remnant of the fresh save file logic, but will be mostly removed for the fully/near complete save file logic. Doing so would allow players to play the Jobs in ANY order granted that they have the Episode unlocked and all of the requirements for said Jobs. This shouldn't really break the final Job in each Episode as they tend to have most to all of the requirements for the previous Jobs anyway. Otherwise, leaving in these connections will have every Episode feel very linear. When I learn how, I'll probably make it an option to turn these connections on and off to be more compatible w/ playing on a fresh save file.

Once this AP World becomes actually playable/testable, then I'll probably include a nearly complete save file for this game to use. This will only be useful for those playing either on a modded/homebrewed console or an emulator, so those who want a purely vanilla experience will likely need to make the save file for themselves.

## What Items & Locations are Included?
So, what is there to expect from this game's AP World? Basically, everything!!

### Locations:
- Completing Jobs and Goals (*Goals are found within Jobs; aka "Tasksanity"*)
- ThiefNet Shop
- Clue Bottles
- Treasures
- Safes (*Unlocked w/ Clue Bottle Items*)
- Sly Masks
- Trophies
- Extra Unlockables (*Unlocked w/ Sly Mask Items*)
- Pickpocket Loot
- Arcade Machines (*Unlocked w/ Treasure Items*)
- Table Tennis (*Yes, really*)

### Items:
- Power-Ups
- Clue Bottles
- Treasures (*Including Safe Treasures that also function as Power-Ups*)
- Sly Masks
- Episodes (*Via story-related items*)
- Characters
- Sly Costumes
- Filler Items include: Cosmetics, Cinematics, Chalk Talks, & Coins (*doesn't actually give you coins in the manual version*)

### Victory Locations:
Currently the only Victory Location is completing the final Job, "Déjà Vu All Over Again!", in the Paris Episode, but since the final boss is probably the lamest in the whole Sly Cooper series, I can see eventually adding in options for alternate Victory Locations, like beating specific 1 or more Boss Fights, collecting a certain number of specific Items/Locations, etc. 

## Future Plans:
Speaking of future things to maybe come, here are some more:
- Turning off specific Locations, like each of the collectables, Trophies, Pickpocketing, Arcade Machines, and Table Tennis
- Turning off specific Items, like each of the collectables, Episodes, Characters, Power-Ups, Costumes, and Filler Items
- An option for accounting/including the Pre-Order Bonus of 3 starting Extra Unlockable Locations/Items
- Additional Locations for %Completion of the whole game and for individual Episodes (*currently incompatible for using a nearly or fully completed save file*)
- An option for adding in Bentley's various Hacking Avatars & Game Modes as Progressive Items.

## Additional Notes for Players:
- This AP World is intended to be played on either a fully or nearly 100% save file! While I originally wanted to plan this out to work with a fresh, new save file, I eventually came to the conclusion that a Manual AP does not work very well when playing from a new save file for this game. As such, it is recommended that you play this Manual using a save file that has the final Job unlocked already, ideally with as little other progress as possible. I believe I should be able to post an intended save file to use for this Manual AP; I'm not sure yet, but keep an eye out for it on the Discord Thread.
- The logic for progressing through the Regions of Episodes 1 & 5 might be flawed, but idk yet (*the world hasn't been playable since realizing this possibility & writing this out*). Needs to be tested.

## Additional Notes for fellow Devs:
- The "requires" section on all of the Job & Goal Locations may not be needed as they are basically redundant with the requirements from the Regions they are a part of. But just to be safe, I included them anyway b/c I wasn't sure.
- Throughout the Game are Goals that appear multiple times in certain Jobs. At first I wasn't sure if I should count them as separate Goal Locations or not, but after 1 specific Job in Ep5 where this occurs MULTIPLE times, I decided that I am going to get rid of all of the duplicate Goal Locations and only count completing the final Goal as a valid Location. I just have not gotten around to deleting them yet.
- Throughout the JSON files I make a reference to a "Custom Debug Menu" to use. While it likely should not be nessissary for anyone to require for any part of playing or making this Manual AP World, if you are interested in checking it out a link to this mod should be posted in the main AP server's thread channel for this game.
