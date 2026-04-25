# L476-HW1-7SegmentDisplay

## Overview

This project uses an STM32 microcontroller and TIM2 timer interrupt to control a 7-segment display connected to GPIOB.

The display counts in hexadecimal format:

0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → a → b → c → d → e → F → repeat

The displayed value updates automatically every 1 second.

---

## Features

* TIM2 timer interrupt
* 7-segment LED control
* Hexadecimal counting (0 to F)
* Automatic repeat loop
* Non-blocking embedded design

---

## Required Header File

```c
#include <stdint.h>
```

Used for:

```c
uint16_t
```

### Unused Header

```c
#include <stdlib.h>
```

This file is not needed because the project does not use:

* malloc()
* free()
* atoi()
* rand()
* abs()

---

## Main Code

```c
#include <stdint.h>

uint16_t LEDS[] = {
    0x003F, //0
    0x0006, //1
    0x005B, //2
    0x004F, //3
    0x0066, //4
    0x006D, //5
    0x007D, //6
    0x0027, //7
    0x007F, //8
    0x0067, //9
    0x005F, //a
    0x007C, //b
    0x0058, //c
    0x005E, //d
    0x007B, //e
    0x0071  //F
};

volatile int Count = 0;

void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    Count++;

    if (Count == 16)
        Count = 0;
}

int main(void)
{
    HAL_Init();
    MX_GPIO_Init();
    MX_TIM2_Init();

    HAL_TIM_Base_Start_IT(&htim2);

    while (1)
    {
        GPIOB->ODR = LEDS[Count];
    }
}
```

---

## Timer Configuration

```c
htim2.Instance = TIM2;
htim2.Init.Prescaler = 39999;
htim2.Init.CounterMode = TIM_COUNTERMODE_DOWN;
htim2.Init.Period = 1999;
htim2.Init.ClockDivision = TIM_CLOCKDIVISION_DIV2;
htim2.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_ENABLE;
```

---

## Timer Calculation

Assume timer clock = 80 MHz

### Timer Frequency

80,000,000 / (39999 + 1) = 2000 Hz

### Overflow Time

2000 / (1999 + 1) = 1 Hz

### Result

Interrupt occurs every 1 second.

---

## Program Flow

1. Initialize system
2. Initialize GPIOB
3. Initialize TIM2
4. Start timer interrupt
5. Main loop updates display
6. Every second interrupt increases counter

---

## Expected Output

```text
0
1
2
3
4
5
6
7
8
9
a
b
c
d
e
F
0
1
...
```

---

## Why Use Timer Interrupt?

Compared with HAL_Delay():

* More accurate timing
* CPU remains free
* Better embedded system design
* Easy to add buttons or sensors later

---

## Suggested Project Files

```text
main.c
README.md
project.ioc
```

---
