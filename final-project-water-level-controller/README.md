# Term Project – Water Level Controller

A control system that keeps the water level of a container inside a range with two pumps, on the TM4C123G LaunchPad. Project text: [project-description.pdf](project-description.pdf)

## How it works

1. The water level sensor is sampled with ADC0, and 256 samples are averaged.
2. The target level is read from a potentiometer with ADC1.
3. The measured level is compared with the target ± 3:

| Level | LED | Pump |
|-------|-----|------|
| Below the range | Red | Pump on PB5 |
| In the range | Green | Off |
| Above the range | Blue | Pump on PB4 |

4. The target and the measured level are shown on the Nokia 5110 LCD.

Sampling and the LCD update are done in the SysTick interrupt, and the pumps are driven in the Timer0A interrupt.

## Hardware

- TM4C123G LaunchPad
- Analog water level sensor
- Potentiometer
- Nokia 5110 LCD
- Two water pumps driven with transistors

| Signal | Pin |
|--------|-----|
| Water level sensor | PE3 (ADC0) |
| Potentiometer | PE2 (ADC1) |
| Pumps | PB4, PB5 |
| LCD clock, CE, DIN, DC, RST | PA2, PA3, PA5, PA6, PA7 |
| RGB LED | On-board LED on port F |

## Source code

The Keil project is [firmware/project.uvprojx](firmware/project.uvprojx).

| File | Content |
|------|---------|
| `main.c` | Main loop and interrupt handlers |
| `Init.h` | ADC, SysTick, GPIO and timer initialization, averaging, LED and pump decision |
| `init_lcd.s`, `init_screen.s` | SPI (SSI0) and LCD initialization, fixed texts |
| `print.s`, `cursor_settings.s` | Writing numbers to the LCD |
| `delay100.s` | Delay subroutine |
| `test_main.s` | Assembly test program for the LCD, not part of the project build |

The LCD part is written completely in assembly, as required by the project.

`submission.zip` is the archive of the project folder.
