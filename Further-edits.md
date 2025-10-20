2. In the [next commit](https://github.com/SAnsell/CombLayer/commit/ec2f43414?w=1), we rename these variables with the `MainRoom` prefix, since we are going to build a room called `MainRoom`. Note that (almost) every variable in CombLayer has both a **name** and a **title**.
The **name** is used as a C++ code variable name, while `title` is used to access the variable in the parameters.
For example, in our geometry, the C++ variable named `mainRoomLength` has the title of `GTFHallMainRoomLength`, and its value can be obtained [with the following code](https://github.com/SAnsell/CombLayer/blob/ec2f434142f79a717fb5256f47edde13ee10c2f5/Model/MaxIV/GunTestFacility/GunTestFacilityHall.cxx#L136):
```
mainRoomLength=Control.EvalVar<double>(keyName+"MainRoomLength");
```
where the component name (`keyName`) is `GTFHall`. The same component can be used in another geometry, and then its variables will be prefixed with a different `keyName` value.