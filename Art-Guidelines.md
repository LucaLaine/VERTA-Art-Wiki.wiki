## Overview

This document dictates the naming conventions,
allowed texture sizes,
3D model parameters and other consistent rules for all art
assets used in the project. Always consult art lead before breaking any of these guidelines.

---

## Naming Conventions within FBX Assets

This section is intended to be used outside the game engine,
keeping naming legible and consistent
in 3D modeling software such as Blender, Maya or 3DS Max.

Mesh names within FBX files should follow the conventions below:

**Use PascalCase for all names.**

- **Non-character asset:** `DescriptiveNameForPart_IfVariantPutNameHere` e.g. `Wheel_FrontLeft` or `Wheel_FrontRight`
- **Character asset:** `DescriptiveNameForPart_CharacterName` e.g. `LegBandages_RangedGrunt`
- **Material name:** `MAT_DescriptiveName` e.g. `MAT_Car_IfVariantPutNameHere` or `MAT_RangedGrunt_LegBandages`
- **Armature name:** `ARM_CharacterName` e.g. `ARM_RangedGrunt`

> Note: DescriptiveName should match the main asset name. E.g., if the asset is a car, use "Car" in the mesh and material names.

---

## 3D Model Guidelines

This section outlines the requirements for 3D models used,
for them to be usable in the game engine.

### Compatability Guidelines

- **File Format:** FBX
- **Scale:** 1 unit = 1 meter
- **Up Axis:** Y-Axis (_Positive_)
- **Forward Axis:** Z-Axis (_Positive_)
- **Right Axis:** X-Axis (_Positive_)
- **Pivot Point:** Base of the model for majority of use cases (This rule can be broken for specific
  use-cases,
  but should be discussed with the art lead first.)

### Model Guidelines

- **Polygon Count:**

| Type               | Size or Usage   | Count        |
|--------------------|-----------------|--------------|
| Generic Asset      | Small           | < 750        |
| Generic Asset      | Medium          | < 1,250      |
| Generic Asset      | Large           | < 2,000      |
| Character          | Basic & NPC     | < 10,000     |
| Character          | Boss & Hero NPC | < 20,000     |
| First Person Model | N/A             | Case by case |

> _Note: These counts are guidelines and can be adjusted based on specific needs,
but should be discussed with the art lead first._

- **Topology:**
  N-gons and tris are allowed only if they do not deform or cause lighting artifacts. (e.g., flat surfaces).
- **Level of Detail (LOD):**
  Assets will have LODs generated automatically in-engine.
- **Modularity:**
  Whenever possible, assets should be designed modularly to allow for reuse and variation.
    - Especially significant for environment assets.

---

## Texture Guidelines

### Texture Resolution Guidelines

Employing proper texture resolutions is crucial for optimizing size on disk and
performance. We're not aiming for photo realism, so textures should be kept as efficient as possible.

- **File Format:** PNG or TGA
- **Allowed texture Sizes:**

| Asset Type          | Size                 | Dimensions  |
|---------------------|----------------------|-------------|
| Non-Hero Asset      | Tiny < 50 cm         | 256 x 256   |
| Non-Hero Asset      | Small < 1 meter      | 512 x 512   |
| Non-Hero Asset      | Medium < 3 meter     | 1024 x 1024 |
| Non-Hero Asset      | Large > 3 meter      | 2048 x 2048 |
| Hero Asset          | Tiny / Small         | 1024 x 1024 |
| Hero Asset          | Medium               | 2048 x 2048 |
| Hero Asset          | Large                | 4096 x 4096 |
| Character           | Basic & NPC          | 2048 x 2048 |
| Character           | Boss & Hero NPC      | 4096 x 4096 |
| First Person Models | Small                | 2048 x 2048 |
| First Person Models | Anything above small | 4096 x 4096 |

> _Note: All textures must have power-of-two dimensions (e.g., 256, 512, 1024, etc.)._

> _Note: Texture sizes can be adjusted based on specific needs,
but should be discussed with the art lead first._

### Texture Packing Guidelines

We're packing our textures to optimize performance and disk usage.
The following guidelines outline how to pack different texture maps into single files.
Unity is able to unpack these maps correctly when assigned to the appropriate material slots.

**Albedo Map:**

- R Channel: **Red**
- G Channel: **Green**
- B Channel: **Blue**
- A Channel: **Opacity** (if applicable)

**Normal Map:**

- Use OpenGL standard (Y+ up)

**MAOS (_Metallic, AO, Smoothness_) Map:**

- R Channel: **Metallic**
- G Channel: **Ambient Occlusion** (if applicable)
- B Channel: **N/A**
- A Channel: **Smoothness**

**Height Map:**

- No changes needed, use standard grayscale height map.

**Mask Map:**

- Typically not used, up to you if you wish to create one.

> _Note: Unity uses Smoothness instead of Roughness, so the values should be inverted
> if texture of choice is roughness based._

---

## UV Mapping Guidelines

Proper UV mapping is essential for ensuring textures display correctly on 3D models,
and helps keep the texture resolution consistent across the surface of the model.

### UV Seam Placement

- Place seams in less visible areas to minimize texture distortion.
- Use natural breaks in the model (e.g., edges, corners) for seam placement.

### UV Islands Layout

- Ensure UV islands are properly scaled to maintain consistent texel density.
- Avoid overlapping UVs unless intentionally done for mirrored parts.
- Add padding between UV islands to prevent texture bleeding.

> Recommended packing tool for Blender can be found [here.](https://www.uv-packer.com)
> Recommended padding amount is around 4-8 pixels to account for mip-mapping.

> **_Warning: Overlapping UVs do not allow for AO baking and lightmapping._**

---

## Asset Review & Import Process

Once an asset is created, it should go through the following review and import process:

1. **Initial Review:**

    - Submit the asset to the art lead for an initial review.
    - Ensure it adheres to all naming conventions and technical guidelines outlined in this document.
    - Make any necessary adjustments based on feedback.

2. **Import into Engine:**

    - Create and upload the asset to a designated location in
      [Google Drive](https://drive.google.com/drive/u/1/folders/1BaWrY48MBOVf8cTGAZV3sFXUcD5B5zxm)
      for team access.
    - Notify the technical artist or designated team member for import.
    - Technical artist or designated team member imports the asset into the game engine
      to make sure it adheres to engine-specific requirements and conventions.

Done! The asset is now ready for use in the project.







