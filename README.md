# SoulVoice 🎵

> **FPGA-based assistive communication system with text-to-speech**

SoulVoice is a hardware-software communication system designed to help students and teenagers with communication difficulties. It combines a Basys 3 FPGA board with a Java desktop application, allowing users to select and speak predefined messages using physical controls.

The project is part of a suite of applications focused on accessibility and inclusive technology.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows-lightgrey.svg)
![Java](https://img.shields.io/badge/Java-21-orange.svg)
![Vivado](https://img.shields.io/badge/Vivado-2023.x-red.svg)

---

<p align="center">
  <img src="images/main-interface.png" alt="SoulVoice Main Interface" width="800">
  <br>
  <em>SoulVoice desktop application</em>
</p>

---

## 📖 Table of Contents

- [System Overview](#-system-overview)
- [Hardware Architecture](#-hardware-architecture)
- [Software Architecture](#-software-architecture)
- [Installation and Setup](#-installation-and-setup)
  - [Install SoulVoice](#1-install-soulvoice-recommended)
  - [Run Without the FPGA Board](#2-run-without-the-fpga-board)
  - [Run from Source](#3-run-from-source-developers)
  - [Build the Windows Installer](#4-build-the-windows-installer-developers)
  - [Program the FPGA](#5-program-the-fpga-optional)
  - [Connect and Test](#6-connect-and-test)
- [Troubleshooting](#-troubleshooting)
- [Technical Implementation](#-technical-implementation)
- [Project Structure](#-project-structure)
- [Authors and Coordination](#-authors-and-coordination)
- [License](#-license)
- [Contact](#-contact)

---

## 🔧 System Overview

SoulVoice consists of two main components:

- **FPGA Board:** Digilent Basys 3 Artix-7, using eight switches and five push buttons for message selection.
- **Desktop Application:** JavaFX interface responsible for serial communication, message display, and text-to-speech.

The FPGA communicates with the desktop application through UART over USB.

### Communication workflow

```text
Physical Switches and Buttons
           |
           v
       FPGA Logic
           |
           v
     UART Transmitter
           |
           v
   USB Serial Connection
           |
           v
     Java Application
           |
           v
     Text-to-Speech
           |
           v
       Audio Output
```

### Message capacity

- 45 predefined messages.
- 9 categories with 5 messages each.
- Custom text-to-speech through keyboard input.

---

## 🔌 Hardware Architecture

### Basys 3 Artix-7 FPGA Board

**Input interface**

- **8 slide switches:** Select the message category.
- **5 push buttons:** Select a message within the active category (Center, Up, Down, Left, Right).

The nine message categories are:

1. Understanding
2. Physical Needs
3. Classroom Requests
4. Emotional State
5. Break / Time
6. Social
7. Technical
8. Emergency
9. General

**Communication interface**

| Parameter | Configuration |
|---|---|
| Protocol | UART |
| Baud rate | 115200 |
| Data bits | 8 |
| Stop bits | 1 |
| Parity | None |
| USB-UART bridge | FT2232HQ |

<p align="center">
  <img src="images/board_setup.jpeg" alt="Basys 3 Board Setup" width="700">
  <br>
  <em>Basys 3 FPGA board with physical switches and push buttons</em>
</p>

### FPGA Implementation

The FPGA design is implemented in Verilog and contains the following modules:

- **Switch Decoder:** Interprets the switch configuration.
- **Button Debouncer:** Filters mechanical button noise.
- **Finite State Machine:** Determines the selected message.
- **Message ROM/LUT:** Stores the 45 predefined messages.
- **UART Transmitter:** Sends the selected message to the desktop application.

The FPGA sends the selected message as a sequence of UART characters.

---

## 💻 Software Architecture

### Java Desktop Application

The desktop application is developed using Java 21 and JavaFX 21.

```text
             UI Layer
             FXML / CSS
                 |
                 v
          Controller Layer
         MainController.java
                 |
                 v
            Service Layer
       SerialBackend.java
          TtsService.java
                 |
                 v
        Operating System
       jSerialComm / SAPI
```

### Technologies

| Component | Technology | Purpose |
|---|---|---|
| Programming language | Java 21 | Application logic |
| UI framework | JavaFX 21 | Desktop interface |
| Serial communication | jSerialComm 2.9.1 | UART communication |
| Text-to-speech | Microsoft SAPI | Speech synthesis on Windows |
| Build system | Maven | Dependency management |
| Packaging | jpackage | Standalone Windows application |

### Application features

- High-contrast user interface.
- Real-time message display.
- Automatic message scrolling.
- Interactive button mapping reference.
- Message history.
- Voice selection and preview.
- Serial port selection and connection diagnostics.
- Custom text-to-speech input.

<p align="center">
  <img src="images/mapping-reference.png" alt="Message Mapping Reference" width="800">
  <br>
  <em>Message category and physical button mapping reference</em>
</p>

---

## 🚀 Installation and Setup

SoulVoice is distributed as a standalone Windows application. You can install and run it without installing Java, Maven, or any development tools.

The desktop application can also run independently of the FPGA board, although the physical board is required to use the hardware controls.

The instructions below target Windows 10 and Windows 11 (64-bit).

### 1. Install SoulVoice (Recommended)

#### Step 1: Download the latest release

1. Open the [SoulVoice Releases page](https://github.com/Robikhx/SoulVoice/releases/latest).
2. Under **Assets**, download the latest `SoulVoice-X.X.X.exe` installer.

#### Step 2: Install the application

1. Locate the downloaded installer.
2. Double-click the `.exe` file.
3. Follow the installation wizard.
4. Choose the installation directory if prompted.
5. Complete the installation.

The installer creates the application shortcuts according to the options selected during installation.

#### Step 3: Launch SoulVoice

Open SoulVoice from the Windows Start Menu or the desktop shortcut, if created.

**No additional Java installation is required.** The packaged application includes its own Java runtime and the dependencies needed to run.

> **Note:** Windows may display a Microsoft Defender SmartScreen warning because the installer is not currently code-signed and may not have an established reputation. Make sure you download it from the official SoulVoice GitHub Releases page.

### 2. Run Without the FPGA Board

The desktop application can be launched without connecting the Basys 3 board.

You can still explore the interface and test custom text-to-speech using the keyboard input.

To use the physical switches and buttons, follow the FPGA setup instructions below.

### 3. Run from Source (Developers)

If you want to modify the Java application or contribute to the project, you can build and run it from source.

#### Requirements

| Requirement | Version | Purpose |
|---|---|---|
| Windows | 10 or 11 (64-bit) | Operating system |
| Git | Latest stable version | Clone the repository |
| Java JDK | 21 | Compile and run the application |
| Apache Maven | 3.8+ | Build and manage dependencies |
| Internet connection | — | Download Maven dependencies |

**Important:** Install a full JDK, not just a Java Runtime Environment.

#### Step 1: Clone the repository

Open PowerShell and execute:

```powershell
git clone https://github.com/Robikhx/SoulVoice.git
cd SoulVoice
```

Navigate to the Java application:

```powershell
cd Java_App
```

#### Step 2: Verify the development environment

Execute:

```powershell
java -version
javac -version
mvn -version
```

Make sure Java 21 is being used.

#### Step 3: Run the application

Execute:

```powershell
.\runApp.ps1
```

The script clears the jSerialComm cache and launches the application through Maven.

The first execution may take longer because Maven needs to download the project dependencies.

If PowerShell blocks the script because of its execution policy, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then retry:

```powershell
.\runApp.ps1
```

This changes the execution policy only for the current PowerShell session.

### 4. Build the Windows Installer (Developers)

To generate your own standalone Windows installer, you need:

- Java JDK 21
- Apache Maven 3.8+
- WiX Toolset 3.14

WiX Toolset 3 can be obtained from the [official WiX 3 releases page](https://github.com/wixtoolset/wix3/releases).

After installing the requirements, navigate to the `Java_App` directory.

#### Step 1: Set the application version

Set the desired application version using an environment variable:

```powershell
$env:APP_VERSION = "1.0.0"
```

Replace `1.0.0` with the version you want to build.

#### Step 2: Run the build script

Execute:

```powershell
.\rebuild.ps1
```

The script automatically:

1. Removes the previous packaged application.
2. Compiles the Java source code.
3. Copies the required dependencies.
4. Packages the application using `jpackage`.
5. Generates the Windows installer.

The generated installer is saved in:

```text
Java_App/installers/
```

The installer filename follows this format:

```text
SoulVoice-X.X.X.exe
```

### 5. Program the FPGA (Optional)

This step is only necessary if you want to use the physical Basys 3 controls.

#### Step 1: Install Vivado

Download and install [AMD Xilinx Vivado](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/vivado.html) with Artix-7 device support.

#### Step 2: Open the Vivado project

Launch Vivado and open:

```text
SoulVoice/FPGA/SoulVoice.xpr
```

#### Step 3: Generate the bitstream

In Vivado:

1. Run Synthesis.
2. Run Implementation.
3. Generate Bitstream.

Wait for the process to complete successfully.

#### Step 4: Program the board

1. Connect the Basys 3 to your computer using a USB cable.
2. Open Hardware Manager.
3. Select **Open Target → Auto Connect**.
4. Select **Program Device**.
5. Choose the generated `.bit` file.
6. Start programming.

### 6. Connect and Test

Once the FPGA is programmed:

1. Connect the Basys 3 board to your PC.
2. Launch SoulVoice.
3. Select the corresponding COM port.
4. Click **Connect**.
5. Flip the switches and press the physical buttons to select messages.

#### Example test

- Activate switch 8 (General category).
- Press the center button.
- The application should receive and display the corresponding message.
- The text-to-speech engine should speak the message.

You can also test custom text-to-speech without connecting an FPGA.

---

## 🛠️ Troubleshooting

### PowerShell refuses to run scripts

If you see an execution policy error, execute:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then retry:

```powershell
.\runApp.ps1
```

This only changes the policy for the current PowerShell session.

### Java or Maven is not recognized

If PowerShell reports that `java` or `mvn` is not recognized:

1. Verify that Java JDK 21 and Maven are installed.
2. Check that their `bin` directories are included in the Windows PATH.
3. Close and reopen PowerShell.
4. Run the version commands again.

### jpackage is not recognized

Make sure you installed JDK 21 rather than a standalone JRE.

Check:

```powershell
where.exe jpackage
jpackage --version
```

If necessary, add the JDK's `bin` directory to PATH.

### Maven dependency or compilation errors

Try cleaning and rebuilding the project:

```powershell
mvn clean package
```

Maven downloads the dependencies declared in `pom.xml` automatically.

If the problem persists, check your internet connection and the error message reported by Maven.

### No COM port is available

1. Check that the Basys 3 is connected.
2. Verify that the USB cable supports data transfer.
3. Open Windows Device Manager.
4. Expand **Ports (COM & LPT)**.
5. Identify the COM port associated with the board.
6. Restart SoulVoice and select the correct port.

If the board is not detected, check whether the required USB drivers are installed.

### Application opens but does not speak

Check that:

- Windows audio output is working.
- A valid Microsoft SAPI voice is installed.
- The system volume is not muted.
- The application has selected an available voice.

---

## ⚙️ Technical Implementation

### FPGA Design Specifications

**Target device:** Artix-7 35T.

| Parameter | Value |
|---|---|
| System clock | 100 MHz |
| UART baud rate | 115200 |
| UART bit period | Approximately 8.68 μs |
| Debounce period | 10 ms |
| Slice LUTs | Approximately 150 |
| Slice registers | Approximately 200 |
| Block RAM | 1 BRAM |

### Java Application Specifications

**Serial configuration**

- Baud rate: 115200
- Data bits: 8
- Stop bits: 1
- Parity: None

**Text-to-speech**

- Engine: Microsoft SAPI 5.4
- Voice: User-selectable

---

## 📁 Project Structure

```text
SoulVoice/
│
├── FPGA/                           # FPGA hardware design
│   ├── SoulVoice.hw/
│   ├── SoulVoice.srcs/
│   │   ├── sources_1/              # Verilog source files
│   │   └── constrs_1/              # Pin constraints
│   └── SoulVoice.xpr               # Vivado project
│
├── Java_App/                       # Java desktop application
│   ├── src/
│   │   └── main/
│   │       ├── java/com/transmitter/
│   │       └── resources/
│   ├── pom.xml
│   ├── runApp.ps1                  # Run from source
│   ├── clearJserialcommCache.ps1   # Clear serial library cache
│   ├── rebuild.ps1                 # Build Windows installer
│   └── rebuild.sh                  # Bash build script
│
├── images/                         # Documentation images
├── README.md
└── LICENSE
```

The `installers/` directory is generated when the Windows installer build script runs. It is not included in a fresh repository checkout.

---

## 👥 Authors and Coordination

### Author

**Tarnita Robert Gabriel**  
📧 tarnita.robert@proton.me

### Project Coordinator

**Prof. Dr. Ing. Cîrlugea Mihaela Cristina**  
Department of Bases of Electronics  
Technical University of Cluj-Napoca, Romania

📧 Mihaela.Cirlugea@bel.utcluj.ro

### Acknowledgments

- AI-assisted message generation and interface design.

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

**Third-party licenses:**

- JavaFX: GPL v2 with Classpath Exception.
- jSerialComm: Apache License 2.0 or LGPL v3.
- Microsoft SAPI: Windows system component.

---

## 📧 Contact

**GitHub Issues:** [SoulVoice Issues](https://github.com/Robikhx/SoulVoice/issues)  
**Repository:** [github.com/Robikhx/SoulVoice](https://github.com/Robikhx/SoulVoice)

---

<p align="center">
  <strong>Built for accessibility. Designed for reliability. ❤️</strong>
</p>