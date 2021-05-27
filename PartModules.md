This wiki page lists all PartModules that add functionality to parts of Kerbal Space Program
(TODO)

# GamePlay

## ModuleKerbetrotterConverter
Enhancement of the Stock [ModuleResourceConverter](https://www.kerbalspaceprogram.com/api/class_module_resource_converter.html). This module adds the option the change the production rate of the resource converter in flight. This is done vía the Part Action Window (PAW).

#### Fields
- *All inherited fields from the stock [ModuleResourceConverter](https://www.kerbalspaceprogram.com/api/class_module_resource_converter.html)*

## ModuleKerbetrotterDockingAdjustment 
This module allows the change the position of the docking port of a part. The movement is controlled via an animation. The user can position the docking part anywhere between the end and the start of the animation of the part. This module expects that a `ModuleAnimateGeneric` is present. The adjustment can only be done when the animation from this module is "deployed".

#### Fields
- `animationName` <sub>_string_</sub> The name of the animation that controls the position of the dock.
- `defaultposition` <sub>_float_</sub> _(optional)_ The default position of the docking port. The default position is the normalized time of the animation controlling the dock position. This value must be in the range [0,1]. This field has a default value of 0.2.

## ModuleKerbetrotterNuclearStorage
Special module for radioactive resources. This module restricts the transfer of the resources in a vessel. The transfer is only possible when a Kerbal with a specified trait and specified level is aboard the vessel

#### Fields
- `fuelResource` <sub>_string_</sub> The name of the resource that is used as fuel
- `wasteResource` <sub>_string_</sub> The name of the resource that is used as waste
- `minLevelFuelTransfer` <sub>_int_</sub> _(optional)_ The minimal level an engineer must have to transfer the fuel. The default value is 1.
- `minLevelWasteTransfer` <sub>_int_</sub> _(optional)_ The minimal level an engineer must have to transfer the fuel. The default value is 3.
- `transferRate` <sub>_float_</sub> _(optional)_ The rate of the resource transfer und units/second. The default value is 35.

# Visual

## ModuleKerbetrotterConstrainedLookAt
This module copies the rotation of a *source transform * to a *destination transform* but locks the rotation of one axis. The rotation of the locked axis is controlled by a *reference transform*

#### Fields
- `destinationTransformName` <sub>_string_</sub> The name of the transform that should be pointed at another transform
- `sourceTransformName` <sub>_string_</sub> The name of the transform to which the `destinationTransformName` should look at.
- `referenceTransformName` <sub>_string_</sub> The name of the transform that should be used as a reference for the locked rotation
- `constrainedAxis` <sub>axis</sub> The axis whitch rotation should be locked. (Allowed values are X,Y and Z)

## ModuleKerbetrotterEditorMesh
This module controls in which situation a transform is visible. E.g. the transform is only visible in the VAB/SPH, but not in flight.

#### Fields
- `transformNames` <sub>_string_</sub> The name of the transforms that should only be visible in certain situations
- `availableInFlight` <sub>_bool_</sub> When _true_, the transform is visible in flight, else it is not visible in flight. The default value is _true_
- `availableInEditor` <sub>_bool_</sub> When _true_, the transform is visible in the VAB/SPH, else it is not visible. The default value is _true_


