# 1.35
## Game Changes:
* Support for MagicaVoxel map importing
* New voxel destruction supported (configure in World Builder)
* Heightmap and Vox files can now be exported from the Builder
* New UI Radio Bar to show current channel/mode and speaking players
* Added new Radio App for phones/walkie-talkies etc.
* Added new keybind and button for changing chat mode (Z by default)
* Added bp.channel permission and command to change chat/voice channel
* Update to latest AI Pathfinding package
* Optimized NavMesh generation slightly
* More failsafe checks for pathfinding
* AI will jump if next nav point is steep (and not climbing)
* Pathfinding logging reduced to Errors Only
* Murder messages fixed in LifeSource
* Fixed potential for negative damage on explosions
* Use an optimized apartment layout for navmeshing
* Added a Submit button to TextPanel
* Fixed heightmap broken materials when more than 1 present
* Added Humanoid and Mob .blend files for cleaner modding (WIP)
* Added Modding Guide info on properly exporting from the blend files
* Offline menu works with maps with spaces in the name
* More Camera/Bounds fixes for scaled and rotated mountable mods
* Fixed trigger issues when entering/exiting hidden interior vehicles
* Sync and display HP on all ShDestroyable types like AT Guns
* Light and LensFlare texture references copied over with ReferencePrefabs
* Use climbState to adjust AI look direction during navigation
* Try to keep current Autoaim target if look input is zero
* Recoil tweaks and difficulty increased (WIP)
* Fixed some input mode desync and unnecessary network traffic
* Minor Resources lookup optimizations
* Fix NPCs following wrong waypoint types after dismounting
* Fix inventory desync when NPCs rob players
* Fixed EquipablePoser to animate with 1.3 skeletons
* Fixed echo in Settings Menu Microphone tester
* Fixed decoding multiple concurrent voice streams
* Better map/entity streaming on server entry for large data
* Fixed some minor App menu layout errors
* Minimaps will update display for each interior now
* Added Ukrainian language translations (Thanks dinizzka)
* Adjusted some volume balancing
* Unity and packages updated to latest
* Removed Herobrine

## API Changes:
* New Voxel event class added (More events coming later)
* Fixed some missing namespaces
* Use HashSet for command lookups
* Mount event implementation moved to GameSource
* Some ShGun parameters/functions moved up to ShWeapon base class
* Global/LocalChatMessage events & packets renamed to ChatGlobal/Local
* New ChatVoice event added
* New handling for ChatLocal messages depending on SvPlayer.chatMode
* SvPlayer.ResetZoom renamed to ResetMode
* Net serializer now supports ushort, int3, and Color32 for new features
* PlaceItemCount moved to SceneManager
* Heightmaps data update ('pngBytes'->'heightmapData' to update old maps)
* New 'Always Visible' Entity parameter (entities always loaded on clients)

## Todo:
* Keep an eye out for latest pathfinding package bug/crash (NPCs just stop)
Revert if necessary