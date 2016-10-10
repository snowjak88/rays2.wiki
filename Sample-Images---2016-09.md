# Sample Images - September 2016

## 2016-09-19

Added support for caustics via photon mapping! We also ditched that mocked-up internal scattering.

![sample image - 2016-09-14](https://github.com/snowjak88/ray2/blob/add-photon-mapping/rays2/doc/sample-images/image%20-%202016-09-19.png)

## 2016-09-14

This illustrates support for Fresnel reflection and refraction, and an oversimplified version of internal scattering.

![sample image - 2016-09-14](https://github.com/snowjak88/ray2/blob/add-photon-mapping/rays2/doc/sample-images/image%20-%202016-09-14.png)

## 2016-09-09
This illustrates spherical environment mapping (using [this environment map image](https://github.com/snowjak88/ray2/blob/master/rays2/src/resources/images/spherical-map-field2.jpg)).

![sample image - 2016-09-09](https://github.com/snowjak88/ray2/blob/add-photon-mapping/rays2/doc/sample-images/image%20-%202016-09-09.png)



## 2016-09-07
This image illustrates the effect of several CSG (constructive solid geometry) operators combined. The object pictured here is the result of:

    The intersection of (
      a cube
      a sphere MINUS (
        the union of 3 cylinders
      )
    )

There are several visual artifacts still visible here -- e.g, spurious shadows -- the causes of which have yet to be tracked down and eliminated.

![sample image - 2016-09-07](https://github.com/snowjak88/ray2/blob/master/rays2/doc/sample-images/image%20-%202016-09-07.png)


## 2016-09-02-2
Same as previous, but with antialiasing.

![sample image - 2016-09-02-2](https://github.com/snowjak88/ray2/blob/add-photon-mapping/rays2/doc/sample-images/image%20-%202016-09-02-2.png)


## 2016-09-02
A field of checkered spheres.

Illustrates objects having separate reflectivity fractions via composite ColorSchemes.
![sample image - 2016-09-02](https://github.com/snowjak88/ray2/blob/master/rays2/doc/sample-images/image%20-%202016-09-02.png)


## 2016-09-01
A field of shiny spheres on a checkered plane.

Illustrates reflection, specular highlights, and fog.
![sample image - 2016-09-01](https://github.com/snowjak88/ray2/blob/master/rays2/doc/sample-images/image%20-%202016-09-01.png)
