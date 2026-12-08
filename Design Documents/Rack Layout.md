# Rack Layout
## Front
+----------------------+
|        Switch        |
|        Patch         |
|        Router        |
|    Home Assistant    |
|        Umbrel        |
|     Airflow blank    |
|     Blank (UPS)      |
|     Blank (UPS)      |
+----------------------+

## Rear:
+--------------------------------+
|        Airflow blank           |
|            Blank               |
|      Router PSU blank          |
|         HA PSU blank           |
|       Umbrel PSU blank         |
|            Blank               |
|         Blank (UPS)            |
|  Blank (UPS, power passthru)   |
+--------------------------------+

# Notes
- **26-12-07**: _Rear Slot 08_ is not physically different from any other blank. The power passthru is in the bottom 0.5U space of the RackMate T1-Plus. The last full U does not occupy this space, allowing room for cables to be passed through it. 
	- **26-12-07**: Alongside the incoming power cable, the WAN cable will pass through the last 0.5U space. 