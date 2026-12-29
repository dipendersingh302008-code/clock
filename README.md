
# 74 LOGIC CLOCK

### Custom Digital Clock Using 74-Series Logic ICs

The 74 Logic Clock is a custom digital clock PCB designed using 74-series logic ICs without a microcontroller.

The project uses a crystal oscillator, frequency divider, logic gates, and BCD-to-seven-segment display drivers. It features six seven-segment LED displays, three push buttons, four indicator LEDs, and a Mini USB-B power interface.

The aim of this project is to explore digital electronics, logic circuits, clock signal generation, and custom PCB development.

## Demo Link

▶️ [View Interactive PCB Design on EasyEDA](https://easyeda.com/editor#project_id=2245ad0860bd40c6959d35ac17990fb2)

## Lapse Link

▶️ [Development Timelapse](https://lapse.hackclub.com/timelapse/CYgvBPX0NKYC)

## Project

### 3D PCB Representation

![74 Logic Clock 3D PCB](image/3d.png)

### PCB Layout

![74 Logic Clock PCB Layout](image/layout.png)

### Circuit Schematic

![74 Logic Clock Schematic](image/semathic.png)

## Repository Structure

| Folder/File | Description |
|---|---|
| Source File/ | Editable EasyEDA design and SVG file |
| Gerber File/ | PCB manufacturing files |
| OBJ File/ | 3D PCB model |
| BOM File/ | Bill of Materials |
| Pick And Place File/ | Component placement data |
| image/ | Project images |
| README.md | Project documentation |

## Bill of Materials (BOM)

The following table contains the components used in the project.

| Component | Designator | Quantity | Unit Price (USD) |
|---|---|---:|---:|
| 100nF | C1-C10 | 10 | $0.010 |
| JML06-1-5P | C20 | 1 | TBD |
| 12pF | C21 | 1 | $0.009 |
| Seven-segment LED display | DIS1-DIS6 | 6 | TBD |
| nSMD050 | F1 | 1 | $0.043 |
| E6C1206YG | LED1-LED4 | 4 | $0.023 |
| 470Ω | R1-R46, R49-R53 | 51 | $0.002 |
| 15MΩ | R47 | 1 | $0.004 |
| 330kΩ | R48 | 1 | $0.002 |
| K9-1267H | SW1-SW3 | 3 | $0.148 |
| Test Point | TP1 | 1 | TBD |
| 74HCT4060D | U1 | 1 | TBD |
| SN74LS47NS | U5-U10 | 6 | $3.806 |
| 74AC32PC | U11-U16 | 6 | TBD |
| Mini USB-B | USB1 | 1 | $0.101 |
| CXAF-019200-2-AL-00 | X1 | 1 | $0.431 |
| SN74LVC1G00DBVR | U2-U4 | 3 | $0.044 |

**Component Subtotal: $24.296 USD**

## How to Build Physically

### 1. Download the Project

Download the repository as a ZIP file and extract its contents.

### 2. Load the Design

Open [EasyEDA](https://easyeda.com/) in your browser.

Import the editable design file from the Source File folder.

Review the circuit schematic and PCB layout.

### 3. Manufacture PCB

Upload the Gerber files from the Gerber File folder to a PCB manufacturer.

Review the manufacturing specifications and place your order.

## Project Status

Current Deliverables:

- Circuit Schematic
- PCB Layout
- 3D PCB Model
- Editable EasyEDA Source File
- Bill of Materials
- Gerber Files
- Pick and Place File


**Design Date:** December 2026
