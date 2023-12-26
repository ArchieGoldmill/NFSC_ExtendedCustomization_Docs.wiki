To add visual representaion of neon, you can add neon markers, that are used to render neon tubes in game.

Marker names are **NEON_STARTXX** and **NEON_ENDXX**, where **XX** is the number of neon tube, for exaple 00, 01, 02 etc. You can add up to 99 neon tubes to a single part.

Neon markers can be added to the following parts:
* FRONT_BUMPER
* REAR_BUMPER
* SKIRT
* INTERIOR

You need to specify it in the car's compile txt file.
You'll have to add them to the list of all markers in NFS-CarToolkit\Data\Carbon\PositionMarkers.txt, do not forget to Reload DATA foler in CTK.

![image](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/assets/52400890/2df6c517-87a1-4525-b024-f4468e22af45)

For example:
```
MARKER		ALL		_NEON_FRONT_START00		NEON_START00		KIT00_BUMPER_FRONT	0 0 0
MARKER		ALL		_NEON_FRONT_END00		NEON_END00		KIT00_BUMPER_FRONT	0 0 0
MARKER		ALL		_NEON_FRONT_START01		NEON_START01		KIT00_BUMPER_FRONT	0 0 0
MARKER		ALL		_NEON_FRONT_END01		NEON_END01		KIT00_BUMPER_FRONT	0 0 0
MARKER		ALL		_NEON_FRONT_START02		NEON_START02		KIT00_BUMPER_FRONT	0 0 0
MARKER		ALL		_NEON_FRONT_END02		NEON_END02		KIT00_BUMPER_FRONT	0 0 0
```