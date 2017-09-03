## Weapons

Offset (Hex)|Size|Description
------------|----|-----------
0000|1 |Equipment [Type and Level](#equipment-type--level)
0001|2 |Equipment ID
0003|2 |Unknown
0005|2 |Decoration 1
0007|2 |Decoration 2
0009|2 |Decoration 3
000B|24|Unknown

## Insect Glaive

Offset (Hex)|Size|Description
------------|----|-----------
0000|1 |Equipment [Type and Level](#equipment-type--level)
0001|2 |Equipment ID
0003|2 |Unknown
0005|2 |Decoration 1
0007|2 |Decoration 2
0009|2 |Decoration 3
000B|1 |Kinsect Type
000C|1 |Kinsect Level
000D|1 |Power Level
000E|1 |Weight Level
000F|1 |Speed Level
0010|1 |Fire Level
0011|1 |Water Level
0012|1 |Thunder Level
0013|1 |Ice Level
0014|1 |Dragon Level
0015|2 |Unknown
0017|1 |Power EXP
0018|1 |Weight EXP
0019|1 |Speed EXP
001A|1 |Unknown
001B|1 |Fire EXP
001C|1 |Water EXP
001D|1 |Thunder EXP
001E|1 |Ice EXP
001F|1 |Dragon EXP
0020|3 |Unknown

## Armor

Offset (Hex)|Size|Description
------------|----|-----------
0000|1 |Equipment [Type and Level](#equipment-type--level)
0001|2 |Equipment ID
0003|2 |Transmogrify Equipment ID
0005|2 |Decoration 1
0007|2 |Decoration 2
0009|2 |Decoration 3
000B|24|Unknown

## Talismans

Offset (Hex)|Size|Description
------------|----|-----------
0000|1 |Equipment [Type and Level](#equipment-type--level)
0001|2 |Equipment ID
0003|2 |Unknown
0005|2 |Decoration 1
0007|2 |Decoration 2
0009|2 |Decoration 3
000B|1 |Skill 1 ID
000C|1 |Skill 2 ID
000D|1 |Skill 1 Level
000E|1 |Skill 2 Level
000F|1 |Slots
0010|1 |Unknown
0011|1 |Grade ID (Rarity Group)
0012|18|Unknown

## Palico Equipment

Offset (Hex)|Size|Description
------------|----|-----------
0000|1 |Equipment Type (May also contain level, but unlikely for Palico equipment, thus level can be ignored)
0001|2 |Equipment ID
0003|2 |Transmogrify Equipment ID
0005|31|Unknown

## Equipment Type & Level

Equipment type and level is packed together in 1 byte however only 12 bits are actually used. 7 bits = level, 5 bits = eqp type.