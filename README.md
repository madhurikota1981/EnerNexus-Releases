# VRTeX EnerNexus

EnerNexus monitors and controls solar and battery plants. It runs on a PC at the plant. Operators and engineers open it in a web browser on the plant network. It works without a cloud service.

This page offers the setup files. The source code of EnerNexus is not published.

## What it does

- **Monitoring:** plant overview, devices, strings and a live single line diagram.
- **Alarms:** alarm list, history, hide rules and notifications.
- **Analysis and reports:** charts, PDF and Excel reports, scheduled reports.
- **Control:** power plant controller, battery, generator sync and breakers, for gateways with a control licence.
- **Data:** readings from the VRTeX gateway through a broker with TLS, history in InfluxDB, backup to a USB drive or an offsite server.

EnerNexus is not a safety or protection system. Read section 5 of the [licence agreement](EULA.txt).

## What you need

| Part | Windows | Ubuntu |
| --- | --- | --- |
| System | Windows 11, version 22H2 or later, 64-bit Intel or AMD. Windows 10 is not supported | Ubuntu 26.04, 64-bit Intel or AMD |
| Memory | 8 GB or more | 8 GB or more |
| Account | Administrator | A user with administrator rights (sudo) |
| Browser | A current Chrome, Edge or Firefox | The same |

The gateway can run on the same PC, or on another machine with Linux: a 64-bit Intel or AMD PC, or a 64-bit ARM board.

The setup files contain everything they install. The plant PC needs no internet connection.

## Install

Download the two files for your system from the [latest release](https://github.com/madhurikota1981/EnerNexus-Releases/releases/latest).

**Windows**

1. Run `EnerNexus-Prerequisites-v2.exe`. If Windows must restart, sign in again with the same account. The setup continues by itself.
2. Run `EnerNexus-Setup-PC64-2.0.0.exe` and choose **Install for all users**.

**Ubuntu**

1. Run `EnerNexus-Prerequisites-PC64-v2.run`.
2. Run `EnerNexus-Setup-PC64-2.0.0.run` as the user that will run EnerNexus, without sudo.

On an Ubuntu desktop, allow the file to run as a program in its **Properties**, then right-click it and choose **Run as a Program**. On a PC without a desktop, type `sh` and the file name.

The setup asks for the plant name, the gateways and the network settings. At the end it shows the address to open and a one-time password for the user `admin`.

To upgrade, run the new setup into the same folder. The plant data and the settings stay.

Each file has a `.sha256` file. Compare the checksum if you want to be sure the download is complete.

The release also has:

- the manuals: EnerNexus Installation Manual, Gateway Installation Manual, Engineer Manual Basic and Engineer Manual Advanced (PDF);
- the gateway setups, for a gateway on its own Intel, AMD or ARM machine, and the signed gateway firmware for **Gateway updates > Firmware**;
- the device library pack (`.vrtlib`), which the setup already contains;
- the Ubuntu installer ZIP, for an installation from a folder.

## Licence

EnerNexus needs a licence from VRTeX Solutions. Without one it collects data and shows it, but it is view-only.

1. After the setup, send the file `amc-setup-request.json` from the `data` folder of the installation to VRTeX.
2. Install the file you get back under **System > Licence**.
3. Under **Setup > UI licence**, press **Download production UI request**, send that file to VRTeX and install the reply on the same page.

VRTeX Solutions Pvt Ltd, Hyderabad, India: madhurik@vrtexsolutions.in

By installing EnerNexus you accept the [end-user licence agreement](EULA.txt). The gateway is free software under the GNU General Public License, version 3 or later. The [third-party notices](THIRD-PARTY-NOTICES.txt) list the other components with their licences and say how to get source code.
