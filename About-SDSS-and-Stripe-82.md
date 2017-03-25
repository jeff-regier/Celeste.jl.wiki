* **SDSS** is the [**Sloan Digital Sky Survey**](http://www.sdss.org/), the project which gathered the imagery on which Celeste runs (currently).
* SDSS divides the sky into regions labeled (hierarchically) by a **run**, **camcol** (camera column) and **field** number; this triplet of numbers uniquely identifies a particular image of some region of the sky (a field) taken at some time. For example, run 4263, camcol 5, field 119.
* **Stripe 82** refers to a portion of the sky which was imaged many times. By *co-adding* imagery from different runs (essentially aligning the images and averaging them), we get a higher signal-to-noise image which allows more accurate detection and assessment of light sources. This is valuable, because we can use the co-added images to derive a "ground truth" catalog of light sources in the field, then run Celeste on imagery from a *single* (not co-added) SDSS run and gauge Celeste's accuracy.
    * The ground truth values come not from running Celete on the co-added imagery, but from running **Photo**, the legacy image analysis pipeline.

## How to get SDSS imagery

Go to the `test/data` directory and run, e.g.,

```
make RUN=4263 CAMCOL=5 FIELD=119
```

to download imagery for the specified RCF into `test/data`. Celeste will know how to find it (via the `SDSSIO` module).

## How to get "ground truth" data for Stripe 82

Stripe 82 catalog data is stored in the SDSS [CAS Stripe 82 database](http://cas.sdss.org/stripe82). Co-add catalog data is stored in the special run numbers 106 and 206. You can find a list of Stripe 82 RCFs [here](http://classic.sdss.org/dr7/coverage/sndr7.html).