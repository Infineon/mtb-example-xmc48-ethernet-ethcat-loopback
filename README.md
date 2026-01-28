# XMC4800 Ethernet - EtherCAT Loopback

This code example demonstrates the implementation of an Ethernet-EtherCAT loopback on Infineon's XMC4800 MCU. The project showcases the EtherCAT (client) and Ethernet (host) configuration. An EtherCAT frame is transmitted from the Ethernet MAC to the input port of EtherCAT client. The host retransmits the received frame indefinitely in loopback.

[View this README on GitHub.](https://github.com/Infineon/mtb-example-xmc48-ethernet-ethcat-loopback)

[Provide feedback on this code example.](https://yourvoice.infineon.com/jfe/form/SV_1NTns53sK2yiljn?Q_EED=eyJVbmlxdWUgRG9jIElkIjoiQ0UyNDI1MzkiLCJTcGVjIE51bWJlciI6IjAwMi00MjUzOSIsIkRvYyBUaXRsZSI6IlhNQzQ4MDAgRXRoZXJuZXQgLSBFdGhlckNBVCBMb29wYmFjayIsInJpZCI6ImJlcmtheS5zaWxzdWVwdWVyQGluZmluZW9uLmNvbSIsIkRvYyB2ZXJzaW9uIjoiMS4wLjAiLCJEb2MgTGFuZ3VhZ2UiOiJFbmdsaXNoIiwiRG9jIERpdmlzaW9uIjoiTUNEIiwiRG9jIEJVIjoiSUNXIiwiRG9jIEZhbWlseSI6IlBTT0MifQ==)


## Requirements

- [ModusToolbox&trade;](https://www.infineon.com/modustoolbox) v3.5 or later (tested with v3.5)
- Board support package (BSP) minimum required version: 1.0.0
- [SEGGER J-Link software](https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack)
- Programming language: C
- Associated parts: [XMC4800 MCU](https://www.infineon.com/cms/en/product/microcontroller/32-bit-industrial-microcontroller-based-on-arm-cortex-m/32-bit-xmc4000-industrial-microcontroller-arm-cortex-m4/xmc4800)


## Supported toolchains (make variable 'TOOLCHAIN')

- GNU Arm&reg; Embedded Compiler v11.3.1 (`GCC_ARM`) - Default value of `TOOLCHAIN`


## Supported kits (make variable 'TARGET')

- [XMC4800 Relax EtherCAT Kit](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc48_rlx_ecat_v2.1/) (`KIT_XMC48_RLX_ECAT_V2.1`) – Default value of `TARGET` </br>


## Hardware setup

Connect a LAN cable from the Ethernet port (connector X400) of the XMC4800 kit to the EtherCAT IN port (connector X100). Connect a micro-USB cable to debug connector (X101) of the board to power up from the PC, as shown in **Figure 1**.

**Figure 1. Complete hardware setup for XMC4800 Relax EtherCAT kit**

<img src="images/xmc.jpg" width="500" height="242">

## Software setup

See the [ModusToolbox&trade; tools package installation guide](https://www.infineon.com/ModusToolboxInstallguide) for information about installing and configuring the tools package. Tools package v3.5 is needed to run this code example.

This example requires no additional software or tools.


## Using the code example


### Create the project

The ModusToolbox&trade; tools package provides the Project Creator as both a GUI tool and a command line tool.

<details><summary><b>Use Project Creator GUI</b></summary>

1. Open the Project Creator GUI tool

   There are several ways to do this, including launching it from the dashboard or from inside the Eclipse IDE. For more details, see the [Project Creator user guide](https://www.infineon.com/ModusToolboxProjectCreator) (locally available at *{ModusToolbox&trade; install directory}/tools_{version}/project-creator/docs/project-creator.pdf*)

2. On the **Choose Board Support Package (BSP)** page, select a kit supported by this code example. See [Supported kits](#supported-kits-make-variable-target)

   > **Note:** To use this code example for a kit not listed here, you may need to update the source files. If the kit does not have the required resources, the application may not work

3. On the **Select Application** page:

   a. Select the **Applications(s) Root Path** and the **Target IDE**

      > **Note:** Depending on how you open the Project Creator tool, these fields may be pre-selected for you

   b. Select this code example from the list by enabling its check box

      > **Note:** You can narrow the list of displayed examples by typing in the filter box

   c. (Optional) Change the suggested **New Application Name** and **New BSP Name**

   d. Click **Create** to complete the application creation process

</details>


<details><summary><b>Use Project Creator CLI</b></summary>

The 'project-creator-cli' tool can be used to create applications from a CLI terminal or from within batch files or shell scripts. This tool is available in the *{ModusToolbox&trade; install directory}/tools_{version}/project-creator/* directory.

Use a CLI terminal to invoke the 'project-creator-cli' tool. On Windows, use the command-line 'modus-shell' program provided in the ModusToolbox&trade; installation instead of a standard Windows command-line application. This shell provides access to all ModusToolbox&trade; tools. You can access it by typing "modus-shell" in the search box in the Windows menu. In Linux and macOS, you can use any terminal application.

The following example clones the "[XMC4800 Ethernet EtherCAT Loopback](https://github.com/Infineon/mtb-example-xmc48-ethernet-ethcat-loopback)" application with the desired name "XMC4800EtherCATLoopback" configured for the *KIT_XMC48_RELAX_ECAT_V1* BSP into the specified working directory, C:/mtb_projects:

   ```
   project-creator-cli --board-id KIT_XMC48_RELAX_ECAT_V1 --app-id mtb-example-xmc48-ethernet-ethcat-loopback --user-app-name XMC4800EtherCATLoopback --target-dir "C:/mtb_projects"
   ```

The 'project-creator-cli' tool has the following arguments:

Argument | Description | Required/optional
---------|-------------|-----------
`--board-id` | Defined in the <id> field of the [BSP](https://github.com/Infineon?q=bsp-manifest&type=&language=&sort=) manifest | Required
`--app-id`   | Defined in the <id> field of the [CE](https://github.com/Infineon?q=ce-manifest&type=&language=&sort=) manifest | Required
`--target-dir`| Specify the directory in which the application is to be created if you prefer not to use the default current working directory | Optional
`--user-app-name`| Specify the name of the application if you prefer to have a name other than the example's default name | Optional

<br>

> **Note:** The project-creator-cli tool uses the `git clone` and `make getlibs` commands to fetch the repository and import the required libraries. For details, see the "Project creator tools" section of the [ModusToolbox&trade; tools package user guide](https://www.infineon.com/ModusToolboxUserGuide) (locally available at {ModusToolbox&trade; install directory}/docs_{version}/mtb_user_guide.pdf).

</details>


### Open the project

After the project has been created, you can open it in your preferred development environment.


<details><summary><b>Eclipse IDE</b></summary>

If you opened the Project Creator tool from the included Eclipse IDE, the project will open in Eclipse automatically.

For more details, see the [Eclipse IDE for ModusToolbox&trade; user guide](https://www.infineon.com/MTBEclipseIDEUserGuide) (locally available at *{ModusToolbox&trade; install directory}/docs_{version}/mt_ide_user_guide.pdf*).

</details>


<details><summary><b>Visual Studio (VS) Code</b></summary>

Launch VS Code manually, and then open the generated *{project-name}.code-workspace* file located in the project directory.

For more details, see the [Visual Studio Code for ModusToolbox&trade; user guide](https://www.infineon.com/MTBVSCodeUserGuide) (locally available at *{ModusToolbox&trade; install directory}/docs_{version}/mt_vscode_user_guide.pdf*).

</details>


<details><summary><b>Arm&reg; Keil&reg; µVision&reg;</b></summary>

Double-click the generated *{project-name}.cprj* file to launch the Keil&reg; µVision&reg; IDE.

For more details, see the [Arm&reg; Keil&reg; µVision&reg; for ModusToolbox&trade; user guide](https://www.infineon.com/MTBuVisionUserGuide) (locally available at *{ModusToolbox&trade; install directory}/docs_{version}/mt_uvision_user_guide.pdf*).

</details>


<details><summary><b>IAR Embedded Workbench</b></summary>

Open IAR Embedded Workbench manually, and create a new project. Then select the generated *{project-name}.ipcf* file located in the project directory.

For more details, see the [IAR Embedded Workbench for ModusToolbox&trade; user guide](https://www.infineon.com/MTBIARUserGuide) (locally available at *{ModusToolbox&trade; install directory}/docs_{version}/mt_iar_user_guide.pdf*).

</details>


<details><summary><b>Command line</b></summary>

If you prefer to use the CLI, open the appropriate terminal, and navigate to the project directory. On Windows, use the command-line 'modus-shell' program; on Linux and macOS, you can use any terminal application. From there, you can run various `make` commands.

For more details, see the [ModusToolbox&trade; tools package user guide](https://www.infineon.com/ModusToolboxUserGuide) (locally available at *{ModusToolbox&trade; install directory}/docs_{version}/mtb_user_guide.pdf*).

</details>


## Operation

1. Import the project to your workspace and prepare the hardware by making all the necessary connections as described in the **Hardware setup** section

2. Build the project. In case of any library-related issues, run the `make getlibs` command from the terminal in ModusToolbox&trade;, as shown in **Figure 2**

   **Figure 2. ModusToolbox&trade; project build**

   <img src="images/build.jpg" width="500" height="97">

3. Click **Generate Launches for \<Application Name>** from the **Quick Panel**, as shown in **Figure 3**

   **Figure 3. Generate project launches for programming**

   <img src="images/launch.jpg" width="300" height="124">


## Debugging

You can debug the example to step through the code.


<details><summary><b>In Eclipse IDE</b></summary>

Use the **\<Application Name> Program (Jlink)** configuration in the **Quick Panel** to program the kit. For details, see the "Program and debug" section in the [Eclipse IDE for ModusToolbox&trade; user guide](https://www.infineon.com/MTBEclipseIDEUserGuide).


</details>


<details><summary><b>In other IDEs</b></summary>

Follow the instructions in your preferred IDE.

</details>


## Design and implementation

**1.Board initialization:**

   - `ECAT_Init` configures the EtherCAT pin routing for Port 0 and Port 1 (RXD0–3, RX_DV, RX_CLK, RX_ERR, TXD0–3, TX_EN, TX_CLK), MCLK, and PHY_CLK25

   - `ETH_MAC_Init` configures ETH0 in RMII mode, maps MAC signals to board pins, initializes the MAC, disables jumbo frames, configures TX pins with the appropriate alternate functions, sets MDIO hardware control, initializes the PHY with auto-negotiation, waits for linkup, applies negotiated speed/duplex, enables RX events/IRQ, and starts TX/RX

**2. Initial transmit:**

   - A 60-byte broadcast frame (`brd_frame`) is sent once at startup. Software provides 60 bytes (minimum without frame check sequence (FCS)); the MAC appends the 4-byte FCS on the wire

**3. Receive interrupt handling (`ETH0_0_IRQHandler`):**

   - Checks for the receive event, disables the event to avoid re-entrancy, reads the RX frame size, bounds it to the buffer capacity, and reads the frame into buffer

   - Zero-fills buffer up to 60 bytes if the received length was shorter to avoid echoing undefined data and to meet the Ethernet minimum
  
   - Publishes the received length to `g_rx_len` and sets `g_received_frame = true`, then reenables the receive event and clears the event status

**4. Link monitoring and reconnect recovery (main loop):**

   - Continuously checks the PHY link status. When the link is down, LED_ERR is driven ON and LED_RUN OFF (software-driven GPIOs)
   - Detects the link-up transition. On linkup, disables MAC RX/TX, reinitializes the PHY (auto-negotiation), waits for linkup, reads speed/duplex, and applies them to the MAC. Clears any stale MAC events, reenables the receive event, and reenables MAC RX/TX
   - Sends a 60-byte broadcast “kick” frame to reseed TX/RX after reconnecting

**5. Frame processing and LED update (main loop):**

   - When `g_received_frame` is true, snapshots `g_rx_len` and validates the frame: Requires length ≥ 30 bytes and EtherType 0x88A4 at buffer [12..13] (EtherCAT)
      - Treats buffer [29] (sixth byte of the EtherCAT datagram data) as an 8-bit LED bitmap:
      - Bit0..Bit7 map to LED1..LED8
      - The demo drives GPIO High for bit=0 and Low for bit=1; visible ON/OFF depends on LED polarity
      - Echoes the frame – uses actual received length if ≥ 60, otherwise 60 (zero-padded), then asserts RUN ON to indicate a processed frame



## Related resources

Resources  | Links
-----------|----------------------------------
Application notes  |
Code examples  | [Using ModusToolbox&trade;](https://github.com/Infineon/Code-Examples-for-ModusToolbox-Software) on GitHub
Device documentation  | [XMC4800 datasheet](https://www.infineon.com/dgdl/Infineon-XMC4700-XMC4800-DataSheet-v01_03-EN.pdf?fileId=5546d462518ffd850151908ea8db00b3) <br/> [XMC4800 reference manual](https://www.infineon.com/dgdl/Infineon-ReferenceManual_XMC4700_XMC4800-UM-v01_03-EN.pdf?fileId=5546d462518ffd850151904eb90c0044)
Development kits | [XMC4800 Relax EtherCAT Kit](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc48_rlx_ecat_v2.1/)
Libraries on GitHub  | [mtb-xmclib-cat3](https://github.com/Infineon/mtb-xmclib-cat3) - XMC&trade; Peripheral Driver Library (XMCLib) <br> [mtb-xmc-emeeprom](https://github.com/Infineon/mtb-xmc-emeeprom) - XMC&trade; emulated EEPROM middleware library <br/> [mtb-xmc-ecat](https://github.com/Infineon/mtb-xmc-ecat) - XMC&trade; EtherCAT middleware library
Tools  | [ModusToolbox&trade;](https://www.infineon.com/modustoolbox) – ModusToolbox&trade; software is a collection of easy-to-use libraries and tools enabling rapid development with Infineon MCUs for applications ranging from wireless and cloud-connected systems, edge AI/ML, embedded sense and control, to wired USB connectivity using PSOC&trade; Industrial/IoT MCUs, AIROC&trade; Wi-Fi and Bluetooth&reg; connectivity devices, XMC&trade; Industrial MCUs, and EZ-USB&trade;/EZ-PD&trade; wired connectivity controllers. ModusToolbox&trade; incorporates a comprehensive set of BSPs, HAL, libraries, configuration tools, and provides support for industry-standard IDEs to fast-track your embedded application development

<br>


## Other resources

Infineon provides a wealth of data at [www.infineon.com](https://www.infineon.com) to help you select the right device, and quickly and effectively integrate it into your design.

For XMC4000 MCU devices, see [32-bit XMC4000 industrial microcontroller based on Arm&reg; Cortex&reg;-M](https://www.infineon.com/cms/en/product/microcontroller/32-bit-industrial-microcontroller-based-on-arm-cortex-m/32-bit-xmc4000-industrial-microcontroller-arm-cortex-m4/).

## Document history

Document title: *CE242539* – *XMC4800 Ethernet EtherCAT loopback*

 Version | Description of change
 ------- | ---------------------
 1.0.0   | New code example

<br>


All referenced product or service names and trademarks are the property of their respective owners.

The Bluetooth&reg; word mark and logos are registered trademarks owned by Bluetooth SIG, Inc., and any use of such marks by Infineon is under license.

PSOC&trade;, formerly known as PSoC&trade;, is a trademark of Infineon Technologies. Any references to PSoC&trade; in this document or others shall be deemed to refer to PSOC&trade;.

---------------------------------------------------------

(c) 2026, Infineon Technologies AG, or an affiliate of Infineon Technologies AG. All rights reserved.
This software, associated documentation and materials ("Software") is owned by Infineon Technologies AG or one of its affiliates ("Infineon") and is protected by and subject to worldwide patent protection, worldwide copyright laws, and international treaty provisions. Therefore, you may use this Software only as provided in the license agreement accompanying the software package from which you obtained this Software. If no license agreement applies, then any use, reproduction, modification, translation, or compilation of this Software is prohibited without the express written permission of Infineon.
<br>
Disclaimer: UNLESS OTHERWISE EXPRESSLY AGREED WITH INFINEON, THIS SOFTWARE IS PROVIDED AS-IS, WITH NO WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, ALL WARRANTIES OF NON-INFRINGEMENT OF THIRD-PARTY RIGHTS AND IMPLIED WARRANTIES SUCH AS WARRANTIES OF FITNESS FOR A SPECIFIC USE/PURPOSE OR MERCHANTABILITY. Infineon reserves the right to make changes to the Software without notice. You are responsible for properly designing, programming, and testing the functionality and safety of your intended application of the Software, as well as complying with any legal requirements related to its use. Infineon does not guarantee that the Software will be free from intrusion, data theft or loss, or other breaches (“Security Breaches”), and Infineon shall have no liability arising out of any Security Breaches. Unless otherwise explicitly approved by Infineon, the Software may not be used in any application where a failure of the Product or any consequences of the use thereof can reasonably be expected to result in personal injury.