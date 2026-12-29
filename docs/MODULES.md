# Modules a standalone DDE expects

> **Rough draft, untested.** Nothing here is bench-verified.

This lists what needs handling. It does not say how to change the DDE software, and it does not cover EWS / immobiliser.

A missing module leaves a fault in the DDE. Each one has to be kept, emulated, or otherwise dealt with.

| Module | DDE fault | What you lose or risk without it | Notes |
|---|---|---|---|
| KOMBI (cluster) | 4992 | Outside temperature may feed air-density correction | [kombi](../modules/kombi.yaml) |
| JBE (body gateway) | 4C03, 4BF3 and others | Every body-module message goes with it | [jbe](../modules/jbe.yaml) |
| IHKA (climate) | 4BF3 | A/C idle-up unknown; compressor clutch and valve need another driver | [ihka](../modules/ihka.yaml) |
| SZL (cruise stalk) | 4C03 | Cruise control | [szl](../modules/szl.yaml) |
| DSC (ABS / traction) | 3F62 | Vehicle speed | [dsc](../modules/dsc.yaml) |
| EKP (fuel pump control) | 49B8 | Possibly fuel delivery. High risk | [ekp](../modules/ekp.yaml) |
| ACSM (crash) | none matched | Crash fuel cut. Fit a separate cut-off | [acsm](../modules/acsm.yaml) |
| EMF (park brake) | none matched | PT-CAN termination resistor | [emf](../modules/emf.yaml) |
| ComBox | none | Nothing found | [combox](../modules/combox.yaml) |
| IBS + generator | none matched | Charging control. Keep these | [ibs-generator](../modules/ibs-generator.yaml) |

## PT-CAN termination

In the E70 only the EMF and DSC carry the PT-CAN terminating resistors. If both are removed, fit 120 ohm at each end of the trunk and expect about 60 ohm between CAN-H and CAN-L with power off.
