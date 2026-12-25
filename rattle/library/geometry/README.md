# geometry

Points, directions and transforms of 3D space in `f64`, as a renderer needs them. Vectors are columns, `a * b` applies `b` first, and `perspective` follows OpenGL: it looks along -z, and depth goes from -1 to 1.

```rust
use geometry::{Mat4, Vec3};
use std::num::MaybeNan;

let view = Mat4::translation(Vec3::new(0.0, 0.0, -5.0)) * Mat4::rotation_y(0.5);
let camera = Mat4::perspective(1.0, 16.0 / 9.0, 0.1, 100.0) * view;
let corner = camera.transform_point(Vec3::new(1.0, 1.0, 1.0)).divide_by_w();
let inside = |c: MaybeNan<f64>| MaybeNan::new(-1.0) <= c && c <= MaybeNan::new(1.0);
assert!(inside(corner.x) && inside(corner.y) && inside(corner.z));
```

`src/tests.rt` runs this example.

## What is proved

Each function's contract says how every entry is rounded, for any input. NaN and infinity are allowed in, so nothing has a precondition. Separate theorems, in `specs/Lemmas`, say how far that is from the exact transform. In them u is 2⁻⁵³, the most that one rounding adds to 1.

| Result | Theorem | Off by at most | When |
| --- | --- | --- | --- |
| `Vec3::dot` | `Dots.dot3_is_near` | 3.5 u × the sum of the products' sizes | they add up to 2¹⁰⁰⁰ or less |
| `Vec4::dot`, so each entry of `Mat4 * Vec4` and `Mat4 * Mat4` | `Dots.dot4_is_near` | 5 u × the same | the same |
| a point turned by `rotation_x`, `_y` or `_z` | `Rotations.rotation_x_is_near`, … | 9 u × (\|a\| + \|b\|), for the two coordinates that turn | a finite angle, and coordinates that add up to 2⁹⁹⁹ or less |
| each entry of `perspective` | `Perspective.perspective_is_near` | 5 u × the entry | see below |

The first three add as many times 2⁻¹⁰⁷⁵, for results close to 0. The theorem on `perspective` takes a field of view from 2⁻¹⁹⁰ to 3 radians, about 171°, and an aspect, planes and distance between the planes from 2⁻²⁰⁰ to 2²⁰⁰, with `far` beyond `near`.

There is no such theorem for `cross`, `divide_by_w`, `translation`, `scaling` or sums of vectors, or for a whole chain of transforms. Their contracts still say how each entry is rounded.
