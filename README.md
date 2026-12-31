# Nova-Points-Color-Rotate
An attempt to show how to put points in formations, animate and color them. Also, to show how to use rotation.order to incline a rotating object.
## Deploy:
https://nova-nasa-maagamed.netlify.app/

![Nasa
](https://github.com/AndyMagwayer/Nova-Points-Color-Rotate/blob/main/tumblr_static_space.jpg)
###NASA’s Fermi and NuSTAR space telescopes, together with another satellite named BRITE-Toronto, are providing new insights into a nova explosion that erupted in 2018. Detailed measurements of bright flares in the explosion clearly show that shock waves power most of the nova's visible light.



Unprecedented observations of a nova outburst in 2018 by a trio of satellites, including NASA’s Fermi and NuSTAR space telescopes, have captured the first direct evidence that most of the explosion’s visible light arose from shock waves — abrupt changes of pressure and temperature formed in the explosion debris.

A nova is a sudden, short-lived brightening of an otherwise inconspicuous star. It occurs when a stream of hydrogen from a companion star flows onto the surface of a white dwarf, a compact stellar cinder not much larger than Earth.


![Spaxe2](https://github.com/AndyMagwayer/Nova-Points-Color-Rotate/blob/main/space2.jpg).
The 2018 outburst originated from a star system later dubbed V906 Carinae, which lies about 13,000 light-years away in the constellation Carina. Over time — perhaps tens of thousands of years for a so-called classical nova like V906 Carinae — the white dwarf’s deepening hydrogen layer reaches critical temperatures and pressures. It then erupts in a runaway reaction that blows off all of the accumulated material.

Fermi detected its first nova in 2010 and has observed 14 to date. Gamma rays — the highest-energy form of light — require processes that accelerate subatomic particles to extreme energies, which happens in shock waves. When these particles interact with each other and with other matter, they produce gamma rays. Because the gamma rays appear at about the same time as a nova's peak in visible light, astronomers concluded that shock waves play a more fundamental role in the explosion and its aftermath.

The Fermi and BRITE data show flares in both wavelengths at about the same time, so they must share the same source — shock waves in the fast-moving debris.

## Audit the shader substitutions on a Three.js upgrade

[script.js](script.js) imports Three.js 0.136.0 and modifies the built-in PointsMaterial shaders through `onBeforeCompile`. The modifications are literal string replacements for shader declarations and include markers such as `gl_PointSize = size;`, `#include <color_vertex>` and `#include <begin_vertex>`. An upgrade can change a marker, leaving a replacement unapplied. In a future dependency migration, inspect the compiled shader and compare point sizes, colors and motion with the pinned version before changing the geometry. This is a source-derived compatibility check, not confirmation that later versions fail.
