# Image Analysis and Computer Vision

Working repository for **Image Analysis and Computer Vision**, a Master's course at Politecnico di Milano (POLIMI), academic year **2026/27**, winter semester.

Lecture PDFs are edited in place. Earlier (clean) versions remain available through the git history of the same files.

## About the course

This course studies how a static or dynamic scene in the 3D world is observed through one or several 2D images, and how a model of that scene can be recovered from those images. Image analysis extracts and relates image features. Computer vision uses those features, together with the geometry of projection, to reconstruct shape and to recognize and localize objects and actions.

Two difficulties run through the course. Noise, degradation, blur, and ill-posedness make feature extraction and matching hard. Projection from 3D to 2D discards information, so 3D reconstruction is hard. The course therefore studies image signal analysis and projective geometry.

## Course objectives

- Extract image features (edges, corners, regions), match them across images, and track them along a video sequence.
- Compute a model of the observed scene: 2D and 3D shape reconstruction, object recognition, object localization, and action recognition.
- Model the camera as an optical sensor and as a pin-hole, and use central projection as the link between a scene point and its image.
- Use planar and spatial projective geometry (points, lines, planes, conics, quadrics, and their transformations) to describe what an image preserves and what it does not.
- Rectify images of planar scenes and prepare the geometric tools used later for camera calibration and multi-view 3D reconstruction.

## Syllabus

The main ideas covered during this course are listed below.

### [Camera optical system](<Lecture Slides/IACV 2026 - B - Camera Optical System.pdf>)

1. The camera as an optical sensor: pixels, optical-to-electric transduction, and frame rate. The optical system selects **one incoming direction** at each pixel.
2. Thin spherical lens (intersection of two spheres of radii ρ<sub>1</sub>, ρ<sub>2</sub>), small (paraxial) angles, and axial symmetry about the optical axis. Surface tilt angles: α<sub>1</sub> = y<sub>1</sub> / ρ<sub>1</sub>, α<sub>2</sub> = −y<sub>2</sub> / ρ<sub>2</sub>. Thin-lens hypothesis: y<sub>1</sub> = y<sub>2</sub> = y.
3. Refraction (index *n*) bends a ray by a deviation proportional to height:

   > **δθ = (n − 1) Y (1/ρ<sub>1</sub> + 1/ρ<sub>2</sub>)**

   The axial ray (Y = 0) is **undeviated**.
4. Parallel rays meet on the **focal plane** Z = −f, with focal length

   > **f = 1 / [ (n − 1) (1/ρ<sub>1</sub> + 1/ρ<sub>2</sub>) ]**
5. Pin-hole model (sensor at Z = −f, object far compared with the aperture): the image of a scene point P is

   > **p = Π ∩ line(O, P)**

   where O is the optical center and Π is the image plane. The **viewing ray** of p is line(O, p).
6. Finite-distance objects obey the thin-lens (Fresnel) relation. Rays from a point at depth Z meet at distance *r* behind the lens:

   > **1/Z + 1/r = 1/f**

   If the screen is not at Z = r, the image of that point is a blur disk.
7. **Central projection** (camera frame with origin at O):

   > **x = f X / Z** &nbsp;&nbsp; and &nbsp;&nbsp; **y = f Y / Z**

   The map is nonlinear. It does not preserve shape or ratios of lengths.
8. In general, parallel lines, circles, midpoints, orthogonal lines, and the outline of a sphere are **not** preserved.
9. Exception: a planar scene parallel to the image plane (Z = Z<sub>0</sub> constant) is a similarity,

   > **x = (f / Z<sub>0</sub>) X = k X** &nbsp;&nbsp; and &nbsp;&nbsp; **y = (f / Z<sub>0</sub>) Y = k Y**

   (shape and angles preserved).

### [2D projective geometry and 2D reconstruction](<Lecture Slides/IACV 2026 - C - 2D Projective Geometry and 2D Reconstruction.pdf>)

1. Vanishing point of a direction, and the **cross ratio** of four collinear points (projective invariant).
2. Points, lines, conics, and dual conics in homogeneous coordinates, including the line at infinity and the circular points.
3. Incidence, and duality between points and lines: a point **x** lies on a line **ℓ** iff **ℓ<sup>T</sup> x = 0**.
4. Homographies from a planar scene or a rotating camera, estimated by the direct linear transform (DLT): **x′ ∼ H x**.
5. Hierarchy of planar maps: isometries, similarities, affinities, and projectivities, with their invariants.
6. Rectification from the vanishing line, known angles, orthogonal lines, circles, or a planar rigid motion.
7. Stratified rectification (projective, then affine, then metric) compared with the direct method.

### [3D projective geometry](<Lecture Slides/IACV 2026 - D - 3D Projective Geometry.pdf>)

1. Points, planes, lines, quadrics, and dual quadrics in homogeneous coordinates. A point **X** lies on a plane **π** iff **π<sup>T</sup> X = 0**.
2. Points at infinity, the plane at infinity **π<sub>∞</sub>**, and duality between points and planes.
3. Cross ratio of collinear points, of concurrent coplanar lines, and of coaxial planes.
4. The **absolute conic** **Ω<sub>∞</sub>**, the union of the circular points of every plane.
5. Hierarchy of spatial maps — Euclidean (6 dof), similarity (7), affine (12), projective (15) — and a rigid motion as a screw.

### [Single-view geometry and camera calibration](<Lecture Slides/IACV 2026 - E - Single-view Geometry and Camera Calibration.pdf>)

1. The projection matrix sends a scene point to an image point:

   > **x ∼ P X = K [R | t] X**

   The viewing ray of **x** is read back from P and **x**.
2. Intrinsic calibration is the matrix **K**; extrinsic calibration is the camera pose (**R**, **t**).
3. A vanishing point **v** is the image of a direction **d**; once **K** is known, **d ∼ K<sup>−1</sup> v**.
4. The image of the absolute conic,

   > **ω = (K K<sup>T</sup>)<sup>−1</sup>**

   is constrained by angles between viewing rays and by homographies of known planes.
5. The camera is localized from the homography between a known plane and its image.
6. One calibrated image rectifies a planar face from its vanishing line.

### [Multi-view geometry](<Lecture Slides/IACV 2026 - F - Multi-view Geometry.pdf>)

1. One image leaves the 3D scene ambiguous; a second view supplies the missing constraint.
2. Corresponding points lie on epipolar lines; the epipoles are the images of the two camera centers.
3. The **fundamental matrix** encodes this constraint:

   > **x′<sup>T</sup> F x = 0**
4. A 3D point is recovered by triangulating the two viewing rays.
5. From **F** alone, the two cameras and the scene are determined only up to a spatial homography.

### [3D reconstruction](<Lecture Slides/IACV 2026 - G - 3D Reconstruction.pdf>)

1. With calibrated cameras, the **essential matrix** **E = [t]<sub>×</sub> R** yields rotation and translation (four solutions); points are then triangulated.
2. Without calibration, two views determine only a projective reconstruction.
3. The plane at infinity upgrades that reconstruction from projective to affine.
4. That plane is recovered from translational motion or from parallel lines in the scene.
5. Orthogonality, or a known **K**, upgrades the affine reconstruction to a metric one.
6. When **K** is constant across views, self-calibration recovers it from the dual image of the absolute conic.

### [Model fitting to noisy images](<Lecture Slides/IACV 2026 - H - Model fitting to noisy images.pdf>)

1. A model such as a line is fitted by minimizing an error: least squares, least absolute deviations, or a minimax residual.
2. Outliers dominate least squares; an M-estimator downweights points far from the model.
3. The Hough transform turns each point into a vote in parameter space; peaks of the vote are the models.
4. RANSAC draws minimal random samples and keeps the model agreed on by the most points.

## Repository structure

```
.
├── Lecture Slides/     lecture PDFs (annotated in place)
├── Labs/               exercise sessions (to be added)
├── Literature/         textbooks and papers (to be added)
├── Recordings/         lecture recordings, when available
├── LICENSE
└── README.md
```

- `Lecture Slides/` — current lecture handouts. Notes are written on these files; do not duplicate “clean” vs “annotated” copies. To recover a previous revision: `git log -- "Lecture Slides/<file>.pdf"` and check out the desired commit.
- `Labs/` — reserved for exercise sessions and later homework or project code.
- `Literature/` — reserved for local copies of references, when added.
- `Recordings/` — reserved for recordings released for the course. Lectures themselves are not streamed.

## Teaching material and references

- R. Hartley and A. Zisserman, *Multiple View Geometry in Computer Vision*, Cambridge University Press, 2nd edition, 2004.
- D. A. Forsyth and J. Ponce, *Computer Vision: A Modern Approach*, Pearson, 2nd edition, 2012.
- Course slides, also distributed on the WeBeep platform. Working copies live in `Lecture Slides/`.

## License

All rights reserved. See `LICENSE`.

The license covers the entire repository (slides, notes, code, and documentation). Public visibility on GitHub is **not a grant of reuse**. Copying, redistribution, modification, commercial use, and reuse of the teaching materials are **not permitted**. Lecture slides **remain copyright of their authors and Politecnico di Milano.**
