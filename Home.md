# Overview

`ray2` is a raytracer written in Java.

Raytracing is generally a combination of two separate functions:
- detecting intersections between rays and objects -- "raytracing", properly speaking
- calculating the light received by points on objects' surfaces -- "light transport"


## Raytracing
At present, `ray2` implements intersection-detected for a variety of shapes:

### Primitives
- Sphere
- Cube
- Plane
- Cylinder

### Constructive-Solid Geometry
- Union
- Intersection
- Minus

## Light Transport
At present, `ray2` implements a hybrid backward-tracing light-transport algorithm:
 - Schlick's approximation to the Fresnel equations is used to determine surface reflectivity vs. transmittance (i.e., "refractivity")
 - diffuse and specular lighting is determined with Phong shading

No forward-tracing light-transport is currently implemented.

# Some Goals
- *Efficiency*. The code currently has had little to no effort expended to optimize it.
- Indirect diffuse-light transport -- e.g., via backward-tracing Monte Carlo sampling
- Transluscency -- in fact, the whole concept of object materials could use a lot of "tightening"