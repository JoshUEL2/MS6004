# CC0 3D & Audio Asset References and Credits (`MS6004-Half`)

All downloaded 3D model and audio packs below are released under the **CC0 1.0 Universal (Public Domain Dedication)** licence by **Kenney** (`kenney.nl`) and **OpenGameArt.org** contributors. Raw downloaded archives have been extracted into `ExternalAssets_CC0/` (gitignored locally so only imported Unreal `.uasset` files are tracked cleanly inside `Content/`).

## CC0 3D Asset Packs (Kenney.nl)

| Pack Name | Author | Official URL | Licence | Downloaded | File Counts & Formats | Use in *Between the Lines / Half* |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Blocky Characters** | Kenney | https://kenney.nl/assets/blocky-characters | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 18 `.fbx`, 18 `.glb`, 18 `.obj` (Imported `SK_Player_BlockyA`, `SK_NPC_BlockyB` into `/Game/Assets/CC0/Characters/`) | Modular low-poly Rec-Room / SUPERHOT-style player & NPC character meshes with animations supporting skin/shirt tinting and swappable hair/accessory sockets |
| **Mini Characters 1** | Kenney | https://kenney.nl/assets/mini-characters-1 | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 43 `.fbx`, 43 `.glb`, 43 `.obj` (Imported NPCs + `SM_Acc_Glasses`, `SM_Acc_Sunglasses` into `/Game/Assets/CC0/Accessories/`) | Stylised low-poly NPCs & animations for dream rooms, plus wearable eyewear accessories in the Character Creator |
| **Furniture Kit** | Kenney | https://kenney.nl/assets/furniture-kit | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 140 `.fbx`, 140 `.glb`, 140 `.obj` | Main menu backdrop stage, pub booth tables/stools, house party sofa/lamps, classroom student desks/chairs, and signing tables |
| **Food Kit** | Kenney | https://kenney.nl/assets/food-kit | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 200 `.fbx`, 200 `.glb`, 200 `.obj` | Pub drinkware/plates and house party cups/bottles/snacks |
| **Nature Kit** | Kenney | https://kenney.nl/assets/nature-kit | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 329 `.fbx`, 329 `.glb`, 329 `.obj` | Stylised low-poly trees, rocks, bushes, and flowers populating the Main Menu stage and Split Earth Hub |
| **City Kit (Commercial)** | Kenney | https://kenney.nl/assets/city-kit-commercial | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 41 `.fbx`, 41 `.glb`, 41 `.obj` | Low-poly doorways, shopfronts, signs, and awnings for the glowing Dream Doors placed around the Earth Hub |

| **Universal Base Characters** | Quaternius | https://quaternius.itch.io/universal-base-characters | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 26 `.fbx`, 18 `.gltf` (Imported native glTF meshes `SuperHero_Male`, `Superhero_Female`, `Eyes`, `Eyebrows`, and 4 hairstyles into `/Game/Assets/CC0/Quaternius/`) | Geometric low-poly human player builds (`TYPE A` / `TYPE B`), facial detail slots (`EyesSlot`, `EyebrowsSlot`), and swappable hairstyles (`Parted`, `Buns`, `Long`, `Buzz`) |
| **Universal Animation Library** | Quaternius | https://quaternius.itch.io/universal-animation-library | CC0 1.0 Universal (Public Domain) | 26 Nov 2026 | 1 `.glb` (`UAL1_Standard.glb`, imported `UAL1_StandardIdle_Loop` and `UAL1_StandardWalk_Loop` into `/Game/Assets/CC0/Quaternius/UAL_GLB/`) | Full-body relaxed `Idle_Loop` and `Walk_Loop` animation clips shared seamlessly via compatible skeletons across `BP_CharPreview` and `BP_DreamPlayer` |
| **Headphones** | CreativeTrio (Poly Pizza) | https://poly.pizza/m/PSsWSIAYIL | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 1 `.glb` (Imported `SM_Acc_Headphones` into `/Game/Assets/CC0/Accessories/`) | Wearable CC0 headphones accessory in the Character Creator |

## CC0 Sound Effects & Music

| Asset / Pack Name | Author | Official URL | Licence | Downloaded | Imported UE 5.9 Assets (`/Game/Audio/`) | Use in *Between the Lines / Half* |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Interface Sounds** | Kenney | https://kenney.nl/assets/interface-sounds | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 100 `.ogg` (Imported `SW_UI_Hover`, `SW_UI_Select`, `SW_UI_Error`, `SW_UI_Confirm`) | UI swatch selection, hover rotation ticks, confirmation chimes, and the Missing Slider midpoint error buzz |
| **UI Audio** | Kenney | https://kenney.nl/assets/ui-audio | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 52 `.ogg` (Imported `SW_UI_Click`) | Menu button clicks and navigation feedback |
| **First Light Particles - CC0 Atmospheric Piano/Ambient Track** | Yoiyami | https://opengameart.org/content/first-light-particles-%E2%80%93-cc0-atmospheric-pianoambient-track | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | `SW_Music_MenuDream` (`.wav`, looping) | Ambient piano/dream background loop on `L_MainMenu` and the Character Creator |
| **Sunset Walk / Ambient / Quiet / Sweet / Loop** | KiluaBoy | https://opengameart.org/content/sunset-walk-ambient-quiet-sweet-loop | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | `SW_Music_GlobeHub` (`.wav`, looping) | Looping ambient soundtrack on the Split Globe Hub (`L_GlobeHub`) |

---

## Notes on Style Integration
* Imported world props use Material Instances of `M_StylisedBase` (`Content/Shaders/`), unifying surface shading into a crisp Rec-Room / SUPERHOT low-poly aesthetic and attaching the `MF_CurvedWorld` World Position Offset node so props curve seamlessly across the Earth Hub and flatten inside interior rooms.
* Playable characters in the Character Creator and Hub use `M_AvatarHero` (`MI_AvatarHero_Male`, `MI_AvatarHero_Female`) driven by barycentric UV region masks (`T_Mask_Male`, `T_Mask_Female`), enabling live Blueprint-driven skin-tone and shirt-colour customisation alongside dark tailored trousers and clean sneakers.
* The Main Menu and Character Creator stage (`/Game/Maps/L_MainMenu`) uses student-authored architectural studio meshes (`SM_StudioCyclorama`, `SM_StudioPlinth`, `SM_PlinthRing`) and materials (`M_StudioCyclorama`, `M_StudioPlinth`, `M_PlinthRing`) paired with bespoke rounded-box UMG widgets (`WBP_MainMenu`, `WBP_CharacterCreator`).
