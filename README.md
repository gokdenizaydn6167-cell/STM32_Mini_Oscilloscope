[readme.md](https://github.com/user-attachments/files/36601623/readme.md)
# STM32F446RE Mini Oscilloscope & RC Filter Test Station

A compact, standalone **signal generator** and **real-time digital oscilloscope** running together on a single **NUCLEO-F446RE** board.

Instead of needing an external function generator to test circuits, this project generates its own 500 Hz analog waveform (`SIN`, `TRI`, `SQR`), passes it through a breadboard RC filter (DUT), samples it back through a protection stage at 100 kSPS, and plots it live on a 0.96" I2C OLED display.

## Why I Built This
This project is designed for students, hobbyists, and anyone learning embedded systems on STM32 who wants a practical lab tool using minimal hardware—just a Nucleo board, an OLED screen, a few passive components, and a breadboard.

## What It Can Do
* **Built-in Signal Generator:** Outputs 500 Hz Sine, Triangle, and Square waves using a 100 kHz PWM carrier (`TIM1`) updated by a 50 kHz lookup table interrupt (`TIM6`).
* **Real-Time Oscilloscope:** Samples at 100 kSPS via `TIM3` hardware triggering and `ADC1` + `DMA2` circular buffering with virtually zero CPU overhead.
* **Live Measurements:** Calculates and displays **Vpp**, **VDC**, true AC **VRMS**, and **Frequency** using a hysteresis-protected rising-edge trigger.
* **Two Display Modes:** Switch easily between the live **Graph View** and the numeric **Analysis View**.
* **Robust OLED Driver:** Uses a lightweight custom SSD1306 driver (1 KB RAM framebuffer) with built-in **I2C bus lockup recovery** so breadboard glitches won't freeze the screen.

## Quick Hardware List (Breadboard Setup)
To build the test station yourself, you only need a few basic components:
* **1×** NUCLEO-F446RE development board
* **1×** 0.96" I2C OLED Display (SSD1306, 128×64)
* **2×** 1 kΩ Resistors (used in the 2-stage RC low-pass filter)
* **1×** 10 kΩ Resistor (used for ADC input protection / current limiting)
* **3×** 100 nF Ceramic Capacitors (2× PWM low-pass filtering & 1× power decoupling)
* **1×** 10 µF Electrolytic Capacitor (3.3 V breadboard rail stabilization)
* **Pushbuttons / Switch** (for Wave Select, Hold, and Graph/Analysis mode)

> **How the circuit works in short:** The 100 kHz PWM output from `PA8` is smoothed by a two-stage RC low-pass filter into a clean analog waveform. Before returning to the STM32's analog input (`PA0`), it passes through the 10 kΩ protection resistor to keep the ADC pin safe from voltage spikes or breadboard wiring mistakes.
> For step-by-step wiring, breadboard row placement, and troubleshooting, check the Breadboard Hardware Guide PDF inside the `docs/` folder.

## Key Pin Connections
* `PA8 (D7)` — Signal Generator PWM Output (`TIM1_CH1`)
* `PA0 (A0)` — Oscilloscope Analog Input (`ADC1_IN0`, via protection stage)
* `PB8 (D15)` — OLED I2C Clock (`I2C1_SCL`)
* `PB9 (D14)` — OLED I2C Data (`I2C1_SDA`)
* `PB10 (D6)` — Waveform Button (`SIN` / `TRI` / `SQR`, internal pull-up)
* `PC1 (A4)` — Hold / Freeze Button (internal pull-up)
* `PC0 (A5)` — Mode Switch (Graph vs. Analysis, internal pull-up)

*(Pins `PA1`, `PA4`, `PB0` for potentiometers and `PB6`, `PB7`, `PB4` for a rotary encoder are already configured in CubeMX for future expansion.)*

## Where to Find Photos & CubeMX Screenshots
All project photos, OLED outputs, and STM32CubeMX screenshots are located in the **`docs/images/`** folder:
* `oled_sin_pp.jpg` — OLED Display showing live Sine wave and Vpp / DC measurements
* `oled_status_scope.jpg` — OLED Display showing scope status (`500 HZ`, `I2C 0x3C`, waveform)
* `hardware_setup.jpg` — Complete breadboard and NUCLEO-F446RE hardware setup
* `nucleo_board.jpg` — Close-up wiring view of the NUCLEO-F446RE board
* `pinout & configuration.jpeg` — STM32CubeMX Pinout & Configuration view
* `clock configuration.jpg` — STM32CubeMX 180 MHz Clock Tree configuration

## Full Documentation (PDF)
All technical reports and circuit guides are stored in the **`docs/`** folder:
* `STM32F446RE Mini Oscilloscope - Technical Architecture and Code Analysis.pdf` — Full technical architecture and code analysis (English)
* `STM32_Mini_Oscilloscope_Teknik_Mimari_TR.pdf` — Full technical architecture and code analysis (Turkish)
* `STM32_Breadboard_Hardware_Guide.pdf` — Step-by-step breadboard wiring, node map, BOM, and troubleshooting guide

## How to Build & Run
1. **Clone this repository:**
   ```bash
   git clone https://github.com/<your-username>/STM32_Mini_Oscilloscope.git
   ```
2. **Open in STM32CubeIDE:**
   Go to `File -> Open Projects from File System...` and select the cloned folder. You can also open `STM32_Mini_Oscilloscope.ioc` in STM32CubeMX to inspect all pin and timer settings.
3. **Important check:** Make sure `MX_DMA_Init()` is always called **before** `MX_ADC1_Init()` inside `main.c`.
4. **Flash to board:** Connect the NUCLEO-F446RE over USB, build (`Ctrl+B`), and run (`F11`). Once ready, the onboard `LD2` LED lights up and the OLED initializes automatically.

## What's Next? (Open for Contributions)
The core project is complete and fully functional, and two natural expansion paths are already prepared in the hardware configuration:
* **Potentiometer Controls (`ADC2`):** Using `PA1`, `PA4`, and `PB0` to adjust frequency, amplitude/offset, and timebase live.
* **Rotary Encoder Interface (`TIM4` + `ENC_SW`):** Adding a lightweight OLED menu and measurement cursors during `HOLD` mode.

## License
This project is released under the **MIT License** (see the `LICENSE` file in the root directory). Feel free to use, modify, and learn from it!
