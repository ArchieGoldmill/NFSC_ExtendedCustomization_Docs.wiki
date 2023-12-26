Attachments are free slots that can represent any part that you want. However if you want to limit attachments to only belong to specific part, you can do that via marker system. This also allows markers to be moved and scaled (similar to how spoilers or roof scoops are attached).

1. Need to specify that attachemnt part even has a marker, to do that need to add **MARKER_** Key attribute. **MARKER_** should start with 0 (**MARKER_0**, **MARKER_1** and so on).
2. Need to do the same for the target part.
Attachments can be connected to the following parts:
* FRONT_BUMPER
* REAR_BUMPER
* INTERIOR
* SKIRT
* BODY
* ROOF,
* BRAKELIGHT (TRUNK)
* HOOD
3. (Optional)Add a marker to the target part mesh, you need to specify it in the car's compile txt file. Marker name is completely up to you.
You'll have to add them to the list of all markers in NFS-CarToolkit\Data\Carbon\PositionMarkers.txt, do not forget to Reload DATA foler in CTK.

![image](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/assets/52400890/2df6c517-87a1-4525-b024-f4468e22af45)

For example:
```
MARKER		ALL	_STEERINGWHEEL		STEERINGWHEEL		KIT00_INTERIOR	0 20 0
MARKER		ALL	_SEAT_LEFT		SEAT_LEFT		KIT00_INTERIOR	0 0 0
MARKER		ALL	_SEAT_RIGHT		SEAT_RIGHT		KIT00_INTERIOR	0 0 0
```
Addtionally you can add **MARKER_X_S**(where **X** is the number) or **MARKER_X_SX**, **MARKER_X_SY**, **MARKER_X_SZ** Floating attributes to specify scaling for the attachment.

In case you do not need to move or rotate attachment, you can ignore step #3.

If attachemnt has **MARKER_** then it will only appear in the list of parts if any of the target parts has the same attribute.

![image](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/assets/52400890/c07e98f7-c219-489c-9c65-8a0723f0de9b)
![image](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/assets/52400890/8ed0aad2-1892-4d6b-8078-2b8d254157c1)

