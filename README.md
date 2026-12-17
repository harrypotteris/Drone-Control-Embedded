# 3x3 Grid Navigation with LCD Drone Display (STM32F429, bare-metal C)

Bare-metal firmware (no HAL) that moves a cursor across a 3x3 LED grid using eight push-buttons, and shows the same position on an ILI9341 LCD as an animated drone flying over a night city. Written at register level for an STM32F429 (Cortex-M4) board, the same board as the Whack-a-Mole project.

Built for the Embedded Systems course at IIT Jodhpur by a team of four.

## Features

- **8-direction control:** four cardinal buttons (up, down, left, right) and four diagonal buttons move the position on a 3x3 grid.
- **Interrupt-driven input:** every button is an EXTI line (falling edge, internal pull-up), handled by four NVIC interrupt vectors: `EXTI0`, `EXTI4`, `EXTI9_5` and `EXTI15_10`.
- **Boundary-checked state:** the position is two `volatile` variables, and each handler only moves the cursor if the target cell exists, so it can never leave the 3x3 grid. Diagonal moves are checked on both axes.
- **LED grid:** nine LEDs show the current cell.
- **LCD drone scene:** the drone is drawn at the centre of the matching cell on a 240x320 ILI9341 display, with spinning propellers, blinking status LEDs, a camera gimbal and a downwash trail, in front of a twinkling starry sky and a city skyline.
- **Software framebuffer:** the whole scene is drawn into a 240x320 RGB565 framebuffer in RAM (153,600 bytes) and then sent to the display over SPI5 in one go, which avoids partial redraws.
- **Register-level drivers:** GPIO, EXTI/SYSCFG, NVIC, SPI5 and TIM2 are configured directly through the CMSIS device header.

## Controls and pin map

Position is a row `x` (0 = top, 2 = bottom) and a column `y` (0 = left, 2 = right).

| Button | Pin | Action |
|---|---|---|
| Up | PB6 | row - 1 |
| Down | PB4 | row + 1 |
| Left | PE0 | column - 1 |
| Right | PB8 | column + 1 |
| Up-left | PB10 | row - 1, column - 1 |
| Up-right | PB11 | row - 1, column + 1 |
| Down-right | PB12 | row + 1, column + 1 |
| Down-left | PB13 | row + 1, column - 1 |

All buttons use the internal pull-up and are active low.

| Grid cell | LED pin |
|---|---|
| top-left | PB5 |
| top-middle | PB9 |
| top-right | PB3 |
| middle-left | PB7 |
| centre | PE1 |
| middle-right | PB2 |
| bottom-left | PB0 |
| bottom-middle | PE2 |
| bottom-right | PB1 |

### LCD (ILI9341 on SPI5)

| Signal | Pin |
|---|---|
| SCK | PF7 (AF5) |
| MISO | PF8 (AF5, configured but not needed for drawing) |
| MOSI | PF9 (AF5) |
| CS | PC2 |
| DC / RS | PD13 |
| RST | PD12 |

## How it works

| Part | Implementation |
|---|---|
| Input | `SYSCFG->EXTICR` maps each button pin to its EXTI line; falling-edge triggers in `EXTI->FTSR`; the handlers update `x` / `y` and call `update_led()` |
| LED output | `update_led()` clears all nine LED pins and sets the one for the current cell |
| Display | `fb_*` functions draw pixels, rectangles, circles and lines into `fb[320][240]`; `lcd_flush()` sets the address window and streams the whole buffer over SPI5 |
| Scene | `draw_stars()`, `draw_city()`, `draw_ground()` and `draw_drone()`, redrawn every frame |
| Drone position | The grid cell is mapped to fixed pixel centres: columns at x = 40, 120, 200 and rows at y = 60, 160, 260 |
| Animation | Propeller blades are drawn in alternating order each frame and the status LED colours alternate, so the drone looks like it is spinning without flickering |
| Timing | TIM2 is used as a millisecond delay for the LCD reset and init sequence |

## Build and run

1. Create a project for the STM32F429 in Keil MDK or STM32CubeIDE with the CMSIS device headers and startup file. No HAL is used.
2. Add `main.c`, build and flash.
3. Wire the LEDs, buttons and LCD as listed above.

The code does not configure the PLL, so the MCU runs from its default internal oscillator, which the TIM2 prescaler (16000 - 1) assumes.

## Known limitations

- **Frame rate is limited by the SPI transfer.** The full 153,600-byte framebuffer is sent after every frame, so the animation speed depends on the SPI clock (fPCLK/8).
- **No button debouncing.** A bouncing contact can trigger several moves.
- **No wrap-around or wall feedback.** A move that would leave the grid is silently ignored.
- **Large static buffer.** The framebuffer uses a large part of the device's RAM.

## Possible improvements

- Debounce the buttons with a timer.
- Send only the changed regions to the LCD, or use DMA for the SPI transfer.
- Animate the drone gliding between cells instead of snapping.
