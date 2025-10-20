# Procedural Jellyfish

This project recreates a fully procedural, animated jellyfish in Houdini using modeling, VEX, and Vellum simulation techniques. Each part of the jellyfish (bell, arms, veins, organs, tentacles) is built in a modular and procedural way so it can adapt to animation and deformation. The project expands on techniques with deeper problem-solving and custom setups.

---



https://github.com/user-attachments/assets/668bbf48-c064-4c9f-835a-bd0d09eb85d7


![](orga.png)
## ✅ Bell (Main Body)
- Created the basic bell shape following the provided tutorial.
- Used a **Null controller** to animate the bell motion.
- Generated a **static (rest) version** of the bell using a **Timeshift** (frame 1 or neutral pose).
- All dependent components (arms, veins, organs, tentacles) use **Point Deform** to stick to the animated bell.

---

## ✅ Arms (Inner Short Tentacles)
- Followed the arm tutorial.
- Built one arm procedurally, then copied around the bell.
- Simulated using **Vellum Hair**.
- Attached to animated bell using **Point Deform**:
  - Input 1: arms at rest
  - Input 2: static bell (timeshift)
  - Input 3: animated bell (OUT_BELL)

---

## ✅ Veins (Shortest Path Network)
- Remeshed the bell to triangles for better topology.
- Created **start** and **end** groups using Group Expression (with static bell).
- Used **Find Shortest Path SOP** to generate organic vein curves.
- Cleaned curves with:
  - Resample (even spacing)
  - Fuse (merge shared points)
  - Smooth (organic flow)
- Added thickness using **Sweep** with scale ramp.
- Attached veins to animation using **Point Deform**.

---

## ✅ Organs (Internal Dangling Shapes)
- Created base organ shape using **Curve SOP** or **Line + Smooth**.
- Tapered with **Sweep**.
- Copied multiple organs under the bell.
- For correct deformation:
  - Built organs relative to **static bell**
  - Point Deform to animated bell (same method as arms/veins)
- added noise and randomness for variation.

---

## ✅ Tentacles (Long Dynamic Hairs)
Goal: Use hair simulation technique to create long flexible tentacles. 
