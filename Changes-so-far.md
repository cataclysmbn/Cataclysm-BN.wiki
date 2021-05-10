Starts with revision 10614 (just before pockets) of CleverRaven/Cataclysm-DDA.

Gameplay:
* Victory condition: <details><summary>spoilers</summary>Somewhere in the rectangular region of the overmap from (0'0, 0'0) to (0'179, 0'179), there's a central lab (accessible from a tile named "access shaft" on z = -1) that has a red-colored "L" tile at its bottom z-level. Find the lab, reach the bottom, then either sacrifice your own life or put in a mininuke.</details>
* (Currently WIP, but already functional) Electric grid system, without use of vehicles
* Removed food freezing/heating/mushy mechanics, rot still affected by temperature. Note that freezers still working as intended and prevent rot and fires make your warm - removal affects food statuses mechanics but does not remove temperature calculation completely
* Remove obesity mechanics and most of stomach mechanics
* Removed animal waste product mechanics
* Removed random cold and flu
* Fungal spores no longer spawn fungaloids, fungal disease doesn't break arms
* Bows buffed
* Crossbows buffed, easier to craft
* Buffed drugs roughly back to their pre-nerf stats
  * Except meth, this one provides a long term (12h), weak (5 speed, 1 per) buff and prevents sleepiness
* Grab and pain penalties stack less
* Physically damaging a grabbing enemy will often break the grab (100% chance for hits taking at least 10% of max hp)
* Grabs don't affect blocking and affect dodging much less
* AoE attacks (from axes, spears and lajatangs) lose their requirements
* Winded condition removed
* Explosives rebalanced: lower ranges, blast damage rounded to 100%/50%/0%, shrapnel hits exactly once for damage not dependent on distance
* Trait costs rebalanced, combat mutations (armor, claws) improved, some "free points" traits removed
* Mutant toxins redesigned: will cause mutations once accumulated high enough, but cause no penalties
* Every character/profession can use helicopters
* Burst fire reworked: all shots fired at same accuracy, with recoil-dependent penalty to all of them. Penalty is of same magnitude as dispersion for most guns and can be 0 for lighter ones
* CBM installation is now guaranteed, but after that failure effects still may appear. So even failed operation gives bionic to player in workable condition. CBM uninstallation still can fail completely. Autodoc can't instantly kill the player due to operation failure- instead of doing fatal damage player will be infected. Damage to player body during operation failures now affected by bionic difficulty.


Quality of life:
* Crafting defaults to in inventory/on the ground, best workbench in radius is used anyway
* Can read items on the floor, in vehicles etc. Reading doesn't automatically pick up books, but leaves them on the spot.
* Crafting in progress displays time left and crafting modifiers
* Butchery uses tools in crafting radius, warns about problems
* Unloading no longer moves the item to inventory if it wasn't there before
* Can move items up and down z-levels in AIM (Advanced Inventory Management)
* Target list (during shooting and reach attacks) allows shooting through windows and above vehicles (from a turret)
* Sight range of at least 1 tile is guaranteed when not blind
* Tile memory does not decay


New content:
* Medical zombie tree, focused on debuffing
* New automated gun turrets replacing CROWS based ones. More balanced and less deadly

Performance:
* Fires do not produce hot air and smoke, no longer affected by wind
* Option to disable event bus system (in Debug tab) - removes one big cycle hog, but also achievements and statistics
* Food isn't affected by radiant heat or hot air
* Removed slow fd_clairvoyant check which only benefited Magiclysm, but slowed down everyone
* Cache list of all vehicles on map, since getting it is slow in 3D mode

Other:
* 3rd party mods translation support
* UnDeadPeople tileset included
* Restored atomic cars
* Restored MBR vests (with some rebalance). ESAPI vest removed