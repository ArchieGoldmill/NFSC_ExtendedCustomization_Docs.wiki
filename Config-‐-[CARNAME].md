Car specific configuration file, should be stored in _scripts\ExtendedCustomizationCars_. The goal of this file is to store everything that is different from [ExtendedCustomization.ini](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/wiki/ExtendedCustomization.ini). For example enabled parts or used cameras.

File name should match the car's name in CARS folder.

### [PART_<PART_NAME>]
Config supports the following parts:

| Section  | Aftermarket | Autosculpt |
| ------------- | ------------- | ------------- |
| PART_BODY  | ✅ | ❌ |
| PART_FRONT_BUMPER | ✅ | ✅ |
| PART_REAR_BUMPER | ✅ | ✅ |
| PART_SKIRT | ✅ | ✅ |
| PART_HOOD | ✅ | ✅ |
| PART_ROOF_SCOOP | ✅ | ✅ |
| PART_SPOILER | ✅ | ✅ |
| PART_EXHAUST | ✅ | ✅ |
| LEFT_SIDE_MIRROR | ✅ | ❌ |
| PART_LEFT_DOOR | ✅ | ❌ |
| PART_LICENSE_PLATE | ❌ | ✅ |
| PART_FRONT_BRAKE | ✅ | ❌ |
| PART_FRONT_ROTOR | ✅ | ❌ |
| DECAL_FRONT_WINDOW_TEX0 | ✅ | ❌ |
| DECAL_REAR_WINDOW_TEX0 | ✅ | ❌ |
| PART_LEFT_HEADLIGHT | ✅ | ❌ |
| PART_LEFT_BRAKELIGHT | ✅ | ❌ |
| PART_FRONT_BUMPER_BADGING | ✅ | ❌ |
| PART_REAR_BUMPER_BADGING | ✅ | ❌ |
| PART_INTERIOR| ✅ | ❌ |
| PART_ROOF| ✅ | ✅ |
| PART_FRONT_WHEEL| ✅ | ✅ |
| PART_REAR_WHEEL| ✅ | ✅ |
| PART_VINYL_GENERIC| ✅ | ❌ |
| PART_CV | ❌ | ✅ |
| PART_MISC | ❌ | ✅ |
| PART_CUSTOM_HUD | ✅ | ❌ |
| PART_STEERINGWHEEL | ✅ | ❌ |
| PART_BRAKELIGHT | ✅ | ❌ |
| PART_HEADLIGHT | ✅ | ❌ |

Each part configuration should start with Section name, for example [PART_FRONT_BUMPER].
Then under it you can define part settings, such as:
| Name | Values |
| ------------- | ------------- |
| AftermarketEnabled  | **-1** - use value from [main config file](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/wiki/Config-%E2%80%90-ExtendedCustomization.ini) (this is default value, so no need to specify explicitly), 0 - remove part from aftermarket parts, 1 - add part to aftermarket parts |
| AutosculptEnabled | **-1** - use value from [main config file](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/wiki/Config-%E2%80%90-ExtendedCustomization.ini) (this is default value, so no need to specify explicitly), 0 - remove part from autosculpt parts, 1 - add part to autosculpt parts |
| Carbon | **-1** - use value from [main config file](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/wiki/Config-%E2%80%90-ExtendedCustomization.ini) (this is default value, so no need to specify explicitly), 0 - part will not have carbon swticher, 1 - part will have carbon swticher |
| Camera | String value of camera to be used for specific part, leave empty or do not specify at all to use value from [main config file](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/wiki/Config-%E2%80%90-ExtendedCustomization.ini) |
| Header | String name of a localized string to be used as a name for a part, leave empty or do not specify at all to use value from [main config file](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/wiki/Config-%E2%80%90-ExtendedCustomization.ini) |
| Animate | Defines part to be animated when part is selected in the customization menu, 0 - none, 1 - headlights, 2 - hood, 3 - left door, 4 - right door, 5 - doors, 6 - trunk. **-1** - use value from [main config file](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/wiki/Config-%E2%80%90-ExtendedCustomization.ini) (this is default value, so no need to specify explicitly)

### [CUSTOM_TEXTURES]
Since cars a loaded dynamically into game memmory, game only loads specific texture names from car's textures.bin. Why not load everything there is you might ask, well in Underground series cars had a lot of alternative textures for different headlights, brakelights and engines. Although Carbon does not have this type of customization anymore the texture load code is still the same.

However if already existing texture names are not enough, you can use Custom Texture names.
To do that simply add Texture_<num> and texture name to load.
For example:
```
[CUSTOM_TEXTURES]
Texture_00 = SKYLINE_STYLE01_ENGINE
Texture_01 = SKYLINE_STYLE02_ENGINE
```
