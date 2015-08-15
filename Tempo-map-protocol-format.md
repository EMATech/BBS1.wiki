File Format with a padding every 4 bytes slightly modified?

```
HEADER [4B] (BBS ):
01: 0x42 (B)
02: 0x42 (B)
03: 0x53 (S)
04: 0x02
MESSAGE LENGTH [2B]:
05: 0x00 (Message length LSB)
06: 0x00 (Message length MSB)
GUESS:
07: 0x09 (Slot Count ?)
-- Entry Start --
08: 0x00
09: 0x00
10: 0x00
11: 0x00 (Slot lenght LSB)
12: 0x00 (Slot lenght MSB)
FILENAME [15B] (empty):
14: 0x65 (e)
15: 0x6D (m)
16: 0x70 (p)
17: 0x74 (t)
18: 0x79 (y)
19: 0x00
20: 0x00
21: 0x00
22: 0x00
23: 0x00
24: 0x00
25: 0x00
26: 0x00
27: 0x00
28: 0x00
UNKNOWN:
29: 0x00 or 0x08 (Loop enabled)
30: 0x00 through 0x08 (Count In, TOTEST superior values)
31: 0x00
32: 0x00
-- Entry End --
Repeat 8 more entries
-- Tempo and signature Start --
SIGNATURE (MSB = TOP [1-A] = 1-15 , LSB = BOTTOM 1 = 2, 2 = 4, 3 = 8, 4 = 16)
BAR COUNT
TEMPO LSB - Ox80 (128)
TEMPO MSB
-- Tempo and signature End --
```
