## About the science

* [[Glossary and guide to Celeste parameters]] is a good place to start (and return to often) to learn about the many domain-specific terms you'll come across in Celeste. In particular, you can find a precise definition of each parameter inferred by Celeste and the appropriate units.
* [[About SDSS and Stripe 82]] will tell you about the source of Celeste's imagery, SDSS
* [[Coordinate systems]] covers some subtle details about coordinate systems in Celeste

## Using the benchmarks

* [[Accuracy benchmarks]] is a suite of scripts for running Celeste on real and synthetic imagery, checking results against ground truth.
* [[GalSim benchmarks]] is a bit of code for generating synthetic imagery using the third-party GalSim library.


## Running Celeste

#### Data
* You'll need images. Celeste is tested with [SDSS DR-12](http://www.sdss.org/dr12/).
* ...

#### On a single computer
* ...

#### On a cluster
* Celeste uses the [Gasp.jl](https://github.com/kpamnany/Gasp.jl) package for running on multiple nodes. `Dtree` is used for  scheduling and `Garray` is used for storing parameters.
* After Gasp.jl is added and built (requires MPI), the environment variable `USE_DTREE` must be set to enable multi-node functionality in Celeste (requires re-precompilation).
* Multi-node runs are launched using `infer-boxes.jl`, which takes the following parameters:
* ...

## About the code

* [[The `Configs.Config` object]]
* [[Joint Inference Walkthrough]]
* [[Infer shared parameters roadmap]]