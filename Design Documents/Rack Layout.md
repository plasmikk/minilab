# Rack Layout
## Front
+----------------------+
|(1)     Switch        |
|(2)     Patch         |
|(3)     Router        |
|(4) Home Assistant    |
|(5)     Umbrel        |
|(6)  Airflow blank    |
|(7)  Blank (UPS)      |
|(8)  Blank (UPS)      |
+----------------------+

## Rear:
+--------------------------------+
|(1)     Airflow blank           |
|(2)         Blank               |
|(3)   Router PSU blank          |
|(4)      HA PSU blank           |
|(5)    Umbrel PSU blank         |
|(6)         Blank               |
|(7)      Blank (UPS)            |
|(8) Blank (UPS, power passthru) |
+--------------------------------+

# Notes
- **26-12-07**: _Rear Slot 08_ is not physically different from any other blank. The power passthru is in the bottom 0.5U space of the RackMate T1-Plus. The last full U does not occupy this space, allowing room for cables to be passed through it. 
	- **26-12-07**: Alongside the incoming power cable, the WAN cable will pass through the last 0.5U space. 