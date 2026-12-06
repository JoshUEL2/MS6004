# Changelog (`MS6004-Half`)

All notable Blueprint, shader, audio, and environment updates for *Between the Lines / Half* in Unreal Engine 5.9 are recorded below.

## [0.18.0] - 2026-12-06
### Added & Changed
- **Coastal Courtyard Upgrade: Docked Sailable Boat & Caribbean Island Market ("The Tourist Price") (`/Game/Maps/L_Room_Courtyard`)**:
  - Preserved the sunlit botanical courtyard (central fountain, pergola, cafe terrace, flowerbeds, 8 living visitors, and optional `BP_CourtyardBenchTrigger` reflection bench), while opening the North quay wall onto a sunlit turquoise Caribbean bay with a wooden mainland pier and seamless ocean ambience (`SW_Island_SeaAmbience`).
  - Imported 13 additional CC0 1.0 meshes into `/Game/Assets/CC0/IslandProps/` (4 `nature-kit` palms: `tree_palm`, `tree_palmBend`, `tree_palmDetailedTall`, `tree_palmShort`; plus 9 `food-kit` stall items: `coconut`, `coconut-half`, `pineapple`, `banana`, `orange`, `barrel`, `soda-bottle`, `soda-glass`, `ice-cream-cup`) and created island sea, sand, boat hull, sail, awning, chalkboard, and holiday outfit materials under `/Game/Shaders/Courtyard/`.
  - Built `/Game/Core/BP_IslandBoat` with gentle idle water bobbing, overlap prompt switching (`[E]  SAIL TO THE ISLAND` / `[E]  SAIL BACK TO COURTYARD`), and smooth 3.2 s bay crossing (`StartSailing`) carrying `BP_DreamPlayer` between the courtyard pier and the tropical island jetty.
  - Built `/Game/Core/BP_MarketQueueTrigger` and `/Game/UI/WBP_IslandMarketUI` for the **"The Tourist Price"** queue encounter (`BP_DreamPlayer.OpenIslandMarket`, `BP_DreamPlayer.HandleIslandMarketAction`): players join a live 3D queue behind their Black British holiday family (`NPC_Queue_Uncle`, `NPC_Queue_Auntie`, `NPC_Queue_Cousin`) from London, watching the queue inch forward as each relative receives `"LOCAL PRICE: $1"`, before the 3D overhead chalkboard sign (`MarketSign3D`) and UI badge flip to `"TOURIST PRICE: $5"` when `{NAME}` reaches the counter.
  - Re-targeted `MarkRoomCompleted("Courtyard")` to completion of the Island Tourist Price encounter and updated Q1 Option 5 in the ending survey (`BP_DreamPlayer.HandleEndingAction`) to `"5. THE ISLAND TOURIST PRICE"`.

## [0.17.0] - 2026-12-06
### Added, Changed & Removed
- **4-Memory Completion Tracker, Ending Reflection Screen & 3-Question Survey (`GI_DreamGameInstance`, `WBP_CaptionHUD`, `WBP_EndingReflectionUI`, `BP_DreamPlayer`)**:
  - Added a persistent top-right tracker pill (`ProgressBanner` / `Txt_Progress`: `MEMORIES: 0 / 4` through `4 / 4  |  COMPLETE`) inside `WBP_CaptionHUD`, driven by `BP_DreamPlayer.RefreshProgressHUD`.
  - Wired `GI_DreamGameInstance.MarkRoomCompleted` (`Pub`, `HouseParty`, `FamilyLunch`, `Courtyard`) and `RefreshProgressHUD` into all four room completion handlers (`HandlePubMapRegion`, `HandlePartyAction`, `HandleFamilyAction`, `HandleCourtyardAction`), updating `MPC_GlobeWorld.SpectrumBlend` (`0.25 -> 0.50 -> 0.75 -> 1.00`) as memories complete.
  - Built `/Game/UI/WBP_EndingReflectionUI` with a three-stage flow auto-triggered on returning to `L_GlobeHub` once all 4 memories are complete: (1) Closing Reflection quote (*"Mixed-race people navigate these interactions every day."*) and `{NAME}` narrative synthesis, (2) 3-question post-play evaluation survey grounded in the GDD (Procedural Rhetoric/Mechanical Frustration, Protagonist-Proxy Embodied Empathy, and Everyday Awareness), and (3) Survey Summary with `KEEP EXPLORING THE GLOBE` and `RETURN TO MAIN MENU`.
  - Added `bEndingShown`, `SurveyA1`, `SurveyA2`, `SurveyA3`, and `RecordSurveyAnswer` to `GI_DreamGameInstance`, plus `OpenEndingReflection` and `HandleEndingAction` on `BP_DreamPlayer`.
- **Map Cleanup (`/Game/Maps/`)**:
  - Removed unused legacy draft maps `/Game/Maps/L_Room_Autograph` and `/Game/Maps/L_Room_Classroom` (both verified zero referencers), leaving strictly the 6 active project maps (`L_MainMenu`, `L_GlobeHub`, `L_Room_Pub`, `L_Room_HouseParty`, `L_Room_FamilyLunch`, `L_Room_Courtyard`).

## [0.16.0] - 2026-12-06
### Added
- **Playable Level 4: *The Sunlit Courtyard* (`/Game/Maps/L_Room_Courtyard`)**:
  - Imported 18 CC0 1.0 Kenney `Nature Kit` botanical/garden props (`bridge_stoneRound`, `flower_purpleA/B`, `flower_redA`, `flower_yellowA/C`, `lily_large/small`, `plant_bushDetailed/Large/Small`, `plant_flatTall`, `grass_large`, `path_stone`, `path_stoneCircle`, `rock_largeA/B`, `fence_simpleLow`) plus 2 Kenney `Furniture Kit` garden benches (`bench`, `benchCushion`) into `/Game/Assets/CC0/CourtyardProps/` (all Nanite disabled).
  - Built an expansive open-air sunlit botanical courtyard featuring perimeter Cotswold limestone walls framed by 4 Quaternius `SM_Hub_CourtyardArch` stone archways, sandstone plaza & stepping-stone paths, an octagonal reflecting pond with a sculpted 3-tier fountain, floating lily pads, and curved stone footbridge, a shaded West timber pergola with benches, an East garden cafe terrace with inward-facing chairs and tea/cake service, 4 lush raised corner flowerbeds, perimeter shade trees, garden lanterns, `Courtyard_ExitDoor` back to `L_GlobeHub`, and 8 living visitors (6 seated across the fountain bench, pergola, North bench, and cafe table, plus 2 strolling along stone garden walkways).
  - Synthesised & imported looping garden fountain & songbird ambience (`SW_Courtyard_GardenAmbience`), and implemented the playable **"Between the Lines"** closing reflection encounter via `BP_CourtyardBenchTrigger`, `WBP_CourtyardReflectionUI` (sleek bottom lower-third card), `BP_DreamPlayer.OpenCourtyardReflection`, and `BP_DreamPlayer.HandleCourtyardAction` with personalised `{NAME}` dialogue, Sense of Self meter, 3 choice responses (`TICK 'OTHER'`, `WRITE IN BOTH`, `REFUSE THE BOX`), and `[STAND UP & BREATHE ->]` completion.

## [0.15.0] - 2026-12-06
### Added & Changed
- **Seated & Living NPCs, Chair Orientations & Reactive 3D Hair Touching (`L_Room_Pub`, `L_Room_HouseParty`, `L_Room_FamilyLunch`)**:
  - Authored 8 looping skeletal animation sequences under `/Game/Assets/CC0/Quaternius/Animations/` (`Anim_Man_SitIdle`, `Anim_Woman_SitIdle`, `Anim_Man_SitTalk`, `Anim_Woman_SitTalk`, `Anim_Man_DanceSway`, `Anim_Woman_DanceSway`, `Anim_Man_ReachHair`, `Anim_Woman_ReachHair`) on the CC0 Quaternius rigs.
  - Upgraded `BP_PubNPC_Man` and `BP_PubNPC_Woman` with instance-editable `bIsSeated`, `bEnablePatrol`, `PatrolPointA`, `PatrolPointB`, `PatrolSpeed`, `PauseDuration`, `WalkAnim`, a `SetActiveAnim` Blueprint helper, randomised playback offsets/rates so crowds never move in unison, and smooth `RInterpTo` endpoint patrols with `WalkAnim` transitions.
  - Corrected all backwards dining chairs, lounge armchairs, and sofas in `L_Room_HouseParty` and `L_Room_FamilyLunch` (plus `Pub_Chair_W1` in `L_Room_Pub` while preserving all hand-placed booth layouts) using visual-bounds-preserving rotation around each seat centre.
  - Seated NPCs naturally across pub bar stools, red corner booths, and South pub tables (`L_Room_Pub`), party lounge sofas, bar stools, and dining table (`L_Room_HouseParty`), and the Sunday roast table and sofa (`L_Room_FamilyLunch`), alongside patrolling hosts behind the bar, island, and kitchen counters.
  - Upgraded **The Uninvited Touch** (`WBP_PartyTouchUI` & `BP_DreamPlayer`) into a live 3D close-up interaction: `WBP_PartyTouchUI` now docks as a crisp bottom lower-third card, `OpenPartyMinigame` frames the player and tagged guest (`Party_HairGuest`) face-to-face as the guest plays `Anim_Man_ReachHair`, `HandlePartyAction` pushes the guest further into personal space on each choice, and `BP_DreamPlayer.ReceiveTick` animates live `HairSlot` Afro spring bounce.

## [0.14.0] - 2026-12-06
### Added
- **Playable Level 3: *Sunday Family Lunch* (`/Game/Maps/L_Room_FamilyLunch`)**:
  - Imported 20 CC0 1.0 Kenney `Food Kit (2.0)` Sunday roast and cooking models (`turkey`, `meat-cooked`, `meat-ribs`, `pot-stew`, `bowl-soup`, `salad`, `bread`, `corn`, `pepper`, `shaker-pepper`, `pepper-mill`, `plate-dinner`, `plate`, `wine-red`, `wine-white`, `cup-tea`, `pie`, `cake`, `frying-pan`, `knife-block`) into `/Game/Assets/CC0/FamilyProps/SM_Fam_*` (all Nanite disabled).
  - Built a bright, sunlit family dining and kitchen interior featuring honey-oak and cream tiled flooring, sage-green kitchen cabinetry and serving island (fridge, stove, hood, sink, microwave, coffee maker, toaster, bar stools, pie, cake, teapot), centre banquet dining table with burgundy runner, 8 chairs, full place settings and Sunday feast, sunlit North patio doors, framed family portraits, cosy West family lounge, South entry hallway with open stairs and `Family_ExitDoor` back to `L_GlobeHub`, and 8 animated Black-side family NPCs (`BP_PubNPC_Man`, `BP_PubNPC_Woman` in warm yellow/terracotta/sage/burgundy/ivory outfits with rich dark brown skins and dark hair).
  - Synthesised & imported looping sunny family-kitchen ambience (`SW_Family_SundayAmbience`), and implemented the playable **"The Table"** Sunday lunch conversation minigame via `BP_FamilyTableTrigger`, `WBP_FamilyLunchUI`, `BP_DreamPlayer.OpenFamilyLunch`, and `BP_DreamPlayer.HandleFamilyAction` with personalised `{NAME}` family teasing, Ease at the Table meter, 3 response choices (`TRY THE PEPPER SAUCE`, `MATCH THEIR ACCENT`, `LAUGH IT OFF`), and `[CLEAR YOUR PLATE ->]` return flow.

## [0.13.0] - 2026-12-06
### Added
- **Playable Level 2: *The House Party* (`/Game/Maps/L_Room_HouseParty`)**:
  - Downloaded & imported 14 CC0 1.0 Kenney `Food Kit (2.0)` models (cups, wine glasses, soda cans, pizza boxes, bowls, fries, donuts, plates, ketchup) plus 43 additional CC0 Kenney `Furniture Kit` models into `/Game/Assets/CC0/PartyProps/` (all Nanite disabled).
  - Built a detailed multi-zone open-plan student house interior featuring an entry hallway (doormat, coat rack, side table, drinks crate, open wooden staircase, `Party_ExitDoor` back to `L_GlobeHub`), West lounge & media wall (indigo feature wall, glowing cyan LED strip, flatscreen TV, stereo speakers, bookcase with books, modern sofas with scatter pillows, glass coffee tables loaded with snacks and drinks), North-West DJ corner (laptop desk, radio, monitor & floor speakers, glowing magenta LED strip, disco lighting), East fitted kitchen & drinks island (fridge, electric stove & hood, sink, microwave, coffee machine, toaster, upper cabinets with warm amber strip, 4 bar stools, stacked pizza boxes and drinks spread), South-East dining nook, moonlit North patio glass doors, and 10 animated party NPCs (`BP_PubNPC_Man`, `BP_PubNPC_Woman` in vibrant party outfits).
  - Synthesised & imported looping muffled bass house-party ambience (`SW_Party_MuffledBeat`) and vinyl-skip cue (`SW_Party_RecordScratch`), and implemented the playable **"The Uninvited Touch"** boundary minigame via `BP_PartyGuestTrigger`, `WBP_PartyTouchUI`, `BP_DreamPlayer.OpenPartyMinigame`, and `BP_DreamPlayer.HandlePartyAction` with personalised `{NAME}` dialogue, Personal Space meter, 3 response choices (`STEP BACK`, `PLEASE DON'T TOUCH`, `LAUGH IT OFF`), and `[STEP OUTSIDE ->]` completion.

## [0.12.0] - 2026-12-04
### Changed
- **CC0 Equirectangular World Map & Accurate Regional Pins (`T_Pub_WorldMap` & `WBP_PubMapUI`)**:
  - Upgraded `/Game/Assets/Pub/T_Pub_WorldMap` from procedural landmass polygons to the CC0 1.0 Natural Earth `BlankMap-Equirectangular` coastline base from Wikimedia Commons, styled for the pub interior with regional & oceanic labels (`NORTH AMERICA`, `SOUTH AMERICA`, `UK`, `EUROPE`, `CARIBBEAN`, `WEST AFRICA`, `EAST AFRICA`, `SOUTHERN AFRICA`, `MIDDLE EAST`, `SOUTH ASIA`, `EAST ASIA`, `OCEANIA`, `PACIFIC OCEAN`, `ATLANTIC OCEAN`, `INDIAN OCEAN`).
  - Realigned all 5 interactive buttons, red pushpins, and connecting thread overlays (`String_Atlantic`, `String_Africa`) in `WBP_PubMapUI` to matching equirectangular coordinates.

## [0.11.0] - 2026-12-04
### Changed
- **Explorable Four-Quadrant Globe Hub, Reverted Pub Tavern & Connected Cobblestone Paths (`L_GlobeHub`)**:
  - Replaced the linear East/West main road strip with a full 2D-wrapped (`7200 x 7200 cm` in both `X` and `Y`) explorable globe dividing the 4 major settings across all 4 quadrants:
    - **Night SW (`(-1450, -1650)`)**: Reverted `HubBuilding_Pub` to Quaternius CC0 `SM_Hub_Pub` (`Pub_Tavern`) tucked into a secluded woodland clearing with garden benches, flanking lanterns, and a ring of pines and oaks.
    - **Night NW (`(-2150, +1650)`)**: **The House Party** (`building-type-q`, disco windows) set inside an 8-house Moonlit Village cluster with a local village street, flush fenced backyards, and cobblestone porch stepping stones.
    - **Day NE (`(+1550, +1750)`)**: **Sunday Family Lunch** (`building-type-t`) set inside an 8-house Sunlit Neighbourhood cul-de-sac cluster with flush fenced backyards and cobblestone porch stepping stones.
    - **Day SE (`(+2150, -1550)`)**: **Daytime Courtyard** (`Courtyard_Arch`) set inside a park promenade with courtyard fencing, seating benches, and shade oak.
  - Built an interconnected network of 310 winding `SM_Hub_PathStone` cobblestones radiating out from the central **Twilight Crossroads** plaza `(0, 0)` across all 4 settings, 4 scenic stone parks (West Moonlit Park, East Sunlit Park, North Twilight Park, South Twilight Glade), intentional open meadows, and 187 full-globe scattered trees + 51 boulders with zero road/stone Z-fighting.

## [0.10.0] - 2026-12-04
### Added & Changed
- **Flat Editor Viewport Shader + Runtime Curvature (`MPC_GlobeWorld` & `BP_DreamPlayer`)**:
  - Set `MPC_GlobeWorld` default `CurvatureStrength = 0.0` so the Unreal Editor viewport renders `L_GlobeHub` completely flat for comfortable map editing, while `BP_DreamPlayer.ReceiveBeginPlay` sets `0.00026` at runtime inside `L_GlobeHub` and `0.0` inside interior rooms.
- **Playable Level 1: *The Local Pub* (`/Game/Maps/L_Room_Pub`)**:
  - Imported 12 CC0 Kenney `furniture-kit` meshes into `/Game/Assets/CC0/PubProps/` and built a warm, dark-timber British pub interior with burgundy-and-gold diamond carpet, oak wainscoting, dado rails, ceiling beams, amber street windows, long mahogany-and-brass bar counter with stools and shelves, corner booth with oxblood sofa, framed World Map wall canvas (`T_Pub_WorldMap`), centre lounge tables, bookcase, warm amber point lights, `SW_Pub_WarmAmbience` loop, `Pub_ExitDoor` back to `L_GlobeHub`, and 6 animated Quaternius pub NPCs (`BP_PubNPC_Man`, `BP_PubNPC_Woman`: bartender waving behind the bar, Regular waving at the corner booth, and 4 bar/lounge patrons).
  - Implemented the interactive **"Where Are You Really From?"** corner booth minigame via `BP_PubBoothTrigger`, `WBP_PubMapUI`, `BP_DreamPlayer.OpenPubBoothMap`, and `BP_DreamPlayer.HandlePubMapRegion` with procedural gibberish voice (`SW_Pub_SpeechBlabber`), personalised `{NAME}` Regular dialogue, escalating pushback when clicking `UK`, compromise red pushpin + thread reveal on other regions (`Caribbean`, `W. Africa`, `Europe`, `N. America`), and a `[FINISH PINT ->]` return trigger.

## [0.9.0] - 2026-12-04
### Changed & Fixed
- **Camera Pitch Limits, Gentler Curvature & Zero Pop-In (`BP_DreamPlayer` & `L_GlobeHub`)**:
  - Eased `CurvatureStrength` on `MPC_GlobeWorld` and `L_GlobeHub` from `0.00038` to `0.00026` for a smoother horizon curve.
  - Tuned `BP_DreamPlayer.CameraBoom` (`TargetArmLength = 395.0`, `SocketOffset.Z = 52.0`, `bDoCollisionTest = False`) and clamped `PlayerCameraManager` vertical pitch (`ViewPitchMin = -36.0`, `ViewPitchMax = 10.0`) so looking upward frames the character's head/afro cleanly without swinging underneath the ground plane.
  - Set `BoundsScale = 12.0` on `Hub_EarthGround`, all landmarks, doors, and `BP_HubInstancer` batches, and widened `+-7200` seam-wrap overlaps (`abs(x) > 900`) to eliminate harsh frustum pop-in/out when walking.
- **British Pub Replacement, Connected Paved Town Roads & Flush Backyard Fences**:
  - Replaced the pub landmark with CC0 Kenney `City Kit (Commercial)` `building-h.glb` (`SM_Hub_PubBritish`) paired with `MI_PubBritish_Warm` (green canopy awning and warm amber glowing windows).
  - Connected Night Town and Day Town with a continuous curved suburban paved main road (`SM_Road_Short` tiled every `200 cm`) plus garden path spurs (`SM_Path_Short`) to every landmark and neighbour house.
  - Corrected `SM_Fence_3x3` and `SM_Fence_2x3` open-face orientations (`0 deg` North / `180 deg` South) so backyards sit flush against the rear walls of House Party, Sunday Family Lunch, the Daytime Courtyard, and town houses.

## [0.8.0] - 2026-12-04
### Added & Changed
- **2 Night / 2 Day Towns, Updated Room Meshes & Backyards (`L_GlobeHub`)**:
  - Updated hub landmarks to match the revised 2 Night / 2 Day structure: **The Local Pub** (`SM_Hub_Pub`, Night `X = -900`), **The House Party** (`building-type-q` 2-storey modern student house, Night `X = -2250`, fenced backyard + glowing disco windows), **Sunday Family Lunch** (`building-type-t` 2-storey family home, Day `X = +1150`, fenced backyard + bench), and **Daytime Courtyard** (`Courtyard_Arch` CC0 Quaternius stone arch, Day `X = +2550`, fenced open-air garden courtyard + benches + shade tree).
  - Built `/Game/Shaders/M_CurvedSuburbanTown` with `MF_CurvedWorld` curvature, linear blue-glass masking, warm amber window glow (`MI_Town_NightWarm`), and time-animated per-window multicoloured disco lighting (`MI_HouseParty_Disco`).
  - Added two curved residential neighbour towns (6 Night houses with warm glowing windows + fences, 6 Day houses + fences) connected by continuous `SM_Hub_PathStone` paths.
  - Created base starter levels `/Game/Maps/L_Room_FamilyLunch` and `/Game/Maps/L_Room_Courtyard` wired to `Hub_Door_Room_FamilyLunch` and `Hub_Door_Room_Courtyard`.
  - Fixed `WBP_CaptionHUD` font reference to `/Game/UI/Fonts/Font_KenneyFuture` and assigned curved `M_StylisedBase` instances (`MI_Nature_*`) to all Nature Kit trees and rocks so zero props float above the curved horizon.

## [0.7.0] - 2026-12-03
### Changed
- **Option 1 Character Creator (Always-Mixed Avatar + Forced Binary Ethnicity Form)**:
  - Updated `BP_CharPreview.ApplyPreviewConfig` and `BP_DreamPlayer.ApplyAvatarAppearance` so both Male (`BusinessMan`) and Female (`AnimatedWoman`) avatars consistently keep the warm mixed-race skin tone (`M_QuatMod_Skin`) and flat-faceted geometric Afro (`SM_QuatMod_Afro`) across the Character Creator and dream hub.
  - Updated `WBP_CharacterCreator` from literal Skin/Hair toggles to a forced binary Ethnicity classification (`WHITE` / `BLACK` buttons, snapping midpoint slider error `"BINARY CLASSIFICATION ONLY - NO MIDPOINT"`, collapsed obsolete hair controls, and `"CLOSE ENOUGH ->"` button).
  - Wrapped `/Game/UI/Fonts/F_KenneyFuture` (`FontFace`) inside a runtime `UFont` asset `/Game/UI/Fonts/Font_KenneyFuture` and applied it cleanly across `WBP_CharacterCreator` and `WBP_CaptionHUD`.

## [0.6.0] - 2026-11-29
### Added & Changed
- **GDD Night/Day Globe Alignment & Connecting Paths (`L_GlobeHub`)**:
  - Repositioned the 4 GDD dream landmarks to match their exact GDD hemisphere assignments: **The Local Pub** (`SM_Hub_Pub`, `X = -850`), **The House Party** (`SM_Hub_House`, `X = -1950`), and **The Autograph Line** (`SM_Hub_Stage`, `X = -3050`) on the **Night** side (`X < 0`), and **The Essay Stamp / Classroom** (`SM_Hub_School`, `X = +1800`) on the **Day** side (`X > 0`), all curving via `MF_CurvedWorld` (`MPC_GlobeWorld` `CurvedWPO`) and linked by continuous `SM_Hub_PathStone` cobblestone paths.
- **CC0 Stylised UI Font, `[E]` Door Prompts & Base Room Levels**:
  - Imported CC0 1.0 `kenvector_future.ttf` (`Kenney Fonts`) into `/Game/UI/Fonts/F_KenneyFuture` and applied it to `WBP_CaptionHUD` (`Txt_Caption`, `Txt_ControlHint`, and `DoorPromptBanner` / `Txt_DoorPrompt`).
  - Wired `BP_DreamDoor` overlap events and `BP_DreamPlayer` `IA_Interact` (`E` key) to display `[E] PRESS E TO ENTER ...` and call `OpenLevel` into the 4 newly created base room levels: `/Game/Maps/L_Room_Pub`, `/Game/Maps/L_Room_HouseParty`, `/Game/Maps/L_Room_Classroom`, and `/Game/Maps/L_Room_Autograph` (with `CurvatureStrength` automatically flattened to `0.0` inside interiors).

## [0.5.0] - 2026-11-29
### Verified & Changed
- **Full CC0 1.0 Licence Verification & Direct Referencing**:
  - Verified live via official Poly Pizza, Kenney, and OpenGameArt pages and pack `License.txt` files that 100% of external 3D models, audio tracks, and UI sound effects imported into the project are released under **CC0 1.0 Universal (Public Domain Dedication)**.
  - Updated `ASSET_CREDITS.md` and `Asset_References_and_Credits.docx` with direct official URLs, verified creator names (`Quaternius`, `iPoly3D`, `Kenney`, `Yoiyami`, `KiluaBoy`, `syncopika`, `Thimras`), source filenames, exact Unreal Engine `/Game/...` asset paths, and a dedicated catalogue of student-authored original assets.
  - Removed obsolete prototype packs (`blocky-characters`, `mini-characters-1`, `fantasy-town-kit`, `food-kit`, `poly-pizza-cc0`, `quaternius-universal-animations`, `quaternius-universal-base-characters`, and unused GLBs) from `ExternalAssets_CC0/` and detached legacy `SK_Player_BlockyA` / `SM_Hair_Straight` struct defaults from `ST_AvatarConfig`.

## [0.4.0] - 2026-11-28
### Added
- **Gender & Name Character Creator Selectors**:
  - Downloaded and imported CC0 Quaternius `AnimatedWoman.glb` (`Casual_Body`, `Casual_Head`, `Casual_Legs`, `Casual_Feet`, `Walk`, and `Idle_Neutral` clips) into `/Game/Assets/CC0/Quaternius/Modular/Woman/`, sharing dynamic `M_QuatMod_Skin` skin-tone customisation and geometric Afro (`SM_QuatMod_Afro`) support alongside `BusinessMan`.
  - Added `PlayerGender`, `PlayerName`, `SetPlayerGender`, `SetPlayerName`, and `FormatNarrativeText` (`{NAME}` template substitution) to `GI_DreamGameInstance`.
  - Updated `WBP_CharacterCreator`, `PC_MainMenu`, and `BP_CharPreview` with `ET_PlayerName` text input and `MALE` / `FEMALE` selector buttons, wired dynamically into `WBP_CaptionHUD` zone captions and `BP_DreamDoor` overlap prompts.
- **Dynamic Day / Sunset / Night / Sunrise Skybox & Ambience**:
  - Created inverted UV sphere `/Game/Assets/Earth/SM_GlobeSkybox/StaticMeshes/SM_GlobeSkybox` (`4500 cm` radius, zero collisions), equirectangular starfield/crescent-moon texture `/Game/Shaders/T_NightStars`, and unlit material `/Game/Shaders/M_GlobeSkybox` driven by `SunHeight` and `TwilightFactor` in `/Game/Shaders/MPC_GlobeWorld`.
  - Downloaded and imported CC0 night cricket ambience (`/Game/Audio/Ambience/SW_Amb_NightCrickets` by `syncopika`) and daytime birdsong ambience (`/Game/Audio/Ambience/SW_Amb_DayBirds` by `Thimras`), crossfading dynamically on `BP_DreamPlayer` Tick as the player crosses between dark and light hemispheres.

### Changed
- **Fixed Curved World Shader Pin (`CurvedWPO`)**:
  - Corrected `MP_WORLD_POSITION_OFFSET` material connections across `M_SplitEarth`, `M_CurvedHubBuilding`, and `M_CurvedDoorGlow` to wire `MF_CurvedWorld` output pin `'CurvedWPO'`.
  - Disabled Nanite on Nature Kit props (`SM_Tree_Oak`, `SM_Tree_Cone`, `SM_Tree_Default`, `SM_Rock_SmallA`) and assigned full material slots so all props bend smoothly with the globe horizon without floating artifacts.
- **Smaller 30-Second Globe Hub (`7200 x 7200 cm`) with Only 4 Buildings**:
  - Tuned `BP_DreamPlayer` walk speed to `240.0 cm/s` (`30.0 s` full circumference loop), matched `Walk` animation play rates (`1.92x` Male, `2.40x` Female scaled cleanly by velocity), and ensured immediate `Idle_Neutral` playback when stationary.
  - Rebuilt `SM_EarthGround` as an `80x80` high-density ground mesh (`6,561` vertices) snapping beneath the player over an invisible solid `Hub_WalkFloor` collider, paired with `M_SplitEarth` (`Day`, `Night`, and a crisp copper-amber transition seam along `X = 0` and `X = +-3600`).
  - Placed strictly the four enterable buildings (`SM_Hub_Pub` at Sunset, `SM_Hub_House` at Daytime, `SM_Hub_School` at Midnight Night, and `SM_Hub_Stage` at Sunrise) using nearest-image coordinate wrapping with zero cloned duplicate buildings.

## [0.3.0] - 2026-11-26
### Added
- Built seamless curved Animal Crossing globe hub (`/Game/Maps/L_GlobeHub`) with four CC0 buildings (`SM_Hub_Pub`, `SM_Hub_House`, `SM_Hub_School`, `SM_Hub_Stage`), cobblestone paths (`SM_Hub_PathStone`), flanking lanterns (`SM_Hub_Lantern`), trees, shrubs, rocks, and warm doorway lighting on `BP_DreamDoor`.

## [0.2.0] - 2026-11-26
### Added
- Replaced prototype block avatar with Quaternius `BusinessMan.glb` (CC0 1.0), dynamic `M_QuatMod_Skin`, and flat-faceted `SM_QuatMod_Afro`.
- Built cosy architectural mirror dressing room in `/Game/Maps/L_MainMenu` (`WBP_MainMenu`, `WBP_CharacterCreator`, `BP_CharPreview`).

## [0.1.0] - 2026-11-25
### Added
- Initial UE 5.9 `ms6004` project scaffolding, CC0 Kenney/OpenGameArt asset pipeline, binary `ST_AvatarConfig` validation sliders, Enhanced Input character controller, and `ASSET_CREDITS.md` documentation.
