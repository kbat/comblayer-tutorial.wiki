In this tutorial, we will build the geometry of an electron gun test facility.
This facility consists of a short electron accelerator with a detector setup. The accelerator is housed in a room with thick concrete walls that provide radiation shielding.

We will work in the [GunTestFacility](https://github.com/SAnsell/CombLayer/tree/GunTestFacility) branch.
The executable used to generate the model is called `maxiv`. To compile it we first generate the `CMake` configuration files by running `CMake.pl -O`, and then compile the executable with `make maxiv`. Obviously, we only need to run `cmake` when adding or removing source files from the project.

> Note that this was the compilation procedure at the time when this tutorial was started (August 2023). Nowadays, the CombLayer build procedure is more standard - you simply run `cmake`, followed by `make maxiv`. If you check out those old commits and try to compile the code now, you might need to fix issues related to C++ version compatibility.

1. Our development starts with this [initial commit](https://github.com/SAnsell/CombLayer/commit/f73f1a469?w=1), where the `.h` and `.cxx` files were created with the [cl-paster](https://github.com/kbat/mc-tools/blob/master/mctools/common/CombLayer/paster/cl-paster.py) tool:
```
cl-paster -model Model/MaxIV/Linac -namespace xraySystem -m "Gun Test Facility building" -t Default GunTestFacilityHall
```
That commit also includes some minor manual edits that are not important for this tutorial.

In order to compile and run the model, 

