# Lab 5 – ADC

An analog input is read on PE3 with ADC0 and the result is printed on the terminal. Outputs: [preliminary-work.pdf](preliminary-work.pdf)

| Folder | Program |
|--------|---------|
| [q1-raw-reading](q1-raw-reading) | Prints the raw 12-bit reading |
| [q2-clamped-reading](q2-clamped-reading) | Prints the reading, limited to the upper half of the range |
| [q3-signed-voltage](q3-signed-voltage) | Converts the reading to a voltage between -1.65 V and +1.65 V |
| [q4-systick-sampling](q4-systick-sampling) | Reads the voltage periodically in the SysTick interrupt |
| [q5-threshold-led](q5-threshold-led) | Turns on the LED when the voltage is above 1.64 V |

Note: `q3.c` and `q4.c` include `Init.h`. In these two folders that file is saved as `Init_q3.c` and `Init_q4.c`, so it has to be renamed to `Init.h` before building. The Keil project of `q3-signed-voltage` also lists `q2.c`, which should be replaced with `q3.c`.
