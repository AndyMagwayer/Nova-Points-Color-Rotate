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

## Distinguish canvas resolution from particle geometry

[script.js](script.js) creates a WebGL renderer and calls `setSize(innerWidth, innerHeight)` at initialization and resize, but never calls `setPixelRatio`. Three.js starts with a pixel ratio of 1; on high-DPI screens the canvas therefore may appear softer than the text overlay. In a derivative, compare a fixed viewport with pixel ratio 1 and a capped device-pixel ratio before tuning particle sizes. Doubling the render pixel ratio quadruples the drawing-buffer pixel count, so check frame time as well as edge quality. This is a source-based review, not a recorded performance test.
