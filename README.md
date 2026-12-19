# Rain Detection System (STM32 + Proteus)

An automatic roof controller simulated in Proteus. When the rain sensor gets wet, the STM32 shows "ROOF CLOSING" on an LCD and switches on the roof motor. When it dries, the motor stops.

Made with Proteus, Keil µVision and STM32CubeMX for the STM32F103C6.

<table>
  <tr>
    <td width="50%" align="center"><img src="images/rain.png" width="100%" alt="Rain detected: roof closing"><br><sub>Rain detected: roof closing</sub></td>
    <td width="50%" align="center"><img src="images/dry.png" width="100%" alt="No rain: roof open"><br><sub>No rain: roof open</sub></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    S[Rain sensor<br>HL-83 + module] -- OUT --> A[PA2<br>input]
    A --> M[STM32F103C6]
    M -- PA1 --> R[Motor / roof LED]
    M -- PB10-PB15 --> L[16x2 LCD]
```

The firmware reads PA2 in a loop. If it is high, rain is detected: PA1 goes low to start the motor and the LCD shows `RAIN DETECTED: Y` and `ROOF CLOSING: Y`. If it is low, PA1 goes high and the LCD shows `N` for both.

| Pin          | Connected to                         |
| ------------ | ------------------------------------ |
| PA1          | Motor and indicator LED (active low) |
| PA2          | Rain sensor OUT                      |
| PB10, PB11   | LCD RS, E                            |
| PB12 to PB15 | LCD D4 to D7                         |

## Requirements

- [Proteus](https://www.labcenter.com/) 9 or newer (the project was saved with Proteus 9)
- [Keil µVision](https://www.keil.com/) only if you want to rebuild the firmware. The compiled `.hex` is already included.

## Install the rain sensor library

Proteus has no rain sensor, so the project uses a third-party model from [The Engineering Projects](https://www.theengineeringprojects.com/). Its files are in `proteus-libraries/`.

1. Close Proteus.
2. Copy **all three files** from `proteus-libraries/` (`RainSensorsTEP.LIB`, `.IDX` and `.HEX`) into the Proteus library folder. It is usually:
   ```
   C:\ProgramData\Labcenter Electronics\Proteus 9 Professional\Library
   ```
   `ProgramData` is hidden in File Explorer, type the path in the address bar. Your folder name may differ by version, and you need administrator permission to copy there.
3. Start Proteus again.
4. **Set the sensor's program file.** Open the project, double-click the rain sensor, click the folder icon next to "Program File" and select `RainSensorsTEP.HEX`. Choose the copy you placed in the Proteus library folder, or the one in this project's `proteus-libraries` folder.

## Run the simulation

1. Open `RainDetectionSensor.pdsprj`.
2. Press **Play**. The firmware is loaded from `MDK-ARM/RainDetectionSensor/RainDetectionSensor.hex`.
3. Click the small test pin next to the sensor to switch between rain (1) and dry (0).

If the sensor is missing, the library files are not installed. If the sensor does nothing, its Program File is not set (see step 4 above). If the microcontroller shows a program error, check that the `.hex` path is still correct.

## Rebuild the firmware

Open `MDK-ARM/RainDetectionSensor.uvprojx` in Keil and press **F7**. To regenerate the project, use `RainDetectionSensor.ioc` in STM32CubeMX.

## Project structure

```
Core/                       Application code (main.c)
Drivers/                    STM32 HAL and CMSIS
MDK-ARM/                    Keil project, LCD driver and compiled .hex
proteus-libraries/          Rain sensor model for Proteus
images/                     Simulation screenshots
RainDetectionSensor.pdsprj  Proteus project
RainDetectionSensor.ioc     STM32CubeMX configuration
```

## Credits

The rain sensor model comes from The Engineering Projects. The LCD driver is `lcd_txt.c`.
