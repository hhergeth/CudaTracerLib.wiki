### General

This project started first and foremost as a learning experience. Secondly it is a study of a GPU implementation of a research oriented ray tracing framework in which new algorithms could be developed. The focus on the GPU was chosen due to the fact that commonly a significant amount of time is spent waiting for rendering results while all the power a GPU has to offer is left unused. Thus the goal is to make this power available without having to focus too much on low level optimizations.

### Comparison to Mitsuba and Brigade
Mitsuba (as PBRT before) is probably the most commonly known realistic renderer geared towards research application.  It can be easily extended with nearly any custom integrator, and especially the Path classes are of great convenience for Metropolis Light Transport algorithms. This library has no intention of competing with Mitsuba in this research area. It is much harder to do memory management on the device and therefore no Metropolis Light Transport algorithm is implemented here. Mitsuba is also easier to debug and simply has the larger and better documented codebase.

On the other end of the spectrum is Brigade, the hope of true real-time ray tracing. Without having any insight into the code, I assume their focus lies more on the optimization aspect, not on a general approach to realistic image synthesis. For further discussion of the real-time aspects of this library please see the appropriate wiki page.

This library tries to place itself somewhere between Mitsuba and Brigade, and it uses the best of both worlds. Please note that using the GPU implies some limitations not expected:

- No `recursive` bsdfs. There are however some bsdf types like `coating` and `blend` which can use only SOME of the other bsdfs, specifically all those defined in BSDF_SIMPLE.h.
- No `recursive` textures. It is not possible to combine textures in mathematical functions to create complex appearances.
- No support for samplers. Only standard random number generators are used leading to unfavourable noise reduction.

All of these features are definitely possible in CUDA, although performance has to be monitored. There was no request for these complex materials up to now, so this was not actively worked on.

There are however some small features which are of less importance in Mitsuba:

- Adaptive Progressive Photon Mapping
- The main 3 volumetric estimators from *A Comprehensive Theory of Volumetric Radiance Estimation using Photon Points and Beams*
- Skeletal animation
- Completely dynamic deformable meshes and a dynamic scene with thousands of dynamic objects
- Parallax Occlusion Mapping and an (unrealistic but cool looking) orthogonal area light
- Dispersion (with Cauchy or Sellmeier model for index of refraction)

### Note

Personal note from the author: I started this project with very limited knowledge of C++ in general and particularly no knowledge of the stl. Because of this, there are definitely parts of the code which should not have been written this way. I am constantly trying to get rid of these legacy issues! The same applies to the git history; the first two years I was misusing the system (sparse commits with tons of changes).
Please see the wiki for further issues and comments on the code.
