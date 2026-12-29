# E70 X5 xDrive35d: DDE7 US wiring reference (A2249)

Connector pinouts and the voltage-supply circuit for the digital diesel electronics control unit (DDE, BMW item **A2249**) in the US-market E70 X5 xDrive35d, transcribed from the BMW wiring diagrams and functional description (Power train / Diesel electronics DDE7 US / Voltage supply and the A2249 plug connector overview).

**Status:** transcribed by hand from screenshots of the diagrams. Not checked against a physical DDE or harness. Check every pin against your own wiring diagram and a meter before powering anything. Signal-type letters are German abbreviations as printed in the source: **E** = input, **A** = output, **M** = ground (Masse), **E/A** = bidirectional.

No dumps, VINs or serial numbers are in this file.

---

## 1. Connectors on the DDE

| Number | Pins, colour | What it carries (from the pin tables below) |
|---|---|---|
| X20001 | 40-pin, black | CAN, pedal, brake, start and terminal 15 signals, fans, heaters |
| X20002 | 8-pin, black | Main power supply (terminal 87), grounds, main relay activation |
| X20008 | 59-pin, black | Engine and exhaust sensors, EGR, throttle, oxygen sensor, crank sensor |
| X20009 | 54-pin, grey | Rail pressure, EGR and turbo actuators, temperature sensors, NOx bus, cam sensor |
| X200052 | 20-pin, black | SCR delivery and tank-heating outputs, tank level sensors |
| X200061 | 12-pin, black | Injectors 1 to 6 |

The source prints the 20-pin connector as `X200052` and the 12-pin as `X200061`, with one digit more than the other connector names. It is kept here as printed.

---

## 2. Voltage supply circuit

Read from the Voltage supply diagram. Wire sizes in mm² and colours as printed.

```
Fuse box A406, fuse F176 (80 A), terminal 30
  └─ X10272 pin 1 → wire 30<176, 10.0 RT
       └─ X64108 pin 1 → wire 30<176, 6.0 RT
            └─ X2085 pin 6 → DDE main relay K2003a, contact 30

K2003a (DDE main relay)
  coil: pin 85 → X2085 pin 4 → wire S_HR, 0.5 WS/BL → DDE X20002 pin 2 (DDE switches the coil to ground)
  contact 87 → X2085 pin 2 → wire U_HR, 6.0 RT/WS → fuse carrier A8682, X8582 pins 1, 3, 5, 7

Fuse carrier, engine electronics A8682
  F01  20 A  (X8582 pin 1)
  F02  20 A  (X8582 pin 3)
  F03  30 A  (X8582 pin 5, output pin 6)
  F04  10 A  (X8582 pin 7)

F03 output → X8582 pin 6 → splice X6960 → three wires U_HR<3, 2.5 RT/BL
  → DDE X20002 pins 4, 6, 8 (supply, terminal 87)

DDE grounds: X20002 pins 3, 5, 7 → three wires 31, 2.5 BR → splice X6458 → X2042 (ground point)

Terminal 15 signal: car access system A149a, X13376 pin 36 → wire 15_MFS, 0.5 GN/BL → DDE X20001 pin 25
```

What the diagram shows, in plain terms:

- The DDE does not take battery power directly. It switches its own main relay on through X20002 pin 2, and all engine-electronics supply comes through that relay and fuse F03 (30 A).
- Three supply pins (X20002 4, 6, 8) and three ground pins (3, 5, 7) are paralleled, so all three of each need connecting.
- The terminal 15 signal on X20001 pin 25 is a low-current signal wire (0.5 mm²), not a supply.
- Fuses F01, F02 and F04 on the same relay output feed other engine-electronics loads. The diagram page does not say which ones.

---

## 3. X20001, 40-pin, black

| Pin | Type | Description | Connects to |
|---|---|---|---|
| 1 | E/A | CAN bus high | NOx sensor after SCR catalytic converter |
| 2 | A | Activation, radiator shutter drive unit | Radiator shutter drive unit |
| 3 | E | Brake light switch signal | Brake light switch |
| 4 | -- | Not used | |
| 5 | -- | Not used | |
| 6 | -- | Not used | |
| 7 | E | Start signal | Car access system |
| 8 | -- | Not used | |
| 9 | E/A | CAN bus low | NOx sensor after SCR catalytic converter |
| 10 | A | Activation, cut-out relay, electric fan | Cut-out relay, electric fan |
| 11 | E | Brake light test signal | Brake light switch |
| 12 | -- | Not used | |
| 13 | E | Wake-up signal, terminal 15 | Connector X10547 |
| 14 | -- | Not used | |
| 15 | -- | Not used | |
| 16 | E/A | TD signal | OBD II socket |
| 17 | A | Diagnosis, fuel heating | Fuel heater |
| 18 | M | Ground | Accelerator pedal module |
| 19 | E/A | Signal PT-CAN low | Powertrain CAN bus |
| 20 | E/A | Signal PT-CAN high | Powertrain CAN bus |
| 21 | -- | Not used | |
| 22 | -- | Not used | |
| 23 | M | Ground | Accelerator pedal module |
| 24 | A | Activation, electric auxiliary heater | Electric auxiliary heater |
| 25 | E | Signal, terminal 15 | Car access system |
| 26 | -- | Not used | |
| 27 | A | Activation, heating, crankcase breather | Heating, crankcase breather |
| 28 | E | Signal, accelerator pedal module | Accelerator pedal module |
| 29 | E | Signal, accelerator pedal module | Accelerator pedal module |
| 30 | -- | Not used | |
| 31 | -- | Not used | |
| 32 | A | Activation, SCR load relay | SCR load relay |
| 33 | -- | Not used | |
| 34 | -- | Not used | |
| 35 | E/A | BSD signal | Battery sensor |
| 36 | E/A | Bus signal | Connector X10134 |
| 37 | -- | Not used | |
| 38 | A | Supply, accelerator pedal module | Accelerator pedal module |
| 39 | A | Supply, accelerator pedal module | Accelerator pedal module |
| 40 | A | Activation, E-box fan | E-box fan |

---

## 4. X20002, 8-pin, black

| Pin | Type | Description | Connects to |
|---|---|---|---|
| 1 | -- | Not used | |
| 2 | A | Activation, DDE main relay | DDE main relay |
| 3 | M | Ground | Ground connector |
| 4 | E | Supply, terminal 87 | Fuse F03 |
| 5 | M | Ground | Ground connector |
| 6 | E | Supply, terminal 87 | Fuse F03 |
| 7 | M | Ground | Ground connector |
| 8 | E | Supply, terminal 87 | Fuse F03 |

---

## 5. X20008, 59-pin, black

| Pin | Type | Description | Connects to |
|---|---|---|---|
| 1 | -- | Not used | |
| 2 | -- | Not used | |
| 3 | -- | Not used | |
| 4 | -- | Not used | |
| 5 | E | Signal, pressure sensor | SCR delivery module |
| 6 | A | Power supply, pressure sensor | SCR delivery module |
| 7 | M | Ground, pressure sensor | SCR delivery module |
| 8 | E | Signal, temperature sensor before SCR catalytic converter | Temperature sensor before SCR catalytic converter |
| 9 | M | Ground, temperature sensor before SCR catalytic converter | Temperature sensor before SCR catalytic converter |
| 10 | E | Signal, temperature sensor, active tank | Temperature sensor, active tank |
| 11 | -- | Not used | |
| 12 | -- | Not used | |
| 13 | -- | Not used | |
| 14 | M | Ground, preheating control unit | Preheating control unit |
| 15 | E/A | Signal, LIN bus | Preheating control unit |
| 16 | -- | Not used | |
| 17 | E/A | BSD signal | Alternator |
| 18 | E/A | BSD signal | Oil condition sensor |
| 19 | E | Speed signal | Crankshaft sensor |
| 20 | A | Supply, crankshaft sensor | Crankshaft sensor |
| 21 | M | Ground, crankshaft sensor | Crankshaft sensor |
| 22 | E | Signal, air mass flow sensor | Air mass flow sensor |
| 23 | E | Signal, air mass flow sensor | Air mass flow sensor |
| 24 | M | Ground, air mass flow sensor | Air mass flow sensor |
| 25 | E | Diagnosis signal | Power switch for tank heating |
| 26 | E | Diagnosis signal | Power switch for tank heating |
| 27 | -- | Not used | |
| 28 | E | Diagnosis signal | Power switch for tank heating |
| 29 | E | Signal, oil pressure | Oil pressure switch |
| 30 | -- | Not used | |
| 31 | -- | Not used | |
| 32 | -- | Not used | |
| 33 | E | Signal, oxygen sensor heating | Oxygen sensor before catalytic converter |
| 34 | E | Signal, oxygen sensor | Oxygen sensor before catalytic converter |
| 35 | M | Ground, oxygen sensor before catalytic converter | Oxygen sensor before catalytic converter |
| 36 | E | Signal, oxygen sensor | Oxygen sensor before catalytic converter |
| 37 | E | Signal, oxygen sensor | Oxygen sensor before catalytic converter |
| 38 | -- | Not used | |
| 39 | -- | Not used | |
| 40 | -- | Not used | |
| 41 | A | Activation, throttle valve | Throttle valve |
| 42 | -- | Not used | |
| 43 | -- | Not used | |
| 44 | E | Signal, temperature sensor after HP-EGR cooler | Temperature sensor after HP-EGR cooler |
| 45 | E | Signal, fuel temperature | Fuel pressure/temperature sensor |
| 46 | M | Sensor ground | Fuel pressure/temperature sensor |
| 47 | E | 5 V supply | Fuel pressure/temperature sensor |
| 48 | E | Signal, fuel temperature | Fuel pressure/temperature sensor |
| 49 | M | Sensor ground | Charge air temperature sensor |
| 50 | E | Signal, charge air temperature sensor | Charge air temperature sensor |
| 51 | A | Activation, LP-EGR valve | LP-EGR valve |
| 52 | A | Activation, solenoid valve, exhaust recirculation cooler bypass | Solenoid valve, exhaust recirculation cooler bypass |
| 53 | M | Sensor ground | Temperature sensor after HP-EGR cooler |
| 54 | A | Supply, charging pressure sensor | Charging pressure sensor |
| 55 | E | Signal, charging pressure sensor | Charging pressure sensor |
| 56 | M | Sensor ground | Charging pressure sensor |
| 57 | M | Ground, exhaust recirculation actuator | Exhaust recirculation actuator |
| 58 | E | Signal, exhaust recirculation actuator | Exhaust recirculation actuator |
| 59 | A | Supply, exhaust recirculation actuator | Exhaust recirculation actuator |

---

## 6. X20009, 54-pin, grey

| Pin | Type | Description | Connects to |
|---|---|---|---|
| 1 | A | Activation, rail pressure control valve | Rail pressure control valve |
| 2 | A | Activation, volume control valve | Volume control valve |
| 3 | A | Activation, exhaust recirculation actuator | Exhaust recirculation actuator |
| 4 | A | Activation, exhaust recirculation actuator | Exhaust recirculation actuator |
| 5 | -- | Not used | |
| 6 | A | 5 V supply | Low pressure EGR position sensor |
| 7 | M | Sensor ground | Low pressure EGR position sensor |
| 8 | E | Signal, temperature sensor | Temperature sensor before catalytic converter |
| 9 | M | Sensor ground | Temperature sensor before catalytic converter |
| 10 | E | Signal, temperature sensor before particulate filter | Temperature sensor before particulate filter |
| 11 | M | Sensor ground | Temperature sensor before particulate filter |
| 12 | M | Sensor ground | Differential pressure sensor, particulate filter |
| 13 | E | Signal, differential pressure sensor, particulate filter | Differential pressure sensor, particulate filter |
| 14 | A | 5 V supply | Differential pressure sensor, particulate filter |
| 15 | E | Signal, oil condition sensor | Oil condition sensor |
| 16 | -- | Not used | |
| 17 | -- | Not used | |
| 18 | A | Activation, SCR metering module | SCR metering module |
| 19 | A | Activation, compressor bypass valve | Compressor bypass valve |
| 20 | A | Activation, SCR metering module | SCR metering module |
| 21 | A | Activation, wastegate valve | Wastegate valve |
| 22 | -- | Not used | |
| 23 | -- | Not used | |
| 24 | A | Activation, electrical changeover valve, engine mount | Electrical changeover valve, engine mount |
| 25 | E | Signal, exhaust gas pressure sensor before turbine | Exhaust gas pressure sensor before turbine |
| 26 | M | Sensor ground | Temperature sensor after LP-EGR cooler |
| 27 | E | Signal, temperature sensor after LP-EGR cooler | Temperature sensor after LP-EGR cooler |
| 28 | -- | Not used | |
| 29 | M | Sensor ground | Coolant temperature sensor |
| 30 | E | Signal, coolant temperature sensor | Coolant temperature sensor |
| 31 | E/A | Bus signal | Nitrogen oxide sensor before SCR catalytic converter |
| 32 | E/A | Bus signal | Nitrogen oxide sensor before SCR catalytic converter |
| 33 | A | Supply, rail pressure sensor | Rail pressure sensor |
| 34 | E | Signal, rail pressure sensor | Rail pressure sensor |
| 35 | M | Sensor ground | Rail pressure sensor |
| 36 | E | Cam sensor signal | Camshaft sensor |
| 37 | M | Sensor ground | Camshaft sensor |
| 38 | -- | Not used | |
| 39 | -- | Not used | |
| 40 | -- | Not used | |
| 41 | -- | Not used | |
| 42 | -- | Not used | |
| 43 | -- | Not used | |
| 44 | -- | Not used | |
| 45 | -- | Not used | |
| 46 | -- | Not used | |
| 47 | A | Activation, turbine control valve | Turbine control valve |
| 48 | A | Signal, swirl flap actuator | Swirl flap actuator |
| 49 | -- | Not used | |
| 50 | -- | Not used | |
| 51 | -- | Not used | |
| 52 | A | Supply, exhaust gas pressure sensor before turbine | Exhaust gas pressure sensor before turbine |
| 53 | E | Signal, low pressure EGR position sensor | Low pressure EGR position sensor |
| 54 | M | Sensor ground | Exhaust gas pressure sensor before turbine |

---

## 7. X200052, 20-pin, black

Pins 1 to 12 are not used.

| Pin | Type | Description | Connects to |
|---|---|---|---|
| 13 | A | Activation, transfer pump | Transfer pump |
| 14 | A | Activation, metering pump | SCR delivery module |
| 15 | A | Activation, power switch for tank heating | Power switch for tank heating |
| 16 | A | Activation, power switch for tank heating | Power switch for tank heating |
| 17 | A | Activation, switchover valve | SCR delivery module |
| 18 | A | Activation, power switch for tank heating | Power switch for tank heating |
| 19 | E | Signal, passive tank fill level sensor | Passive tank fill level sensor |
| 20 | E | Signal, active tank fill level sensor | Active tank fill level sensor |

---

## 8. X200061, 12-pin, black (injectors)

Each injector has two pins.

| Pin | Type | Description |
|---|---|---|
| 1 | A | Injector 5 |
| 2 | A | Injector 1 |
| 3 | A | Injector 5 |
| 4 | A | Injector 6 |
| 5 | A | Injector 6 |
| 6 | A | Injector 3 |
| 7 | A | Injector 2 |
| 8 | A | Injector 3 |
| 9 | A | Injector 4 |
| 10 | A | Injector 2 |
| 11 | A | Injector 4 |
| 12 | A | Injector 1 |

Pairs: injector 1 = pins 2 and 12, injector 2 = pins 7 and 10, injector 3 = pins 6 and 8, injector 4 = pins 9 and 11, injector 5 = pins 1 and 3, injector 6 = pins 4 and 5.

---

## 9. Notes for a standalone build

These are readings of the tables above, not tested behaviour. See [MODULES.md](MODULES.md) for what the DDE expects from missing modules.

- **Pins that tie the DDE to other cars' modules:** X20001 pin 7 (start signal), pin 13 (terminal 15 wake-up), pin 25 (terminal 15 signal), pins 3 and 11 (brake light switch signal and test signal), pins 19 and 20 (PT-CAN), pin 36 (bus signal to X10134), pin 35 (battery sensor BSD signal). Each of these needs something supplying it, or a plan for what the DDE logs when it is absent.
- **Brake switch:** the DDE reads two brake signals (pins 3 and 11), a signal and a test signal. A single plain switch will probably not satisfy both. Check against your own wiring diagram.
- **Pedal:** pins 18 and 23 are two pedal grounds, 28 and 29 the two pedal signals, 38 and 39 the two pedal supplies. This is the two-track pedal circuit the Toyota pedal has to be matched to.
- **Emissions hardware:** a large part of X20008, X20009 and X200052 is SCR, DPF, NOx and tank-heating wiring. Which of these inputs a build keeps or removes, and what the DDE then logs, is covered in the module and DFC files, not here.
- **Second CAN pair:** X20001 pins 1 and 9 are a CAN pair to the NOx sensor after the SCR catalyst. It is separate from PT-CAN on pins 19 and 20. X20009 pins 31 and 32 carry a bus signal to the NOx sensor before the SCR catalyst.
- **Power-up order:** the DDE closes its own main relay through pin 2 of X20002. Something has to wake the DDE first (the terminal 15 wake-up on X20001 pin 13) before it can switch its own supply on.

---

## Source

BMW E70 X5 xDrive35d SAV, Wiring Diagrams and Functional Description: Power train / Diesel electronics DDE7 US / Voltage supply, and the A2249 plug connector overview and pin assignment tables for X20001, X20002, X20008, X20009, X200052 and X200061. Screenshots supplied by the repo owner, Dec 2026. The wiring diagrams themselves are not stored in this repo.
