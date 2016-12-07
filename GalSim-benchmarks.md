# GalSim benchmarks

The code in the [galsim/benchmarks](https://github.com/jeff-regier/Celeste.jl/tree/master/benchmark/galsim) directory uses [GalSim](https://github.com/GalSim-developers/GalSim) to generate synthetic star and galaxy imagery and uses these images to benchmark Celeste's accuracy.

## Fetching pre-built test images

Run `make` in `benchmark/galsim`.

## Generating test images

If you wish the generate test images yourself, the script `generate_test_image.py` generates the images using GalSim. If you have GalSim installed on your local Python you can run it directly (see `bootstrap.sh`, or follow the [GalSim installation instructions][1] Installing GalSim is a bit cumbersome, though, so you may wish to use the included `Vagrantfile`:

[1]: https://github.com/GalSim-developers/GalSim/blob/releases/1.4/INSTALL.md

1. Install [Vagrant](https://www.vagrantup.com/).
2. From this directory, run `vagrant up`. This will take a while the first time (downloading a machine image and installing GalSim, a process handled by `bootstrap.sh`) but should be less than a minute thereafter.
3. Run `vagrant ssh`. You will now be logged into the virtual machine with GalSim installed.
4. From within the VM, run `cd /vagrant && python generate_test_image.py`.

You will then have a file `output/galsim_test_images.fits` (under `benchmark/galsim`) containing the test images in a multi-extension FITS file.

## Running Celeste on test images

Once you have `output/galsim_test_images.fits`, use `julia run_galsim_benchmark.jl` to run Celeste on each test case and report inferred and ground truth values.

## Using the test images yourself

The generated FITS file contains five images ("extensions") per test case, one for each of the five color bands. The first five extensions correspond to the first test case, the next five to the second case, etc. The FITS header on each extension includes all ground truth data along with metadata describing the test case. See [[Glossary-and-guide-to-Celeste-parameters]] for explanations of these parameters; that page, in combination with the comments present in the FITS header, should be sufficient to understand all the header data. Here's an example of the custom header fields present, in addition to standard ones describing the WCS:

```
CL_CASEI=                   19 / Celeste: test case index
CL_DESCR= 'overlapping_galaxies' / Celeste: comment
CL_IOTA =               1000.0 / Celeste: counts per nMgy
CL_SKY  =                 0.01 / Celeste: "epsilon" sky level (nMgy each px)
CL_NOISE=                    F / Celeste: was Poisson noise added?
CL_SIGMA=                    4 / Celeste: Gaussian PSF sigma (px)
CL_BAND =                    2 / Celeste: color band
CL_NSRC =                    2 / Celeste: number of sources
CL_X1   = 0.004779444444444445 / Celeste: X center in world coordinates (deg)
CL_Y1   = 0.004779444444444445 / Celeste: Y center in world coordinates (deg)
CL_FLUX1=                   10 / Celeste: reference (=3) band brightness (nMgy)
CL_TYPE1= 'galaxy  '           / Celeste: "star" or "galaxy"?
CL_ANGL1=                  135 / Celeste: major axis angle (degrees from x-axis)
CL_RTIO1=                  0.2 / Celeste: minor/major axis ratio
CL_RADA1=                  1.5 / Celeste: half-light radius (arcsec)
CL_RADP1=    3.787878787878788 / Celeste: half-light radius (pixels)
CL_X2   = 0.006168333333333334 / Celeste: X center in world coordinates (deg)
CL_Y2   = 0.006168333333333334 / Celeste: Y center in world coordinates (deg)
CL_FLUX2=                   10 / Celeste: reference (=3) band brightness (nMgy)
CL_TYPE2= 'galaxy  '           / Celeste: "star" or "galaxy"?
CL_ANGL2=                   35 / Celeste: major axis angle (degrees from x-axis)
CL_RTIO2=                  0.5 / Celeste: minor/major axis ratio
CL_RADA2=                  1.5 / Celeste: half-light radius (arcsec)
CL_RADP2=    3.787878787878788 / Celeste: half-light radius (pixels)
```

The per-source headers are suffixed with an integer 1-`CL_NSRC` indexing the relevant light source (e.g., `CL_FLUX1`, `CL_FLUX2`, etc).

## Defining new test images

Take a look at the bottom of `test_case_definitions.py`. There are many simple examples and you can add a new (decorated) function to define a new test case.
