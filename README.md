# Gas Leak Alarm (Arduino)

An Arduino Uno gas-leak detector built as a Circuits 2 course project. An MQ-2 sensor reads the gas concentration, and when it passes a threshold the board sounds a buzzer and lights an LED.

## Hardware
- Arduino Uno R3
- MQ-2 gas sensor module
- Buzzer
- LED with 220 ohm resistor
- Breadboard and jumper wires

## Wiring
- MQ-2 analog output -> A0
- Buzzer -> D8
- LED -> D9

## How it works
The sketch reads A0 on every loop. When the reading passes 500, it turns on the buzzer and the LED.

## Status
Course project, graded 10/10.
