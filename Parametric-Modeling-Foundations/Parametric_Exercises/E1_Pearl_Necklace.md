**✅ E1 — Parametric Pearl Necklace**
Exercise from Parametric Camp — Introduction to Parametric Modeling
🔹 Overview

This exercise focuses on distributing a series of spheres (“pearls”) along a curve in a fully parametric way.
The goal is to understand curve evaluation, parametric division, and geometry instancing in Grasshopper.

The pearl of necklace is defined by four simple inputs:
- The actual thread of the necklace (Curve).
- The amount of pearls -> (NUM OF PEARLS)
- Since the number of pearls will be determined by the thread length, input of the radius and diameter is not required in this scenario.
![alt text](../Screenshots/E1-ParametricCamp-Pearl-Necklace-Explain.png)


**🔹 Steps I Followed**
1. Curve Setup
- Drew a base polyline/curve directly in Rhino.
- Imported the curve into Grasshopper using the Curve component (Set One Curve).

_____________________________________________________________________________
2. Pearl Count Parameter
- Added a Number Slider to let the user define how many pearls they want on the curve.
- This serves as the main input controlling the system.

_____________________________________________________________________________
3. Prepare the Division Count
Grasshopper’s Divide Curve requires the number of segments, not the number of points.
So I used an Expression (x-1) to convert:
```Number of Pearls → Number of segments```
This ensures:
- If user wants 10 pearls
- Curve must be divided into 9 segments
This creates evenly distributed points.

_____________________________________________________________________________
4. Dividing the Curve
- Plugged the segment count into Divide Curve.
- Extracted:
    - Points (pearl centers)
    - Tangents (not used yet, but useful for future exercises)
    - Parameters (curve domain values)

_____________________________________________________________________________
5. Curve Length
- Used Length to get the total curve length.
- Helps understand spacing logic later.

_____________________________________________________________________________
6. Distribution Expression
Created a simple spacing logic expression:
```(L / D) * 0.5```
Where:
- L = curve length
- D = number of pearls
- Output = an initial spacing factor

This is not physically accurate, but it’s perfect for learning how to control distribution mathematically.

_____________________________________________________________________________
7. Creating the Pearls
- Used Sphere component.
- Supplied:
    - Base → points from Divide Curve
    - Radius → constant radius for now (improve later)

_____________________________________________________________________________
**🔹 Notes & Observations**
- In reality, pearls are not perfectly uniform → good future improvement.
- Adjacent spheres currently intersect — this will be part of later exercises on:
    - collision avoidance
    - adaptive radii
    - variable distribution
- The definition is clean, organized, and readable — following Grasshopper best practices.

_____________________________________________________________________________
**🔹 What I Learned**

- How to divide a curve parametrically based on a user-defined count.
- Relationship between:
    - number of pearls
    - number of segments
- How expression components help control logic without writing full scripts.
- How to use curve-based data to drive instancing of geometry.
- Importance of spatial logic before visual details.

_____________________________________________________________________________
**🔹 Screenshots**
GH Definition screenshot: definition.png
![alt text](../Screenshots/E1-GH-Parametric-Pearl-Necklace.png)
Rhino Rendered screenshot: final_result.png
![alt text](../Screenshots/E1-Rhino-Parametric-Pearl-Necklace.png)