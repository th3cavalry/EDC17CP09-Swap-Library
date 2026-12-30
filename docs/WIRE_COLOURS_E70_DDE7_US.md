# E70 X5 35d DDE7 wire colours

**Rough draft, untested.** Read from the wiring diagrams in the LEMON manual, Dec 2026. Stripes are small on the scans; match them against your harness. A "?" means no wire was seen. Pin functions: [WIRING_E70_DDE7_US.md](WIRING_E70_DDE7_US.md).

Where this differs from that page:

- X20001 pin 10 is the fan signal and pin 33 the fan relay on the diagrams; the connector view lists pin 10 as the cut-out relay and 33 as unused.
- X200061 pin 17 drives a switchover valve on the diagrams but is not in the connector view.
- Fuse 3, which feeds X20002 pins 4, 6, 8, is labelled "hot at all times". Meter it.

## DDE X20001 (40 pins, chassis side)

| Pin | Wire | Signal |
|---|---|---|
| 1 | BLU/BRN | CAN high, NOx sensor after SCR |
| 2 | BRN/WHT | Radiator shutter drive |
| 3 | BLU/RED | Brake light switch in |
| 7 | BLK | Start signal from CAS |
| 9 | BLU/BLK | CAN low, NOx sensor |
| 10 | BLK/GRN | Fan signal. Connector page calls it the cut-out relay; the diagrams disagree with that |
| 11 | BRN/GRY or BLU/GRY | Brake light test signal in |
| 13 | GRN/RED | Terminal 15 wake-up (via X10547) |
| 16 | BLK | TD signal to OBD-II socket |
| 17 | WHT/GRY | Fuel heater diagnosis |
| 18 | BRN/GRN | Pedal ground |
| 19 | RED | PT-CAN low |
| 20 | BLU/RED | PT-CAN high |
| 23 | BRN | Pedal ground |
| 24 | WHT | Electric auxiliary heater |
| 25 | GRN/BLU | Terminal 15 from CAS |
| 27 | BRN | Crankcase breather heater |
| 28 | WHT | Pedal signal |
| 29 | WHT/GRN | Pedal signal |
| 32 | BLU/WHT | SCR load relay |
| 33 | BRN/WHT | Fan relay, per A/C and engine performance diagrams. Connector page wrongly lists it unused |
| 35 | GRY | Battery sensor (BSD), from the sensor on the battery |
| 36 | WHT | Bus signal via X10134 |
| 38 | YEL | Pedal supply |
| 39 | YEL/GRN | Pedal supply |
| 40 | BRN/ORG | E-box fan |

Listed as unused: 4, 5, 6, 8, 12, 14, 15, 21, 22, 26, 30, 31, 34, 37

## DDE X20002 (power and ground, from engine performance sheet 4)

| Pin | Wire | Function |
|---|---|---|
| 2 | WHT/BLU or BRN | DDE main relay coil control (relay pin 4) |
| 3, 5, 7 | BRN | Ground, X2042 |
| 4, 6, 8 | RED/BLU | Supply from fuse 3 (30 A), engine electronics fuse carrier |

Pin 1 empty.

**DDE main relay:** pin 6 (coil feed) and pin 1 from fuse F176 (80 A, rear fuse box), pin 4 to DDE X20002 pin 2, pin 2 output (RED/WHT) to the engine electronics fuse carrier X8582 pin 1. Sheet 4 labels fuse 3 "hot at all times", so meter it on the donor's fuse carrier before assuming it is switched or unswitched.

## PT-CAN members (computer data lines diagrams)

DDE (X20001 pins 19 low, 20 high), transmission (X8532 pins 2, 6), transfer case (X8603 pins 6, 7), DSC, gear selector switch, fuel pump module (EKPS), junction box electronics, plus chassis modules you are dropping (dynamic drive, active steering, parking brake, ICM, rear axle torque, vertical dynamics).

The diagrams draw no terminating resistors. With power off, measure across CAN high and low: about 60 ohms means two terminators are present, about 120 means one.

Diagrams: https://lemon-manuals.la/images25/VA361135/ to VA361140, VA362110 to VA362112 (data lines)

## DDE X20008

| Pin | Wire | Signal |
|---|---|---|
| 5-7 | BLK, BLU/GRY, BRN/GRN | SCR delivery module pressure sensor |
| 8-9 | YEL/WHT, BRN/VIO | Temp sensor before SCR cat |
| 10 | BLK/WHT | Active tank temp sensor |
| 14-15 | BRN/WHT, VIO/WHT | Glow module ground and LIN |
| 17 | VIO | Alternator (BSD) |
| 18 | VIO/BRN | Oil condition sensor (BSD) |
| 19-21 | BLK/RED, BLU/RED, BRN/RED | Crankshaft sensor |
| 22-24 | YEL/BLK, GRY/BLK, BRN/BLK | Air mass sensor |
| 25, 26, 28 | VIO/BLU, VIO/RED, ? | Tank heater power switch diagnosis |
| 29 | BLK/GRY | Oil pressure switch |
| 33-37 | WHT/YEL, GRY/BRN, BRN, GRY/BLU, BLK/YEL | O2 sensor before cat |
| 41 | GRY | Throttle valve |
| 44, 53 | YEL/BLU, BRN/YEL | Temp sensor after HP-EGR cooler |
| 45-48 | YEL/RED, BRN/RED, BLU/BLK, YEL/GRN | Fuel pressure/temp sensor |
| 49-50 | BRN/WHT, BLK/WHT | Charge air temp |
| 51 | WHT | LP-EGR valve |
| 52 | WHT/YEL | EGR cooler bypass solenoid |
| 54-56 | BLU/GRN, BLK/BLU, BRN/BLU | Boost pressure sensor |
| 57-59 | BRN/GRN, BLK, BLU/BRN | EGR actuator (ground, signal, supply) |

## DDE X20009 (54 pins)

| Pin | Wire | Signal |
|---|---|---|
| 1 | WHT/BLK | Rail pressure control valve |
| 2 | WHT/VIO | Volume control valve |
| 3-4 | GRY/GRN, WHT/YEL | EGR actuator drive |
| 6-7 | BLU, BRN/VIO | LP-EGR position sensor supply and ground |
| 8-9 | YEL/BLU, BRN/YEL | Temp sensor before cat |
| 10-11 | GRY/WHT, BRN | Temp sensor before DPF |
| 12-14 | BRN/ORG, BLK, BLU/GRY | DPF differential pressure sensor |
| 15 | BRN/GRN | Oil condition sensor |
| 18, 20 | BLK/RED, YEL/BLK | SCR metering module |
| 19 | GRY/GRN | Compressor bypass valve |
| 21 | GRY | Wastegate valve |
| 24 | GRY/RED | Engine mount changeover valve |
| 25, 52, 54 | YEL, BLU/BLK, BRN/ORG | Exhaust pressure sensor before turbine |
| 26-27 | BRN/WHT, YEL/RED | Temp sensor after LP-EGR cooler |
| 29-30 | GRN, BLK/VIO | Coolant temp sensor |
| 31-32 | YEL, BLK | NOx sensor before SCR (bus) |
| 33-35 | BLU/WHT, YEL/BRN, BRN/GRY | Rail pressure sensor |
| 36-37 | YEL/VIO, BRN/YEL | Camshaft sensor |
| 47 | WHT | Turbine control valve |
| 48 | WHT/BRN | Swirl flap actuator signal |
| 53 | BLK | LP-EGR position signal |

## DDE X200061 (injectors and switchover valve)

| Injector | Pins and wires |
|---|---|
| 1 | 2 RED/WHT, 12 BRN/WHT |
| 2 | 7 BRN/BLU, 10 RED/BLU |
| 3 | 6 RED/YEL, 8 BRN/YEL |
| 4 | 9 RED/GRN, 11 BRN/GRN |
| 5 | 1 RED/BLK, 3 BRN/BLK |
| 6 | 4 BRN/VIO, 5 RED/VIO |

Pin 17, GRN/VIO: switchover valve, via X4220 pin 10. The connector page does not list it.

## DDE X200052 (pins 1-12 unused)

| Pin | Wire | Signal as listed |
|---|---|---|
| 13 | WHT/BRN | Transfer pump |
| 14 | GRN | SCR metering pump |
| 15, 16, 18 | BRN/GRY, WHT, BLU/WHT | Tank heater power switch |
| 17 | ? | SCR switch-over valve |
| 19 | VIO | "Fuel level sensor, passive tank" |
| 20 | GRN/YEL | "Fuel level sensor, active tank" |

Pins 19 and 20 are probably SCR fluid levels, since "active/passive tank" is SCR wording. That is an inference.
