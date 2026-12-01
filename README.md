
# Automatic Sensor-Based LED Control System Using STM32

## Aim
To interface a digital sensor with an STM32 microcontroller and automatically control an LED according to the digital output received from the sensor.

## Apparatus Required

| S. No. | Component | Quantity |
|---|---|---|
| 1 | STM32 Development Board | 1 |
| 2 | Digital Sensor / Push Button | 1 |
| 3 | LED | 1 |
| 4 | 220–330 Ω Resistor | 1 |
| 5 | Breadboard | 1 |
| 6 | Jumper Wires | As required |
| 7 | USB Cable | 1 |

## Theory

An STM32 microcontroller is a 32-bit ARM-based microcontroller used in embedded systems. GPIO (General Purpose Input/Output) pins allow the microcontroller to communicate with external devices such as sensors, LEDs and switches.

In this experiment, a digital sensor provides a HIGH or LOW signal to the STM32. The microcontroller reads the sensor output and controls the LED based on the programmed condition.

- **HIGH input:** LED turns ON.
- **LOW input:** LED turns OFF.

## Pin Configuration

| Component | STM32 Pin |
|---|---|
| Sensor Digital Output | PA0 |
| LED Output | PA5 |
| Sensor VCC | 3.3V |
| Sensor GND | GND |

## Algorithm

1. Start the program.
2. Initialize the STM32 microcontroller.
3. Configure PA0 as a GPIO input.
4. Configure PA5 as a GPIO output.
5. Read the digital sensor output continuously.
6. Check whether the sensor output is HIGH or LOW.
7. If the sensor output is HIGH, turn ON the LED.
8. If the sensor output is LOW, turn OFF the LED.
9. Repeat the process continuously.

## Program

```c
#include "main.h"

int main(void)
{
    GPIO_PinState sensorState;

    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();

    while (1)
    {
        sensorState = HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0);

        if (sensorState == GPIO_PIN_SET)
        {
            HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
        }
        else
        {
            HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
        }
    }
}
```

## CIRCUIT DIAGRAM
<img width="1351" height="947" alt="Screenshot 2026-10-28 104906" src="https://github.com/user-attachments/assets/3cc916f2-eb06-4b9c-84da-b1e9be016f7c" />



## Working Principle

1. The digital sensor detects the required condition.
2. The sensor sends a digital signal to GPIO pin PA0.
3. The STM32 reads the sensor output.
4. When PA0 is HIGH, the LED connected to PA5 turns ON.
5. When PA0 is LOW, the LED turns OFF.

## Result

The digital sensor-based LED control system was implemented using the STM32 microcontroller. The LED connected to PA5 turns ON when the sensor input at PA0 is HIGH and turns OFF when the sensor input is LOW.

## Applications

- Automatic lighting systems
- Smart home automation
- Motion detection systems
- Sensor-based control applications
- Embedded system applications

## Technologies Used

- STM32 Microcontroller
- Embedded C
- STM32CubeIDE
- STM32 HAL Library
- GPIO Interfacing
