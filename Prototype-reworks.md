# Prototype reworks

| Serial number      | Modifications*                                                | Notes      |
| ------------------ | ------------------------------------------------------------ | ---------- |
| 1907180PW0006A0101 | - R363 changed to 10k <br /> - R377, R378 changed to 10k <br /> | Si549: LVDS + LVDS variant |
| 1907180PW0006A0102 | - R377, R378, R379, R380, R363, R364 changed to 10k <br /> - Resoldered IC43, IC44 | Si549: LVDS + LVDS variant |
| 1907180PW0006A0103 | - EEPROM changed to 2kbit <br /> - Heatsink milled to fit in NAT-R5 crate <br /> | Si549: LVDS + LVDS variant |
| 1907180PW0006A0104 |  | Si549: LVDS + LVDS variant|
| 1907180PW0006A0105 |  | Si549: LVDS + LVDS variant|

\* *Other than listed below*

All boards have these additional modifications with respect to v1.0 schematics:
* Si549 RC variant changed to LVDS version:
  * R278 changed to 0R
  * Removed C561 
  * R349 changed to 0R 
  * Removed R351 
  * Added 100nF C557 
  * Changed R331 R332 to 0R
  * Removed R110 R111
  * C576 C577 changed to 0R
* Fixed SDRAM reference voltage - Grounded C346 
* Fixed FLASH programming and readout - Removed R13