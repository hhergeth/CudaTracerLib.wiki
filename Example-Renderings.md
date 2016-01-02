# Example Renderings

## Production Scenes

[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadLivingRoom_20151230_121053_BDPT.jpg" width="800">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadLivingRoom_20151230_121053_BDPT.jpg)

The living room scene is a standard Corona scene which exhibits friendly lighting conditions.
Rendering time on a GTX 680 : 2 hours. The lighting setup was not completely reconstructed because Corona uses a proprietary sun light. 

[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadHouse_20151230_104655_BDPT.jpg" width="600">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadHouse_20151230_104655_BDPT.jpg)

An example where the lighting is more difficult with many indirect paths and many highly glossy materials like the metals or the leather.
Rendering time here about 20 minutes.

## Traditional Global Illumination

All images below were rendered on a Nvidia GTX 680 in about 3-5 minutes unless otherwise noted.

[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadBox_20150716_080109_PPPM.jpg" width="800">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadBox_20150716_080109_PPPM.png)

The ``Box`` scene by ``Toshiya Hachisuka`` with participating media rendered using **PPPM**. The sharp volume edges were only visible after about 90 minutes of rendering.

[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadCornellBox_20151016_095051_PPPM.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadCornellBox_20151016_095051_PPPM.png) |  [<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadGreeble_20151203_075218_PPPM.jpg" width="542">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadGreeble_20151203_075218_PPPM.jpg)
:-------------------------:|:-------------------------:
Two examples of subsurface scattering  |  both rendered using **PPPM**

[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadConference_20151111_014540_PPPM.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadConference_20151111_014540_PPPM.png) |  [<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadGreeble_20151203_103917_BDPT.jpg" width="542">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadGreeble_20151203_103917_BDPT.jpg)
:-------------------------:|:-------------------------:
**PPPM** on the conference scene |  **Bidirectional Path Tracing** and highly glossy transport

In the image of the conference scene, **PPPM** averages about 3 million photons per second with around 5 million per iteration. Next event estimation and density estimation have to be balanced optimally.

[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadBox_20151203_070152_PPPM.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadBox_20151203_070152_PPPM.jpg) |  [<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadVeachBidir_20150318_124250_PPPM.jpg" width="542">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadVeachBidir_20150318_124250_PPPM.png)
:-------------------------:|:-------------------------:
Again the box scene, this time showing the strenghts of **PPPM**  |  The unrealistic orthogonal area light in action

[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadVol_20151203_112101_PPPM.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadVol_20151203_112101_PPPM.jpg) |  [<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadGreeble_20150208_073143_VCM.jpg" width="483">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadGreeble_20150208_073143_VCM.png)
:-------------------------:|:-------------------------:
Jarsoz's 1D beam beam radiance estimate|  **Vertex Connection and Merging**

[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadSibenik_20151203_111402_WavefrontPath.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadSibenik_20151203_111402_WavefrontPath.jpg) |  [<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadMaterialTest_20150804_072419_PPPM.jpg" width="426">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadMaterialTest_20150804_072419_PPPM.png)
:-------------------------:|:-------------------------:
A simple scene for the old **Path Tracer**  |  Jarsoz's beam radiance estimate

The left image also shows **Parallax Occlusion Mapping** which is quite effective with high sample counts. The right image had a render time of more than 5 minutes.

[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadSponza_20151203_115909_BDPT.jpg" width="886">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadSponza_20151203_115909_BDPT.jpg)

The Crytek Sponza Auditorium rendered with **Bidirectional Path Tracing** in about 8 minutes.


## Dispersion
[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadBox_20151216_025438_PPPM.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadBox_20151216_025438_PPPM.jpg) |  [<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadGreeble_20151221_120133_Photon.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadGreeble_20151221_120133_Photon.jpg)
:-------------------------:|:-------------------------:
**PPPM**  |  **Volumetric Photon Tracing**
[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadGreeble_20151219_094109_Photon.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadGreeble_20151219_094109_Photon.jpg) |  [<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadGreeble_20151218_021318_VCM.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadGreeble_20151218_021318_VCM.jpg)
**Volumetric Photon Tracing**  |  **VCM**

All of these scenes used an unrealistic linear model for the relationship between wavelength and index of refraction instead of the Cauchy or Sellmeier equation. The **PPPM** scene took one and a half hours to converge and the others about 5 minutes.

## Pseudo Realtime / Applications

[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadGreeble_20151208_072955_BDPT.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadGreeble_20151208_072955_BDPT.jpg) |  [<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/_20151208_062440_BDPT.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/_20151208_062440_BDPT.jpg)
:-------------------------:|:-------------------------:
Skeletal animation on an old Doom 3 mesh  |  Bullet physics
[<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/_20151208_065333_BDPT.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/_20151208_065333_BDPT.jpg) |  [<img src="http://hhergeth.markab.uberspace.de/Git-Wiki-Files/thumbnails/loadGreeble_20151208_112428_Path.jpg" width="480">](http://hhergeth.markab.uberspace.de/Git-Wiki-Files/loadGreeble_20151208_112428_Path.jpg)
Tons of dynamic objects in a single scene (each tank = ~40 meshes)  |  Deformable meshes, here a simple sin(x²y²) wave

All of these were rendered in about 15 minutes at a resolution of 2000² pixels.

For the Doom 3 model with about 3000 triangles, the time for rebuilding the BVH is in the order of 3ms. Suprisingly, the "Tiger 2 in the ball pit" scene with about 600 meshes is significantly slower at 10ms. 