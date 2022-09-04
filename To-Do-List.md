# 1.3
## Done:
* New Unity UI Toolkit support for UI/HUD rendering and input handling
* Many new events added for modding support
* New CustomPacket event for pre-login UI handling
* New WarSource example PVP plugin with custom skins/loadouts and login flow
* API: [Target] attribute deprecated, Override new Events classes for custom handling
* API: Should call 'Parent' (base) method inside all relevant events manually
* All Managers and World classes are now Singletons with Instance accessors
* Manager reference no longer passed to Manager events (use Singleton classes)
* BPAPI changed to static class
* GroupManager -> GroupHandler for consistency with other static classes
* BrokeProtocol.API.Types namespace removed
* Player Maintenance loop moved to GameSource
* All crime, jail, and police handling moved to GameSource
* Garage doors can now be used outside of Private Apartments for Parking Garages, etc.
* Garage doors now check for key in inventory when parking like normal doors
* Fixed TriggerBox/Sphere color initialization
* Added gizmo icon to Triggers so they're always visible even with clear alpha
* Fixed some World Builder cleanup leaks on exit
* Dropping items sets the 'spawner' field on entities (for modding)
* Added customData field to ConnectionData for pre-join modding
* Added World Builder warning when other door reference is set incorrectly
* Fixed NavMesh volume check to include all interiors
* Fixed many modded (custom scaled) vehicles unable to park in garages
* Multiple progress bars can be used simultaneously (with IDs)
* Removed GroupIndex.Gangster (just use 'Criminal' now)
* Territory capturing and logic moved to GameSource
* Login/Register Flow completely moved to GameSource for modding
* New Territory Prefab (old maps should be updated with new territories)
* Jail, RestrictedArea, ThrowableTarget, Repair, Rearm prefabs converted to normal Triggers
* Fixed damage inflicted at hostage when firing at mounted player
* Removed Missions for now
* Fixed voice volume not being applied correctly
* Removed ShScalable class (Every object can now be scaled in World Builder and API)
* All object types have a Data field now (use in World Builder and in API)
* Null strings are now handled by the network serializer as empty strings
* Fixed MilkCarton and Bloodbag textures
* Fixed SmashedCar mesh errors
* Fixed potential reload clip count error (Thanks @2140)
* Fixed Targeting reticle drawn in opposite direction too
* Translucent materials now rendered even on mobile shaders
* Fixed some Trigger/collider manipulation exploits/bugs
* Environment color commands now accept byte values or hex color codes
* Stop all entity coroutines immediately on destruction (prevent some race conditions)
* Multiple TextPanel stacking supported with IDs, better cursor support, and color parsing
* Multiple Menu stacking supported in a similar way with IDs
* API: Must manually call SvDestroyMenu(id) (except when showing a new menu with the same ID)
* Added Toggle Cursor binding in Controls (only necessary for Text Panels now)
* Human/Mob meshes updated for better Blender compatibility
* Data string field restored after entity respawns (Thanks @Olivrrr)
* AI navigation improvements and new API fields related to pathfinding
* AI can now navigate through doors
* More aggressive AI gang war behavior
* Random spawning logic moved to GameSource
* Tracer audio effect added and delay sprite rendering
* Added SetMaxSpeed() to ShMovable class (for modding)
* Default groups.json modified to give Offline players (Host) all commands
* AI States moved to GameSource for full modding support (additive or override)
* Added Microphone input selection and Test button to Settings
* Moved Language setting to Main Menu with flags replacing Text
* Language setting shared on playerlist to aid communication/RP
* Added ExecutionMode.Additive (similar to Override except overridden events are still executed)
* Removed ExecutionMode.Final (easy to abuse/misuse)
* All events can now return a boolean to stop execution other functions on that same event chain
* AI will select best Attachments in SetBestWeapon/Equipable
* World Builder Focusing will update interior to match focused object
* World Builder File Dialog Save/Load button changes appearance based on filepath
* Include MSVC Runtime with game (fix voice chat issues)
* Territories can be named on the map now
* Rebalanced all audio levels
* AI will block and zoom with weapons again
* More robust entity initialization for better modability
* Connection related data like deviceID and passwordHash moved to svPlayer.connectData
* Networking and memory optimizations
* Always clear injuries and restore stats on calling Spawn

## Todo:
* WarSource AI and logic
* test inventory/shop changes and all entity button actions
* More UITK packets for different element types
* Send Change and Click events as packets
* fix recoil when holding down after empty clip
* docs are showing showing 'packages' instead of namespaces (fix/revert the java/c# setting)
* Update UI toolkit docs and remove CEF references
* Update unity to latest
* Test mic selection on Android