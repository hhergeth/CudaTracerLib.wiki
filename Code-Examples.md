## Host Example

Initializing the library and creating a scene is done like this

``` c++
	const int width = 1024, height = 1024;
	const float fov = 90;
	const int NPasses = 10;

	InitializeCuda4Tracer(data_path);
	SimpleFileManager fManager;
	Sensor camera = CreateAggregate<Sensor>(PerspectiveSensor(width, height, fov));
	DynamicScene scene(&camera, SceneInitData::CreateForScene(10, 10, 1000), &fManager);
```

Objects can be loaded and positioned like this
``` c++
	{
		auto ground = scene.CreateNode(data_path + "plane2.obj");
		scene.SetNodeTransform(float4x4::Scale(Vec3f(10)), ground);
		scene.instanciateNodeMaterials(ground);
		auto mat = scene.getMaterials(ground)(0);
		mat->bsdf = CreateAggregate<BSDFALL>(diffuse(CreateAggregate<Texture>(ImageTexture(TextureMapping2D(), "cobblestone.jpg", Spectrum(1.0f)))));
		mat->SetHeightMap("cobblestone_disp.jpg"); mat->enableParallaxOcclusion = true; mat->HeightScale = 0.025f;
		mat.Invalidate();
	}

	{
		auto window = scene.CreateNode(data_path + "plane2.obj");
		scene.SetNodeTransform(float4x4::Translate(1, 6, 0) % float4x4::RotateZ(PI / 2), window);
		scene.instanciateNodeMaterials(window);
		auto mat = scene.getMaterials(window)(0);
		mat->bsdf = CreateAggregate<BSDFALL>(dielectric(1.0f, CreateAggregate<Texture>(ConstantTexture(Spectrum(0.0f))), CreateAggregate<Texture>(ImageTexture(TextureMapping2D(), "WindowTexture.jpg", Spectrum(1.0f)))));
		mat.Invalidate();
	}
```

Finishing the scene setup this adds a light, volume and positions the camera
``` c++
	auto light = scene.CreateLight(SpotLight(Vec3f(5, 10, 0), Vec3f(0, 5, 0), Spectrum(1000), 10, 10));

	camera.SetToWorld(Vec3f(-5.107796f, 5.408825f, -5.528843f), Vec3f(0.3678481f, -0.3674385f, 0.8542113f));

	auto pFunc = CreateAggregate<PhaseFunction>(IsotropicPhaseFunction());
	scene.CreateVolume(HomogeneousVolumeDensity(pFunc, float4x4::Translate(-10,0,-10) % float4x4::Scale(11,7,20), 0.005f, 0.05f, 0));

	scene.setEnvironementMap(Spectrum(1), "envmap.exr");
```

Lastly a tracer needs to be constructed for rendering images
``` c++
	Image outImage(width, height);

	ExampleTracer tracer;
	tracer.Resize(width, height);
	tracer.InitializeScene(&scene);
	scene.UpdateScene();
	outImage.StartRendering();
	for (int i = 0; i < NPasses; i++)
		tracer.DoPass(&outImage, !i);
	outImage.EndRendering();

	outImage.WriteDisplayImage("result.jpg", "");
```

For completeness here is the SimpleFileManager referenced above. The library compiles meshes into a simple binary format which holds BVH instances for faster loading times. This FileManager simply stores them in a sub directory.
``` c++
const std::string data_path = "Data/";
class SimpleFileManager : public IFileManager
{
public:
	virtual std::string getCompiledMeshPath(const std::string& name)
	{
		return data_path + "Compiled/" + name;
	}
	virtual std::string getTexturePath(const std::string& name)
	{
		return data_path + name;
	}
	virtual std::string getCompiledTexturePath(const std::string& name)
	{
		return data_path + "Compiled/" + name;
	}
};
```

## Device Example

As discussed a simple tracer only needs to override RenderBlock like this
``` c++
class ExampleTracer : public Tracer<true, true>
{
public:
	ExampleTracer()
	{

	}
	void Debug(Image* I, const Vec2i& p);
protected:
	virtual void RenderBlock(Image* I, int x, int y, int blockW, int blockH);
};
```

Implement the following in a ``*.cu`` file to use CUDA
``` c++
CUDA_FUNC_IN Spectrum ComputePixel(const Ray& r, CudaRNG& rng)
{
	auto prim_res = traceRay(r);
	if (!prim_res.hasHit())
		return 0.0f;
	DifferentialGeometry dg;
	BSDFSamplingRecord bRec(dg);
	prim_res.getBsdfSample(r, bRec, ETransportMode::ERadiance, &rng);

	const int NSamples = 4;
	float acc_dist = 0, acc_weight = 0;
	for (int i = 0; i < NSamples; i++)
	{
		prim_res.getMat().bsdf.sample(bRec, rng.randomFloat2()).average();
		auto res = traceRay(Ray(dg.P, bRec.getOutgoing()));
		if (res.hasHit())
		{
			acc_dist += res.m_fDist / g_SceneData.m_sBox.Size().length();
			acc_weight += 1;
		}
	}
	return acc_dist / acc_weight;
}

CUDA_GLOBAL void pathKernel(unsigned int w, unsigned int h, unsigned int xoff, unsigned int yoff, BlockSampleImage img)
{
	Vec2i pixel = TracerBase::getPixelPos(xoff, yoff);
	CudaRNG rng = g_RNGData();
	if (pixel.x < w && pixel.y < h)
	{
		Ray r;
		Spectrum imp = g_SceneData.sampleSensorRay(r, Vec2f(pixel.x, pixel.y) + rng.randomFloat2(), rng.randomFloat2());
		Spectrum col = imp * ComputePixel(r, rng);
		img.Add(pixel.x, pixel.y, col);
	}
	g_RNGData(rng);
}

void ExampleTracer::RenderBlock(Image* I, int x, int y, int blockW, int blockH)
{
	pathKernel << <BLOCK_SAMPLER_LAUNCH_CONFIG >> > (w, h, x, y, m_pBlockSampler->getBlockImage());
}
```

Splitting the code into multiple functions like this enables one to do simple debugging
``` c++
void ExampleTracer::Debug(Image* I, const Vec2i& pixel)
{
	k_INITIALIZE(m_pScene, g_sRngs);
	CudaRNG rng = g_RNGData();
	Ray r;
	Spectrum imp = g_SceneData.sampleSensorRay(r, Vec2f(pixel.x, pixel.y) + rng.randomFloat2(), rng.randomFloat2());
	ComputePixel(r, rng);
}
```