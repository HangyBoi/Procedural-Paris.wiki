## Overview
The entry point of the system is the `CitySectorGenerator`. Think of this component as the **Urban Planner**. Its responsibility is not to build the buildings, but to designate *where* they can be built.

Unlike standard city generators that rely on Manhattan-style grids, this project aims for the organic, chaotic flow of 18th-century Paris. To achieve this, I implemented a pipeline based on computational geometry, specifically **Voronoi Tessellation**.

**Core Script:** `CitySectorGenerator.cs`

---

## 1. The Voronoi Pipeline
To avoid repetitive grid patterns, the plot generation follows a strict four-step algorithmic pipeline:

<img alt="image" src="https://github.com/user-attachments/assets/9d447f90-29fc-4a82-97e1-9d14ab97f3eb" />

*Image showing the process of Delaunay Triangulation forming the Voronoi Cells*

### Step A: Seed Scattering & Triangulation
The system scatters randomized seed points across the sector (typically 1000x1000 units). Using the **MIConvexHull** library, I generate a **Delaunay Triangulation**.
* **Why Delaunay?** The Voronoi diagram is the mathematical dual of the Delaunay triangulation. The vertices of the Voronoi cells are derived from the **circumcenters** of these triangles.

### Step B: The Clipping Problem (Sutherland-Hodgman)
Raw Voronoi cells are mathematically infinite or extend well beyond the sector bounds. To constrain them, I implemented the **Sutherland-Hodgman Clipping Algorithm**.
* **Logic:** The algorithm slices the polygon against each of the four edges of the city's bounding box iteratively.
* **Result:** This ensures every plot is perfectly contained within the city limits, creating a clean "sector" edge.

```csharp
    /// <summary>
    /// Clips a polygon against a single infinite clipping edge.
    /// </summary>
    /// <param name="subjectPolygon">The input polygon vertices.</param>
    /// <param name="clipEdgeP1">Start point of the clipping edge vector.</param>
    /// <param name="clipEdgeP2">End point of the clipping edge vector. "Inside" is to its left.</param>
    /// <returns>The list of vertices of the polygon clipped against this single edge.</returns>
    private static List<Vector2> ClipAgainstEdge(List<Vector2> subjectPolygon, Vector2 clipEdgeP1, Vector2 clipEdgeP2)
    {
        var outputList = new List<Vector2>();
        if (subjectPolygon.Count == 0) return outputList;

        // 's' is the start point of the current subject polygon edge. Initialize with the last vertex.
        Vector2 s = subjectPolygon[subjectPolygon.Count - 1];

        foreach (Vector2 e in subjectPolygon)
        {
            // 'e' is the end point of the current subject polygon edge.
            bool s_inside = IsInsideClipEdge(clipEdgeP1, clipEdgeP2, s);
            bool e_inside = IsInsideClipEdge(clipEdgeP1, clipEdgeP2, e);

            // Case 1: Both points are inside -> only add the end point 'e'.
            if (s_inside && e_inside)
            {
                outputList.Add(e);
            }
            // Case 2: Start is inside, end is outside -> add the intersection point.
            else if (s_inside && !e_inside)
            {
                outputList.Add(CalculateIntersectionPoint(clipEdgeP1, clipEdgeP2, s, e));
            }
            // Case 3: Start is outside, end is inside -> add the intersection point, then the end point 'e'.
            else if (!s_inside && e_inside)
            {
                outputList.Add(CalculateIntersectionPoint(clipEdgeP1, clipEdgeP2, s, e));
                outputList.Add(e);
            }
            // Case 4: Both points are outside -> do nothing.

            s = e; // Advance to the next edge.
        }
        return outputList;
    }
```

### Step C: Street Generation (Polygon Shrinking)
Once the cells are clipped, they represent property lines that touch each other. To create streets:
1.  I calculate the **Centroid** of each polygon.
2.  I apply a mathematical inset (shrinking) operation, moving vertices towards the centroid by a configurable `Street Width` parameter.
3.  The gap left between the original cell and the shrunk cell becomes the street network.

---

## 2. Plot Validation & Quality Control
Not every mathematical polygon makes a good building. Before handing the data to the "Architect" (the building generator), the `CitySectorGenerator` runs a validation pass using `PolygonUtils.ValidatePlotGeometry`.

I discard plots based on three criteria to prevent geometric artifacts:
1.  **Area:** Is the plot too small to house a viable building?
2.  **Edge Length:** Are any sides too short to fit a modular wall segment?
3.  **Acute Angles:** Does the plot feature angles sharper than 30 degrees? (These cause mesh generation issues).

<img alt="image" src="https://github.com/user-attachments/assets/b01e1531-76ee-4220-8ee8-690e728a153c" />

*A top-down view of the final generated plots on the map | Red Vertex Seeds -> Green Delaunay Triangles -> Blue Voronoi Cells -> Yellow Validated Plots.*

---

## 3. The Handoff
Once a plot is generated and validated, the **City Planner** instantiates the **Architect** (`PolygonBuildingGenerator`).

It passes the 2D coordinates (the footprint) to the building generator and assigns a **Building Style** (Scriptable Object). This keeps the *Layout Logic* completely decoupled from the *Mesh Generation Logic*.

> **Next Page:** [Read how the Architect constructs the 3D Building](https://github.com/HangyBoi/Procedural-Paris/wiki/Procedural-Architecture-(The-Architect))