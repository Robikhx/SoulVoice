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
  - [Requirements](#1-requirements)
  - [Install the Dependencies](#2-install-the-dependencies)
  - [Download the Project](#3-download-the-project)
  - [Run the Desktop Application](#4-run-the-desktop-application)
  - [Build the Windows Executable](#5-build-the-windows-executable)
  - [Program the FPGA](#6-program-the-fpga)
  - [Connect and Test](#7-connect-and-test)
- [Troubleshooting](#-troubleshooting)
- [Technical Implementation](#-technical-implementation)
- [Project Structure](#-project-structure)
- [Authors and Coordination](#-authors-and-coordination)
- [License](#-license)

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

The desktop application can be used independently of the FPGA board.

There are two ways to run it:

1. **Run from source:** Recommended for development and testing.
2. **Build a standalone executable:** Creates a Windows application that can be launched without Maven or a separate Java installation.

The instructions below target Windows 10 and Windows 11 (64-bit).

### 1. Requirements

#### Desktop application

| Requirement | Version | Purpose |
|---|---|---|
| Windows | 10 or 11 (64-bit) | Operating system |
| Java JDK | 21 | Compilation and execution |
| Apache Maven | 3.8+ | Build and dependency management |
| Git | Latest stable version | Downloading the project |
| Internet connection | — | Downloading Maven dependencies |

**Important:** Install a full JDK, not just a Java Runtime Environment. The JDK includes the `javac` compiler and `jpackage` packaging tool.

#### FPGA programming (optional)

| Requirement | Purpose |
|---|---|
| Digilent Basys 3 board | Hardware interaction |
| USB Type-A to Micro-B cable | Board connection |
| AMD Xilinx Vivado 2023.x | FPGA programming |

Vivado and the physical FPGA board are not required to run the desktop interface.

### 2. Install the Dependencies

Install the following software before downloading and building the project.

#### 2.1 Install Git

Git is required to download the project repository.

1. Open the [Git for Windows download page](https://git-scm.com/downloads/win).
2. Download the installer.
3. Run the installer and follow the setup wizard.
4. The default installation options are sufficient.
5. Open a new PowerShell window.

Verify the installation:

```powershell
git --version
```

You should see the installed Git version.

#### 2.2 Install Java JDK 21

The project uses Java 21 and requires the JDK for compilation and packaging.

1. Open the [Eclipse Temurin JDK 21 download page](https://adoptium.net/temurin/releases/?version=21).
2. Select the following options:

   - Version: 21 (LTS)
   - Operating System: Windows
   - Architecture: x64
   - Package Type: JDK
   - Installer: MSI

3. Download and run the installer.
4. If the installer offers the options, enable:
   - Add to PATH
   - Set JAVA_HOME
5. Complete the installation.

Verify the installation by opening a new PowerShell window:

```powershell
java -version
javac -version
jpackage --version
```

All three commands should work and report Java 21.

#### 2.3 Install Apache Maven

Maven manages the Java dependencies and builds the application.

1. Open the [official Apache Maven download page](https://maven.apache.org/download.cgi).
2. Download the **Binary zip archive**.
3. Extract the archive to a convenient location, for example:

```text
C:\Program Files\Apache\Maven
```

The extracted directory should contain a `bin` folder with `mvn.cmd`.

4. Add the Maven `bin` directory to the Windows PATH:

```text
C:\Program Files\Apache\Maven\bin
```

To modify PATH:

1. Search Windows for **Edit the system environment variables**.
2. Open **Environment Variables**.
3. Under System variables, select `Path`.
4. Click **Edit**, then **New**.
5. Add the Maven `bin` directory.
6. Confirm all dialogs.

Open a new PowerShell window and verify:

```powershell
mvn -version
```

The output should show Maven 3.8 or newer and Java 21.

#### 2.4 Install Vivado (Optional)

Vivado is only required if you want to program the Basys 3 FPGA.

1. Open the [AMD Vivado download page](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/vivado.html).
2. Download a Vivado version compatible with the project.
3. Install Vivado with Artix-7 device support.
4. Complete the installation.

The desktop application does not require Vivado.

### 3. Download the Project

Open PowerShell and execute:

```powershell
git clone https://github.com/Robikhx/SoulVoice.git
```

Navigate to the repository:

```powershell
cd SoulVoice
```

Then navigate to the Java desktop application:

```powershell
cd Java_App
```

You should now be inside the `Java_App` directory.

### 4. Run the Desktop Application

This method launches SoulVoice directly from its source code.

#### Step 1: Verify the development environment

Execute:

```powershell
java -version
javac -version
mvn -version
```

Make sure Java 21 is being used.

#### Step 2: Run the application

Execute:

```powershell
.\runApp.ps1
```

The script performs the following operations:

1. Clears the jSerialComm cache.
2. Starts Maven.
3. Compiles the application.
4. Launches the JavaFX interface.

The first execution may take longer because Maven needs to download the project dependencies.

**Note:** PowerShell may block scripts depending on your execution policy. If you receive an execution policy error, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then retry:

```powershell
.\runApp.ps1
```

This changes the execution policy only for the current PowerShell session.

### 5. Build the Windows Executable

Use this method when you want to create a standalone application.

#### Step 1: Verify jpackage

Make sure the JDK is installed correctly:

```powershell
jpackage --version
```

If the command is not recognized, check that the JDK `bin` directory is included in PATH.

#### Step 2: Navigate to Java_App

If you are not already there:

```powershell
cd SoulVoice\Java_App
```

#### Step 3: Run the build script

Execute:

```powershell
.\rebuild.ps1
```

The script automatically:

1. Removes the previous packaged application.
2. Compiles the Java source code.
3. Copies the required dependencies.
4. Packages the application using `jpackage`.

#### Step 4: Locate the generated application

After a successful build, the application should be located in:

```text
Java_App/
└── SerialMonitor/
    ├── SerialMonitor.exe
    └── app/
```

#### Step 5: Launch SoulVoice

Execute:

```powershell
.\SerialMonitor\SerialMonitor.exe
```

Alternatively, open the `SerialMonitor` directory in File Explorer and double-click `SerialMonitor.exe`.

The generated application includes its own Java runtime. Therefore, Java and Maven do not need to be installed on computers that only run the packaged application.

### 6. Program the FPGA

This step is only necessary if you want to use the physical Basys 3 controls.

#### Step 1: Open the Vivado project

Launch Vivado and open:

```text
SoulVoice/FPGA/SoulVoice.xpr
```

#### Step 2: Generate the bitstream

In Vivado:

1. Run Synthesis.
2. Run Implementation.
3. Generate Bitstream.

Wait for the process to complete successfully.

#### Step 3: Program the board

1. Connect the Basys 3 to your computer using a USB cable.
2. Open Hardware Manager.
3. Select **Open Target → Auto Connect**.
4. Select **Program Device**.
5. Choose the generated `.bit` file.
6. Start programming.

Wait for the programming operation to complete.

### 7. Connect and Test

Once the FPGA is programmed:

1. Connect the Basys 3 board to your PC.
2. Launch `SerialMonitor.exe` or run the application from source.
3. Select the corresponding COM port.
4. Click **Connect**.
5. Flip the switches and press the physical buttons to select messages.

#### Example test

- Activate switch 8 (General category).
- Press the center button.
- The application should receive and display the corresponding message.
- The text-to-speech engine should speak the message.

You can also test custom text-to-speech through the application's keyboard input without connecting an FPGA.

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
│   ├── rebuild.ps1                 # Build Windows application
│   └── rebuild.sh                  # Bash build script
│
├── images/                         # Documentation images
├── README.md
└── LICENSE
```

The `SerialMonitor/` directory is generated when the Windows packaging script runs. It is not necessarily present in a fresh repository checkout.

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