One of the ways to link parts together are bodykits. Ulike vanilla, Extended Customization provides Pro Street like approach to bodykits, where kit consists of various parts, such as bumpers, skirts, fenders etc.

## KITNUMBER
Each bodykit should have **KITNUMBER** Boolean attribute, this is the starting point to build your kit. All other parts are going to use it to connect.

## KITW_
Bodykit can have the following parts included:
* HOOD
* FRONT_BUMPER
* REAR_BUMPER
* SKIRT
* FRONT_BUMPER_BADGING_SET(FRONT_FENDER)
* REAR_BUMPER_BADGING_SET (REAR_FENDER)
* BRAKELIGHT (TRUNK)
* HEADLIGHT
* LEFT_HEADLIGHT
* LEFT_BRAKELIGHT
* LEFT_SIDE_MIRROR
* DOOR_LEFT
* EXHAUST
* SPOILER
* FRONT_WINDOW
* FRONT_LEFT_WINDOW
* FRONT_RIGHT_WINDOW
* REAR_WINDOW
* REAR_LEFT_WINDOW
* REAR_RIGHT_WINDOW
* INTERIOR
* ROOF

_Notice that some parts only include left option, this is due to the fact that they also use other way of linking, see [Linking Parts - Special cases](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/wiki/Linking-Parts-%E2%80%90-Special-cases)_

To link part to a bodykit, it should have at least one **KITW_** Integer attribute. The value should be equal to the bodykit's [KITNUMBER](#KITNUMBER).

Parts can have unlimited ammount of **KITW_** attributes, but it should start from 0, **KITW_0**, **KITW_1** and so on.

If part has **KITW_** then it gets only visible when specific bodykit is installed on the car, parts with other **KITW_** values or without it are filtered out.

When new bodykit is installed, script verifies that only supported parts are installed on the car, if any of the current parts is not compatible with new kit, the first compatible part will be installed instead.