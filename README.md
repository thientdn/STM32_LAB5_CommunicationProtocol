\# Lab 5 – UART Communication and ADC



\## Overview



This project implements UART-based communication between an STM32 microcontroller and a terminal application. The system uses finite state machines (FSMs) to parse incoming commands, perform ADC conversion, transmit data, and handle acknowledgment and retransmission.



The project is developed using STM32CubeIDE and STM32 HAL.



\## Features



\- UART command parsing using a finite state machine.

\- ADC conversion triggered by a valid command.

\- ADC data transmission through UART.

\- Acknowledgment handling.

\- Automatic packet retransmission when an acknowledgment is not received within the timeout period.



\## Command Protocol



The command parser recognizes the following commands:



| Command | Description |

|---|---|

| `!RST#` | Request an ADC conversion and data transmission |

| `!OK#` | Acknowledge the received data packet |



After receiving `!RST#`, the STM32 performs an ADC conversion and sends the result using the following format:



```text

!ADC=value#

```



The terminal should send `!OK#` to acknowledge the transmitted packet.



If the acknowledgment is not received within 3000 ms, the STM32 retransmits the previously transmitted packet.



\## Finite State Machines



\### Command Parser FSM



The command parser processes incoming UART data one character at a time.



It recognizes the `!RST#` and `!OK#` commands. Invalid characters cause the parser to return to the `NORMAL` state.



\### UART Communication FSM



The UART communication FSM manages the communication process through the following states:



\- `IDLE`

\- `READ\_ADC`

\- `SEND\_DATA`

\- `WAIT\_ACK`

\- `RETRANSMIT`



The FSM performs ADC conversion, transmits the data packet, waits for acknowledgment, and retransmits the previous packet when the acknowledgment timeout is reached.



\## Project Configuration



The project uses STM32CubeMX configuration and STM32 HAL drivers.



The UART and ADC peripherals should be configured according to the project's `.ioc` file and the target STM32 board.



\## How to Build and Run



1\. Open the project in STM32CubeIDE.

2\. Open the `.ioc` file and verify the peripheral configuration.

3\. Build the project.

4\. Connect the STM32 board to the computer.

5\. Open a serial terminal and configure it to match the UART settings in the project.

6\. Send the `!RST#` command.

7\. Observe the ADC data packet received from the STM32.

8\. Send `!OK#` to acknowledge the packet.



\## Author - Cao Thiên



