# 1.35
## Game Changes:
* New UI Radio Bar to show current channel/mode and speaking players
* Added new Radio App for phones/walk-talkies etc.
* Added new keybind and button for changing chat mode (Z by default)
* Added bp.channel permission and command to change chat/voice channel
* Update to latest AI Pathfinding package
* Optimized NavMesh generation slightly
* More failsafe checks for pathfinding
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
* Removed Herobrine

## API Changes:
* Fixed some missing namespaces
* Use HashSet for command lookups
* Mount event implementation moved to GameSource
* Some ShGun parameters/functions moved up to ShWeapon base class
* Global/LocalChatMessage packets renamed to ChatGlobal/Local/Voice
* New ChatVoice event added
* New handling for ChatLocal messages depending on SvPlayer.chatMode
* SvPlayer.ResetZoom renamed to ResetMode
* Net serializer now supports ushort (used for radio channels)
* PlaceItemCount now in SceneManager

## Todo:
* Test new navgen around fast food / hospital doors / bank stairs
* Force AI jump if next corner is steep (and not climbing)
* Update to latest Unity and packages
* move exportentities to gitignore
* More UITK packets for different element types
* secret cool feature B)