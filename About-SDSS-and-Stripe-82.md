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

Stripe 82 catalog data is stored in the SDSS [CAS Stripe 82 database](http://cas.sdss.org/stripe82). Co-add catalog data is stored in the special run numbers 106 and 206. You can find a list of Stripe 82 RCFs [here](http://classic.sdss.org/dr7/coverage/sndr7.html), or you can run this CAS query:

```sql
select distinct run, camcol, field, ramin, ramax, decmin, decmax
from dr8.frame
where
  rerun = 301 and
  ramin > 0 and ramax < 1 and
  decmin > 0 and decmax < 1
order by run, camcol, field
```

Then, you can fetch ground truth catalog data by selecting the "Stripe82" context (top left of CasJobs interface) and running a query such as

```sql
--declare @BRIGHT bigint set @BRIGHT=dbo.fPhotoFlags('BRIGHT')
declare @SATURATED bigint set @SATURATED=dbo.fPhotoFlags('SATURATED')
declare @EDGE bigint set @EDGE=dbo.fPhotoFlags('EDGE')
declare @NODEBLEND bigint set @NODEBLEND=dbo.fPhotoFlags('NODEBLEND')
declare @bad_flags bigint set @bad_flags=(@EDGE|@NODEBLEND)

select *
from (
  select
    objid, rerun, run, camcol, field, flags,
    ra, dec, probpsf,
    psfmag_u, psfmag_g, psfmag_r, psfmag_i, psfmag_z,
    devmag_u, devmag_g, devmag_r, devmag_i, devmag_z,
    expmag_u, expmag_g, expmag_r, expmag_i, expmag_z,
    fracdev_r,
    devab_r, expab_r,
    devphi_r, expphi_r,
    devrad_r, exprad_r,
    (flags & @SATURATED) as is_saturated
  into coadd_field_catalog
  from stripe82.photoobj
  where
    run in (106, 206) and
    ra between 0.442 and 0.607 and
    dec between 0.410 and 0.636
) as tmp
where
  ((psfmag_i < 22 and probpsf = 1) 
   or (probpsf = 0 and (expmag_i < 22 or devmag_i < 22)))
  and (flags & @bad_flags) = 0
```

where you can modify the bounds on `ra` and `dec`. Finally, download the `MyDB.coadd_field_catalog` table as a FITS file (you can go to the "MyDB" tab and follow the links). (If you've already run this query, you'll need to delete the `coadd_field_catalog` table from your `MyDB`, or change the name.)

### How to run CAS queries

Go to https://skyserver.sdss.org/CasJobs/SubmitJob.aspx. You will need to create a (free) account.