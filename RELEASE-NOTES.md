# VRTeX EnerNexus 2.0.0: release notes

**For a licence, a quotation, a demonstration or support, contact VRTeX Solutions: [vrtexsolutions.in/#contact](https://vrtexsolutions.in/#contact)**

EnerNexus monitors and controls solar and battery plants. It runs on a PC at the plant, opens in a web browser and works without a cloud service. Version 2.0.0 is the first public release.

| Part | Version |
| --- | --- |
| EnerNexus | 2.0.0 |
| VRTeX gateway | R.1.0-20261221-11 |
| Prerequisites | version 2 |
| Device library | #35 |

The [README](https://github.com/madhurikota1981/EnerNexus-Releases/blob/main/README.md) says what you need, how to install and how to get a licence.

Features marked * are off after the setup. An Admin switches them on under **System > Plant settings**.

## Features

### Monitoring

- **Overview** with power, energy for today, month and year, performance ratio, weather, power trend and a Mini SLD card.
- **Plant view:** a card for each block with its meter and its string combiner boxes or inverters.
- **Single line diagram** with live breaker positions, block RMUs and transformers. **Generate** draws it from the plant structure.
- **Transformer temperatures:** OTI and WTI values with their alarm and trip limits.
- **CO₂ and ESG summary*** on the Overview and in the reports.

### Alarms

- Alarm list and history with sort and filter on every column. The exports follow the filter.
- Acknowledge and shelve, with every operator action recorded.
- **Alarm plans:** approved rules hide expected alarms, for example at night or during planned work.
- **Hide alarms behind an open breaker or a tripped relay***. Fire, safety, protection and P1 alarms never hide.
- Notifications by email, and text alerts for selected alarms.

### Analysis and reports

- Charts for any device and parameter, over short and long periods.
- **Performance:** expected yield, temperature-corrected performance ratio, plant availability and grid outages.
- **String comparison** finds open and weak strings.
- **Fault analysis** rebuilds protection faults from the events of IEC 60870-5-104 relays.
- **Energy accounting** from revenue meters, with the monthly joint meter reading statement.
- PDF and Excel reports, your own Excel templates and scheduled reports.

### Power plant control*

Control needs a gateway with a control licence.

- Zero export and export limit at the point of interconnection.
- Active and reactive power control with ramp limits, power factor and night reactive power.
- **Grid support:** frequency response, Volt-Watt, Q(V) and Q(P), with a preset for the Indian CEA rules.
- **SLDC curtailment** over IEC 60870-5-104.
- **Battery (BESS)*:** self-consumption, zero-export absorb, peak shaving, charge rules and a time-of-day schedule.
- **DG sync*:** limits PV so that every running diesel generator keeps its minimum load.
- **Forecast and schedule*:** power forecast, day-ahead and intraday schedules, and deviation.
- STATCOM as a source of reactive power.
- Breaker open and close from EnerNexus, with the result of each command recorded.

### Devices and gateway

- The VRTeX gateway reads devices over Modbus, IEC 60870-5-104 and DLMS/COSEM, and serves plant data to a SCADA system over IEC 60870-5-104.
- **Device library** with ready drivers. Engineers add devices from it and check them before they are sent to the gateway.
- Readings are kept at the gateway during a network outage and sent afterwards.
- **Gateway pair*:** a second gateway on warm standby takes over if the first one fails.
- Gateway firmware and settings are updated from the browser.
- Plant files from the VRTeX Plant Simulator can be imported.

### Data, backup and sharing

- History in InfluxDB on the plant PC.
- Weekly backup to a USB drive, and encrypted **offsite backup*** to an SFTP server or S3 storage.
- **Export jobs** as CSV, JSON, Excel or PDF to SFTP, FTPS, HTTPS or a folder.
- A read-only **data API** for other systems.
- **Fleet view** of several plants in one place.

### Security

- Three customer roles: Engineer, Operator and Viewer. Two-factor sign-in.
- Encrypted connections between browser, server and gateway.
- Gateway firmware and device library packs are signed and checked before use.
- Audit log of settings and operator actions.
- **Cyber compliance pack*:** log forwarding to a log server, audit log export and an incident report form.
- A security contact and a vulnerability and patch policy that everyone can read.
- Remote access through the VRTeX relay, switched on by the plant.

### Installation and support

- Setup files for Windows 11 and Ubuntu 26.04 with everything they install. The plant PC needs no internet connection.
- Setup checklist, health page, troubleshooting page and a diagnostics download. Support needs no command line.

## Operating notes

- **Not a safety system:** EnerNexus does not replace protection relays or safety systems. Read section 5 of the [licence agreement](https://github.com/madhurikota1981/EnerNexus-Releases/blob/main/EULA.txt).
- **Export limit:** set the PoI meter and the inverters to be read every second. With slower readings, export after a sudden drop in load lasts longer. Keep a margin below the permitted export.
- **Gateway pair, setup:** the second gateway is set up on its own machine with the gateway setup.
- **Gateway pair, transformer limits:** a changed OTI or WTI limit is stored only on the active gateway. After a change, press **Switch over** (System > Redundancy) and set the same limit again, so that both gateways have it. Otherwise the old alarm and trip limits apply when the other gateway takes over.
- **Gateway pair, commands:** a command that worked can show the result "failure", because the standby gateway answers too. Check the position of the breaker or the limit value before you repeat a command.
- **Gateway pair with DG sync:** when the other gateway takes over while a generator runs, set **Gateway pair** to *Full* for the inverters (Devices). The standby gateway does not read serial devices, so this does not help them.
- **Night reactive power with an export limit:** while a battery keeps swinging the grid power over the export limit at dusk, the plant stays in day mode. Night starts once the swinging stops.
- **Apply** on the PPC, battery and DG sync pages restarts the gateway for a few seconds.
- **Text alerts:** the hourly limit (at most 10 for each recipient) also counts for P1 alarms. Do not rely on texts alone for P1 alarms.
