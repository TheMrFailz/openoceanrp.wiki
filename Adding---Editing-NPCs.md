# Overview:
There's a number of "NPCs" added / included with OORP to help you facilitate RP stuff. In particular there's a fish market, smugglers, vehicle shops, and more. Additionally you can add your own custom NPCs from other addons or your own to mix things up a bit.

To start, head over to the npcspawn.lua file in openoceanrp/gamemode. Any edits that are performed may require refreshing the main init.lua file if you're already running an instance of the game (usually done by resaving init.lua). ~Also, due to some old code that may or may not be removed by the time you're reading this fishing will probably break until you restart the game / level.~ Haven't fixed this yet but there's a command now to force reload the fishing code so that it stops being broken. Just type "fixfishtable" in server console (or your normal one if you're running this locally).

# Adding NPCs:
Under the table "npcoorptable" you'll see multiple entries, this is where you add your npc to get it to automatically spawn. The format is as follows:
> {"fishdude", "Fish Market (RH)", Vector(-9944.103516, 13818.609375, 0.320469), Angle(4.290401, -43.788239, 0.000000)},
* The first section, "fishdude" is the entity class name. You can get this from either the entity's folder name or by right clicking the entity in the spawn menu and hitting copy. This will work with gamemode or custom npcs.
* The second section, "Fish Market (RH)", is the entity's print name. This currently isn't used anywhere so use it to keep track of which entity is which.
* The final two segments are entity position and entity angle. Use the "getpos" command in console to find the arguments for these. I recommend lowering the z axis position by ~60 units to get their feet on the floor.

**_To do: Add list of default npc classes with descriptions._**
