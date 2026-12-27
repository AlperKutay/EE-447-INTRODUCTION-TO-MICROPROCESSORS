# EE447 – Introduction to Microprocessors

Laboratory work and term project from the EE447 Introduction to Microprocessors course at METU Electrical and Electronics Engineering (Fall 2022). The programs are written in ARM assembly and C for the **TM4C123G LaunchPad** (ARM Cortex-M4) with Keil µVision.

## Term project

**[Water level controller](final-project-water-level-controller)** – measures the water level with an analog sensor, keeps it in a range set by a potentiometer using two pumps, and shows the values on a Nokia 5110 LCD.

## Labs

| Lab | Topics |
|-----|--------|
| [Lab 0 – Assembly basics](labs/lab0-assembly-basics) | Thumb-2 instructions, loops, memory access, debugging |
| [Lab 1 – Number conversion and UART](labs/lab1-number-conversion-and-uart) | Subroutines, number conversion, terminal input and output |
| [Lab 2 – GPIO and keypad](labs/lab2-gpio-and-keypad) | Software delay, buttons and LEDs, 4x4 keypad scanning, debouncing |
| [Lab 3 – SysTick and stepper motor](labs/lab3-systick-and-stepper-motor) | SysTick interrupt, stepper motor driving |
| [Lab 4 – Timers and pulse capture](labs/lab4-timers-and-pulse-capture) | General purpose timers, pulse generation, edge capture |
| [Lab 5 – ADC](labs/lab5-adc) | Analog reading, conversion to voltage, periodic sampling |

## Repository layout

```
final-project-water-level-controller/   Term project
labs/                                   Lab 0 to Lab 5, one folder per question
extras/                                 Small projects outside the labs
docs/datasheets/                        Datasheets and user manuals
docs/course-supplementary-codes/        Assembly helper files given in the course
```

## Opening the projects

Each question has its own Keil µVision project. Open the `.uvprojx` file, build it and load it to the board. The programs that use the terminal communicate over the serial port of the board at 9600 baud.

`InChar.s`, `OutChar.s`, `OutStr.s` and `Startup.s` in the project folders are the helper files given in the course.
