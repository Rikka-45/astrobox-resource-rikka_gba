# 编译与打包流程（审核方自行编译用）

所有模拟器都是**裸机 Canopus 原生模块**（thumb-freestanding-eabi / Cortex-M33），
不用 Rust、不用 Android NDK，纯 C/C++ 交叉编译后由 `canopus-pack.py` 打成 `.canopus`。

## 工具链

| 组件 | 用途 | 说明 |
|---|---|---|
| `zig` (0.14+) | 交叉编译器 | 直接用 `zig cc` / `zig c++` 当 freestanding 编译器，无需装 ARM GCC |
| `canopus-sdk` | 打包与门禁 | `tools/elf_trim.py`（裁剪 ELF 形状）、`tools/load_gate.py`（加载门禁）、`pack/canopus-pack.py`（打包/校验） |
| Python 3.10+ | 跑脚本 | 无第三方依赖 |

`SDK` 与 `ZIG` 都可以用环境变量指到任意位置，脚本里默认是作者本机路径。

## 目标固件

`xiaomi-band-9-pro-3.1.190`，固件哈希：

```
3e264bc267431ec71843cc7c2e4acd928b9280ea39ee1cd888636adcebabf82f
```

这个哈希是硬校验，包里的 `firmware_sha256` 必须与设备一致，否则安装直接被拒。

## 通用收尾（每个模块都一样）

```bash
python3 $SDK/tools/elf_trim.py module.o module.elf --shape --wire-entry
PYTHONPATH=$SDK/tools python3 $SDK/tools/load_gate.py module.elf     # 加载门禁
python3 $SDK/pack/canopus-pack.py build     --module-id <ID> --version <VER> --version-code <VC>     --target xiaomi-band-9-pro-3.1.190=module.elf     --firmware-sha256 xiaomi-band-9-pro-3.1.190=3e264bc267431ec71843cc7c2e4acd928b9280ea39ee1cd888636adcebabf82f     --resources <资源目录> -o out.canopus
python3 $SDK/pack/canopus-pack.py verify out.canopus
python3 $SDK/pack/canopus-pack.py inspect out.canopus
```

`--resources` 只在包内带资源时才需要（例如 GBA 的分页 ROM 缓冲、Java 的按键图 `btn_java.bin`）。
全部模拟器都是 **norom** 包：不带任何 ROM，游戏由用户自己放。

## GBA（gba 0.17.4 / vc174）

源码：`source/gba-0.17.4-source.zip` → 解出 `gba-0.17.4-source/`。

结构：`gpsp-libretro/`（gpSP 核心，GPL）、`probe9/`（手环侧壳 + 按键 + 存档）、`shim/`（libc 垫片）、`build.sh`。

```bash
cd gba-0.17.4-source
SDK=/path/to/canopus-sdk ZIG=/path/to/zig VER=0.17.4 ./build.sh
# 产物：/tmp/gba_obj*/module.elf
```

`build.sh` 做的事：`zig cc/c++` 以 `-Os` 编 `cpu.cc / video.cc / main.c / input.c / gba_memory.c`（t2dyn 动态翻译：`t2dyn.c / t2hook.c`），
`zig ld.lld -T probe9/gba/merge.ld` 链接，`probe9/gba/fix_full.py` 修重定位，最后 `elf_trim.py` 出可加载 ELF。

打包：`--module-id gba --version 0.17.4 --version-code 174`，资源目录放那 4 个分页 ROM 缓冲 bin。

修复记录见 `修复说明-0.17.4.md`（0.17.4 = 0.17.2 功能 + 版本号，direct 内存方案已整段回滚）。
