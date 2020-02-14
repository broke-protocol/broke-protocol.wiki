* [v0.88 - The Downtown Update | 11/9/18](#v088)
* [v0.87 - The Farmland Update | 10/27/18](#v088)
* [v0.86 - The World Builder Update | 10/14/18](#v086)
* [v0.80 - The Crimes and Clothing Update | 06/17/18](#v080)
* [v0.79 - The SpecOps Update | 26/05/2018](#v079)
* [v0.78 - The Floods, Fires, Frying Pans and Job Ranks Update | 05/16/2018](#v078)
* [v0.77 - The Military Base Update | 4/3/2018](#v077)
* [v0.76 - The Sneaky Beaky Update | 3/23/2018](#v076)
* [v0.75 - The Speed Dial Update | 3/19/2018](#v073)
* [v0.74 - The Odd Jobs Update | 3/14/2018](#v073)
* [v0.73 - The Heavy Armor Update | 1/18/2018](#v073)
* [v0.72 - The Chase Camera Update | 1/11/2018](#v072)
* [v0.71 - The Reinforcements Update | 1/4/2018](#v071)
* [v0.70 - The Land, Sea, and Air Update | 12/6/2017](#v070)
* [v0.67 - The Helicopter Update | 08/26/2017](#v067)
* [v0.666 - The Electronics Update | 07/18/2017](#v0666)
* [v0.66 - The Apartments Update | 07/18/2017](#v066)
* [v0.652 - The Heavy Duty Update | 06/24/2017](#v0652)
* [v0.65 - The Gangs Update | 06/20/2017](#v065)
* [v0.64 - The Firefighter Update | 06/01/2017](#v064)
* [v0.63 - The Paramedic Update | 05/22/2017](#v063)

v0.88
=====
* Fixed connection error handling
* Tweaked packet throttling settings (crazy lag)
* Fixed off-by-one error in apartment index calculation
* Asynchronous client-side game loading
* Added Exit button during loading
* Update to latest Unity Engine release
* New weapon added (SPAS-12)
* Updated gunshop and merchant with new weapon
* New city objects, buildings, landmarks, and props
* New netcode powered by ENET (faster and more robust)
* Fixed player orientation and hit registration problems
* Increased server tickrate by 60% for more accurate player syncing
* Optimized graphics system for multithreaded performance
* Hide unselected interiors in editor
* Fixed'X' Button to nullify objects in editor
* Fixed casting exceptions in the editor
* Fixed AI getting stuck often due to new player physics
* Correctly reset AI after theyve been knocked out
* Some new buildings added to Default map
* Slight Default map waypoint tweaks to prevent stuck AI
* Spawned AI without nearby waypoints/navmesh will be destroyed
* Added map warnings for missing waypoint/door/inventory references
* Fixed ocean animation and correctly sync across client/server
* Updated VOIP library to latest release
* More accurate server player count reporting
* Slight flood chance increase
* Reduced rain audio volume a bit
* Fixed client map loading stuck after joining different servers
* Improved server data throttling during initial map transfer
* Clean up memory after map is loaded
* Don't need to sync some serverside objects with client
* Fixed duplicate items in furniture menu
* Reduced boat/plane/helo stabilizer forces
* Many road and prop mesh fixes and cleanup
* Fixed police lights stuck not rotating

v0.87
====
* Added farm props, objects, and items
* 2 new drivable off-road capable vehicles: Ute and Flatbed
* 2 new characters and clothing options: Farmer and Wrangler
* Crouching now reduces vertical recoil when firing
* Aiming improves accuracy and reduces movement speed
* Reduced iron-sight jitter
* Smooth destructible object movement
* Tweaked aircraft and boat physics for stability
* Fixed player physics to prevent sliding around on slopes
* Added search bar to prefab browser
* Fixed UI decimal inputs to work in all localisations
* Fixed World Builder memory leak when loading folders
* Fixed potential duplicate ID server crash
* Optimized many higher-order functions out of code
* Tuned max packet size for better compatibility
* Saving player data works in apartments now
* Enabled VSync by default to reduce CPU/GPU usage
* Separated Airport Gangway Connector to allow different rotations
* Small Default map tweaks at airport
* Updated to latest Unity Engine patch

v0.86
=====
* Added World Builder (accessible from main menu)
* Added custom terrain support (PNG format: RGB -> colors, alpha -> heightmap)
* Resources organazation and management system for custom map support
* Custom Server Map can be set in settings.txt configuration
* In-game map now uses textured rendering for better readability
* Map legend, NavMesh and AI generated at runtime to support custom maps
* Much improved AI vehicle NavMesh
* Updated Unity Engine to latest 2018.2.12 patch
* Fixed null parent exceptions related to growing drugs in apartments
* Added custom packet data serializer
* Occasional apartment cleanup crash with thrown objects fixed
* Fixed hidden police lights
* Lockpicked vehicles are relocked when respawning
* Fixed server window display race condition
* Optimized server data loading algorithm and packet throttling
* Cleaner object and menu instantiation code
* Using Opaque shader on placement prefabs for compatibility
* After changing maps, users saves reset position and apartment
* Added automatic refunding into bank for lost apartment items
* Fixed bug in loading wearable items from save
* Better AI cleanup if lost on NavMesh
* Spawns can now be placed within interiors

v0.80
=====
* Added Clothing Shop interior at Mega Mall Location
* Added furry handcuffs
* Added many new clothing items and models
* Added missing colliders to some objects and optimized others
* Better navmesh for AI
* Bombs/bazookas moved into a safe with 3-star Robbery crime if stolen
* Camera better matches head position during crouching
* Changing outfits can reduce wanted level
* Chest furniture inventory graphic fixed
* Chests and Safes in apartments are now private for the owner
* Cleaned up some unnecessary casting within the code
* Exploding cars no longer place a crime on the last driver
* Fixed church flickering texture
* Fixed house porch mesh error
* Fixed incorrect equipment order after adding/removing items
* Fixed occasional invisible players when apartments get cleaned up
* Fixed occasional stuck ragdoll glitch
* Fixed some jittery physics
* Fixed some wall alignment issues in office interiors
* Fixed texture compression artifacts on some items
* Fixed unable to view large inventories
* Guns and ammo no longer trigger a Contraband crime if they are licensed
* Key witness reported in crime info panel
* Many crimes reworded and reorganized
* More accurate job expiration tracking
* Morphine now gives a proper reward
* Most crimes now need a witness
* NPC Medics and Firemen properly can properly target again
* Optimized/fixed some airliner meshes
* Parked SUV moved to the pier
* Reduced Police/SpecOps NPC spawning
* Reduced rate of police entering interiors
* Removed ticketing
* Reworked map area around pizza place
* Saved player data now uses JSON format for easy editing and future-proofing
* Slightly reduced crime penalties for jobs
* SpecOps added to phone call menu
* SpecOps Color changed to desert color
* Town Hall door texture fixed
* Updated to Unity Engine 2018.1.5
* Witnesses can be killed to reduce wanted level 

v0.79
=====
* New SpecOps job available at the military base entrance
* SpecOps now must chase and eliminate the server's Most Wanted
* SpecOps and Police now allowed to enter military base
* Apartment cabinet furniture can now be used for storage
* Chest item moved into Furniture options
* Civilian AI will now flee if shots nearby
* Entering bank basement will trigger a trespassing crime for civilians
* Bandages/morphine works in vehicles now
* Slighty higher chance for NPCs helping handcuffed players
* Reduced chance of floods and slower weather cycles
* Put a hard edge on beaches making it easier to properly climb up
* NPCs filtered out from Player List menu
* Chat and Player lists use colors according to job
* Smaller chat size, longer input length, and allow rich text
* AI will reset their behaviors correctly when despawned
* Fixed crash if 2 apartment owners disconnect at the same time
* Fixed floating canal pipe
* Map legend moved left to prevent some overlapping
* Chat input moved above minimap
* Cleaner input handling
* Fixed AI despawning when starting a chase while driving
* Fixed bullet impacts floating in midair
* Fixed server crash if trading with inactive AI
* Upgraded to Unity 2018.1.2
* Filter rich text from player chat
* Some missing areas are navmeshed now 

v0.78
=====
* Added construction worker player and clothing options
* Added fire hose and uniform upgrades on firefighter rank 3
* Added flooding based on weather conditions
* Added job ranks system with payment and equipment upgrades
* Added paramedic/doctor upgrades on rank 3
* Added sheriff uniform upgrades on police rank 3
* Added swim animations and fixed Jesus effect
* Added taxi/delivery driver upgrades on rank 3
* Adding fry pan melee weapon
* AI will sometimes free innocent handcuffed players
* Car repair toolkit now works correctly
* Coroutine optimizations to reduce stutter
* Correctly cleanup apartments on disconnect
* Criminal chance of robbing items reduced
* Fires can now spread
* Fixed criminal NPCs robbing beards from people
* Fixed drug and main menu camera/audio effects
* Fixed server/client water level desync
* Game start time is now randomized
* Gang members rank up with better weapons
* Job punishment with demotion when committing crimes outside your duty
* Lower visibility during bad weather
* More reliable ragdoll handling
* More server authoritive control for modding support
* Objects far out of world bounds will be reset
* Optimized AI pathfinding
* Packet handling optimizations
* Paramedics have bandages for single use and morphine for unlimited healing
* Player have better air control again
* Players can't suicide when handcuffed now
* Players no longer take damage from water
* Police only receive a gun and license at Rank 2
* Remove extra job items on death to prevent duping
* Return to original orientation after ragdolling
* Road mesh fixes and optimized colliders
* Server IP can now be assigned via settings.txt
* Soldiers and merchants now behave correctly when jailed
* Some Special Forces use M4's
* Some volume balancing
* Stop ragdolls moving around the map
* Weather cycles last longer and higher chance for rain now

v0.77
=====
* Added 3 new vehicles: Stairway Truck, Luggage Tractor, and Army Truck
* Added 6 new characters and clothing items
* Added Combat uniforms, gear, and backpack
* Added more drinks to Delivery Driver items
* Added restricted military base area
* Added Special Forces NPC security forces
* All physical objects now have floating properties
* Backpacks now double carrying capacity
* Bank moved near center of the map
* Basketball replacing football in the jailyard
* Check before trying to enter a deactivated vehicle
* Collecting an object now equips it
* Collect money for longer basketball shots
* Correctly hide thrown entities from hand
* Entering base commits a new crime (Trespassing)
* Fixed Battle Royale circle placement and counter messages
* Fixed client crash on server join
* Fixed coroutine cannot be started server spam
* Fixed crash when loading from a dead player save
* Fixed duplicate meshes on highway ramp
* Fixed floating buoys
* Fixed massive lag due to a little packet loss
* Fixed medics not reviving players if they are handcuffed
* Fixed missing Apache particle effects and rockets
* Fixed player reset position forcing view upright during lag
* Fixed Prison escape crime while in a vehicle
* Fixed see through areas at airport
* Fixed servers running out of resources with dead clients
* Made capturing territories a bit easier
* Moved APCs, Apaches, Bazookas, and Bombs to military base
* Moved map legend to right side
* Optimized lighting systems for improved night performance
* Police and Special Forces issued gun licenses by default
* Police cars can now follow into the airport
* Reduced number of police in station
* Reorganized airport layout
* Rockets and grenades now do damage more reliably
* Servers can have long server_info message again
* Several mesh pivot fixes
* Special forces will drive Army trucks
* Thrown objects doing damage will assign a crime to its owner
* Tweaked throwable physics (can now bounce)

v0.76
=====
* Added first silenced weapon – MP5SD
* AI can now free itself from handcuffs after a couple minutes
* Improved 3rd person camera distance/focus
* Key binds now shown on Equipment Menu
* Mac-10 damage and recoil slightly increased
* Mac-10 texture uses light gray now
* Map markers forced upright
* Reset animation parameters on respawn
* Reworked electronics shop interior
* Reworked inventory menus to a grid system
* Server crash fixes
* Username field is now blank by default

v0.75
=====
* Added usable Smartphones for calling Services (more features later)
* Better inventory cleanup handling
* Car explosions do damage again
* Cash registers can now be stolen and sold at the pawn shop
* Empty cars left on roads cleared automatically for traffic
* Fixed AI pathfinding crash
* Fixed mesh error on house
* Increased some melee item ranges
* Inventory menus now shows which items are equipable
* New items and better lighting at Electronics shop
* Reduced Taser ammo price and increased supply to police
* Updated to Unity Engine 2017.3.1p4

v0.74
=====
* Added a few more shop items
* Added new T-Shirts and Varsity Jackets to some characters
* Added smoking barrels after firing weapons
* Added spacing for list menu items
* Added windows to jail to stop easy escapes
* AI passengers will react when hit now
* Better vehicle damage effects
* Code cleanup and Network optimizations
* Correct trade handling for occupied players
* Drug dealer moved near beachfront
* Fixed AI as passenger behavior
* Fixed AI unstuck behavior
* Fixed drug dealer seed counts
* Fixed highway ramp mesh alignment
* Fixed overlapping building
* Fixed player weight calculation (beards and hair now weigh 0 kg)
* Fixed stuck players and NPCs
* Gangs now swarm players attacking territories
* Higher AI spawn rate
* Improved door particle effects
* Improved map markers and legend
* Locking/Unlocking owned vehciles fixed
* Need minimum of 3 votes and 50% for a successful votekick
* New Delivery Driver Job at Pizza restaurant
* New Taxi driver job at Airport terminal
* No item load delay when entering/exiting buildings
* Police now target most wanted players
* Re-positioned game timer
* Territories only shown for gangster positions
* Unity Engine upgrade to 2017.3.1
* Vehicles reset to original lock state
* Voice-chat library update
* Weapons now correctly do damage on initial spawn

v0.73
=====
* Accurate Explosion locations on client
* Added buyable Armored Cars at the hangar and airstrip
* Added view constraints within vehicles
* AI correctly track enemies within vehicles
* Armed vehicles will shoot vehicle weapons instead of personal weapon
* Bulletholes and splatters are now hidden/culled correctly
* Corrected wheel physics force application point
* Explosions have a push force
* Explosions won’t hurt through walls anymore
* Explosive power and range increased for grenades and rockets
* First-person ragdoll camera improvements
* Fixed animation corruption if loading game from Knocked Out state
* Fixed empty furniture list after placing item in apartment
* Fixed flickering texture on PowerMainSmall building
* Fixed linux quit on server hang
* Fixed waypoints near overpass
* Flashlight lightsource now correctly at the lens
* Grenades are now illegal contraband
* Improved serverside object cleanup
* Increased gun ranges to match view distance
* Mesh fixes around overpass
* Reduced log spam from disconnects
* Reduced police spawn rate
* Removed Fire Vehicle key
* Ribbon particle effects added to projectiles
* Taser Ammo and Meth can now be placed
* Unity Engine Upgrade to 2017.3.0p2
* Vehicles have firing sounds and muzzle flashes
* Zoom reset on camera change

v0.72
=====
* Added 3rd-person camera (Cycle with C)
* Added scriptable serverside UI system (for UUH)
* AI search for waypoints improved
* AI will reset correctly if target invalid
* Allow rich text (color changes, etc.) to Server Info and Game Messages
* Better fatal error handling on the server
* Fixed AI waypoint being lost after Unstuck State
* Mayor will collect money for granting licenses
* Ragdolls stay in 1st person
* Raised cloud height
* Revert to Stable .Net 3.5
* Smoother first person weapon movement

v0.71
=====
* Added AI police entering buildings with wanted criminals
* Added female hostess character  with new clothing options
* Added map legend
* Added patrolling guards within shops
* Added Pizza Delivery car
* Added Taxi
* AI Waypoint selection optimization
* Back-end code cleanup and fixes
* Better sorted item lists
* Fixed AI police in owned apartments that might've crashed the server
* Fixed boats rocketing into the air
* Fixed crash on buying property
* Fixed menu typo in settings
* Fixed some items on the wrong physics layer
* Some map building replacements
* Updated to Unity Engine 2017.3.0p1

v0.70
=====
* Added drivable boats to docks around the city
* Added flyable Cessnas at the airport (more aircraft coming)
* Added mayor job and Town hall (1 per server)
* Added spam protection for mission and kick voting
* Added votekicking ability from Players menu
* AI aim slightly improved
* Almost doubled view/spawn distance
* Fixed AI combat range movement
* Fixed some item scales
* Gave rockets to the Apache (Default fire key: X)
* Illegal inventory items are highlighted in yellow
* Implemented water physics for anything entering the ocean
* Improved player physics standing in/on vehicles
* Kicked players now unable to rejoin for 10 minutes
* Ocean wave displacement is now synced for all players
* Players menu now lists every players job
* Reduced player air control physics
* Require licenses for gunshop entry, vehicles, planes, and boats
* Translucent clouds
* Unity Engine upgrade (.Net 4.6)
* Waves now react to weather

v0.67
=====
* Added flyable civilian and military choppers at the airport
* Fixed crate inventory saving corruption in apartments
* Fixed rendering UTF characters on overhead text
* Fixed toilet brush texture
* Improved Offline Mode reliability
* Legacy shaders for compatibility
* Minor mesh fixes and optimizations
* UI Text changes

v0.666
=====
* Added Electronics Shop interior with dozens of new gadgets to add to your apartments.
* Fixed safehouse furniture and items sometimes being lost on logging out. 

v0.66
=====
* 4-bit item indexes are hashed and can index millions of objects
* Added buyable apartments where items can be saved
* Added many new interior models/items
* AI now flee correctly after being searched
* Banning players comments their username in the file
* Better cheat detection / server reporting
* Better star rendering
* Code cleanup and optimizations
* Fixed driving AI
* Fixed particle effects (fire extinguisher)
* Fixed placing objects on ceilings
* Fixed server hit registration bug
* Fixed Stop.sh bash script on Linux
* Fixed typos in item action menu
* Following this update, saves will work across versions
* Furniture buying system implemented inside apartments
* Gangsters and criminals won’t leave vehicles to fight so much
* International fonts now work correctly
* Jail timer is now more accurate
* Login names can now have special characters
* More mesh and collider optimizations
* More reliable server connections
* Player Saves filenames are hashed for OS compatibility
* Progress bar on server join
* SERVER ADMINS: Game ports changed to 5557 and 5558
* Tweaked waterline position on some boats
* Vehicle damage is no longer a crime (to stop baiting)

v0.652
====
* Added Exit option to register window
* Added vehicles: Work Van and Humvees (check police lot and airport)
* AI will reset correctly after being jailed
* AI will Reset correctly if pathfinding to an unreachable target
* Beautified many particle effects
* Drivers may now be hurt in collisions
* Fixed abandoned vehicles disappearing if the driver exits
* Fixed AI getting stuck in reverse gear in vehicles
* Fixed bearded ladies
* Fixed being able to login twice with the same name
* Fixed player vehicle disappearing if disconnecting
* Fixed server reconnection to masterserver
* Fixed some minor mesh errors
* Fixed unhandling disconnection bug if connecting to bad server
* Memory cleanup everywhere in the code
* Muzzle flashes tweaked
* Reverted Unity version due to engine memory leak
* Stars now animated

v0.65
====
* Added AI defenders for territories
* Added job descriptions when getting new job
* Added new Punk character clothes
* Added territories that can be taken over
* AI will prefer their job uniform over civilian clothes
* Better protection against a null AI state
* Fixed and balanced spawn rates for the different jobs
* Fixed best weapon calculation for AI (will prefer guns)
* Fixed cloud rendering on some setups
* Fixed gun damaging shooter in some cases Fixed some office mesh errors 
* Fixed instantly fires and grenades causing errors on joining server
* Fixed potential server infinite loop
* Fixed registration character model sometimes stuck onscreen
* Gangs Added (Red, Green, and Blue)
* Get gang jobs by applying with the bosses (contract icons on map)
* Improved server physics handling (less flipped vehicles)
* Minor building and prop UV fixes Fixed Bazooka price (back up to 000)
* More reliable buffering data on player connection
* Police added to fire station
* Really fixed floating/underground briefcases and fires
* Reduced Drug prices so NPCs can afford them
* Reduced fire damage and range
* Stopped connection message spamming on joining server
* Updated Renderer to use DX11 by default (DX9 is still the fallback)

v0.64
====
* Added Firefighter job, uniform, station interior, extinguisher, and fire truck
* Added Fires after car explosions
* Admins can now arrest, teleport to, and remove player jobs
* AI drivers will try to stop if players in the way
* AI Firefighters will attempt to extinguish Fires
* AI now take into account their weapon range
* AI will now jump to unstuck themselves
* Can now ban servers from the master
* Cleaned up damaged shop model and UV mapping
* Cleaned up Entity Action Menu code
* Fixed Action menu bugged out after placing drug seeds
* Fixed Action menu stuck after death
* Fixed AI getting out of handcuffs after Hands Up state
* Fixed AI trying to attack/arrest itself
* Fixed Mesh Renderer references and errors on the server
* Fixed ragdolls re-animating and standing up when you’re not looking
* Fixed slow vehicle physics bugs
* Fixed some texture UVs
* Fixed stuck sprint animation in car
* Fixed vehicle quick despawning bugs
* Fixed vehicle suspensions and friction
* Game message show when out of date
* Merchants cannot be incriminated and robbed by police for their items
* Minor building clipping bugs fixed
* More reliable Server pings
* Moved drug dealer to the suburbs
* No longer lose your job equipment on death
* No more floating briefcases
* Optimized SendToAll game packets
* Ragdolls (dead and knocked out players) are now synced across network
* Reduced explosion damage and radius
* Static fonts now used for performance/missing font fixes
* Updated to latest Unity Engine 5.6.1p2
* Upgraded wearables (armor) is lost on death

v0.63
====
* Action Menu correctly disappears if not focused
* Added Defibrillator to revive knocked out players
* Added drivable Ambulance near hospital
* Added Hospital interior and items
* Added Knocked Out effect if health <= 15% (need Paramedic)
* Added Paramedic AI behaviors (will try to revive downed players)
* Added Paramedic job and uniform
* Added Tasers to police inventory (knockdown effect with range < 20ft)
* Added whitelisted servers (edit whitelist.txt & settings.txt)
* All new registered players get 000 startup cash
* Better Offline Mode startup reliability
* Better player join packet throttling
* Broken ATMs and server-side wanted levels fixed
* Can no longer enter vehicles while ragdolled
* Cars now awesomely explode after catching fire
* Changed out blocky font for more readable text
* Easier to select action on moving entities
* Explosions now do vehicle damage
* Fixed AI pawn shop navigation
* Fixed collision sounds (Police car and Soccerball) 
* Fixed hit detection against players in vehicles
* Fixed players ragdolling and stuck upright in vehicles
* Fixed server-side death handling and ‘Murder’ message spamming
* Fix for server disconnection/log spamming bug
* Fixing money duping bug with AI trading
* Hurt and Downed players are shown on minimap to Paramedics
* Improved Explosion lighting effects
* Improved suspension for heavier vehicles
* MG ammo is now illegal contraband
* No more flickering highlights in vehicles
* No more randomly negative or bonus bank balances
* Police no longer lose jobs for crimes (Need feedback on this)
* Quicker name highlighting on Players
* Reduced vehicle armor
* Reduced voice chat distance/volumeNo more message beep
* Removed default ‘admin’ from admin_list.txt
* Respawned NPCs have their crimes cleared now
* Rockets now fly straight out of the bazooka
* Security Guards now have shotguns
* Separate Vertical and Horizontal Sensitivity (allows invert mouse)
* Some item models have filled holes and correct pivots now
* Stolen parked cars don’t insta-despawn when entering a building anymore
* Strafe animation better syncs with movement
* The Battle Royale area model is hidden when radius = 0
* UI is now completely scalable with any resolution
* Your car running over others is still Murder even if you jump out