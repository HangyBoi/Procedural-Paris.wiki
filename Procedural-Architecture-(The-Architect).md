## Overview
Once the **City Planner** has defined a valid building plot (a 2D polygon), the `PolygonBuildingGenerator` takes over. This component acts as the **Architect**.

Its responsibility is to construct a watertight, culturally accurate 18th-century Parisian building that adapts to *any* irregular N-gon footprint. The generation creates a hierarchy of child objects, organizing the mesh into logical layers (Facades, Corners, Roofs, Windows).

**Core Script:** `PolygonBuildingGenerator.cs`

![PolygonBuildingGeneratorShowcase_2](https://github.com/user-attachments/assets/dc6ef750-0a31-4c11-9276-a8dfae0e62f7)

---

## 1. The Building Anatomy
The generation process is modular, constructing the building vertically layer-by-layer. This ensures that even on complex polygon shapes, the building maintains architectural logic.

![Parisian Building_Edit](https://github.com/user-attachments/assets/a5ef2ea5-510c-454f-99a9-97cff9002b02)
*Breakdown of the procedural building layers: Ground Floor, Middle Floors, Cornices, and Multi-stage Roof*

### The Generation Loop (`GenerateBuilding`)
The system executes the following pass order:
1.  **Pavement:** Generates the sidewalk mesh around the footprint using Ear Clipping triangulation.
2.  **Facades:** Iterates through every edge of the polygon to instantiate wall modules.
3.  **Corners:** Instantiates geometric quoins or rounded edges at vertices.
4.  **Roofs:** Procedurally generates the Mansard and Attic slopes using custom mesh generation (not prefabs).
5.  **Details:** Raycasts against the generated roof mesh to place dormer windows accurately.

---

## 2. Facade & Corner Logic
The challenge with Voronoi plots is that wall lengths are never standard. A wall might be 11.5 units long, while my modular window asset is 3 units wide.

### Adaptive Fitting Algorithm
For every edge of the building footprint:
1.  **Analysis:** The script calculates the exact edge length.
2.  **Fitting:** It determines how many modular segments (windows/walls) fit into that length.
3.  **Scaling:** To avoid gaps or overlapping geometry, the system applies a localized scale factor to the instantiated modules, stretching them slightly to create a watertight fit along the edge.

### Corner Handling
Corners on Voronoi cells can range from acute (<60°) to obtuse (>120°).
* **Logic:** The `CornerGenerator` calculates the angle bisector at each vertex.
* **Mesh Selection:** Based on the angle, it places appropriate corner meshes (e.g., Quoins/Chimneys) or adjusts the wall endpoints to prevent "Z-fighting" or mesh intersection at sharp corners.

---

## 3. Procedural Roof Generation (The Algorithm)
The most technically complex aspect of this project is the **Mansard Roof**. Unlike the walls, the roof is not made of prefabs. It is a procedural mesh generated at runtime to fit the specific irregular polygon of the building.

<img alt="Procedural Roof_Edit" src="https://github.com/user-attachments/assets/0bc57450-733c-46ec-9838-533da2f1b82e" />

*The procedural roof pipeline: Wall Edge -> Mansard Strip -> Attic Strip -> Flat Cap -> Windows Placement*

### The "Inset & Raise" Pipeline
The `RoofGenerator` script uses a recursive loop to build the roof tiers:

1.  **Base Input:** Takes the ordered list of vertices defining the top of the walls (The Outer Loop).
2.  **Mansard Layer:**
    * Calculates a **New Inner Loop** by offsetting the outer loop inwards (horizontal distance) and upwards (rise height).
    * Generates a **Mesh Strip** (quads) connecting the Outer Loop to the Inner Loop.
3.  **Attic Layer:**
    * The Inner Loop from step 2 becomes the Outer Loop for this step.
    * The process repeats with steeper angle parameters to create the classic Parisian "double-slope" silhouette.
4.  **Cap Triangulation:**
    * The final innermost loop creates a hole at the top.
    * I utilize an **Ear Clipping Algorithm** (`GeometryUtils.TriangulatePolygonEarClipping`) to close this hole with a flat roof cap mesh.

**Key Mathematical Challenge:**
Calculating the inner loop on irregular polygons is difficult because simple vertex offsetting causes self-intersections on sharp corners. I implemented a robust line-line intersection logic to calculate exactly where the new "inset" vertices should be.

---

## 4. Post-Generation Customization
A critical requirement for Level Design tools is non-destructive editing. The buildings are not static meshes; they are data-driven instances.

**Component:** `BuildingInstanceDataManager.cs`

This script acts as a database for the generated building. It stores references to every instantiated module (windows, wall segments, roof pieces). This allows for **O(1)** modification of specific elements without regenerating the entire building geometry.

**Capabilities:**
* **Style Swapping:** Changing a building from "Grey Limestone" to "Red Brick" instantly updates the material references on all child renderers.
* **Toggle Visibility:** Designers can turn off specific corner elements or windows if they block a gameplay path.
* **Real-Time Reshaping:** Using the custom Editor Tool (`PolygonBuildingGeneratorEditor`), I can drag vertices to reshape the footprint, and the entire Facade and Roof system recalculates instantly.

> **Next Page:** [Tech Art: Shaders & Optimization](https://github.com/HangyBoi/Procedural-Paris/wiki/Tech-Art-&-Optimization)