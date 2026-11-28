# STM32F446RE Hardware Lab Gallery

Media documentation for the **STM32F446RE Nucleo-64** embedded systems labs. All images are converted to web-compatible `.jpg`, all videos are encoded in H.264/AAC `.mp4` (`faststart`), and all file metadata (EXIF/XMP/device/location tags) has been stripped for GitHub hosting.

---

## Lab 08 — Switch & LED Interface (`Lab08_SwitchLEDinterface`)

Positive-logic external push-button (`PC12`) and current-limited red LED (`PA6`) on a breadboard, tested with a logic analyzer.

- **Video**: [lab08_switch_led_demo.mp4](./Lab08_SwitchLEDinterface/lab08_switch_led_demo.mp4)

| Logic Analyzer Setup (1) | Logic Analyzer Setup (2) | Breadboard Circuit | LED Active Demo |
| :---: | :---: | :---: | :---: |
| ![Logic Analyzer Setup 1](./Lab08_SwitchLEDinterface/lab08_logic_analyzer_setup_01.jpg) | ![Logic Analyzer Setup 2](./Lab08_SwitchLEDinterface/lab08_logic_analyzer_setup_02.jpg) | ![Breadboard Circuit](./Lab08_SwitchLEDinterface/lab08_breadboard_circuit.jpg) | ![LED Active Demo](./Lab08_SwitchLEDinterface/lab08_led_on_demo.jpg) |

---

## Lab 09 — Functional Debugging (`Lab09_FunctionalDebugging`)

Non-intrusive runtime state/timing trace verified with an 8-channel USB logic analyzer and external push-button.

- **Video**: [lab09_logic_analyzer_demo.mp4](./Lab09_FunctionalDebugging/lab09_logic_analyzer_demo.mp4)

---

## Lab 10 — Traffic Light Moore FSM (`Lab10_TrafficLight`)

11-state table-driven Moore FSM controlling 8 traffic/pedestrian LEDs across `GPIOA`/`GPIOB`/`GPIOC` with 3 push-button sensors.

- **Video**: [lab10_traffic_light_demo.mp4](./Lab10_TrafficLight/lab10_traffic_light_demo.mp4)

| LED Array Setup | Breadboard Top View | Breadboard Angled View |
| :---: | :---: | :---: |
| ![LED Array Setup](./Lab10_TrafficLight/lab10_led_array_setup.jpg) | ![Breadboard Top](./Lab10_TrafficLight/lab10_breadboard_top.jpg) | ![Breadboard Angle](./Lab10_TrafficLight/lab10_breadboard_angle.jpg) |

| Nucleo CN9/CN10 Wiring | Nucleo CN7/CN8 Wiring |
| :---: | :---: |
| ![Nucleo CN9/CN10](./Lab10_TrafficLight/lab10_nucleo_cn9_cn10_wiring.jpg) | ![Nucleo CN7/CN8](./Lab10_TrafficLight/lab10_nucleo_cn7_cn8_wiring.jpg) |

---

## Lab 12 — Tuning Fork (`Lab12_TuningFork`)

880 Hz `SysTick` interrupt driving a 440 Hz square wave to a ceramic piezo transducer, toggled via the Nucleo user button (`PC13`).

- **Video**: [lab12_tuning_fork_demo.mp4](./Lab12_TuningFork/lab12_tuning_fork_demo.mp4)

---

## Lab 13 — 4-Bit R-2R DAC Piano (`Lab13_DAC`)

4-bit R-2R resistor ladder DAC (`10 kΩ` / `20 kΩ`) with 32-point sine wave DDS and 4 push-button piano keys driving a piezo transducer.

- **Video**: [lab13_dac_piano_demo.mp4](./Lab13_DAC/lab13_dac_piano_demo.mp4)

| R-2R Ladder Close-Up | R-2R Ladder Side View | Full Wiring |
| :---: | :---: | :---: |
| ![R-2R Ladder Close-Up](./Lab13_DAC/lab13_r2r_ladder_closeup.jpg) | ![R-2R Ladder Side](./Lab13_DAC/lab13_r2r_ladder_side.jpg) | ![Full Wiring](./Lab13_DAC/lab13_full_wiring.jpg) |

---

## Lab 14 — Mixed-Signal ADC Angle Meter (`Lab14_Measurement`)

12-bit `ADC1` rotary potentiometer (`240°` fixed-point calibration) displayed on a 400 kHz `I2C1` SSD1306 OLED.

- **Video**: [lab14_adc_meter_demo.mp4](./Lab14_Measurement/lab14_adc_meter_demo.mp4)

| OLED & Potentiometer Close-Up | Full Setup |
| :---: | :---: |
| ![OLED & Pot Close-Up](./Lab14_Measurement/lab14_oled_pot_closeup.jpg) | ![Full Setup](./Lab14_Measurement/lab14_full_setup.jpg) |

---

## Lab 15 — Space Invaders (`Lab15_SpaceInvaders`)

Real-time arcade game engine combining `ADC1` potentiometer steering, `EXTI9_5` fire buttons, 4-bit R-2R DAC audio, and SSD1306 OLED graphics.

- **Videos**:
  - [lab15_gameplay_closeup.mp4](./Lab15_SpaceInvaders/lab15_gameplay_closeup.mp4)
  - [lab15_full_demo.mp4](./Lab15_SpaceInvaders/lab15_full_demo.mp4)

| Game Over Top View | Full Setup (Front) | Full Setup (Side) |
| :---: | :---: | :---: |
| ![Game Over Top](./Lab15_SpaceInvaders/lab15_gameover_top.jpg) | ![Full Setup Front](./Lab15_SpaceInvaders/lab15_full_setup_front.jpg) | ![Full Setup Side](./Lab15_SpaceInvaders/lab15_full_setup_side.jpg) |

---

## Lab 16 — Dual-MCU IoT Weather Station (`Lab16_IoT`)

STM32F446RE master (`I2C1` SSD1306 OLED + `USART1` bridge) paired with a NodeMCU ESP32 Wi-Fi/HTTPS coprocessor fetching live OpenWeatherMap telemetry.

- **Videos**:
  - [lab16_iot_weather_demo_01.mp4](./Lab16_IoT/lab16_iot_weather_demo_01.mp4)
  - [lab16_iot_weather_demo_02.mp4](./Lab16_IoT/lab16_iot_weather_demo_02.mp4)

| Dual-MCU Setup | OLED Weather Close-Up | ESP32–STM32 Wiring |
| :---: | :---: | :---: |
| ![Dual-MCU Setup](./Lab16_IoT/lab16_dual_mcu_setup.jpg) | ![OLED Weather Close-Up](./Lab16_IoT/lab16_oled_weather_closeup.jpg) | ![ESP32-STM32 Wiring](./Lab16_IoT/lab16_esp32_stm32_wiring.jpg) |
