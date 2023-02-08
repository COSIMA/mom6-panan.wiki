There are a few steps that we need to go through to set up the basic input files for a new regional configuration.

# Domain
The first thing to be done is to decide on the domain, and generate a grid which encompasses the domain with an appropriate resolution. There are some tools like [make_hgrid](https://github.com/NOAA-GFDL/FRE-NCtools/tree/master/tools/make_hgrid) to help with this, but ultimately this is the underpinning of all the following inputs! The file we need for this step is `ocean_hgrid.nc`, which has double-resolution *x* and *y* points (defining cell/edge centres and corners), as well as *dx*, *dy* and the cell area, which can be useful for other downstream tools.

# Topography
Once you have a domain (and therefore a grid), the actual topography for the model is needed. This is particularly important for defining the land/sea mask, used in both the model components, and the exchange grid between the different coupler components. The [COSIMA Domain Tools](https://github.com/COSIMA/domain-tools), for example, could be used during this step.

# Masks
The combination of grid file and topography are the inputs we need to generate the masks. There are two types of masks we generate: the *exchange grid* (also known as the mosaic), which tells the coupler how to pass data between the different model components; and the *computational mask*, which is simply used for masking off processors who would be doing no work because their local domain is entirely land.

## Generating the exchange grid
For this step, we use two tools: [make_solo_mosaic](https://github.com/NOAA-GFDL/FRE-NCtools/tree/master/tools/make_solo_mosaic) and [make_quick_mosaic](https://github.com/NOAA-GFDL/FRE-NCtools/tree/master/tools/make_quick_mosaic). Here's an example invocation of these:

```command
$ make_solo_mosaic --num_tiles 1 --dir . --mosaic_name ocean_mosaic \
  --tile_file ocean_hgrid.nc --periodx 360
$ make_quick_mosaic --input_mosaic ocean_mosaic.nc --mosaic_name grid_spec \
  --ocean_topog ocean_topog.nc
```

This will create a few new files that define the exchange grid:
- `atmos_mosaic_tile1Xland_mosaic_tile1.nc`
- `atmos_mosaic_tile1Xocean_mosaic_tile1.nc`
- `land_mosaic_tile1Xocean_mosaic_tile1.nc`
- `grid_spec.nc`

## Generating the computational mask
We use the [check_mask](https://github.com/NOAA-GFDL/FRE-NCtools/tree/master/tools/check_mask) tool for this step. At this point, you'll make the decision about the computational layout of the model: the number of processors and/or their tile size. If you know ahead of time the processor layout *X,Y* you'd like to use, you can specify these directly (replacing **X** and **Y** by their actual values).

```command
$ check_mask --grid_file ocean_mosaic.nc --ocean_topog ocean_topog.nc \
  --layout X,Y
```

Otherwise, you can generate a suite of masks for different processor counts in a specified range:

```command
$ check_mask --grid_file ocean_mosaic.nc --ocean_topog ocean_topog.nc \
  --min_pe <min_processors> --max_pe <max_processors>
```

# Forcing
This is a pretty tricky part of the whole puzzle. A modification of the original workflow used to set up the forcing has been packaged up as the [mom6-regional-scripts](https://github.com/COSIMA/mom6-regional-scripts). Unfortunately, this isn't entirely general and will probably still require you to get your hands dirty. The two main considerations are:

1. boundary forcing (cut out from a source model)
2. initial condition (restart/snapshot from a source model)

**Very important** for both of these: FMS struggles with NaN values. Whether there are missing values in the forcing/initial condition, or even the `_FillValue` is set to NaN, you'll likely see strange failures. Some possible culprits:

<details><summary>Example failures</summary>

## NaN in the fill value
```
WARNING from PE   782: btstep: eta has dropped below bathyT:  -1.5232255253979678E+36 vs.  -1.6280322265625000E+03 at  -1.8238E+02 -3.7198E+01    392    339

 h<0 at k=           1 h_old=  1.132898881447171E-006 wup=
  0.000000000000000E+000 wdn=  5.679951354068180E-003 dw_dz=
 -5.679951354068180E-003 h_new= -5.678818455186733E-003 h_err=
  1.261202554407466E-018

FATAL from PE   788: MOM_regridding: adjust_interface_motion() - implied h<0 is larger than roundoff!
```

This could be traced back by running with a debug-enabled executable, ending up with the following backtrace:
```
forrtl: error (65): floating invalid
Image              PC                Routine            Line        Source             
symmetric_FMS2-9b  00000000062F2B4B  Unknown               Unknown  Unknown
libpthread-2.28.s  0000152311709CF0  Unknown               Unknown  Unknown
symmetric_FMS2-9b  0000000005D07F01  mpp_io_mod_mp_mpp         630  mpp_io_util.inc
symmetric_FMS2-9b  0000000005CF79B6  mpp_io_mod_mp_mpp         162  mpp_io_util.inc
symmetric_FMS2-9b  0000000006007501  time_interp_exter         449  time_interp_external.F90
symmetric_FMS2-9b  000000000311D216  mom_interp_infra_         262  MOM_interp_infra.F90
symmetric_FMS2-9b  0000000000E46C1E  mom_open_boundary         855  MOM_open_boundary.F90
symmetric_FMS2-9b  0000000001A036E3  mom_state_initial         607  MOM_state_initialization.F90
symmetric_FMS2-9b  0000000000652EA7  mom_mp_initialize        2596  MOM.F90
symmetric_FMS2-9b  00000000031E3C62  ocean_model_mod_m         277  ocean_model_MOM.F90
symmetric_FMS2-9b  0000000003E180A8  coupler_main_IP_c        1837  coupler_main.F90
symmetric_FMS2-9b  0000000003E02707  MAIN__                    611  coupler_main.F90
symmetric_FMS2-9b  0000000000412762  Unknown               Unknown  Unknown
libc-2.28.so       000015231136BD85  __libc_start_main     Unknown  Unknown
symmetric_FMS2-9b  000000000041266E  Unknown               Unknown  Unknown
```

</details>