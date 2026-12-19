# Drone Flight Controller

This is a **Drone** project with a custom flight controller and custom firmware that hopefully in the future uses **computer vision** for flight.  

This is an **ongoing project**, and the flight controller is still in development. A prototype flight controller can be seen in the photo on the bottom. A more refined PCB implementation of this flight controller is in the works, named **'Atlas Flight Controller'**. This board uses the rp2350A microcontroller from Raspberry Pi, micro-usb power and data, ICM-42688-P IMU chip (6-axis), BMP384 barometer, 16MB flash memory (W25Q128JVS), an automatic power switching circuit for use with both external power and micro-usb power. This board will be powered by 12v input (from PDB) during flight which has voltage regulators for smooth and stable power delivery. 

## Flight Controller
**11/11/26 Update**:
-I've been overhauling the FC design, mainly the power circuit and IMU choice. Instead of the ICM-20948, I've swapped it for the ICM-42688-P (due to its 24 MHz SPI capabilities). Another big change is the board can accept a standard 12v input now instead of 5v. Due to this I needed to add a buck converter for the initial 12v to 5v conversion. Beyond this I replaced the PMOS switching to a diode-OR IC, since the PMOS had a chance of back feeding. Plus diode-OR is the safer bet in terms of power source switching. This way the the status of the power source can be red from GPIO1 now. See updated schematics below,
<p align='center'>
  <img width="1246" height="860" alt="image" src="https://github.com/user-attachments/assets/d9275311-3de6-4e06-878c-6dc8b3d2515a" />
  <img width="1587" height="970" alt="image" src="https://github.com/user-attachments/assets/8bd43058-3447-4d46-9945-669e33a1ca57" />
  <img width="977" height="865" alt="image" src="https://github.com/user-attachments/assets/370a04c9-75e5-49e8-86e5-e4f9f0cea778" />
</p>
- Software:
  - Connects to the IMU and adjusts motor speed for flight stability
  - Goal: implement PID control (a feedback control system that continuously adjusts an output to reach a target value)  
  - Runs the main motor-control software  
  - Includes a custom transmitter/receiver interface program

- ATLAS Flight Controller v0.6 (OLD VERSION, new one soon):

<p align='center'>
  <img width="882" height="824" alt="image" src="https://github.com/user-attachments/assets/ea34e43a-18b0-4ca0-bc92-d3d873dd16b6" />
</p>

This board uses the **RP2350A** microcontroller from Raspberry Pi, micro-usb power and data, **ICM-42688-P IMU** chip (6-axis), BPM 384 barometer sensor, 16MB flash memory (W25Q128JVS), an automatic power switching circuit for use with both external power and micro-usb power. This board will be powered by 12v input (from PDB) during flight which has voltage regulators for smooth and stable power delivery. This board is still in development and has not been tested yet. The current design sports a **4-layer** design, with the top and bottom for routing, second layer for GND copper pour, and the third layer for a 3.3v copper pour.

## Dual Power Supply PCB

(OLD power design idea, dual power supply PCB no longer needed because of the integrated 12v to 5v conversion. However I'm keeping this in incase anyone is interested in making one. Although I'd recommend using a buck converter for the initial 12v to 5v, then voltage regulation there after.)

<p align='center'>
  <img width="662" height="417" alt="image" src="https://github.com/user-attachments/assets/f2267e4d-806f-4f32-a5cb-de38a164c665" />
</p>

- Provides regulated power for sensors and radio receiver
- Uses **PDB 12V pins** as input
- Includes both **5V and 3.3V outputs** for versatility
  - After testing the manufactured power supply, it works as expected. 12v goes into the input side, can turn each channel on or off using the blue switches.
  - 5v and 3.3v are extremely accurate and stable.
  - Minimal heat produced.
- **KiCad files included** for open access  
- **Gerber, BOM, and Pick-and-Place files** included for quick ordering

## Drone Frame

- Modified STL files sourced online and optimized for **3D printing in PLA**  
- All screw holes intended for **M3 screws** (not pre-threaded — use nuts)  
- Due to 3D-printer tolerances, some holes may require **M2 screws with nut and lock washer**  
- Ensure all screws are tightened **as much as possible** to avoid structural weakness  

## How to Use

*This repo is best used as a guide for building your own custom autonomous drone, as the implementation is specific to the materials used.*

-Materials: 3D printer, PLA filament, 4 BLDC motors (I'm using 920kv DJI), 3S lipo, 4 ESC's, 1 PDB (power distribution board), radio ELRS controller, radio ELRS to PWM receiver, Raspberry Pi 5, Raspberry Pi Pico, IMU board
- Upload all files in the **Flight Controller** folder to a **Raspberry Pi Pico** running the latest Micropython  
- Follow the GPIO mappings in `esc_control.py` and `controller_input.py`, or adjust as needed  
- Ensure BLDC motors adjacent to each other rotate in **opposite directions**
- Optional: order dual channel power distribution board for smooth and effecient power
- *Flight Computer instructions are still in progress*

My progress so far:


![drone](https://github.com/user-attachments/assets/f177758e-e5d2-44e2-8123-dc4d9e2fefe5)


*This is a work in progress*


MIT License
