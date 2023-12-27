## RIDE_HEIGHT_OFFSET
Use **RIDE_HEIGHT_OFFSET** Boolean attribute on BODY part to give it additional ride height offset, could be negative or positive depending on if you want car to be lower or higher with certain bodykit.

## TIRE_OFFSET
The are three attributes to define tire offset. You can use **FRONT_TIRE_OFFSET** and **REAR_TIRE_OFFSET** Floating attributes on **BODY** part to define track width. This will override VLT values also allowing to setup trackwidth for bokykits with kinumber higher then 6.

Alternatively you can use **TIRE_OFFSET** Floating attribute on **FRONT_BUMPER_BADGING_SET**(FRONT_FENDER) and **REAR_BUMPER_BADGING_SET**(REAR_FENDER) parts to define track width per axle, front and rear respectively.

