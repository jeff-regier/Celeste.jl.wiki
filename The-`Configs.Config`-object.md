The `Configs` module contains a `Config` type which holds various configuration parameters for Celeste. The intention is that all top-level entry points will accept a `Config` object and all top-level callers will create one. The inner constructor includes defaults for all parameters, so callers can simply instantiate the defaults and customize what they need. The `Config` object **should not be mutated** once it is passed into Celeste (doing so can lead to unintended coupling across distant parts of Celeste and make for hard-to-debug problems). It will, likely, eventually be passed as the first argument to most major functions, so it will be readily available in most parts of the code.

The initial implementation includes legacy wrappers which instantiate the default `Config` object when one is not provided, but these ought to go away in time.

## Rationale and roadmap

(Adapted from #538)

The immediate goal of the Config object is to **eliminate webs of keyword arguments** and to **permit passing an option from a top-level caller deep into the Celeste call chain**.

Why is this better? First, it's just ugly to have a web of keyword args spreading through the code; this makes for large blocks of repetitive, hard-to-read code, and makes it hard to separate the actual data flowing through the code (e.g., images, variational params) from the configuration options. Second, because you want to make them optional, you either have to duplicate the default value in many places, or you have to do all this Nullable business, which isn't particularly pretty in Julia. (You could alternatively make a global const holding the default value but I find that ugly too for all the global references.)

Why is this bad? Because eventually this object could grow gigantic, holding parameters for disparate parts of the Celeste codebase. Then it's hard to tell what's used where or what the effect of changing a parameter is, and it's generally harder to understand and reason about the codebase. For that reason, if you can put a locally-relevant set of parameters into its own object, you should do that in preference to pulling all params into the `Configs.Config` object.

That's why the initial implementation is just a first step. If it does succeed and grow, it should be refactored into a hierarchy of smaller objects, each corresponding to a subset of the Celeste code. If it doesn't take off, no time wasted.

For example, maybe three modules of the Celeste code are 1) image preparation (choosing patches, active pixels, etc), 2) multiple source handling (single/joint inference & threading), 3) the inference method (MOG, FFT). You might have something like

```julia
type ImagePreparationConfig
  radius_override_px::Nullable{Float64}
  min_radius_px::Float64
  noise_fraction::Float64

  ImagePreparationConfig() = ImagePreparationConfig(Nullable{Float64}(), 8.0, 0.5)
end

abstract InferenceConfig
type MixtureOfGaussiansConfig <: InferenceConfig ...(options)... end
type ImageFFTConfig <: InferenceConfig ...(options)... end

abstract MultipleSourceConfig
type SingleInferConfig <: MultipleSourceConfig
  inference_config::InferenceConfig
  ...
end
type JoinInferConfig <: MultipleSourceConfig
  inference_config::InferenceConfig
  ...
end

type Config
  image_preparation_config::ImagePreparationConfig
  multiple_source_config::MultipleSourceConfig

  Config() = ...(defaults)...
end

function run_celeste(config::Config, catalog, images, target_sources, ...etc...)
  patches = prepare_images(config.image_preparation_config, images, catalog)
  results = run_inference(config.multiple_source_config, patches, catalog, target_sources)
  ...etc...
end

function run_inference(config::SingleInferConfig, ...)
  ...
  results = infer_source(config.inference_config, ...)
  ...
end
function run_inference(config::JointInferConfig, ...)
  ...
  results = infer_source(config.inference_config, ...)
  ...
end

# in DeterministicVI.jl
function infer_source(config::MixtureOfGaussiansConfig, images, neighbors, entry) ...
# in DeterministicVIImagePSF
function infer_source(config::ImageFFTConfig, images, neighbors, entry) ...

# top-level caller
config = Config()
config.image_preparation_config.min_radius_px = 40.0
config.inference_config = ImageFFTConfig()
run_celeste(config, catalog, ...)
```

Some notable things:
* Top-level caller code is clean, and only does as much work as it wants to to customize the defaults.
* Defaults are encoded in one place, the config constructor.
* Each submodule only receives the config relevant to its operation, which should make the code a bit easier to understand (than if a single giant config object were passed everywhere).

This example also includes a fancier feature, using different types of Config (sub)objects for dynamic dispatch. Instead of having different entry points for different versions of a module (e.g., `infer_source()` and `infer_source_fft()`) and explicitly dispatching with conditionals (`if use_fft...`) or callback params (e.g., `infer_source_callback`), we dispatch a single entry point method call on the type of the config object, for each module. The latter would be an improvement, I think, as it makes the code easier to read and enforces better separation between modules. But it's a fairly invasive change right now, so it will have to evolve when the time is right.