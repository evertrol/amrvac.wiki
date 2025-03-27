3D case

Intel(R) Xeon(R) CPU E5-2630, 16 GB, Ubuntu 24.04.2


Case used: tests/hd/benchmark_KH3D

base: version 3.1, april 29 2024, with one fix (`usr_init_one_grid => initonegrid_usr` in mod_usr.t)

Parameters:
  Block and domain sizes: 16 & 64.
  autconvert = F


Results:
Single core

base: 53.882

generic-nd: 53.817 sec


Four cores

base: 15.913 sec

generic-nd: 15.353 sec
