Some parts in game consits of multiple, and so to make customization easier they are combined into groups.

Since usually when you install left mirror, you'd also want right mirror to be changed with it.

To  make this happen Extended Customization treats **LEFT** or **FRONT** part as a main one. This measn that changing left part whould cause other connected parts to change.

To link parts together we need to add **KITNUMBER** Integer attribute to each of the parts with the same value.

| Part  | Connected parts |
| ------------- | ------------- |
| LEFT_SIDE_MIRROR | RIGHT_SIDE_MIRROR |
| LEFT_HEADLIGHT  | RIGHT_BRAKELIGHT, LEFT_HEADLIGHT_GLASS, RIGHT_HEADLIGHT_GLASS  |
| LEFT_BRAKELIGHT | RIGHT_BRAKELIGHT, LEFT_BRAKELIGHT_GLASS, RIGHT_BRAKELIGHT_GLASS |
| FRONT_WINDOW | DECAL_FRONT_WINDOW |
| REAR_WINDOW | DECAL_REAR_WINDOW |
| DOOR_LEFT | DOOR_RIGHT |
| FRONT_BRAKE | REAR_BRAKE |
| FRONT_ROTOR | REAR_ROTOR |