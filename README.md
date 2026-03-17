# StellarH7V2 – VTX Power Control Switcher (Skyzone/DJI)

## Context
+ Flight Controller (FC): StellarH7V2
+ Transistor: BD131 (NPN Bipolar Junction Transistor)
+ VTX1: Analog Skyzone TX2501CN
+ VTX2: DJI Unit O4 (WIP)


Experimental results show:
+ Maximum power (Pmax): 2500 mW
+ Input voltage: 12V
+ Measured current: ≤ 1A (typically ~0.9A)

BD131 is a suitable choice for this application.
```
# from BD131 datasheet:
• High current (max. 3 A)
• Low voltage (max. 45 V).
```

# Wiring Configuration (Single Transistor)
For single analog VTX case:
+ Base (B): connected to S5 (SERVO9) output from FC
+ Collector (C): connected to +12V from the board
+ Emitter (E): connected to +VTX (power input)
+ GND: common ground (not switched / not interrupted)

# TODO: VTX2 Section (DJI)

# Notes:
1. [StellarH7V2 Documentation, ArduPilot Docs](https://ardupilot.org/sub/docs/common-stellarh7v2.html)
2. [BD131 Datasheet, alldatasheet.com](https://www.alldatasheet.com/datasheet-pdf/pdf/16167/PHILIPS/BD131.html)
3. [GPIOs, ArduPilot Docs](https://ardupilot.org/copter/docs/common-gpios.html)
4. [Relay Switch, ArduPilot Docs](https://ardupilot.org/copter/docs/common-relay.html)
5. [StellarH7V2 Flight Controller - hwdef.dat, Github](https://github.com/ArduPilot/ardupilot/tree/master/libraries/AP_HAL_ChibiOS/hwdef/StellarH7V2)