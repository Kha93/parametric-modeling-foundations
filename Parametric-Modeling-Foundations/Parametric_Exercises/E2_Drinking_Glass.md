**✅ E2 — Parametric Drinking Glass**

Exercise from Parametric Camp — Introduction to Parametric Modeling

**🔹 Overview**

This exercise focuses on generating a drinking glass using a fully parametric profile and the Revolve operation.
The goal is to learn how to construct geometry from minimal inputs, control proportions numerically, and use revolve-based modeling in Grasshopper.

The drinking glass is defined by four simple inputs:
- Center point
- Base radius (R)
- Horizontal offset (b) → controls inclination
- Height (h)

![alt text](../Screenshots/E2-ParametricCamp-Drinking-Glass-Explain.png)

These values generate the profile curve, which is then revolved 360° to create the final shape.

**🔹 Steps I Followed**

1. Base Center Point
- Started with a Point component in Grasshopper.
- Set the point manually from Rhino (Set One Point).
- This serves as the origin of the glass geometry.

_____________________________________________________________________________
2. Constructing the Bottom Profile Point
Using the base center point and the bottom radius R:
- Deconstructed the center point into X, Y, Z.
- Added R to the X component to create:
    - A point R units away from the center.
- Reconstructed the point with the new X and the same Y/Z.
This gives the outer bottom radius point of the cup.

_____________________________________________________________________________
3. Constructing the Upper Profile Point
To create the slanted side of the glass:
- Took the bottom profile point’s X coordinate.
- Added horizontal offset b to it → controls the outward tilt.
- Added height h to the Z coordinate → moves point upward.
Final top point:
- X = (center.x + R) + b
- Y = center.y
- Z = center.z + h
This defines the rim of the glass.

_____________________________________________________________________________
4. Creating the Profile Curve
- Connected the points in order:
    - Center point
    - Bottom radius point
    - Top point

Used a Polyline component to create the profile curve that will be revolved.
This profile represents the cup’s cross-section on one side.

_____________________________________________________________________________
5. Building the Axis Line
Revolve needs an axis:
- Used the center point as Axis Start.
- Constructed another point directly above it (Z offset can be any value).
- Built a line between these two points.

This is the vertical axis around which the profile rotates.

_____________________________________________________________________________
6. Revolving the Profile
- Used the Revolve component.
- Inputs:
    - Curve → profile polyline
    - Axis → constructed axis line
    - Domain → 0 to 2π (full 360° revolution)
Output is a clean NURBS surface representing the drinking glass.

_____________________________________________________________________________
**🔹 Notes & Observations**

- Small changes in b (horizontal offset) create big changes in the inclination.
- The definition is extremely lightweight — only three points + a revolve.
- Future improvements:
    - Add wall thickness (offset surface).
    - Add filleted transitions at base and rim.
    - Parameterize the upper radius independently of R + b.
    - Add material/render variations.

This is a foundational Grasshopper technique used in many architectural workflows involving rotational geometries.

_____________________________________________________________________________
**🔹 What I Learned**

- How geometry can be controlled through minimal numeric parameters.
- How to build a parametric profile curve.
- How to use revolve to produce rotational solids.
- Modular thinking: instead of drawing, constructing geometry from relationships.
- How point manipulation (offsets, heights) builds more complex forms.

_____________________________________________________________________________
**🔹 Screenshots**
- GH Definition screenshot: definition.png
![alt text](../Screenshots/E2-GH-Parametric-Parametric_Drinking_Glass.png)
- Rhino Rendered screenshot: final_result.png
![alt text](../Screenshots/E2-Rhino-Parametric-Drinking-Glass.png)
