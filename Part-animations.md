To add some dynamics to your car mod, you can use animation markers to tell ExtendedCustomization script which parts to animate.

## Animation markers
Adding animation markers is as simple as any other marker in the game, you need to specify it in the car's compile txt file.
The markers are:
* ANIM_START
* ANIM_END

You'll have to add them to the list of all markers in _NFS-CarToolkit\Data\Carbon\PositionMarkers.txt_, do not forget to Reload DATA foler in CTK.

![image](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/assets/52400890/2df6c517-87a1-4525-b024-f4468e22af45)

Here is example for marker setup for open hood animation, notice that only one actual marker __HOOD_AMIM00_ is used, since hood only need to roate, not to move, but you can use different ones for _ANIM_START_ and _ANIM_END_
```
MARKER	ALL	_HOOD_AMIM00	ANIM_START	KIT00_HOOD	0 0 0
MARKER	ALL	_HOOD_AMIM00	ANIM_END	KIT00_HOOD	0 -60 0
```
<img src="https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/assets/52400890/4a387df3-8cef-4647-a5f8-c44dfcbb3f27" width=300><br />
<br />
##How it works:
_ANIM_START_ defiens axis of rotation and initial position, _ANIM_END_ defines the final position and roation angles.<br />
<br />
## Sub parts
Animated parts also include sub parts that are going to be aniamted with them.
Currently only the following parts support animations:
| Part  | Sub parts |
| ------------- | ------------- |
| HOOD | |
| LEFT_HEADLIGHT | LEFT_HEADLIGHT_GLASS |
| RIGHT_HEADLIGHT | RIGHT_HEADLIGHT_GLASS |
| DOOR_LEFT | FRONT_LEFT_WINDOW, LEFT_SIDE_MIRROR |
| DOOR_RIGHT | FRONT_RIGHT_WINDOW, RIGHT_SIDE_MIRROR |
| BRAKELIGHT (trunk) | REAR_WINDOW, DECAL_REAR_WINDOW, SPOILER, UNIVERSAL_SPOILER_BASE, LICENSE_PLATE |
| SPOILER |  |

_Notice that SPOILER can be sub part of TRUNK, in this case spoiler can not have its own animation._

## Animation attributes
Since some parts are out of car's scope, TRUNK part supports the following attributes
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| ANIMATE_SPOILER | Boolean | Disables or enables SPOILER animation with TRUNK part. |
| ANIMATE_LICENSE_PLATE | Boolean | Disables or enables LICENSE_PLATE animation with TRUNK part. |

other sub parts support **ANIMATE** Boolean attribute, that can define per part if it should be animated.

## Active aero
Besides animation markers, SPOILER part should also have **ACTIVE_AERO** Floating attribute, that defines the speed in KM/H, at which activate aero should be activated.