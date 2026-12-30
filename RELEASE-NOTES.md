# VRTeX EnerNexus 2.2.0: Release Notes

**For a licence, a quotation, a demonstration or support, contact VRTeX Solutions: [vrtexsolutions.in/#contact](https://vrtexsolutions.in/#contact)**

For plant owners, and for the engineers who install and run EnerNexus.

Release date: 31 December 2026.

## Release summary

EnerNexus 2.2.0 replaces 2.1.0. The battery can keep a small export as a margin against load changes. After a planned switch-over, hot standby copies only what differs. A new gateway needs only its address and SSH login. An Engineer can change the address of a gateway. A source kit can be turned into your own version and installed at a plant. Security is tightened on the plant PC and in the gateway, and faults of 2.1.0 in the gateway's Modbus bridge and in the driver editor are corrected.

| Part | Version |
| --- | --- |
| EnerNexus | 2.2.0 |
| Gateway (vrmpgw) | R.1.0-20261230-3 |
| Prerequisites | version 2 |

The plant PC needs an Intel Core i3 of the 6th or 7th generation or better and 8 GB of RAM. Plan at most 100 devices for each gateway.

## Upgrading from 2.1.0

1. Make a backup.
2. **Windows:** the setup, run as administrator, no longer uses a Python 3.12 that is installed for one Windows user only. If it stops with *Python 3.12 in … can be changed without administrator rights*, remove Python 3.12 in **Settings > Apps** and run the setup again. EnerNexus does not run until that setup has finished. A Python from the Microsoft Store can stay: the setup ignores it.
3. Run the 2.2.0 setup into the same installation folder and choose **Upgrade**.
4. **UI licence:** 2.2.0 has a new licence component, so every installation needs a new UI licence. Ask VRTeX for it before the upgrade and install it on **Setup > UI licence** directly after the upgrade. Until then the pages, the alarm list and the control pages, including the emergency shutdown, are locked, and alarm e-mails and push messages can stop. Data collection and the control in the gateways go on. Without a licence made in advance, press **Download production UI request** on the same page, send the file to VRTeX and install the file VRTeX returns. With hot standby, always use this way.
5. **Gateways:** update EnerNexus first, then every gateway to the gateway version of this release. With a gateway pair, update the standby gateway first, press **Switch over** (System > Redundancy), then update the other one.
6. With hot standby, update the standby PC first and the active PC directly after it, without a switch-over in between, with **Automatic takeover** off until both are done (Advanced user manual, 31.14). The standby PC copies the database again only after both have the new UI licence.
7. Make a new backup. A backup can be restored only by the release that made it.

If the upgrade fails, setup puts the previous version back and starts it. That version uses the old licence. This does not cover a power cut or a setup that was ended by force: keep the backup from step 1.

## Changes to check after the upgrade

- **Expired UI licence:** pages show plain text, and calculated values show **NA**. Raw device values, alarms, the emergency shutdown, control and the licence page stay usable. Report downloads, scheduled alarm reports, IV curve scans and the upload of the alarm workbook are refused until renewal. Performance ratio rows in the data API and exports stay blank; energy and measured values go on. After the renewal the pages come back without a restart.
- **Battery:** **Min import kW** is now **Start discharge below kW**, and the sign is turned: export is positive, import is negative. Stored values keep their meaning, so a former import of 20 kW shows as -20.
- **IEC-104 without allowed_clients** (read-only endpoints): only the first host that became active after a gateway start can take over an active connection or freeze counters. If your SCADA uses two addresses that must take over from each other, enter both in `allowed_clients`.
- **Modbus slave bound to a plant-LAN address:** a program on the gateway computer now needs an entry under **Modbus slave write clients** to write.
- **Modbus bridge:** when a unit does not answer, hosts that may not write get exception 11 for it at once, and the gateway asks the unit again later. With many silent units, a unit that comes back can take some minutes to be read again. A client that does not read its replies is disconnected.
- **Alarm CSV files on the gateway:** at most 100 files of 512 KiB for each device. The oldest are removed. Alarms that wait to be sent are not affected.
- **Modbus bridge, serial line:** a serial line that only the bridge uses now runs at the baud rate set for the bridge. Before, that setting was ignored. Check that it is right for the devices on the line.
- **Emergency stop over Modbus:** while the authority is **Local**, a SCADA can no longer release a stop that EnerNexus has set (exception 4). It can always stop the plant. This does not hold after the gateway has restarted or, in a gateway pair, after the other gateway has taken over: from then on a SCADA that writes 0 to coil 77 releases the stop, as in 2.1.0.
- **Commands in a device file:** an Engineer can no longer change the scaling, type or length of a command that is enabled. An Admin can.
- **Readings with a wrong date:** a reading dated more than 31 days ahead of the plant PC is refused. An alarm is kept with the time it arrived. Check the clock of the gateway when the log says so.
- **A gateway that reports another gateway ID** than the one it was added with is refused. To change the ID, an Admin removes the connection and adds it again.
- **Large files:** an alarm workbook may unpack to 25 MB and have at most 2 million cells and 20 million characters. A plant may have 128 blocks.
- **Performance and deviation pages:** the plant PC calculates one past day at a time. When several people open past days together, a page can ask to try again in a minute.
- **Reverse proxy in front of EnerNexus:** it must set `X-Forwarded-For`, so that sign-in limits count for each user and not for all together.

## Battery

- **Start discharge below kW** is the export the battery keeps as a margin, so that a sudden rise of the load does not cause import. Example: the load is 400 kW and solar gives 300 kW. With 0 the battery discharges 100 kW. With 10 it discharges 110 kW, and 10 kW goes to the grid. The default is 0.
- Zero export, an export limit and a plant active-power limit always win. Enter 0 if the plant may not export.
- A value above 0 needs the gateway of this release. An older gateway refuses it and keeps its previous settings, and EnerNexus shows **Not sent**.
- **Before you go back to older gateway firmware,** set the value to 0 or less and press **Apply**. EnerNexus refuses the installation until then.

## Plant control over several gateways

- One export limit or zero export can now cover the PPC blocks of several gateways. One gateway is the master and reads the PoI meter. The others follow it over the plant network.
- A gateway that no longer hears the master goes to its own fallback power. EnerNexus raises an alarm for each gateway that does not follow.
- It is off by default: **Plant settings > Features > Plant control over several gateways**. Every gateway that takes part needs the gateway version of this release. Set-up, test and limits: Advanced user manual, chapter 34.

## Hot standby

- After a switch-over with the button or a planned stop, only the rows that differ are copied, not the whole database. The Standby page shows how far it is in per cent. Older history waits until it is done. Rows that the former active PC still wrote after the switch-over are kept in a file, named under **Kept copy**. Keep that file as safe as a backup.
- Remote access works on the backup PC after a takeover: its keys and certificates are copied over the link between the two PCs. Before, that PC never connected to the relay.
- After a failure or an update, or if the two databases cannot be matched, the whole database is copied.

## Gateways and gateway pairs

- **Add gateway** (Plant gateways) asks for the address, login and password of the gateway's machine. Compare the host key and confirm it: EnerNexus then adds the gateway and installs it. The gateway ID (the next free one) and the SSH port (22, then 2222) are under **Advanced**. For a machine without SSH, press **Install by hand**.
- **Plant set up for one PC only:** a gateway on another machine now gets the network address of the EnerNexus PC. EnerNexus adds that address to the broker certificate and restarts the broker. For a gateway that stopped at *Port 8883 on 127.0.0.1*, press **Install on machine** again.
- **Broker port in the firewall:** the upgrade adds the rule for the broker port (8883) when it is missing, except when the setup was told not to open it. A rule that is there stays as it is.
- A gateway added or installed from this page starts with **Maximum devices** 100.
- **Address** (Plant gateways) changes the address of a gateway connected over SSH, for an Engineer on the plant network too. Read the host key and trust it. EnerNexus then sends nothing to the new address until someone enters the gateway's broker password on the **Firmware** tab of Gateway updates and presses **Confirm address**. The password is the `PASSWORD` line in `server-config.txt` in the gateway's bundle. A changed host key and **Install on machine** on another machine ask for it too.
- **Gateway pair:** a gateway now sends its pair requests on its own acknowledge topic. **System > Redundancy** shows a notice when a gateway needs the new firmware or an acknowledge topic of its own.

- **Nightly restart removed:** the gateway no longer stops and starts itself at midnight. Daily energy starts again at midnight as before.
- **New inverter:** an inverter that is added during the day starts its first day at 0 kWh.
- **Certificates of OPC UA, IEC-104 and DNP3** are read when the gateway starts. Restart the gateway after you replace one.

## Source kit

For customers who have a source kit:

- **Make package** turns your changed program files into a package. **Install** puts it on the plant PC with a backup, and **Go back** returns to the version from before the last package.
- The version text in the menu names your own version.
- A standard setup over your own version warns you, replaces it and puts the changed program files into the upgrade backup. The standard version then needs its own UI licence.

## Security

- **Windows:** the message broker runs as *Local Service*, no longer with the rights of the system. The upgrade changes this by itself. If the broker does not start under the new account, setup gives it the previous one back and says that the refresh failed.
- Network inputs of the gateway are hardened: DNP3, IEC-104, IEC 61850, OPC UA, DLMS, MQTT, the Modbus bridge and the files for export, diagnostics and logs. Update every gateway.
- EnerNexus limits what a single message, file, page or report can make the plant PC do, so that one bad sender cannot stop it.
- An IEC-104 connection has no password. Enter the addresses of the control centres in `allowed_clients` on every connection.

## Fixed

- Modbus bridge of the gateway: write confirmations, and all readings from serial devices, now arrive whole. In 2.1.0 they were damaged.
- Gateway: a change of the computer's clock no longer disturbs its internal timers, and the Modbus slave opens its port again after a fault.
- **Export limit:** adding or removing a PPC block on a gateway with a plant export limit could leave the limit without its settings until plant control was sent again. The settings now follow the PoI meter.
- **Release after an emergency shutdown:** a gateway refused the release, and other commands, when its clock was behind the plant PC, even by a second. It now accepts a difference of up to 10 seconds, and EnerNexus sends a refused release once more by itself.
- **Release after an emergency shutdown:** an inverter that did not come back could hold the other inverters near 0. They now rise at the set ramp.
- **Emergency shutdown:** the block status now shows the power while the plant is stopped, no longer the last value before it.
- **PPC page:** when the PoI meter does not answer, the page shows **Meter lost** and the chart shows a gap. Before, the last reading stayed.
- Plant control: a jump of the gateway's clock no longer makes readings count as old. With a generator running it could reduce solar power to almost nothing.
- The gateway connects again by itself after the broker has ended the connection.
- Plant control no longer shows *sun limited* when the sun is not the reason.
- Driver editor: **Reset** at a changed point or field of a library driver works again.

## Known limits

- **Emergency stop and work on the plant:** the emergency stop is a command, not an isolation. Before anyone works on the equipment, switch it off and lock it. If a SCADA writes coil 77, make sure that it does not write 0 while the plant must stay stopped.
- **Emergency shutdown alarm:** when a stopped block is removed or moved to another gateway, the alarm can say *released* although nobody released it.
- **Plant control over several gateways:** tested with two gateways and simulated inverters, not yet at a plant.
- **Changed gateway address:** not tried with a real gateway. An address that was changed before the upgrade is not flagged.
- **Source kit:** making and installing a package was tried on one PC, not yet at a plant.
- **Test coverage:** trackers, IEC 61850 relays, grid-code tests, IV scans, Woodward easYgen controllers and the PM-KUSUM formats have not been tried on real equipment. Check them on your plant before you rely on them.
- **Hot standby:** several gateways, the shared address, and commands or plant control during a takeover have not been tested.
- **Hot standby:** if EnerNexus on the active PC hangs while its message broker still runs, the standby PC does not take over by itself. Use **Take over now**.
- **Windows setup** has been tried on few PCs. Keep the backup from step 1.
- **Restore** to a replacement disk has not been tested completely.
- **Trackers:** commands that still wait when EnerNexus stops are never sent.
- An administrator of the PC can delete entries of the audit log.
- **Modbus bridge and DNP3** of the gateway: use them only on the plant network, and enter the address of each control centre that may connect.
- **Export limit:** set the PoI meter and the inverters to be read every second. Keep a margin below the permitted export.
- **Reactive power without a ramp limit:** on a plant whose reactive power has no ramp limit, it can swing a little around the set point. Set the ramps of Q below 100 % per minute: 100 or more sets no limit.
