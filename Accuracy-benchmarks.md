The code in `benchmarks/accuracy` and the module `src/AccuracyBenchmark.jl` supports a variety of possible
benchmarks of Celeste's accuracy.

## Overview

Each accuracy benchmark consists of running Celeste on a single field images (five images
techincally, one for each band) and comparing inferred parameters for all sources present to known
"ground truth" values. Here are the components of an accuracy benchmark:

1. We start with a ground truth catalog.
2. We get a set of band images corresponding to this catalog.
3. We run Celeste on these images, with particular initialization values corresponding to the given
   images, generating a predition catalog.
4. We compare one or more prediction catalogs to the ground truth, summarizing accuracy for each
   parameter.

All catalogs are stored in a common CSV format; see `AccuracyBenchmark.{read,write}_catalog()`.

At each step we have some choices:

## Ground truth catalog

The command

```
$ julia write_ground_truth_catalog_csv.jl [coadd|prior]
```

writes a ground truth catalog to the `output` subdirectory.

* `coadd` uses the SDSS Stripe82 "coadd" catalog, already pulled from the SDSS CasJobs
server (in FITS format). By default, this uses the coadd file for the 4263/5/119 RCF stored under `test/data`, but you can specify a path manually as the next command-line argument. (Use `make RUN=... CAMCOL=... FIELD=...` in the `test/data` directory to pull these files from the SDSS server.)
* `prior` draws 500 random sources from the Celeste prior (with a few added prior distributions for
  parameters which don't have a prior specified in Celeste).

## Imagery

For Stripe82, one can use real SDSS imagery which has already been downloaded (under
`test/data`).

For any ground truth catalog, one can generate synthetic imagery in two ways:

* Using GalSim, with the `benchmark/galsim/galsim_field.py` script. See the README in that directory
  for more details (setting up GalSim is nontrivial). This process will generate a FITS file under
  `benchmark/galsim/output`.
* By drawing from the Celeste likelihood model (implemented in `src/Synthetic.jl`), using the command
    ```
    $ julia generate_synthetic_field.jl <ground truth CSV>
    ```

## Reading the Stripe82 "primary" catalog

The command

```
$ julia sdss_rcf_to_csv.jl --objid-csv <coadd_catalog>
```

will read the Stripe82 "primary" catalog (from pre-downloaded FITS files) and write it in CSV form
to the `output` subdirectory. (The coadd catalog is used only for `objid` matching.) This is useful
for two things:

1. Initializing Celeste for a run on Stripe82 imagery.
2. Comparing Celeste's accuracy to the "primary" catalog.

You can also specify a different RCF and omit the ground truth catalog, to run Celeste outside of Stripe82 and compare to primary.

## Running Celeste

The script `run_celeste_on_field.jl` will run Celeste on given imagery, with a given initialization
catalog, writing predictions to a new catalog under the `output` subdirectory.

* You can specify a FITS file containing imagery, or the default behavior is to read Stripe82 SDSS
  imagery.
* By default, Celeste will be initialized only with a noisy position, so you can pass a ground truth
  catalog for synthetic imagery without "cheating". Alternatively, if you pass
  `--use-full-initialization`, Celeste will be initialized with all information from the given
  catalog, so you can mimic how Celeste get initialized with the SDSS "primary" catalog in real
  runs.
* The script supports single or joint inference.
* The script writes predictions in both the common catalog CSV format and JLD format, a direct serialization of the `OptimizedSource` Julia structures. (This is how results are saved in production Celeste runs.)

## Scoring accuracy

The command

```
$ julia benchmark/accuracy/score_predictions.jl \
    <ground truth CSV> <predictions CSV> [predictions CSV]
```

compares one or two prediction catalogs to a ground truth catalog, summarizing their performance
(and comparing to each other, if two are given). You can also use

```
$ julia benchmark/accuracy/score_uncertainty.jl \
    <ground truth CSV> <Celeste predictions CSV>
```

to examine the distribution of errors relative to posterior SDs (for those parameters with a posterior distribution).


## Examples

Here are some examples of use (commands are relative to the `benchmark/accuracy` directory):

* To run Celeste on Stripe82 real imagery using "primary" predictions for initialization, as in real
  runs, and compare Celeste to Stripe82 primary accuracy:
    
    ```
    $ julia write_ground_truth_catalog_csv.jl coadd
    $ julia sdss_rcf_to_csv.jl \
        --objid-csv output/coadd_for_4263_5_119_<hash>.csv
    $ julia run_celeste_on_field.jl --use-full-initialization \
        output/sdss_4263_5_119_primary_<hash>.csv
    $ julia score_predictions.jl \
        output/coadd_for_4263_5_119_<hash>.csv \
        output/sdss_4263_5_119_primary_<hash>.csv \
        output/sdss_4263_5_119_predictions_<hash>.csv
    $ julia score_uncertainty.jl \
        output/coadd_for_4263_5_119_<hash>.csv \
        output/sdss_4263_5_119_predictions_<hash>.csv
    ```
    
* To run Celeste on GalSim imagery from a "prior" ground truth catalog, using partial information
  from the ground truth catalog for initialization, and compare single to joint inference:
    
    ```
    $ julia write_ground_truth_catalog_csv.jl prior
    # go to benchmark/galsim/ and generate synthetic imagery from the above-generated catalog
    $ julia run_celeste_on_field.jl \
        output/celeste_prior_catalog_<hash>.csv
        --image-fits ../galsim/output/celeste_prior_catalog_<hash>_images_<hash>.fits
    $ julia run_celeste_on_field.jl \
        output/celeste_prior_catalog_<hash>.csv
        --image-fits ../galsim/output/celeste_prior_catalog_<hash>_images_<hash>.fits
        --joint
    $ julia score_predictions.jl \
        output/celeste_prior_catalog_<hash>.csv \
        output/celeste_prior_catalog_<hash>_images_<hash>_predictions_<first hash>.csv
        output/celeste_prior_catalog_<hash>_images_<hash>_predictions_<second hash>.csv
    ```
* To run Celeste on another SDSS RCF using "primary" predictions both for initialization and as ground truth:
    
    ```
    $ julia sdss_rcf_to_csv.jl \
        --run 6075 --camcol 2 --field 29
    $ julia run_celeste_on_field.jl --use-full-initialization \
        --run 6075 --camcol 2 --field 29 \
        output/sdss_6075_2_29_primary_<hash>.csv
    $ julia score_predictions.jl \
        output/sdss_6075_2_29_primary_<hash>.csv \
        output/sdss_6075_2_29_predictions_<hash>.csv
    ```

## Utilities

SDSS imagery, as downloaded from the server, comes in one FITS file per frame, with pixels in units of nMgy, sky-subtracted, with somewhat complicated calibration data in additional extensions. Celeste works with pixels in units of nelec, with sky added. (See [[About SDSS and Stripe 82]] for details.) The script `extract_sdss_image.jl` reads SDSS imagery for a given RCF using `SDSSIO.jl` and writes a single FITS file with all five frames (one for each band) included as five extensions, with pixels in units of nelec, sky-added, as analyzed by Celeste. This is also the way synthetic and GalSim images are written, so this facilitates direct comparison between real and synthetic imagery for the same frame. The output file from `extract_sdss_image.jl` also includes average sky level and gain parameters (in the extension headers), for convenience. (But in real SDSS imagery, these calibration values can vary across the image, so this is just a summary.)

The script `jld_catalog_to_csv.jl` converts a JLD catalog to the common catalog CSV format. Note this is slightly more than just converting numbers from one format to another---in some cases, units also change, as the JLD catalog uses Celeste's internal parameter representation, while the common catalog CSV format sometimes uses more interpretable physical units.