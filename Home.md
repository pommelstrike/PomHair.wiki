# PomHair XL — User Guide

**Version:** 1.9.8  
**Blender:** 4.1.1+  
**Authors:** pommelstrike, percy_verence  
**Location:** 3D Viewport → Sidebar → **PomHair v1.9.8** tab

PomHair XL is a Blender addon that applies Baldur's Gate 3–style vertex color painting to hair card and fur meshes. It also provides tools for selecting hair cards by scalp proximity or UV islands, generating weight gradients, auto-weighting from armatures, sampling weights from a target mesh, and shaping hair cards with straightening, S-curves, and jitter.

---

## Table of Contents

- [Installation](#installation)
- [Apply PomHair (Vertex Paint)](#apply-pomhair-vertex-paint)
- [Scalp Texture Cycling](#scalp-texture-cycling)
- [Scalp Proximity Select](#scalp-proximity-select)
- [UV Island Selection](#uv-island-selection)
- [Weight Gradient](#weight-gradient)
- [Auto Weight from Armature](#auto-weight-from-armature)
- [Sample Weights from Target](#sample-weights-from-target)
- [Hair Card Shaping](#hair-card-shaping)
  - [Straighten Edge Loops](#straighten-edge-loops)
  - [Auto S-Curve](#auto-s-curve)
  - [Jitter Hair Cards](#jitter-hair-cards)

---

## Installation

1. Download the addon `.zip` file (or clone this repository).
2. Open Blender and go to **Edit → Preferences → Add-ons**.
3. Click **Install…** and select the downloaded `.zip` file.
4. Enable the addon by checking the checkbox next to **Object: PomHair**.
5. In the 3D Viewport, open the sidebar (press **N**) and look for the **PomHair v1.9.8** tab.

> **Requirement:** Blender 4.1.1 or newer.

---

## Apply PomHair (Vertex Paint)

Paints vertex colors onto selected hair card faces. The painted colors are stored in a color attribute layer called `POMHAIR` and are used by game engines (e.g. Unreal Engine) to drive hair rendering features like graying, thickness variation, and highlights.

**Mode required:** Edit Mode (select faces first)

When you run the operator, a dialog appears with the following settings:

### Mode

| Mode | What it does |
|------|-------------|
| **Linear Gradient** | Paints a gradient along the chosen axis (X, Y, or Z). Useful for simple directional effects. |
| **UV Root to Tip Gradient** | Paints a gradient based on the V coordinate of your UV layout. The bottom of the UV (root) gets one value, the top (tip) gets another. This is the most common mode for hair cards. |
| **Underside Thickness** | Paints based on how much a vertex normal faces downward. Faces pointing straight down get full intensity — useful for adding thickness to the underside of hair. |
| **Strand Highlights** | Paints based on how much a vertex normal faces sideways (perpendicular to up). Great for edge highlights along hair strands. |
| **PomCluster Variations** | Randomizes the vertex color per connected island of faces, giving each hair card a unique color. This mimics the dynamic, varied look of in-game BG3 hair. |

### Effect Channel

Each effect paints into a specific color channel (Red, Green, or Blue). These channels correspond to different hair rendering features in the game engine:

| Effect | Channel | Purpose |
|--------|---------|---------|
| **None (Black)** | — | Clears / paints black (no effect). |
| **Graying (Red)** | R | Controls where and how strongly gray/white hair appears. |
| **Thickness (Green)** | G | Controls hair strand thickness variation. |
| **Highlights (Blue)** | B | Controls where highlight shimmer appears on the hair. |

### Additional Settings

| Setting | Description |
|---------|-------------|
| **Gradient Axis** | Which world axis to use for Linear Gradient mode (X, Y, or Z). |
| **Invert Gradient** | Flips the gradient direction. |
| **Gradient Steps** | Quantizes the gradient into discrete steps (1 = smooth, higher = banded/staircase look). Only available for Linear and UV Gradient modes. |
| **Graying Brightness Intensity** | Multiplies the Red channel value. Higher = stronger graying effect. |
| **Thickness Brightness Intensity** | Multiplies the Green channel value. Higher = stronger thickness effect. |
| **Highlights Brightness Intensity** | Multiplies the Blue channel value. Higher = stronger highlight effect. |
| **Brightness** (PomCluster) | Overall brightness of the random colors in PomCluster mode. |
| **Contrast** (PomCluster) | Overall contrast of the random colors in PomCluster mode. |
| **Preview in Vertex Paint** | When enabled, automatically switches to Vertex Paint mode after applying so you can see the result. |

---

## Scalp Texture Cycling

Lets you browse through scalp texture files on disk and apply them to scalp meshes in your scene. This is useful for quickly previewing different scalp textures (e.g., different skin tones or scalp detail maps).

| Control          | What it does                                                                                                                                    |
| ------------------| -------------------------------------------------------------------------------------------------------------------------------------------------|
| **Scalp Path**   | Set the folder path where your scalp texture files are stored. The addon looks for files ending in `_scalp.png`, `_scalp.dds`, or `_scalp.tga`. |
| **◀ / ▶ arrows** | Cycle backward and forward through the scalp textures found in the folder.                                                                      |

The current texture name is displayed between the arrows.

> ⚠️ **This operator does not work yet.** It requires a material library that has not been added to the addon at this time.
---

## Scalp Proximity Select

Selects faces on your hair card mesh that are close to a separate scalp mesh object. This is useful for quickly finding and selecting the root portions of hair cards.


**Mode required:** Edit Mode

| Setting | Description |
|---------|-------------|
| **Scalp Object** | Pick the mesh object that represents the scalp/head. The addon measures distance from this surface. |
| **Distance Threshold** | How close a face must be to the scalp to get selected. Small values select only faces touching the scalp; larger values select more. |
| **Mode** | **Proximity** — selects only individual faces where all vertices are within the distance threshold. **Whole Island** — if *any* vertex of a connected hair card island is near the scalp, the entire island is selected. |

---

## UV Island Selection

Expands a partial face selection to complete UV islands. If you select just a few faces of a hair card with circle select or box select, this operator will select the entire UV island (the full hair card).

**Mode required:** Edit Mode (select some faces first)

### Expand Mode

After completing the initially selected islands, the operator can optionally find and select additional nearby islands:

| Mode | What it does |
|------|-------------|
| **None** | Only completes the partially selected UV islands — no expansion. |
| **+X / +Y / +Z Axis** | Also selects nearby islands that are aligned along the chosen world axis. Islands must face the same direction (within the angle threshold) and be within the expand distance. Useful for selecting a row or column of hair cards. |
| **UV BBox + 3D Proximity** | Also selects islands whose UV bounding boxes overlap *and* are within a 3D distance of the already-selected islands. Useful when multiple hair card layers share the same UV space. |

### Settings

| Setting | Description |
|---------|-------------|
| **Expand Distance** | Maximum 3D distance for expansion. Only nearby islands are considered. |
| **Angle Threshold** | (Axis modes only) Maximum angle between island normals for them to be considered "facing the same way." |
| **UV Overlap Margin** | (UV Overlap mode only) Extra padding added to UV bounding boxes before checking for overlap. |

---

## Weight Gradient

Generates a vertex weight gradient along hair cards based on UV coordinates. This creates a vertex group where the weight goes from full (1.0) at the root to zero (0.0) at the tip (or vice versa), which can drive armature deformations, shape keys, or shader effects.

**Mode required:** Object Mode

| Setting | Description |
|---------|-------------|
| **UV Axis** | **V (Root→Tip)** — uses the V coordinate (standard for hair cards). **U (Across)** — uses the U coordinate (across the card width). |
| **Gradient Falloff** | Controls the shape of the falloff curve. Negative values create an ease-in (slow start), positive values create an ease-out (fast start). Zero is linear. |
| **Invert** | Flips the gradient so the tip gets weight 1.0 and the root gets 0.0. |
| **Create New Group** | When enabled, creates a new vertex group. When disabled, paints into the currently active vertex group. |
| **Group Name** | Name for the new vertex group (default: "gradient"). |

After running, the mesh switches to Weight Paint mode for inspection.

---

## Auto Weight from Armature

Parents your hair card mesh to an armature using Blender's automatic weights, then optionally cleans up and refines the result with post-processing steps.

**Mode required:** Object Mode

| Setting | Description |
|---------|-------------|
| **Armature** | Pick the armature to parent the mesh to. |

### Post-Processing Options

These are applied after the initial auto-weight assignment:

#### Clear Roots

Removes weight paint from vertices near the scalp so the roots of the hair stay firmly attached to the head without deforming.

| Option | Description |
|--------|-------------|
| **Clear Roots** | Toggle this feature on/off. |
| **Distance** | How far from the scalp surface to clear weights. Uses the **Scalp Object** set in the Scalp Proximity Select section if available; otherwise falls back to UV V coordinate (V near 0 = root). |

#### Smooth Weights

Blurs/averages vertex weights for smoother deformations.

| Option | Description |
|--------|-------------|
| **Factor** | How much smoothing to apply (0 = none, 1 = maximum). |
| **Iterations** | Number of smoothing passes. More iterations = smoother result. |
| **Expand/Contract** | Positive values expand the weight influence outward; negative values shrink it inward. |

#### Tweak Levels

Adjusts all weights with an offset and gain, similar to a levels adjustment in image editing.

| Option | Description |
|--------|-------------|
| **Offset** | Adds a fixed amount to all weights. |
| **Gain** | Multiplies all weights by this factor. |

---

## Sample Weights from Target

Transfers vertex weights from a separate target mesh (such as a character body) onto your hair card mesh. This is useful when the body already has well-painted weights and you want the hair to follow.

**Mode required:** Object Mode

| Setting | Description |
|---------|-------------|
| **Target Mesh** | The mesh to copy weights from (must be a mesh with vertex groups). |

### Sampling Methods

| Method | What it does |
|--------|-------------|
| **Nearest Vertex** | For each vertex on the hair mesh, finds the closest point on the target mesh and copies the weights there. Gives per-vertex precision. |
| **Root Center** | For each UV island (hair card), finds the root center point, samples weights there, and applies the same weights uniformly to the entire card. Good for rigid hair cards that should move as one piece. |
| **Projected (Data Transfer)** | Uses Blender's built-in Data Transfer modifier to project weights from the target. Best for meshes that closely wrap around the target. |

---

## Hair Card Shaping

A set of tools for bending, straightening, and randomizing hair card geometry. All shaping operators work on selected faces in Edit Mode and use UV island detection to understand individual hair cards.

### Straighten Edge Loops

Straightens the long edge loops of hair cards. Each hair card (UV island) is analyzed, and vertices along each column (root to tip) are moved toward a straight line or smoothed out.

**Mode required:** Edit Mode (select hair card faces)

| Setting        | Description                                                                                                                                                                                                                   |
| ----------------| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Method**     | **Line** — projects each vertex onto a straight line from the first to last vertex in the column. **Smooth** — applies Laplacian smoothing, which gently averages vertex positions with their neighbors over multiple passes. |
| **Strength**   | How much to straighten. At 0, nothing changes. At 1, vertices are fully straightened.                                                                                                                                         |
| **Iterations** | (Smooth method only) Number of smoothing passes. More passes = straighter result.                                                                                                                                             |

### Auto S-Curve

Applies a sinusoidal or triangular S-curve bend to hair cards, giving them a natural wavy or snake-like shape. The curve is applied from root to tip based on UV coordinates.

**Mode required:** Edit Mode (select hair card faces)

| Setting | Description |
|---------|-------------|
| **Strength** | How far the curve displaces vertices. Positive values bend one way; negative values bend the other. |
| **Number of Curves** | How many S-curves to fit along the length of the hair card. 1 = one gentle wave, higher = tighter ripples. |
| **Bend Direction** | **In-Plane (Snake)** — bends the hair card sideways within its own flat plane, like a snake. **Out-of-Plane (Wave)** — bends the hair card perpendicular to its surface, like a waving flag. |
| **Profile** | **Sine (Smooth)** — smooth, rounded curves. **Sharp (Triangle)** — tighter, more angular bends. |

### Jitter Hair Cards

Randomizes duplicated hair cards with position offsets and strand noise to add natural volume and variation. Each UV island (hair card) gets a unique random offset and noise pattern based on the seed.

**Mode required:** Edit Mode (select hair card faces)

| Setting | Description |
|---------|-------------|
| **Seed** | Random seed value. Change this to get a different random pattern. Using the same seed gives the same result every time. |

#### Position Offset

Moves each hair card as a whole in a random direction.

| Setting | Description |
|--------|-------------|
| **Amount** | Maximum distance each card can be offset. |
| **Offset Along** | **Normal Only** — offsets along the card's surface normal (adds volume/lift). **Width Only** — offsets along the card's width (spreads cards apart). **Normal + Width** — offsets along both axes for full random placement. |

#### Strand Noise

Adds per-vertex wavy displacement along each strand, making individual hair cards look less flat and more organic.

| Setting | Description |
|--------|-------------|
| **Amount** | Maximum displacement per vertex from the noise. |
| **Frequency** | How many noise bumps appear along the strand length. Higher = tighter waves. |

#### Pin Roots

| Setting | Description |
|--------|-------------|
| **Pin Roots** | When enabled, the root end of each hair card stays in place so the hair stays attached to the scalp. |
| **Pin Ratio** | What fraction of the strand length to keep pinned (0 = nothing pinned, 1 = entire strand pinned). A value around 0.15 pins just the root portion. |
