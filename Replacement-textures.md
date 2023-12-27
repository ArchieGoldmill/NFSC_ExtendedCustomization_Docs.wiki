Replacement textures use special placeholder names that then can be dynamically replaced in game. You'll have to add them to the list of generic textures in NFS-CarToolkit\Data\Carbon\GenericTextures.txt, do not forget to Reload DATA foler in CTK.

![image](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/assets/52400890/2df6c517-87a1-4525-b024-f4468e22af45)

## INTERIOR
**INTERIOR** is used with **TEXTURE_NAME** Key attribute, this way interior texture can be replaced on car parts that use it but are not part of interior mesh, for example: doors interior part or roof. First script will look directly for **TEXTURE_NAME**, in case not found it will attempt to use **TEXTURE_NAME**_OFF.

## INTERIOR_GLOW
**INTERIOR_GLOW** is used to swap interior on and off textures when in frontend or in race. This texture also uses **TEXTURE_NAME** Key attribute to define base texture name, and then adds _OFF and _ON postfixes. This textures can benefit from [Emissive On](https://github.com/ArchieGoldmill/NFSC_ExtendedCustomization_Docs/wiki/Emissive-textures) class name.

## REVERSE
**REVERSE** is used to swap textures when car is going backwards, so now not only the flare but also the texture is indicating. The textures to swap are [CARNAME]_REVERSE_OFF and [CARNAME]_REVERSE_ON.

## DAMAGE
Headlights and brakelights now support Pro Street like damage textures to them. You need to use default texture names, such as HEADLIGHT_LEFT, HEADLIGHT_GLASS_LEFT etc to make it work. Script checks if damage texture exists and applies it when car get certain amount of damage. Texture name should countain **_DAMAGE0** in the end, for example [CARNAME]_KIT00_HEADLIGHT_DAMAGE0.