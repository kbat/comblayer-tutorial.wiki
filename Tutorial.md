In this tutorial, we will build the geometry of an electron gun test facility.
This facility consists of a short electron accelerator with a detector setup. The accelerator is housed in a room with thick concrete walls that provide radiation shielding.

We will work in the [GunTestFacility](https://github.com/SAnsell/CombLayer/tree/GunTestFacility) branch.

1. Our development starts with this [initial commit](https://github.com/SAnsell/CombLayer/commit/f73f1a469?w=1) where the `.h` and `.cxx` files were created with the [cl-paster](https://github.com/kbat/mc-tools/blob/master/mctools/common/CombLayer/paster/cl-paster.py) tool:
```
cl-paster -model Model/MaxIV/Linac -namespace xraySystem -m "Gun Test Facility building" -t Default GunTestFacilityHall
```
Note that at the time of that commit, the CombLayer build procedure was slightly different: instead of directly running CMake directly, you first had to generate the `CMakeLists.txt` files with `CMake.pl -O` script, and only then run `cmake` followed by `make`.
