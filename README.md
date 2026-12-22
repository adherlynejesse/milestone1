# Milestone 1: STM32 LED Blinking

## Description
This project demonstrates basic GPIO configuration and LED control using the STM32F401CCU6 microcontroller.

The program configures GPIO pin PC13 as a general-purpose output pin to control an onboard LED. The LED blinks continuously with a 500 ms ON delay and a 500 ms OFF delay.

## Hardware Used
- STM32F401CCU6 (Black Pill)
- Onboard LED (PC13)
- ST-LINK programmer/debugger

## Programming Language
- C

## Development Tools
- Keil µVision
- STM32F4 CMSIS Device Library

## Expected Output
- LED turns ON for approximately 500 ms.
- LED turns OFF for approximately 500 ms.
- The sequence repeats continuously.

## Learning Outcomes
- Understanding GPIO configuration.
- Learning RCC, MODER, OTYPER, PUPDR and BSRR registers.
- Understanding active-low LED operation.
- Implementing software delay functions.

## Video Demonstration
Watch the project demonstration here:
https://youtu.be/cfqInH3etjc
