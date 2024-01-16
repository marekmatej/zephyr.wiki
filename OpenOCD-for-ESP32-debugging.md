# OpenOCD and ESP32

To debug ESP32 SoCs, we need the correct version of the OpenOCD.
We can use the following repository to get and build the OpenOCD with full ESP32 support:
- https://github.com/espressif/openocd-esp32

After cloning, building, and installing the OpenOCD-ESP32,
Make a variable pointing to the actual OpenOCD to be used:

```
OPENOCD_BIN=$HOME/tools/openocd-esp32/bin/openocd
```

Supposedly, we have the Zephyr SDK installed and ready, so we can use the provided GDB binaries:

```
ZEPHYR_ESP32_GDB_BIN=$HOME/zephyr-sdk-0.16.1/xtensa-espressif_esp32_zephyr-elf/bin/xtensa-espressif_esp32_zephyr-elf-gdb
ZEPHYR_ESP32S2_GDB_BIN=$HOME/zephyr-sdk-0.16.1/xtensa-espressif_esp32s2_zephyr-elf/bin/xtensa-espressif_esp32s2_zephyr-elf-gdb
ZEPHYR_ESP32S3_GDB_BIN=$HOME/zephyr-sdk-0.16.1/xtensa-espressif_esp32s3_zephyr-elf/bin/xtensa-espressif_esp32s3_zephyr-elf-gdb
ZEPHYR_ESP32C3_GDB_BIN=$HOME/zephyr-sdk-0.16.1/riscv64-zephyr-elf/bin/riscv64-zephyr-elf-gdb
```

## Supporting scripts

The following simple scripts are used to attach and debug the ESP32xx targets.
You can copy those bash functions as is into your `~/.bashrc` file.

### ESP32

**NOTE:** we need the connect external debugger to our ESP32 target (if that is not included on development board, as on *esp_wrover_kit*)

```
# connect to the esp32_devkitc
function esp32_attach {
  $OPENOCD_BIN -s tcl -c 'set ESP_RTOS none' -c 'set ESP32_ONLYCPU 1' -c 'set ESP_FLASH_SIZE 0' -c 'set ESP32_FLASH_VOLTAGE 3.3' -f 'interface/ftdi/esp32_devkitj_v1.cfg' -f 'target/esp32.cfg' -c "init; reset halt"
}

# connect to the esp_wrover_kit
function esp32_wroverkit_attach {
  $OPENOCD_BIN -s tcl -c 'set ESP_RTOS none' -c 'set ESP32_ONLYCPU 1' -c 'set ESP_FLASH_SIZE 0' -f 'interface/ftdi/esp32_devkitj_v1.cfg' -f 'target/esp32.cfg' -c "init; reset halt"
}

# start the debug session
function esp32_debug {
  $ZEPHYR_ESP32_GDB_BIN -ex 'target extended-remote :3333' ${1} -ex 'set remote hardware-watchpoint-limit 2' -ex flushregs -ex 'mon reset halt' -ex 'thb main' -ex 'tui enable' -ex '
layout next' -ex 'layout next' -ex 'focus src' -ex 'add-symbol-file esp-rom-elfs/esp32/eagle.pro.rom.out'
}
```

### ESP32-S2

**NOTE:** we need the connect external debugger to our ESP32-S2 target

```
# connect the debugger
function esp32s2_attach {
  $OPENOCD_BIN -s tcl -c 'set ESP_RTOS none' -c 'set ESP32_ONLYCPU 1' -c 'set ESP_FLASH_SIZE 0' -f 'board/esp32s2-kaluga-1.cfg' -c "init; reset halt"
}

# start the debug session
function esp32s2_debug {
  $ZEPHYR_ESP32S2_GDB_BIN -ex 'target extended-remote :3333' ${1} -ex 'set remote hardware-watchpoint-limit 2' -ex flushregs -ex 'mon reset halt' -ex 'thb main' -ex 'tui enable' -ex 'layout next' -ex 'layout next' -ex 'focus src' -ex 'add-symbol-file esp-rom-elfs/esp32s2/eagle.pro.rom.out'
}
```

### ESP32-S3

**NOTE:** The ESP32-S3 SoC has a built-in JTAG adapter which can be used if assembled on the board. We can use external tool as *ESP-Tool* as well.

```
# connect the debugger
function esp32s3_attach {
  $OPENOCD_BIN -s tcl -c 'set ESP_RTOS none' -c 'set ESP32_S3_ONLYCPU 1' -c 'set ESP_FLASH_SIZE 0' -f board/esp32s3-builtin.cfg  -c "init; reset halt"
}

# OR we can connect the external JTAG adapter as mentioned earlier
function esp32s3_ftdi_attach {
  $OPENOCD_BIN -s tcl -c 'set ESP_RTOS none' -c 'set ESP32_S3_ONLYCPU 1' -c 'set ESP_FLASH_SIZE 0' -f board/esp32s3-builtin.cfg
}

# start the debug session
function esp32s3_debug {
  $ZEPHYR_ESP32S3_GDB_BIN -ex 'target extended-remote :3333' ${1} -ex 'set remote hardware-watchpoint-limit 2' -ex flushregs -ex 'mon reset halt' -ex 'thb main' -ex 'tui enable'  -ex 'layout next' -ex 'layout next' -ex 'focus src' -ex 'add-symbol-file esp-rom-elfs/esp32s3/eagle.pro.rom.out'
}
```

### ESP32-C3

**NOTE:** The ESP32-C3 SoC has a built-in JTAG adapter which can be used if assembled on the board. We can use external tool as *ESP-Tool* as well.

```
# connect the debugger
function esp32c3_attach {
  $OPENOCD_BIN -c 'set ESP_RTOS none' -c 'set ESP_FLASH_SIZE 0' -f board/esp32c3-builtin.cfg -c "init; reset halt"
}

# connect external debugger
function esp32c3_ftdi_attach {
  $OPENOCD_BIN -s tcl -c 'set ESP_RTOS none' -c 'set ESP_FLASH_SIZE 0' -c 'set ESP32_ONLYCPU 1' -f board/esp32c3-ftdi.cfg  -c "init; reset halt"
}

# start the debug session
function esp32c3_debug {
  $ZEPHYR_ESP32C3_GDB_BIN -ex 'target extended-remote :3333' ${1} -ex 'set remote hardware-watchpoint-limit 2' -ex flushregs -ex 'mon reset halt' -ex 'thb main' -ex 'tui enable' -ex 'layout next' -ex 'layout next'-ex 'add-symbol-file esp-rom-elfs/esp32c3api1/eagle.pro.rom.out'
}
```