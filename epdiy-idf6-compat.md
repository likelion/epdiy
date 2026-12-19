# Patching epdiy 1.0.2-patched for ESP-IDF v6 Compatibility

This is the follow-up to [`epdiy-idf5-compat.md`](./epidy-idf5-compat.md), which targeted
ESP-IDF v5 (ESPHome 2026.2.x). **ESPHome 2026.12.1 builds against ESP-IDF 6.1.1 with the
xtensa `esp-15.2.0` (GCC 15) toolchain.** The forward-compatibility risk called out at the end
of the v5 doc became real: IDF v6 changed/removed a few of the low-level HAL / peripheral
symbols the v5 port relied on. The `1.0.2-patched` branch now carries guards for those too, so
the same tree still compiles on IDF v4, v5 and v6.

Same philosophy as the v5 port: stay as low-level as Espressif still allows, never depend on
the driver components ESPHome excludes, and gate every change with
`#if ESP_IDF_VERSION >= ESP_IDF_VERSION_VAL(6, 0, 0)` so the existing v4/v5 paths are untouched.

## What broke under IDF v6, and the fix

### 1. ADC one-shot start gained a second argument

`hal/adc_ll.h` changed `adc_oneshot_ll_start(adc_unit_t)` to
`adc_oneshot_ll_start(adc_unit_t adc_n, bool en)` (`en == true` starts a conversion, identical
to the old single-argument call).

* **File:** `src/epd_driver/board/epd_board_common.c`
* **Fix:** call `adc_oneshot_ll_start(ADC_UNIT_1, true)` under an IDF-v6 guard; keep the
  one-argument form for v5.

### 2. `PERIPH_RMT_MODULE` / `PERIPH_I2S1_MODULE` removed from the periph enum

For classic ESP32, `soc/periph_defs.h` shrank to a small `shared_periph_module_t` list that no
longer contains RMT or I2S1, so `periph_module_enable(PERIPH_RMT_MODULE)` /
`periph_module_enable(PERIPH_I2S1_MODULE)` no longer compile.

At the same time, `soc/dport_reg.h` was deleted for ESP32, so the DPORT clock-gate / reset
constants are no longer provided either. They are, however, fixed silicon registers
(`DPORT_PERIP_CLK_EN_REG` = 0x3FF000C0, `DPORT_PERIP_RST_EN_REG` = 0x3FF000C4; RMT = bit 9,
I2S1 = bit 21), so under an IDF-v6 guard the drivers define them locally and drive them
directly — exactly what IDF's own `hal/rmt_ll.h` (`rmt_ll_reset_register`) does. Enabling a
module = set its clock-gate bit (read-modify-write, leaving other peripherals' gates intact)
then pulse the reset bit. This mirrors the old `periph_module_enable()` behaviour.

* **Files:** `src/epd_driver/rmt_pulse.c`, `src/epd_driver/i2s_data_bus.c`
* **Fix:** replace the `periph_module_enable()/disable()` calls with the DPORT register writes
  under a v6 guard.

### 3. `gpio_matrix_out()` removed

The `gpio_matrix_out()` wrapper is no longer declared for ESP32. The always-available ROM
equivalent is `esp_rom_gpio_connect_out_signal(gpio_num, signal_idx, out_inv, oen_inv)`
(`esp_rom_gpio.h`, `esp_rom` component), with the same argument order.

* **Files:** `src/epd_driver/rmt_pulse.c`, `src/epd_driver/i2s_data_bus.c`
* **Fix:** call `esp_rom_gpio_connect_out_signal(...)` under a v6 guard; keep `gpio_matrix_out`
  for v5.

### 4. `I2S1O_DATA_OUT0_IDX` / `I2S1O_WS_OUT_IDX` not transitively included

The I2S GPIO-matrix signal-index macros still live in `soc/gpio_sig_map.h` on ESP32, but IDF v6
no longer pulls that header in transitively through the older includes, so `i2s_data_bus.c`
needs an explicit include.

* **File:** `src/epd_driver/i2s_data_bus.c`
* **Fix:** add `#include "soc/gpio_sig_map.h"` to the IDF-v5+ include block (covers v6 too).

## Files changed (v6 only)

| File | Change |
|------|--------|
| `board/epd_board_common.c` | `adc_oneshot_ll_start()` second `bool` arg |
| `rmt_pulse.c` | RMT clock gate via DPORT; `esp_rom_gpio_connect_out_signal`; include `esp_rom_gpio.h` |
| `i2s_data_bus.c` | I2S1 clock gate via DPORT; `esp_rom_gpio_connect_out_signal`; include `esp_rom_gpio.h` + `soc/gpio_sig_map.h` |

Every change is inside `#if ESP_IDF_VERSION >= ESP_IDF_VERSION_VAL(6, 0, 0)`; the `#else` keeps
the v4/v5 code exactly as it was, so the branch remains backward compatible.

## Validation

`esphome compile epaper-display.yaml` on ESPHome 2026.12.1 (ESP-IDF 6.1.1, GCC 15) produces
`libepdiy.a`, `epaper_display.cpp.obj` and the full firmware image with **zero compiler warnings
and zero errors**.

## Tradeoffs / caveats

* The DPORT register addresses and bit positions are classic-ESP32 only (as is all of epdiy
  1.0.2). If IDF ever removes direct access to those registers, this needs revisiting — the
  supported alternative would be the new `PERIPH_RCC_ACQUIRE_ATOMIC` clock-tree API, but that
  is only practical from a driver that owns the peripheral, which epdiy deliberately is not.
* The I2S1/RMT reset handling was changed from "deassert reset" (old `periph_module_enable`) to
  a brief reset pulse (assert then release), matching IDF's own RMT reset. This is harmless on a
  fresh init and guarantees a clean peripheral state; it is the one behavioural difference vs.
  the v5 path and is worth an on-hardware display test.
