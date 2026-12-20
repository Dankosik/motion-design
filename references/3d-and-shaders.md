# 3D and Shaders

## Cameras and framing

- **Dolly speed.** At fixed focal length, a frontal subject's projected size varies inversely with depth. A constant-speed approach accelerates the apparent growth near the subject. Use that rush deliberately, or interpolate depth exponentially for equal scale ratios in equal time. For a dolly zoom, vary focal length in proportion to subject depth to hold its size while the background changes.
- **Bounding-axis FOV**: when recomposing a 3D camera across aspect ratios, derive field of view from the axis bounding the subject rather than keeping vertical FOV fixed.

## Depth and coplanar surfaces

- **Tight depth precision**: push the near plane as far forward as visible geometry permits, or use reversed-Z floating-point depth (`[0, 1]` clip-space), to prevent distant z-fighting.
- **Explicit coplanar separation**: separate stacked cards, screens, and decals via deliberate depth spacing, polygon offset, or explicit draw order instead of razor-thin epsilons.

## Orientations and rails

- **Rotation paths.** When only the end poses matter, use hemisphere-aligned quaternions for a shortest-arc blend. Preserve a specified spin with an unwrapped angle about its axis or intermediate keys less than 180° apart along the intended path. Decompose affine matrices into translation, rotation and scale/stretch before blending.
- **Parallel-transport rail frames**: transport orientation along 3D camera rails, ribbons, and swept paths with rotation-minimizing frames instead of Frenet normals or fixed world-up to prevent 180° roll flips.

## Shaders and SDFs

- **Numeric and MSAA guards**: block `NaN` and negative-power values before blur or bloom, use centroid interpolation with renormalized normals to stop MSAA silhouette fireflies, and filter high-curvature speculars.
- **SDF bounds**: keep SDF and extrusion bevels below half the thinnest stroke, and scale march steps by the smallest axis under non-uniform scaling.
