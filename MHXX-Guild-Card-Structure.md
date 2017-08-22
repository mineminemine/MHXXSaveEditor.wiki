## Guild Card

Offset (Hex)|Size|Description
------------|----|-----------
0000|12|Name (UTF-16) ??
000C|12|Unknown
0018|1|Weapon type
0019|1|Voice
001A|1|Eye color
001B|1|Clothing
001C|1|Gender
001D|1|Hunting style
001E|1|Hairstyle
001F|1|Face
0020|1|Features
0021|3|Unknown
0024|4|Chest armor pigment
0028|4|Arms armor pigment
002C|4|Waist armor pigment
0030|4|Legs armor pigment
0034|4|Head armor pigment
0038|4|Skin color
003C|4|Hair color
0040|4|Features color
0044|4|Clothing color
0048|320|Unknown
0188|548|[Prowler](#palico)
03CC|580|First [Palico](#palico)
0610|580|Second [Palico](#palico)
0854|6|Unknown
07DA|2|Total completed Village quests
07DC|2|Total completed Low Hub quests
07DE|2|Total completed High Hubs quests
07E0|2|Total completed Special Permits quests
07E2|2|Total completed Arena quests
07E4|2|Total Street Pass tags
07E6|66|Unknown
08B0|8|Guild Card ID
08B8|30|Village Weapons Usage (15 Weapons, 2 bytes each)
08D6|30|Hub Weapon Usage (15 Weapons, 2 bytes each)
08F4|30|Arena Weapon Usage (15 Weapons, 2 bytes each)
0912|2|Unknown
0914|4|Play Time
0918|162|[Hunting Log](#Hunting Log) 1
...|...|...
0ECA|162|[Hunting Log](#Hunting Log) 10
0F6C|??|Unknown

## Palico

Offset (Hex)|Size|Description
------------|----|-----------
000|12|Name (UTF-16)
012|
024|4|Coat RGBA value
028|4|Right Eye RGBA Value
02C|4|Left Eye RGBA Value
030|4|Vest/Apron RGBA Value
034|20|Unused color values (RGBA - always sets of 00 00 00 FF)
04C|4|Experience
050|1|Level
051|1|Forte
052|1|Enthusiasm
053|1|Target
054|8|Equipped Action 1-8
05C|8|Equipped Skill 1-8
064|16|Learned Action 1-16
074|12|Learned Skill 1-12
080|2|Learned Action "RNG"
082|2|Learned Skill "RNG"
084|4|Original owner's ID (first half of Guild Card ID)
088|3|Forte-specific ID (has no effect on legality)
08B|1|Palico ID (always 0?)
08C|60|Greeting
0C8|32|Name Giver
0E8|32|Previous Master
108|288?|Unknown

## Hunting Log

Offset (Hex)|Size|Description
------------|----|-----------
00|8|Unknown
08|32|Title of the quest
28|28|Unknown (Time? Rare Reward? Size Record?)
44|22|Unknown (First Character) (UTF-16 Name @00)
5A|16|Second Hunter Name (UTF-16)
6A|6|Second Hunter Terminator (90 D9 FF 0F 28 7E)
70|16|Third Hunter Name (UTF-16)
80|6|Third Hunter Terminator (90 D9 FF 0F 28 7E)
86|16|Fourth Hunter Name (UTF-16)
96|6|Fourth Hunter Terminator (90\|00 D9\|00 FF 0F 28 7E)
9C|1|First Hunter Weapon Type
9D|1|Second Hunter Weapon Type
9E|1|Third Hunter Weapon Type
9F|1|Fourth Hunter Weapon Type