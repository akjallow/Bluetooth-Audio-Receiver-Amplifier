# Bluetooth-Audio-Receiver-Amplifier
A compact audio board that receives wireless audio via a 2.4 GHz Bluetooth interface and drives a speaker using an integrated DAC and Class-D amplifier.
# Overview
The board is built around the [STM32WB55CEU6](https://www.digikey.in/en/products/detail/stmicroelectronics/STM32WB55CEU6/9919555) RF-capable microcontroller, which integrates a 2.4 GHz Bluetooth radio and an ARM Cortex-M4 core for audio processing.

An audio signal received via the onboard 2.4 GHz inverted-F Bluetooth antenna is handled by the STM32 MCU, where it is filtered and digitally processed. The processed digital audio stream is then converted into an analog signal using a high-resolution 32-bit DAC.

The analog output is fed into a high-efficiency Class-D amplifier,the amplified output passes through an LC low-pass filter to remove high-frequency noise  before driving the speaker.
# TOP VIEW
<img width="2160" height="1515" alt="TOP VIEW" src="https://github.com/user-attachments/assets/90a6067c-1583-43ef-8a3c-fe849d1bd43f" />

# BOTTOM VIEW
<img width="2160" height="1515" alt="BOTTOM VIEW" src="https://github.com/user-attachments/assets/932f332e-e35a-4ed3-8b23-f04a5b894d5a" />

# Stack Up
    1-SIGNAL / 2-GND / 3-GND / 4-SIGNAL
