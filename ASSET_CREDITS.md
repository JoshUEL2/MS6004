# CC0 3D Asset References & Credits (`MS6004-Half`)

All downloaded 3D model packs below are released under the **CC0 1.0 Universal (Public Domain Dedication)** licence by **Kenney** (`kenney.nl`). Raw downloaded archives have been extracted into `ExternalAssets_CC0/` (gitignored locally so only imported Unreal `.uasset` files are tracked cleanly inside `Content/`).

| Pack Name | Author | Official URL | Licence | Downloaded | File Counts & Formats | Intended Use in *Between the Lines / Half* |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Blocky Characters** | Kenney | https://kenney.nl/assets/blocky-characters | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 18 `.fbx`, 18 `.glb`, 18 `.obj` | Modular low-poly Rec-Room / SUPERHOT-style player & NPC character meshes with animations; supports future Character Creator skin/hair slot swapping |
| **Mini Characters 1** | Kenney | https://kenney.nl/assets/mini-characters-1 | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 43 `.fbx`, 43 `.glb`, 43 `.obj` | Stylised diverse low-poly NPCs & animations for the pub regular, house party guests, and autograph queue fans |
| **Furniture Kit** | Kenney | https://kenney.nl/assets/furniture-kit | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 140 `.fbx`, 140 `.glb`, 140 `.obj` | Pub booth tables/stools, house party sofa/snack table/lamps, classroom student desks/chairs, and signing tables |
| **Food Kit** | Kenney | https://kenney.nl/assets/food-kit | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 200 `.fbx`, 200 `.glb`, 200 `.obj` | Pub drinkware/plates and house party cups/bottles/snacks |
| **Nature Kit** | Kenney | https://kenney.nl/assets/nature-kit | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 329 `.fbx`, 329 `.glb`, 329 `.obj` | Stylised low-poly trees, rocks, bushes, paths, and horizon silhouettes bent by `MF_CurvedWorld` on the Split Earth Hub |
| **City Kit (Commercial)** | Kenney | https://kenney.nl/assets/city-kit-commercial | CC0 1.0 Universal (Public Domain) | 25 Nov 2026 | 41 `.fbx`, 41 `.glb`, 41 `.obj` | Low-poly doorways, shopfronts, signs, and awnings for the glowing Dream Doors placed around the Earth Hub |

---

## Notes on Style Integration
* Each imported mesh in Unreal Engine 5.9 will use a Material Instance of `M_StylisedBase` (`Content/Shaders/`), unifying surface shading into a crisp Rec-Room / SUPERHOT low-poly aesthetic and attaching the `MF_CurvedWorld` World Position Offset node so props curve seamlessly across the Earth Hub and flatten inside interior rooms.
