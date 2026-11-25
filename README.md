# MS6004-Half (*Between the Lines* / Working Title)

**Module:** MS6004 Games Beyond Entertainment (University of East London)
**Engine:** Unreal Engine 5.9 (Blueprints Only + World Position Offset Shaders)
**Visual Style:** Rec-Room / SUPERHOT Stylised Chunky Low-Poly 3D + Animal Crossing Curved-World Globe Hub

---

## Project Architecture (Modular Foundation)

* **Dual-MCP Port Setup:** Runs on `http://127.0.0.1:8001/mcp` (`unreal-mcp-59`) so it can operate alongside other Unreal Engine sessions on port `8000`.
* **`Content/Shaders/`:** `MPC_GlobeWorld`, `MF_CurvedWorld` (quadratic `-Z` World Position Offset based on horizontal distance from the player/camera), and `M_StylisedBase` so all imported CC0 low-poly props bend with the Earth hub and flatten automatically inside rooms (`CurvatureStrength` `1.0 -> 0.0`).
* **`Content/Core/`:**
  * `ST_AvatarConfig` & `GI_DreamGameInstance`: Persists future Character Creator choices (`SkinToneIndex`, `HairMesh`, `ShirtColour`) and room completion progress across levels.
  * `BP_DreamPlayer`: Blueprint First-Person character built with swappable skin/clothes material slots and a `HairSocket` Static Mesh ready for the binary Character Creator prologue.
  * `BP_DreamDoor`: Modular glowing doorway placed around the Split Earth hub.
* **CC0 Assets:** See [ASSET_CREDITS.md](./ASSET_CREDITS.md) for the complete reference list of every CC0 1.0 pack downloaded for this project.
