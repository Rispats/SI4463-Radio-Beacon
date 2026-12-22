# GPS-Enabled RF Beacon

A GPS-enabled RF beacon system for transmitting and receiving real-time GPS coordinates (date, time, latitude, longitude) over user-customizable frequency bands (142-1050 MHz) in addition to replicating traditional RF beacon functionality of transmitting periodic bursts of continuous waves (tones).

All the RF parameters such as frequency, modulation scheme, datarate, deviation etc., of the SI4463 module can be tuned via the WDS software by Silicon Labs.

Designed using Arduino/ESP32 microcontrollers, GNSS module, and the SI4463 RF transceiver, the system supports multiple transmitters with unique IDs, checksum validation, and real-time monitoring via a C-based command-line interface.

---


## *FEATURES* 
- Real-time GPS data (NMEA strings) acquisition using the EVE GNSS L89.
- Wireless transmission via SI4463 RF transceiver (162 MHz, 433 MHz and 868 MHz; all were tested using 2GFSK, 2FSK and OOK).
- Continuous Wave (160.725 MHz) transmission for traditional beacon functionality (Detectable via dedicated receivers such as the DF500N). 
- Multi-transmitter operation with unique IDs (TX_A1, TX_A2, …).
- Easily scalable since adding (and removing too) new transmitters is a simple process. 
- Packet robustness and integrity ensured through start/stop bits and checksum validation.
- Simple C program UI for live data monitoring & filtering.



## *COMPONENTS USED*
- **Arduino Nano ESP32-S3** → Transmitter MCU.
- **ESP32-C3-M1** → Receiver MCU.
- **EVE GNSS L89** → GPS Module.
- **GNice RF4463PRO-868** → Sub-GHz Transceiver.
- A generic copper wire as antenna (Coiled ~2.2 cm / Extended ~25 cm).
<p align = "center">
<img width="250" height="250" alt="Screenshot from 2025-09-16 21-53-05" src="https://github.com/user-attachments/assets/00c07dfb-4116-4019-940d-fc2f95081034"/>
</p>

## *PIN CONNECTIONS*
### 1) Arduino Nano ESP32-S3 to SI4463:
Arduino Nano ESP32-S3 | SI4463
:---: | :------:
3.3V | Vcc
Gnd | Gnd
D7 | SDN
D10 | nSEL
D13 | SCLK
D12 | SDO
D11 | SDI

### 2) Arduino Nano ESP32-S3 to EVE GNSS L89:
Arduino Nano ESP32-S3 | EVE GNSS L89
:---: | :------:
3.3V | 3.3V
Gnd | Gnd
D4 | RX
D3 | TX


### 3) ESP32-C3-M1 to SI4463:
ESP32-C3-M1  | SI4463
:---: | :------:
3.3V | Vcc
Gnd | Gnd
GPIO7 | SDN
GPIO10 | nSEL
GPIO4 | SCLK
GPIO5 | SDO
GPIO6 | SDI

## *SYSTEM DESIGN*
### 1) Transmitter:
- Acquires GPS data in the form of NMEA strings and sends it to the microcontroller.
- The TinyGPS++ library (in MCU firmware) then parses these NMEA strings and extracts the date, time, lat and long values.
- A string containing this GPS data, start/stop bit and the transmitter ID is then constructed.
- Format of the final string that is to be transmitted looks like:
```
$TX_XX,DD/MM/YYYY,HH:MM:SS,LAT,LONG*[CS]
```
- Transmits this string over RF using SPI-configured SI4463.
  
### 2) Receiver:
- Continuously listens for packets.
- Upon receiving packet; checks for Start/Stop bits, validates data with checksum & discards corrupted/invalid strings.
- Only VALID strings are relayed to the serial port which will be read by the C program for display.
- Provides real-time monitoring via the C program on the terminal window.
- Each transmitter ID is allotted its own dedicated space to display only the latest data that has arrived.
- Format of the received signal looks like:
```
&TX_XX,DD/MM/YYYY,HH:MM:SS,LAT,LONG*[calc_cs|recv_cs][STATUS: status]

// Status is either VALID or INVALID
```

### 3) C Program:
- When executed, it reads the VALID strings relayed to the serial port, parses them to extract transmitter ID, date, time, latitude and longitude.
- Allots each transmitter ID and the data associated with it some space on the terminal window in a table like format.
- This table is updated for each transmitter ID as the latest values arrive.
- All transmitters are displayed by default when no argument is passed while executing the C program. If the user wants only specific transmitter to show up on the screen he can do so by passing The transmitter IDs as arguments while executing the program, such as:
  
```
./a.out TX_A1 TX_A3

// This will only show transmitter A1 and A3 on the terminal screen
```

<p align="center">
<img width="800" height="500" alt="Screenshot from 2025-09-17 21-53-54" src="https://github.com/user-attachments/assets/a786933e-c164-491d-9a76-c8ab44eb8e8e"/>
</p>

## *WORK FLOW*
- GPS locks onto sufficient number of satellites and outputs NMEA strings.
- TinyGPS++ parses NMEA data to extract date, time, latitude, and longitude.
- Transmitter forms a packet with Tx ID, date, time, latitude, and longitude.
- Start/stop bytes are added, checksum is calculated, and the packet is transmitted.
- Receiver detects incoming packets, checks framing, and verifies checksum.
- Invalid packets are discarded, valid packets are processed.
- A C program extracts Tx ID, date, time, latitude, and longitude from valid packets.
- Data is displayed in a clean table like manner with dedicated space for each transmitter.
- Program supports filtering to show data from selected transmitters only.


## *RESULTS*

Range measured at maximum power. All bars use the same scale.

### 162 MHz:

| Modulation | Antenna | Range |
| :--- | :--- | :--- |
| **OOK** | Coiled | $\color{red}\rule{2px}{10px}$ 2 m |
| | Extended | $\color{blue}\rule{7px}{10px}$ 10 m |
| **2FSK** | Coiled | $\color{red}\rule{3px}{10px}$ 4 m |
| | Extended | $\color{blue}\rule{83px}{10px}$ 120 m |
| **2GFSK** | Coiled | $\color{red}\rule{4px}{10px}$ 6 m |
| | Extended | $\color{blue}\rule{28px}{10px}$ 40 m |

### 433 MHz:

| Modulation | Antenna | Range |
| :--- | :--- | :--- |
| **OOK** | Coiled | $\color{red}\rule{41px}{10px}$ 60 m |
| | Extended | $\color{blue}\rule{131px}{10px}$ 190 m |
| **2FSK** | Coiled | $\color{red}\rule{117px}{10px}$ 170 m |
| | Extended | $\color{blue}\rule{138px}{10px}$ 200 m |
| **2GFSK** | Coiled | $\color{red}\rule{103px}{10px}$ 150 m |
| | Extended | $\color{blue}\rule{159px}{10px}$ 230 m |

### 868 MHz:

| Modulation | Antenna | Range |
| :--- | :--- | :--- |
| **OOK** | Coiled | $\color{red}\rule{97px}{10px}$ 140 m |
| | Extended | $\color{blue}\rule{200px}{10px}$ 290 m |
| **2FSK** | Coiled | $\color{red}\rule{117px}{10px}$ 170 m |
| | Extended | $\color{blue}\rule{186px}{10px}$ 270 m |
| **2GFSK** | Coiled | $\color{red}\rule{103px}{10px}$ 150 m |
| | Extended | $\color{blue}\rule{186px}{10px}$ 270 m |

### **OVERALL COMBINED RESULT:**

| Modulation | Setup | Range |
| :--- | :--- | :--- |
| **OOK** | 162 MHz Coiled | $\color{blue}\rule{2px}{10px}$ 2 m |
|  | 162 MHz Extended | $\color{orange}\rule{7px}{10px}$ 10 m |
|  | 433 MHz Coiled | $\color{green}\rule{41px}{10px}$ 60 m |
|  | 433 MHz Extended | $\color{red}\rule{131px}{10px}$ 190 m |
|  | 868 MHz Coiled | $\color{purple}\rule{97px}{10px}$ 140 m |
|  | 868 MHz Extended | $\color{brown}\rule{200px}{10px}$ 290 m |
| **2FSK** | 162 MHz Coiled | $\color{blue}\rule{3px}{10px}$ 4 m |
|  | 162 MHz Extended | $\color{orange}\rule{83px}{10px}$ 120 m |
|  | 433 MHz Coiled | $\color{green}\rule{117px}{10px}$ 170 m |
|  | 433 MHz Extended | $\color{red}\rule{138px}{10px}$ 200 m |
|  | 868 MHz Coiled | $\color{purple}\rule{117px}{10px}$ 170 m |
|  | 868 MHz Extended | $\color{brown}\rule{186px}{10px}$ 270 m |
| **2GFSK** | 162 MHz Coiled | $\color{blue}\rule{4px}{10px}$ 6 m |
|  | 162 MHz Extended | $\color{orange}\rule{28px}{10px}$ 40 m |
|  | 433 MHz Coiled | $\color{green}\rule{103px}{10px}$ 150 m |
|  | 433 MHz Extended | $\color{red}\rule{159px}{10px}$ 230 m |
|  | 868 MHz Coiled | $\color{purple}\rule{103px}{10px}$ 150 m |
|  | 868 MHz Extended | $\color{brown}\rule{186px}{10px}$ 270 m |

## *REFERENCES*
[Arduino Nano ESP32-S3 Data sheet](https://docs.arduino.cc/resources/datasheets/ABX00083-datasheet.pdf)

[Espressif Systems, ESP32-C3 Series Datasheet](https://documentation.espressif.com/esp32-c3_datasheet_en.html)

[Quectel Wireless Solutions, L89 GNSS Module Data Sheet](https://evelta.com/content/datasheets/027-L89.pdf) and [L89 GNSS Protocol Specification](https://evelta.com/content/datasheets/L89-AT-command-manual.pdf)

[Silicon Labs, Si446x Data Sheet](https://www.silabs.com/documents/public/data-sheets/Si4463-61-60-C.pdf)

[Silicon Labs, Wireless Development Suite General Description](https://www.silabs.com/documents/public/application-notes/AN796.pdf)

[G-Nice RF4463PRO-868 (RF Transceiver)](https://www.nicerf.com/fsk-front-end-module/868mhz-rf-module-rf4463pro.html)

[Mikal Hart, TinyGPS++: Arduino Library for Parsing NMEA Sentences](https://github.com/mikalhart/TinyGPSPlus)

[Direction Finder DF-500N MetOcean Telematics](https://metocean.com/wp-content/uploads/2017/09/DF-500N-1.pdf)

[Circuit Basics, Basics of the SPI Communication Protocol](https://www.circuitbasics.com/basics-of-the-spi-communication-protocol/)

[Circuit Basics, Basics of UART Communication](https://www.circuitbasics.com/basics-uart-communication/)

[Antenna Theory (for general RF and Antenna concepts)](https://www.antenna-theory.com/antennas/main.php)

### NOTE: 
All the radio config files are for maximum transmitter power (20 dBm) and data rate of 9.6 kbps.
