# Copyright (c) 2025
# SPDX-License-Identifier: Apache-2.0

if(CONFIG_HAL_TI_TIVAWARE)

  zephyr_library()

  zephyr_include_directories(
    ${CMAKE_CURRENT_LIST_DIR}
  )

  zephyr_library_sources(
    driverlib/adc.c
    driverlib/aes.c
    driverlib/can.c
    driverlib/comp.c
    driverlib/cpu.c
    driverlib/crc.c
    driverlib/des.c
    driverlib/eeprom.c
    driverlib/emac.c
    driverlib/epi.c
    driverlib/flash.c
    driverlib/fpu.c
    driverlib/gpio.c
    driverlib/hibernate.c
    driverlib/i2c.c
    driverlib/interrupt.c
    driverlib/lcd.c
    driverlib/mpu.c
    driverlib/onewire.c
    driverlib/pwm.c
    driverlib/qei.c
    driverlib/shamd5.c
    driverlib/ssi.c
    driverlib/sw_crc.c
    driverlib/sysctl.c
    driverlib/sysexc.c
    driverlib/systick.c
    driverlib/timer.c
    driverlib/uart.c
    driverlib/udma.c
    driverlib/usb.c
    driverlib/watchdog.c
  )

  if(CONFIG_HAL_TI_TIVAWARE_PART)
    zephyr_compile_definitions(${CONFIG_HAL_TI_TIVAWARE_PART})
  endif()

endif()
