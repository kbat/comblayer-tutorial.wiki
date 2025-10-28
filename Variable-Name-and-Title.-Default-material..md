# 2. Edit variable names
In the [next commit](https://github.com/SAnsell/CombLayer/commit/ec2f43414?w=1), we rename these variables with the `MainRoom` prefix, since we are going to build a room called `MainRoom`. Note that (almost) every variable in CombLayer has both a **name** and a **title**.
The **name** is used as a C++ code variable name, while `title` is used to access its value.
For example, in our geometry, the C++ variable named `mainRoomLength` has the title of `GTFHallMainRoomLength`, and its value can be obtained [with the following code](https://github.com/SAnsell/CombLayer/blob/ec2f434142f79a717fb5256f47edde13ee10c2f5/Model/MaxIV/GunTestFacility/GunTestFacilityHall.cxx#L136):
```
mainRoomLength=Control.EvalVar<double>(keyName+"MainRoomLength");
```
where the component name (`keyName`) is `GTFHall`. The same component can be used in another geometry, and then its variables will be prefixed with a different `keyName` value.

# 3. Add voidMat variable
Commit [ba8e7de7e](https://github.com/SAnsell/CombLayer/commit/ba8e7de7e?w=1) adds a new variable, `voidMat`, which defines the material of the vacuum:
```
voidMat=ModelSupport::EvalDefMat(Control,keyName+"VoidMat","Void");
```
Normally the vacuum material is `Void`, but sometimes (e.g. for ozone production estimation) it needs to have a realistic air composition.
[Notice](https://github.com/SAnsell/CombLayer/blob/ba8e7de7ef9c5ab881bebe681f770382741755fc/Model/MaxIV/GunTestFacility/GunTestFacilityHall.cxx#L145) that `Void` is used as a default value if `VoidMat` is not set.

# 4. Back walls
Commit [8b5cc76a4](https://github.com/SAnsell/CombLayer/commit/8b5cc76a4?w=1) adds two cells for back walls and reorders some `#include` directives.
* We rename `MainCell` to `MainRoom` since our geometry will have several rooms.
* [Notice](https://github.com/SAnsell/CombLayer/blob/8b5cc76a4381c5cb7a851b9e2afb30fe6dddda9a/Model/MaxIV/GunTestFacility/GunTestFacilityHall.cxx#L173) that planes 11 and 14 are built with respect to planes 1 and 4, at a `backWallThick` distance.

# 5. Distance to floor and roof
Commit [cd733a6a8](https://github.com/SAnsell/CombLayer/commit/cd733a6a8?w=1) introduces a variable named `Depth`, which follows a fundamental naming convention used in CombLayer.