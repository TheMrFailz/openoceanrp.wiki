# Overview:
There's a number of "NPCs" added / included with OORP to help you facilitate RP stuff. In particular there's a fish market, smugglers, vehicle shops, and more. Additionally you can add your own custom NPCs from other addons or your own to mix things up a bit.

To start, head over to the npcspawn.lua file in openoceanrp/gamemode. Any edits that are performed may require refreshing the main init.lua file if you're already running an instance of the game (usually done by resaving init.lua). Also, due to some old code that may or may not be removed by the time you're reading this fishing will probably break until you restart the game / level.

# Adding existing NPCs:
Under the table "npcoorptable" you'll see multiple entries, this is where you add your npc to get it to automatically spawn. The format is as follows:
> {"fishdude", "Fish Market (RH)", Vector(-9944.103516, 13818.609375, 0.320469), Angle(4.290401, -43.788239, 0.000000)},