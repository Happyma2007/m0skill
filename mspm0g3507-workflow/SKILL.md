---
name: mspm0g3507-workflow
description: Build, flash, and debug TI MSPM0G3507 / LP-MSPM0G3507 embedded projects on Windows. Use when Codex needs to set up or verify an MSPM0 SDK project, choose Arm GCC instead of MinGW gcc, copy TI SDK examples, run SysConfig/make builds, program XDS110 CMSIS-DAP with pyOCD, start GDB debugging, or diagnose pyOCD/XDS110 errors such as already open, unknown file format out, expected DAP_SWJ_CLOCK. 适用于 Windows 上的 MSPM0G3507 工程搭建、编译、下载、调试和常见 XDS110/pyOCD 问题处理。
---

# MSPM0G3507 Workflow / 工作流

## 1. Check Tools / 查工具

Use embedded Arm GCC, not MinGW `gcc`.

用 `arm-none-eabi-gcc`，不要用 MinGW 的电脑端 `gcc`。

```powershell
Get-Command arm-none-eabi-gcc,make,pyocd -ErrorAction SilentlyContinue
arm-none-eabi-gcc --version
pyocd list
pyocd list --targets | Select-String mspm0g3507
```

Known paths on this PC, verify before use:

本机已验证路径，使用前再确认：

```text
SDK:       D:/m0sdk/mspm0_sdk_2_02_00_05
SysConfig: D:/sysconfig/sysconfig_cli.bat
Arm GCC:   E:/toolchain/gcc/xpack-arm-none-eabi-gcc-15.2.1-1.1-win32-x64/xpack-arm-none-eabi-gcc-15.2.1-1.1
Probe:     XDS110 CMSIS-DAP MG350001
```

## 2. Start From SDK Example / 从例程开始

Copy a close TI SDK example; avoid hand-writing startup or linker files.

复制 TI SDK 相近例程；不要手写启动文件和链接脚本。

```text
D:/m0sdk/mspm0_sdk_2_02_00_05/examples/nortos/LP_MSPM0G3507
```

Good starter:

推荐模板：

```text
driverlib/gpio_toggle_output
```

Keep TI layout:

保持 TI 目录结构：

```text
project/
  *.c
  *.syscfg
  gcc/makefile
```

## 3. Build / 编译

Run make with explicit paths:

显式指定 SDK、GCC、SysConfig：

```powershell
make -C path/to/gcc MSPM0_SDK_INSTALL_DIR=D:/m0sdk/mspm0_sdk_2_02_00_05 GCC_ARMCOMPILER=E:/toolchain/gcc/xpack-arm-none-eabi-gcc-15.2.1-1.1-win32-x64/xpack-arm-none-eabi-gcc-15.2.1-1.1 SYSCONFIG_TOOL=D:/sysconfig/sysconfig_cli.bat
```

Verify output:

检查产物：

```powershell
Get-Item path/to/output.out
arm-none-eabi-size path/to/output.out
```

## 4. Flash / 下载

Use pyOCD and force ELF format for TI `.out`.

TI `.out` 要加 `--format elf`。

```powershell
pyocd load -t mspm0g3507 --probe MG350001 --format elf path/to/output.out
```

## 5. Debug / 调试

Terminal 1:

终端 1：

```powershell
pyocd gdbserver -t mspm0g3507 --probe MG350001 -p 3333
```

Terminal 2:

终端 2：

```powershell
arm-none-eabi-gdb path/to/output.out -ex "target remote localhost:3333"
```

## 6. Quick Fixes / 快速排错

`unknown file format 'out'`: add `--format elf`.

`unknown file format 'out'`：加 `--format elf`。

`already open`: close CCS/UniFlash/VS Code debug/pyOCD, or unplug and replug USB.

`already open`：关闭 CCS、UniFlash、VS Code 调试和 pyOCD，必要时拔插 USB。

`expected DAP_SWJ_CLOCK`: stop pyOCD, replug board, retry `pyocd list`.

`expected DAP_SWJ_CLOCK`：结束 pyOCD，拔插板子，再试 `pyocd list`。

PowerShell `make clean` fails: remove generated files manually.

PowerShell 下 `make clean` 失败：手动删生成文件。

```powershell
Remove-Item -Force -ErrorAction SilentlyContinue path/to/gcc/*.obj,path/to/gcc/*.out,path/to/gcc/*.map,path/to/gcc/device.opt,path/to/gcc/device.lds.genlibs,path/to/gcc/ti_msp_dl_config.*,path/to/gcc/Event.dot
```

## Done / 完成标准

- Build from clean state. / 能从清理状态编译。
- `.out` exists and `arm-none-eabi-size` works. / `.out` 存在且 size 可读。
- If requested, `pyocd load` succeeds. / 如需下载，`pyocd load` 成功。
