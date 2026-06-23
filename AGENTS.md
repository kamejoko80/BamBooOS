# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
BamBooOS (BOS) is bare-metal RTOS **firmware** for the ARM Cortex-M0+ (NXP
FRDM-KL46Z board). Source lives under `FRDM_KL46Z_BOS_V1.3/`. There is **no
package manager, no server/service, no database, and no port-bound process** —
"running" means flashing the firmware onto a physical FRDM-KL46Z and observing
LEDs / the UART serial shell.

### Hard environment constraints (read before trying to "build & run")
- The canonical build is the **Keil MDK / µVision GUI** (`rtos.uvprojx`), which
  is Windows-only and uses the **ARM Compiler 5 (`armcc`/`armasm`)**. It cannot
  run on this Linux VM.
- `src/bos/arch/context.c` uses ARMCC-only embedded assembler (`__asm void f(void){...}`)
  and `RTE/Device/MKL46Z256xxx4/startup_MKL46Z4.s` uses ARMCC `armasm` syntax
  (`AREA`, `EQU`, `SPACE`, `PRESERVE8`). Neither is compatible with GCC/GNU `as`,
  so the full firmware **cannot be linked with `arm-none-eabi-gcc`** without
  porting (do not port unless explicitly asked).
- The CMSIS device headers it includes (`MKL46Z4.h`, `core_cm0plus.h`) are **not
  in the repo** — they come from the NXP/Keil device family pack.
- QEMU has no KL46Z machine model (the firmware pokes KL46Z UART0/I2C0/GPIO
  registers directly), so the real app cannot be emulated either.

### What IS set up here (development toolchain)
The update script installs the GNU ARM Embedded toolchain and QEMU:
- `arm-none-eabi-gcc` / `binutils-arm-none-eabi` — cross-compile/assemble/inspect
  code for the project's target CPU (`-mcpu=cortex-m0plus -mthumb`).
- `qemu-system-arm` — can execute generic Cortex-M0 ELFs (e.g. `-M microbit`)
  for toolchain validation, NOT the KL46Z firmware itself.

### Validating the environment works (no repo files needed)
Compile + run a small Cortex-M0 program (semihosting) to prove the toolchain:
```
arm-none-eabi-gcc -mcpu=cortex-m0 -mthumb -nostartfiles -nostdlib -ffreestanding -O2 -T link.ld hello.c -o hello.elf
qemu-system-arm -M microbit -cpu cortex-m0 -nographic -semihosting -kernel hello.elf
```
Inspect target objects with `arm-none-eabi-objdump -d` / `arm-none-eabi-size`.

### True end-to-end testing
Requires Keil MDK on Windows (build) + a physical FRDM-KL46Z board (flash via
OpenSDA/PEmicro, settings in `pemicro_connection_settings.ini`) + a serial
terminal at the UART baud configured in `src/bos/drivers/uart.c`. None of this
is possible in this cloud VM.
