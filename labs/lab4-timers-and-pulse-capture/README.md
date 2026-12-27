# Lab 4 – Timers and Pulse Capture

Pulse generation and measurement with the general purpose timers. Code and terminal outputs: [preliminary-work.pdf](preliminary-work.pdf)

| Folder | Program |
|--------|---------|
| [q1-pulse-generation](q1-pulse-generation) | Generates a pulse train on PF2 with the Timer0A interrupt |
| [q2-pulse-measurement](q2-pulse-measurement) | Captures the edges on PB4 with Timer1A and prints the duty cycle, pulse width and period |
| [q3-continuous-measurement](q3-continuous-measurement) | Measures the pulse width continuously and prints a scaled value |

`preliminary-work-q3.docx` contains the screenshots of Question 3.

Note: the Keil project of `q1-pulse-generation` lists a file named `Pulse_init.c`, which is not in the folder. The program is in `Example1.c` and `Example1 (2).c`, so one of them has to be added to the project instead.
