# VRTeX EnerNexus 2.1.0: Release Notes

**For a licence, a quotation, a demonstration or support, contact VRTeX Solutions: [vrtexsolutions.in/#contact](https://vrtexsolutions.in/#contact)**

For plant owners, and for the engineers who install and run EnerNexus.

## Release summary

EnerNexus 2.1.0 replaces 2.0.0. It adds hot standby with a second plant PC, an emergency shutdown and more control of single inverters in the power plant controller (PPC), pages for solar trackers, anomalies and grid-code tests, IEC 61850 relay import, IV curves, the PM-KUSUM data push and field tools for commissioning. Faults in shutdown, restart, setup and backup are corrected. The AMC guard is new, so **every site needs a new UI licence** after the upgrade.

| Part | Version |
| --- | --- |
| EnerNexus | 2.1.0 |
| Gateway (vrmpgw) | R.1.0-20261226-3 |
| Prerequisites | version 2 |
| AMC guards | new |
| Device library | #37 (layout v11) |

The plant PC needs an Intel Core i3 of the 6th or 7th generation or better and 8 GB of RAM. Plan at most 100 devices for each gateway.

## Upgrading from 2.0.0

1. Make a backup.
2. Run the 2.1.0 setup into the same installation folder and choose **Upgrade**. Databases, settings, accounts and certificates are kept. The setup needs administrator rights and can take a few minutes while it checks the permissions of the program files.
3. **UI licence:** until the new licence is installed, the protected pages stay locked.
   1. On **Setup > UI licence**, press **Download production UI request** and send the file to VRTeX.
   2. Install the file VRTeX returns on the same page.
4. **Gateways:** update EnerNexus first, then every gateway to R.1.0-20261226-3. The EnerNexus setup updates a gateway on the same PC. For a gateway on another machine, use **Gateway updates** with the package VRTeX supplies for 2.0.0 gateways. With a gateway pair, update the standby gateway first, press **Switch over** (System > Redundancy), then update the other one.
5. **Field tools:** tools that work through a gateway on another machine need the 2.1.0 gateway setup run on that machine once. VRTeX does this.
6. Make a new backup. A backup can be restored only by the release that made it.

If the upgrade fails, setup puts the previous version back and starts it. This does not cover a power cut or a setup that was ended by force: keep the backup from step 1. A gateway that was already updated on the same Windows PC keeps its new version.

**Do not leave a gateway on 2.0.0 or older with plant control.** Its answers carry no gateway ID, so its PPC writes and emergency stops show as not answered, even when they were carried out.

## Changes to check after the upgrade

- **Shutdown** in the PPC now ramps down to the minimum power at the grid connection (PoI) and then stops the inverters.
- **Minimum and maximum PoI power** apply. Without your own values, the gateway uses 10 % and 100 % of the plant capacity for active power.
- **Remote Admin sign-in** needs a second factor. Set it up once on the plant network before the next remote sign-in.
- **Engineers** no longer see the list of IEC-104 and DNP3 changes.
- **PPC switched off** now means no plant control: its pages and commands are locked.
- **Licence agreement:** version 1.1. The setup shows it and asks you to accept it.

## Hot standby

- A second plant PC can stand by and take over (**System > Standby**). Hot standby must be in the AMC licence. One UI licence request covers both PCs.
- The backup PC is a new installation: choose **Fresh install** if the PC already had EnerNexus, then **The backup PC of a plant**. **Upgrade** does not offer this choice.
- The main PC finds the backup PC by its address. You compare its ID and enter the one-time code that the backup PC shows on its own screen.
- The main PC then copies the database and shows the percentage and time left. Until the copy is done, nobody can sign in on the backup PC. Older history follows in the background.
- Both PCs need the same EnerNexus version. For a later update, update the standby PC first, switch over, then update the other one.
- On Windows, set the network of both PCs to **Private**. On the main PC, set **Web access (HTTPS)** to **The plant network** and tick the firewall box, so that the backup PC can reach it.
- To go back to one PC, an Admin presses **End standby** on the main PC. The button shows after the other PC was silent for 10 minutes.
- A shared address is available on Ubuntu only. Use a stable network for the copy; a cable is better than Wi-Fi.

## Power plant control

- **Emergency shutdown:** one button stops every inverter of the PPC blocks at once, without a ramp. It is not a safety device and isolates nothing. While it is active, no inverter can be started, put back or given a new power.
- **After a shutdown is released**, active power starts at the minimum and rises at the ramp-up rate. Reactive power starts at 0 and follows its own ramp. Before, the output could jump.
- **Set point:** it stays within one ramp step of the measured output.
- **Stop commands** are sent once and compared with the readings. They are repeated only when a reading differs or is missing.
- **Inverters out of plant control:** take out one or several for maintenance, set their power or stop them, and put them back. **Start** ends an inverter's own emergency stop first.
- **Inverters table:** power, load, set point, reactive power, energy today, yield, temperature and alarms. It follows quickly when you mark Active Power, Reactive Power, Power Factor, Active Power Setpoint, Start Stop and Emergency Shutdown as fast data in the Device library.
- Settings apply without a gateway restart.
- **Day and night:** night can start at sunset instead of when PV power drops.
- **Answers from the gateway:** each new gateway has its own acknowledge topic, ending in its gateway ID. Gateways set up before keep the shared topic. With two or more gateways on the shared topic, Gateway configuration shows a warning with the topic to set.

## Trackers, strings and analysis

- **Trackers** (Operate): state and angle of each row, wind stow, and **Stow**, **Manual angle** and **Back to auto** for chosen rows. Commands need a reason and the gateway control licence. Do not use Stow as storm protection: the tracker's own wind stow does that.
- **Anomalies** (Analytics): compares inverters, transformers and meters with each other and with their own history.
- **IV curves** (Analytics > Strings): import curve files and compare strings.
- **Money lost** and **Guarantee** (Performance): value of lost energy by cause, and the state of a performance guarantee.
- A cleaning date is suggested from the soiling.

## Grid code and grid operator

- **Grid code** tab in the PPC: voltage ride-through hold, voltage control, test signals, recordings and the Grid-India controller tests with a PDF report. A test changes the plant output: agree the time with the SLDC first. The report is a record of your tests, not an acceptance by the grid operator. The dip and swell tests need a simulator.
- **PM-KUSUM:** a new data push in **Reports > Data sharing**, and the gateway message format MNRE-SEDM (version 2). Neither has been tried against a real state platform. Enter the field names from your state's document before you switch the push on.

## IEC 61850

- **Add IEC 61850 device** reads the relay's own file (.icd, .cid or .scd) and makes the driver. EnerNexus reads the relay and sends it no commands. The AMC licence must include IEC 61850.

## Commissioning and fault finding

- **Field tools** (System, for Admin and Engineer): plant scan with commissioning report, bus search, point check, meter and wiring check, inverter command test, ready for handover, flow check, bus quality, disk space and cleaning, repeated errors, what happened and what changed, detailed logging for a limited time.
- **Ready for handover** also lists points that are in alarm without an active alarm.
- **Health page:** CPU, RAM, disk and EnerNexus over 5 minutes to 24 hours. **Monitor health** shows the same for one gateway at a time. The gateway needs the 2.1.0 software. A gateway on the same Ubuntu PC is not listed, because the PC cards cover it.

## Pages, reports and accounts

- **Live** opens with the meters. Live, the single line diagram, Overview, Alarms and Reports open faster. Excel and PDF downloads are faster.
- Overview cards can show values a few seconds old.
- **Two-factor for every account:** an Admin can require it (User Management). It is off after the upgrade.

## Setup and backup

- If a new installation over an existing plant fails, the setup puts the old plant back and starts it. A gateway already on the PC stays.
- The Windows broker log no longer grows without limit. At 50 MB the broker restarts and the gateways reconnect.
- **Uninstall on Windows:** on a PC first set up with 2.0.0, Mosquitto stays installed. Remove it under Windows Settings > Apps if no other program uses it.
- A database import keeps this PC's own backup, archive and InfluxDB settings.
- A new backup made by 2.1.0 is needed to bring back the archived five-minute history.

## Security

- Sign-in, uploads, remote access, gateway messages, backups and setup are hardened. Install this release on every PC and gateway.
- Five wrong passwords at a confirmation end the session.
- Stored passwords and keys must be entered again when the server address they belong to changes.
- Very large messages (over 2 MB) and oversized files are refused.

## Gateway

- Modbus refusals are answered as Modbus exceptions, and connections are limited.
- A serial setting without parity N, E or O is now reported as an error. Odd parity works.
- The debug console without a password can only read.
- The gateway is free software (GPL-3.0-or-later). Its source code is available on request: see the written offer in THIRD-PARTY-NOTICES.txt.

## Known limits

- **Test coverage:** plant control was tested with a real gateway and simulated inverters. Trackers, IEC 61850 relays, grid-code tests, IV scans, Woodward easYgen controllers and the PM-KUSUM formats have not been tried on real equipment. Check them on your plant before you rely on them.
- **Hot standby:** tested on two Ubuntu PCs and on two Windows PCs with one gateway: pairing, database copy, switch-over by button and takeover after the active PC was shut down (about 2 minutes). Not tested: several gateways, the shared address, and commands or plant control during a takeover.
- **Hot standby:** after a longer break the whole database is copied again, not only the changes. This can take hours over Wi-Fi.
- **Windows setup** has been tried on few PCs. Keep the backup from step 1.
- **Restore** to a replacement disk has not been tested completely.
- **Hot standby:** if EnerNexus on the active PC hangs while its message broker still runs, the standby PC does not take over by itself. Use **Take over now**.
- **Trackers:** commands that still wait when EnerNexus stops are never sent.
- An administrator of the PC can delete entries of the audit log.
- **Modbus bridge and DNP3** of the gateway: use them only on the plant network, and enter the address of each control centre that may connect.
- **Export limit:** set the PoI meter and the inverters to be read every second. Keep a margin below the permitted export.
