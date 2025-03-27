# Setup

- Add a macro flag to the compiler flags: `-DGENDIM`

  Best to do this in the relevant arch/*defs file; adding it in the
  project makefile won't build the library with the flag, since the
  library has its own makefile, which itself (again) reads the
  relevant *defs file.

  This macro is already added to the default and debug builds.

- Use `setup.pl -d=3` as usual, and run `make`.

- set `autoconvert = F` in the parameter file. This part has not been
  modified for generic n-D use.

- Set the `block_nx?` to 0 for the dimensions that will not be used;
  thus, starting with `block_nx3`.


# Benchmarks 

Test case used: tests/hd/benchmark_KH3D

base: master branch (244c677), april 29 2024, with one fix (`usr_init_one_grid => initonegrid_usr` in mod_usr.t)
Roughly equivalent to version 3.1

Parameters:
  Block and domain sizes: 16 & 64.
  autconvert = F

## Platform: Intel(R) Xeon(R) CPU E5-2630, 16 GB, Ubuntu 24.04.2

Results:
Single core

base: 53.882

generic-nd: 53.817 sec


Four cores

base: 15.913 sec

generic-nd: 15.353 sec


# Platform: M1, macbook pro, 16 GB, macOS 14.6.1

One core

base: 15.552 sec

generic-nd: 14.678 sec

Four cores

base: 4.694 sec

generic-nd: 4.652 sec
