# Digital Function Generator

## Overview

The Digital Function Generator is an Arduino-based project designed to generate three different waveforms: sine, square, and triangular waves. It uses an R-2R ladder Digital-to-Analog Converter (DAC) to convert digital signals from the Arduino into analog waveform outputs.

The project provides hands-on experience in waveform generation, digital-to-analog conversion, and microcontroller interfacing.

## Components Used

- Arduino Uno
- R-2R Ladder DAC
- Potentiometer
- Push Buttons (Waveform Selection)
- Resistors
- Connecting Wires
- Oscilloscope

## Working Principle

The Arduino generates digital values corresponding to the selected waveform. These digital outputs are passed through the R-2R ladder DAC, which converts them into analog voltage signals.

Three push buttons are used to select the desired waveform:

- **Sine Wave:** Generates a sinusoidal waveform using digitally calculated values.
- **Square Wave:** Generates a waveform by switching between two voltage levels.
- **Triangular Wave:** Generates a linearly increasing and decreasing waveform.

A potentiometer is used to adjust the frequency of the generated waveform. The output signals can be observed using an oscilloscope.

## Features

- Generation of sine, square, and triangular waveforms.
- Push-button-based waveform selection.
- Potentiometer-based frequency adjustment.
- Digital-to-analog conversion using an R-2R ladder DAC.

## Technologies and Concepts

- Arduino Programming
- Embedded C/C++
- Digital-to-Analog Conversion
- R-2R Ladder Network
- Signal Generation
- Microcontroller Interfacing

## Learning Outcomes

- Understanding the working of DAC circuits.
- Implementing waveform generation using Arduino.
- Exploring digital and analog signal concepts.
- Gaining practical experience with oscilloscope measurements.

## Project Outcome

Successfully developed a basic digital function generator capable of producing three different waveforms, combining microcontroller programming with analog circuit interfacing.
