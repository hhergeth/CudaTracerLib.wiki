# Example Renderings

## Production Scenes

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadKitchen_20170627_071007_WavefrontPath.jpg?raw=true" width="800">]()

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadDiningRoom_20170628_040009_PPPM.jpg?raw=true" width="800">]()

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadCoffee_20170630_124125_WavefrontPath.jpg?raw=true" width="395">]() |  [<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadStaircase_20170630_011152_WavefrontPath.jpg?raw=true" width="395">]()

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadCar2_20170629_061241_WavefrontPath.jpg?raw=true" width="800">]()

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadCar_20170629_062116_WavefrontPath.jpg?raw=true" width="800">]()

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadLamp_20170630_123016_WavefrontPath.jpg?raw=true" width="395">]() |  [<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadStaircase2_20170630_012407_WavefrontPath.jpg?raw=true" width="395">]()

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadLivingroom_20170630_020113_WavefrontPath.jpg?raw=true" width="800">]()

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadLivingroom2_20170630_022308_WavefrontPath.jpg?raw=true" width="800">]()

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadLivingroom3_20170628_050451_WavefrontPath.jpg?raw=true" width="800">]()

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadGlassOfWater_20170627_041128_WavefrontPath.jpg?raw=true" width="800">]()

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadSpaceship_20170630_125553_WavefrontPath.jpg?raw=true" width="800">]()

I would like to thank [Benedikt Bitterli](https://benedikt-bitterli.me/resources/) and the original artists for all of the above scenes!

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadLivingRoom_20160209_011814_BDPT.jpg?raw=true" width="800">]()

The living room scene is a standard Corona scene(courtesy of the original author Ludvik Koutny!) which exhibits friendly lighting conditions.
Rendering time on a GTX 680 was one hour. The lighting setup was not completely reconstructed because Corona uses a proprietary sun light. 

## Standard Global Illumination Scenes

All images below were rendered on a Nvidia GTX 680 in about 3-5 minutes unless otherwise noted.

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadBox_20150716_080109_PPPM.jpg?raw=true" width="800">]()

The ``Box`` scene by ``Toshiya Hachisuka`` with participating media rendered using **PPPM**. The sharp volume edges were only visible after about 90 minutes of rendering.

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadCornellBox_20151016_095051_PPPM.jpg?raw=true" width="370">]() |  [<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadGreeble_20151203_075218_PPPM.jpg?raw=true" width="370">]()
:-------------------------:|:-------------------------:
Two examples of subsurface scattering  |  both rendered using **PPPM**

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadConference_20151111_014540_PPPM.jpg?raw=true" width="370">]() |  [<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadGreeble_20151203_103917_BDPT.jpg?raw=true" width="370">]()
:-------------------------:|:-------------------------:
**PPPM** on the conference scene |  **Bidirectional Path Tracing** and highly glossy transport

In the image of the conference scene, **PPPM** averages about 3 million photons per second with around 5 million per iteration. Next event estimation and density estimation have to be balanced optimally.

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadVol_20151203_112101_PPPM.jpg?raw=true" width="370">]() |  [<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadGreeble_20150208_073143_VCM.jpg?raw=true" width="370">]()
:-------------------------:|:-------------------------:
Jarsoz's 1D beam beam radiance estimate|  **Vertex Connection and Merging**

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadSibenik_20151203_111402_WavefrontPath.jpg?raw=true" width="370">]() |  [<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadMaterialTest_20150804_072419_PPPM.jpg?raw=true" width="370">]()
:-------------------------:|:-------------------------:
A simple scene for the old **Path Tracer**  |  Jarsoz's beam radiance estimate

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadSponza_20151203_115909_BDPT.jpg?raw=true" width="800">]()

The Crytek Sponza Auditorium rendered with **Bidirectional Path Tracing** in about 8 minutes.


## Dispersion
[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadBox_20151216_025438_PPPM.jpg?raw=true" width="370">]() |  [<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadGreeble_20151219_094109_Photon.jpg?raw=true" width="370">]()
:-------------------------:|:-------------------------:
**PPPM**  |  **Volumetric Photon Tracing**

All of these scenes used an unrealistic linear model for the relationship between wavelength and index of refraction instead of the Cauchy or Sellmeier equation. The **PPPM** scene took one and a half hours to converge and the others about 5 minutes.

## Pseudo Realtime / Applications

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadGreeble_20151208_072955_BDPT.jpg?raw=true" width="370">]() |  [<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/_20151208_062440_BDPT.jpg?raw=true" width="370">]()
:-------------------------:|:-------------------------:
Skeletal animation on an old Doom 3 mesh  |  Bullet physics

[<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/_20151208_065333_BDPT.jpg?raw=true" width="370">]() |  [<img src="/hhergeth/CudaTracerLib/raw/master/docs/images/loadGreeble_20151208_112428_Path.jpg?raw=true" width="370">]()
:-------------------------:|:-------------------------:
Large number of dynamic objects  |  sin(x²y²) wave as deformable object

All of these were rendered in about 15 minutes at a resolution of 2000² pixels.

For the Doom 3 model with about 3000 triangles, the time for rebuilding the BVH is in the order of 3ms. Suprisingly, the "Tiger 2 in the ball pit" scene with about 600 meshes is significantly slower at 10ms.

The stones on the floor are not present in the scene geometry but only created with Parallax Occlusion Mapping.