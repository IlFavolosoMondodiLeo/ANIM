# ANIM — Automatic Network Interface Management

**Automatically manage Windows network interfaces with scheduled tasks.**

ANIM is a Windows Batch application designed to automate the enabling and disabling of network interfaces.

It allows you to configure up to ten network interfaces and schedule their deactivation and reactivation at specific times. It also includes a weekly forced reboot task and a collection of utilities for monitoring, logging and maintaining the installation.

The project is particularly useful in business environments where computers need to remain powered on overnight while their network connectivity is managed automatically.

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

---

## Table of Contents

- [Overview](#overview)
- [Main Features](#main-features)
- [How ANIM Works](#how-anim-works)
- [System Requirements](#system-requirements)
- [Download](#download)
- [Installation](#installation)
- [Network Interface Detection](#network-interface-detection)
- [Configuration](#configuration)
- [Installing Scheduled Tasks](#installing-scheduled-tasks)
- [Using an RMM Platform](#using-an-rmm-platform)
- [Power Management Configuration](#power-management-configuration)
- [Automated Services](#automated-services)
  - [DisableNetwork.bat](#disablenetworkbat)
  - [EnableNetwork.bat](#enablenetworkbat)
  - [ForcedReboot.bat](#forcedrebootbat)
- [Utilities](#utilities)
  - [LogGenerator.cmd](#loggeneratorcmd)
  - [TemporaryFileRemove.bat](#temporaryfileremovebat)
  - [Oops.bat](#oopsbat)
  - [Uninstall.bat](#uninstallbat)
- [Additional Tools](#additional-tools)
- [Installation Summary](#installation-summary)
- [Domain Environment Installation](#domain-environment-installation)
- [Troubleshooting](#troubleshooting)
- [Known Issues](#known-issues)
- [Project Information](#project-information)
- [License](#license)

---

## Overview

ANIM stands for **Automatic Network Interface Management**.

It is a Windows Batch application that automatically manages selected network interfaces according to a predefined schedule.

The original configuration uses the following schedule:

| Operation | Default schedule |
|---|---|
| Disable network interfaces | Every day at 21:00 |
| Enable network interfaces | Every day at 06:30 |
| Force a system reboot | Every Saturday at 16:00 |

All three schedules can be customized.

The purpose of ANIM is to allow a computer to remain powered on overnight while selected network interfaces are disabled.

This can be useful in environments where computers need to remain available for local operations but should not maintain network connectivity outside working hours.

## Main Features

- Automatic network interface management.
- Support for up to ten network interfaces.
- Interface discovery using Windows `netsh`.
- Scheduled network deactivation and reactivation.
- Weekly forced system reboot.
- Automatic task creation through Windows Task Scheduler.
- Compatibility with RMM deployment platforms.
- Detailed diagnostic logs.
- Manual execution of the main services.
- Emergency cancellation of a scheduled reboot.
- Uninstallation utility.
- Additional Windows management shortcuts.

## How ANIM Works

ANIM is composed of several Batch and CMD files.

The main components are:

| File | Purpose |
|---|---|
| `ShowInterface.bat` | Displays and saves a list of installed network interfaces |
| `Configuration.cmd` | Defines which interfaces ANIM manages |
| `ALWAYS ON.bat` | Installs the scheduled tasks |
| `DisableNetwork.bat` | Disables the configured interfaces |
| `EnableNetwork.bat` | Enables the configured interfaces |
| `ForcedReboot.bat` | Restarts the computer |
| `LogGenerator.cmd` | Generates diagnostic logs |
| `TemporaryFileRemove.bat` | Removes temporary files and logs |
| `Oops.bat` | Cancels a pending system shutdown or reboot |
| `Uninstall.bat` | Removes ANIM and its scheduled tasks |

The application relies on Windows built-in tools, primarily:

- `NETSH`
- `SCHTASKS`
- `SHUTDOWN`
- `TIMEOUT`
- `FSUTIL`

## System Requirements

- Microsoft Windows.
- Administrator privileges for installation and network interface management.
- At least one network interface.
- Windows Task Scheduler.
- The `C:\ANIM` installation directory.

For computers that must remain available overnight, configure the power management settings so that the operating system does not enter sleep mode during the scheduled operations.

## Download

The original ANIM 1.0 package is available from the project website.

| Property | Value |
|---|---|
| Project | ANIM |
| Version | 1.0 |
| Language | English |
| Archive | `ANIM 1.0.zip` |
| Size | 7,670 bytes |
| MD5 | `bbe5a6aefbc68279a604461e26bec052` |
| License | CC BY-NC-SA 4.0 |

[Download ANIM](https://www.ware.altervista.org/)

[Original project article](https://ilfavolosomondodileo.wordpress.com/2026/02/14/usiamo-anim-per-gestire-automaticamente-le-schede-di-rete/)

## Installation

Download the archive and extract its contents directly into the root of the `C:` drive.

The expected installation directory is:

```text
C:\ANIM
```

The resulting directory structure is:

```text
C:\ANIM
│
├── UTILITY
│   ├── ncpa.cpl
│   ├── powercfg.cpl
│   └── taskschd.msc
│
├── ALWAYS ON.bat
├── DisableNetwork.bat
├── EnableNetwork.bat
├── ForcedReboot.bat
├── Oops.bat
├── ShowInterface.bat
├── TemporaryFileRemove.bat
├── Uninstall.bat
├── Configuration.cmd
└── LogGenerator.cmd
```

The files have different responsibilities and should remain together in the installation directory.

## Network Interface Detection

Before configuring ANIM, identify the network interfaces installed on the computer.

Run:

```batch
ShowInterface.bat
```

The script executes:

```batch
@ECHO OFF

TITLE ShowInterface

COLOR 02

CLS

netsh interface show interface

netsh interface show interface > ShowInterface.txt

PAUSE

EXIT
```

The command:

```batch
netsh interface show interface
```

displays the available network interfaces, including their administrative state, connection state, type and name.

The output is also saved to:

```text
C:\ANIM\ShowInterface.txt
```

This file makes it easier to inspect the available interfaces and decide which ones should be managed by ANIM.

You can also open the Windows Network Connections panel by executing:

```batch
ncpa.cpl
```

## Configuration

Open `Configuration.cmd` with Notepad or Notepad++.

The file contains ten variables that identify the network interfaces managed by ANIM.

```batch
SET INTERFACE01=

SET INTERFACE02=

SET INTERFACE03=

SET INTERFACE04=

SET INTERFACE05=

SET INTERFACE06=

SET INTERFACE07=

SET INTERFACE08=

SET INTERFACE09=

SET INTERFACE10=
```

Enter the exact names displayed by `ShowInterface.bat`.

For example:

```batch
SET INTERFACE01=Ethernet

SET INTERFACE02=Ethernet 2

SET INTERFACE03=Ethernet 3

SET INTERFACE04=Wi-Fi

SET INTERFACE05=vEthernet (Ethernet 2)

SET INTERFACE06=vEthernet (Ethernet)

SET INTERFACE07=vEthernet (Ethernet 3)

SET INTERFACE08=vEthernet (Wi-Fi)

SET INTERFACE09=

SET INTERFACE10=
```

### Configuration rules

- Interface names must match the names reported by Windows.
- Do not enclose interface names in quotation marks.
- Spaces are allowed.
- Unused variables should remain empty.
- Up to ten interfaces can be configured.

For easier identification, it is recommended to preserve the same order used by `ShowInterface.bat`.

For example, if the interface list displays `vEthernet (Ethernet 2)` before `vEthernet (Ethernet)`, use the same order in the configuration file.

## Installing Scheduled Tasks

ANIM uses Windows Task Scheduler to execute its services automatically.

The installation script creates three scheduled tasks:

| Task name | Executable | Frequency | Default time |
|---|---|---|---|
| `EnableNetwork` | `EnableNetwork.bat` | Daily | 06:30 |
| `DisableNetwork` | `DisableNetwork.bat` | Daily | 21:00 |
| `ForcedReboot` | `ForcedReboot.bat` | Weekly, Saturday | 16:00 |

The original installation commands are:

```batch
SCHTASKS /Create /RU "DOMAIN\Administrator" /RP "password" /SC DAILY /TN "EnableNetwork" /TR "C:\ANIM\EnableNetwork.bat" /ST 06:30 /F /RL HIGHEST

SCHTASKS /Create /RU "DOMAIN\Administrator" /RP "password" /SC DAILY /TN "DisableNetwork" /TR "C:\ANIM\DisableNetwork.bat" /ST 21:00 /F /RL HIGHEST

SCHTASKS /Create /RU "DOMAIN\Administrator" /RP "password" /SC WEEKLY /D SAT /TN "ForcedReboot" /TR "C:\ANIM\ForcedReboot.bat" /ST 16:00 /F /RL HIGHEST
```

Replace:

- `DOMAIN\Administrator` with the appropriate administrator account.
- `password` with the corresponding account password.
- The execution times with your preferred schedule.

For a computer outside a domain, specify the appropriate local account instead.

The `/F` parameter allows an existing task with the same name to be replaced.

The `/RL HIGHEST` parameter requests the highest available execution privileges.

Run the installation script at least once with an account that has administrator privileges.

### Installation script: ALWAYS ON.bat

If you are not using an RMM platform, create a Batch file named:

```text
ALWAYS ON.bat
```

Insert the three `SCHTASKS` commands shown above.

Execute this file once as an administrator.

Running it again will replace the existing scheduled tasks, making it possible to change their execution times without manually recreating each task.

## Using an RMM Platform

ANIM can be deployed through an RMM (Remote Monitoring and Management) platform.

The original article describes an implementation using NinjaOne.

Create a Batch script with the following settings:

| Property | Value |
|---|---|
| Name | ALWAYS ON |
| Description | MANAGES NETWORK INTERFACES |
| Language | Batch |
| Operating system | Windows |
| Architecture | All |
| Run as | System |
| Script variables | None |
| Parameters | None |

Insert the three scheduled-task creation commands in the script.

The RMM platform can then execute the installation remotely on the target computer.

This approach is particularly useful when deploying ANIM across multiple computers in a business environment.

The same installation can also be performed without an RMM by using `ALWAYS ON.bat`.

## Power Management Configuration

ANIM relies on Windows Task Scheduler. If the computer enters sleep mode, scheduled operations may not execute at the expected time.

This is particularly relevant for laptops, where closing the lid can trigger sleep mode.

Open the Windows power settings by executing:

```batch
powercfg.cpl
```

### Desktop computers

Configure the active power plan so that:

- The computer never enters sleep mode.
- The scheduled operations can run while the computer remains powered on.

Also review the behaviour of the power buttons and disable Fast Startup if required by the installation procedure.

### Laptops

Configure the laptop so that closing the lid does not put the computer into sleep mode.

This is especially important when the laptop is connected to a docking station and is expected to remain operational overnight.

Keep in mind that a laptop that does not enter sleep mode consumes more power and may generate additional heat.

For mobile use, restore appropriate power settings before transporting the computer in a bag or other enclosed space.

## Automated Services

### DisableNetwork.bat

This script disables all the network interfaces specified in `Configuration.cmd`.

Its main operation is performed through:

```batch
netsh interface set interface name="INTERFACE_NAME" admin=DISABLED
```

The script:

1. Loads `Configuration.cmd`.
2. Checks whether the configured interfaces exist.
3. Starts the logging procedure, if `LogGenerator.cmd` is available.
4. Processes the configured interfaces.
5. Displays the current network interface status.
6. Disables each selected interface.
7. Records the end of the operation.

The script also contains an error-handling section.

If `Configuration.cmd` is missing or one of the specified interfaces cannot be found, the script displays an error message identifying the problem.

The original implementation also displays the network administrator contact information.

### EnableNetwork.bat

This script performs the opposite operation.

It enables all network interfaces specified in `Configuration.cmd`.

Its main command is:

```batch
netsh interface set interface name="INTERFACE_NAME" admin=ENABLED
```

The execution flow is similar to `DisableNetwork.bat`:

1. Loads the configuration.
2. Checks that the configured interfaces exist.
3. Starts the logging procedure, if available.
4. Processes the selected interfaces.
5. Enables each interface.
6. Records the end of the operation.

Both scripts can be executed manually.

To do so, use an administrator account and select **Run as administrator** from the Windows context menu.

### ForcedReboot.bat

This script performs the scheduled system reboot.

The original implementation is:

```batch
@ECHO OFF

TITLE Reboot

COLOR 02

CLS

CD C:\ANIM

CALL Configuration.cmd

shutdown /r /t 300 /d p:5:19 /c "YOUR COMPUTER WILL RESTART IN 5 MINUTES"
```

The command:

```batch
shutdown /r /t 300 /d p:5:19 /c "YOUR COMPUTER WILL RESTART IN 5 MINUTES"
```

has the following meaning:

| Parameter | Function |
|---|---|
| `/r` | Restarts the computer |
| `/t 300` | Sets a 300-second countdown |
| `/d p:5:19` | Specifies a planned shutdown reason |
| `/c` | Displays a comment explaining the restart |

Windows treats a positive timeout as implying forced application closure through the `/f` behaviour.

The user therefore has five minutes to save open documents and close applications before the restart.

The default schedule is every Saturday at 16:00.

## Utilities

### LogGenerator.cmd

`LogGenerator.cmd` is a diagnostic utility that creates log files containing information about ANIM and the Windows environment.

It can be called from other Batch or CMD scripts.

Example:

```batch
IF EXIST LogGenerator.cmd CALL LogGenerator.cmd START DisableNetwork
```

The parameter supplied to the script becomes a section heading in the generated log.

For example:

```batch
CALL LogGenerator.cmd START EnableNetwork
```

The resulting log contains the heading:

```text
START EnableNetwork
```

The log files are stored in:

```text
C:\ANIM\LOG
```

Each file is named using the following structure:

```text
YYYYMMDD.log
```

For example:

```text
20260210.log
```

The log includes:

- Date and time of the operation.
- A description of the current process.
- ANIM configuration variables.
- Windows environment variables.
- Current status of the configured network interfaces.
- Technical information about the network interfaces.
- Details about the scheduled tasks.
- Network configuration information obtained through `ipconfig /all`.

The utility also queries the following scheduled tasks:

- `DisableNetwork`
- `EnableNetwork`
- `ForcedReboot`

#### Logging control

The main scripts call `LogGenerator.cmd` only when the file is available.

For example:

```batch
IF EXIST LogGenerator.cmd CALL LogGenerator.cmd START EnableNetwork
```

If you do not want ANIM to generate logs, remove or rename `LogGenerator.cmd`.

The original implementation generates diagnostic information during normal execution. An error occurring before the logging procedure is reached may not produce a log file.

#### Custom log sections

The text supplied to `LogGenerator.cmd` is used as the heading of a section.

Examples:

```batch
CALL LogGenerator.cmd START DisableNetwork

CALL LogGenerator.cmd START EnableNetwork

CALL LogGenerator.cmd EXAMPLE
```

The original implementation supports long section headings, splitting them into lines of up to 100 characters.

### TemporaryFileRemove.bat

This utility removes temporary files and log data.

Its original commands are:

```batch
@ECHO OFF

TITLE TemporaryFileRemove

COLOR 02

CLS

IF EXIST ShowInterface.txt DEL /Q ShowInterface.txt

IF EXIST LOG RMDIR /S /Q LOG
```

It deletes:

- `ShowInterface.txt`
- The `LOG` directory and all its contents.

The script does not request confirmation before deleting the files.

It does not require administrator privileges.

### Oops.bat

`Oops.bat` provides a way to cancel a pending Windows shutdown or reboot.

Its main command is:

```batch
shutdown /a
```

If a restart countdown has already been initiated, running this script attempts to abort it.

Example:

```batch
@ECHO OFF

TITLE Oops

COLOR 02

CLS

shutdown /a
```

Windows displays a notification when the cancellation succeeds.

### Uninstall.bat

`Uninstall.bat` removes ANIM from the computer.

The uninstall procedure:

1. Removes the `DisableNetwork` scheduled task.
2. Removes the `EnableNetwork` scheduled task.
3. Removes the `ForcedReboot` scheduled task.
4. Deletes the `C:\ANIM` directory.

The original script defines the task names through variables:

```batch
SET TASK01=DisableNetwork

SET TASK02=EnableNetwork

SET TASK03=ForcedReboot

SET TASK04=
SET TASK05=
SET TASK06=
SET TASK07=
SET TASK08=
SET TASK09=
SET TASK10=
```

Additional task names can be entered in the remaining variables if required.

#### Uninstallation procedure

Before executing the uninstaller:

1. Copy or move `Uninstall.bat` outside `C:\ANIM`.
2. Open its properties or context menu.
3. Select **Run as administrator**.
4. Wait for the uninstall process to finish.
5. Delete the remaining copy of `Uninstall.bat` manually.

The script must be executed from outside the installation directory because it removes `C:\ANIM` during execution.

Administrator privileges are required to remove the scheduled tasks correctly.

## Additional Tools

The `UTILITY` directory contains three Windows management shortcuts.

```text
C:\ANIM\UTILITY
│
├── ncpa.cpl
├── powercfg.cpl
└── taskschd.msc
```

| File | Purpose |
|---|---|
| `ncpa.cpl` | Opens Network Connections |
| `powercfg.cpl` | Opens Power Options |
| `taskschd.msc` | Opens Task Scheduler |

These tools provide quick access to the Windows settings used by ANIM.

## Installation Summary

Follow these steps to install ANIM on a standalone Windows computer.

1. Download `ANIM 1.0.zip`.
2. Extract the archive into `C:\`.
3. Run `ShowInterface.bat`.
4. Inspect the detected interfaces.
5. Edit `Configuration.cmd`.
6. Enter the names of the interfaces to manage.
7. Edit `ALWAYS ON.bat` and configure the account credentials and execution times.
8. Configure Windows power management to prevent sleep during scheduled operations.
9. Run `ALWAYS ON.bat` as an administrator.

ANIM is now installed.

You can execute the following scripts manually, with administrator privileges:

- `DisableNetwork.bat`
- `EnableNetwork.bat`
- `ForcedReboot.bat`

Alternatively, wait for the scheduled tasks to execute automatically.

## Domain Environment Installation

When deploying ANIM in a business domain, the installation procedure can be performed remotely from the IT department.

Recommended workflow:

1. Download `ANIM 1.0.zip` on the IT workstation.
2. Extract the archive.
3. Copy the `ANIM` directory to `C:\` on the target computer.
4. Run `ShowInterface.bat` on the target computer.
5. Configure `Configuration.cmd` with the network interfaces to manage.
6. Prepare the `ALWAYS ON` installation script.
7. Configure the administrator account and the scheduled execution times.
8. Configure the target computer's power settings.
9. Deploy and execute the installation script with administrative privileges.

If an RMM platform is available, use it to deploy the installation script remotely.

Otherwise, execute `ALWAYS ON.bat` on the target computer.

The scheduled tasks can subsequently be managed through Task Scheduler.

## Troubleshooting

### ANIM does not manage network interfaces automatically

Check that:

- The account specified in the installation script has administrator privileges.
- The account password is correct.
- The installation script has been executed at least once with administrative privileges.
- The scheduled tasks have been created successfully.
- The configured interface names match the names reported by Windows.

### Network interfaces remain disabled in the morning

Check the Windows power settings.

The computer must not enter sleep mode before the scheduled `EnableNetwork` task executes.

Also review Fast Startup settings if the computer does not behave as expected.

### Errors appear when DisableNetwork.bat or EnableNetwork.bat starts

Make sure that `ALWAYS ON.bat` has been executed at least once with administrator privileges.

The scheduled tasks must be created with the appropriate permissions.

### A network interface cannot be found

Run:

```batch
ShowInterface.bat
```

Compare the displayed names with the entries in:

```text
Configuration.cmd
```

Correct any spelling differences, missing spaces or incorrect interface names.

## Known Issues

### The final closing parenthesis is not displayed

The original article documents a display issue affecting network interface names ending with a closing parenthesis.

For example:

```text
vEthernet (Ethernet)
```

In certain Batch command blocks, the final `)` may not be displayed correctly in the console output.

The article investigates the relevant `IF` block structure and explains how the issue can be reproduced.

### Unexpected termination

The original project documents an unexpected termination issue in a separate troubleshooting section.

For additional details, consult the original article.

## Project Information

**Project:** ANIM — Automatic Network Interface Management  
**Version:** 1.0  
**Author:** Leonardo Pumo  
**Website:** [Il Favoloso Mondo di Leo](https://ilfavolosomondodileo.wordpress.com/)  
**Article:** [Using ANIM to Automatically Manage Network Interfaces](https://ilfavolosomondodileo.wordpress.com/2026/02/14/usiamo-anim-per-gestire-automaticamente-le-schede-di-rete/)

---

## License

ANIM © 2026 Leonardo Pumo is licensed under the:

**Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0).**

[Read the full license](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)
