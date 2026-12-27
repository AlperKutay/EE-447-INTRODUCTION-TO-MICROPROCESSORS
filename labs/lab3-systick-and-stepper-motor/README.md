# Lab 3 – SysTick and Stepper Motor

A stepper motor is connected to PB0–PB3 through a driver board. The SysTick interrupt advances the motor by one step, so its reload value sets the speed. The connections are shown in [preliminary-work.pdf](preliminary-work.pdf).

| Folder | Program |
|--------|---------|
| [example1-systick-toggle](example1-systick-toggle) | Toggles PC5 in the SysTick interrupt (assembly) |
| [example2-stepper-motor](example2-stepper-motor) | Drives the stepper motor (C) |
| [q1-constant-speed](q1-constant-speed) | Turns the motor at a constant speed |
| [q2-button-control](q2-button-control) | Moves the motor with two push buttons |
| [q5-speed-control](q5-speed-control) | Changes the direction and the speed with the push buttons |

Note: `q5.c` contains a typing error (`=<` instead of `<=`), so it does not compile as it is.
