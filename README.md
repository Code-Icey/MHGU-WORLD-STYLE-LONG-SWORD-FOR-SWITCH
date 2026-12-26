# MHGU 世界风格太刀 v1.3 — Switch / yuzu 兼容版

本仓库是 [CDD0321/MHGU-WORLD-STYLE-LONG-SWORD](https://github.com/CDD0321/MHGU-WORLD-STYLE-LONG-SWORD) 的 **yuzu / Forge 兼容分支**。原版插件针对 Windows MHGURecomp 构建；本分支修复了它在 yuzu（环境等价于 Switch 原版 1.4.0）上「进入任务后无响应」的问题，玩法逻辑与原版一致。

> 免费游玩，请勿购买。原作 by 幼刀CDD & GPT；原始动作与素材来自 Akumi-xu 的世界风格太刀项目，游戏及素材权利归 CAPCOM 所有。

## 下载安装包

前往本仓库的 [Releases](../../releases/latest) 下载：

- `MHGU_WORLD_STYLE_YUZU_COMPAT_v1.3.zip`（完整安装包，约 16 MB）
- `MHGU_WORLD_STYLE_YUZU_COMPAT_v1.3.zip.sha256`（校验值）

安装包内已经包含：**兼容版 `mhw_ls_rebuild.nro` + 原版 v1.3 的动作/音效/特效 ARC**。Forge 本体和游戏本体不包含在内，请继续使用你现有的 Forge。

> 安装包文件 SHA-256 在对应 Release 与包内 `SHA256SUMS.txt` 中均有记录。补丁版 NRO 的 SHA-256 为  
> `3e02d62a8105b591ecb21c0dca0ab179e1d01b536d911b0442b69b74b1e82a9a`。

### 安装步骤（yuzu）

1. 正常退出游戏并关闭 yuzu，备份存档和旧版 `MHGU_WORLD_STYLE` 文件夹。
2. 确认 Forge 已安装，且测试版本为 **Forge 2.0.0**：
   `%APPDATA%\yuzu\load\0100770008DD8000\forge`
   其中应包含 `exefs\subsdk9` 和 `romfs\nativeNX\forge\...`。
3. 解压下载的 ZIP，把其中的 `MHGU_WORLD_STYLE` 整个文件夹复制到：
   `%APPDATA%\yuzu\load\0100770008DD8000\`
   最终插件路径应为：

   ```text
   %APPDATA%\yuzu\load\0100770008DD8000\MHGU_WORLD_STYLE\romfs\nativeNX\plugins\mhw_ls_rebuild.nro
   ```

4. 在 yuzu 中右键 **MONSTER HUNTER GENERATIONS ULTIMATE** → 属性 / Properties → 附加项 / Add-ons：
   - 确认 `forge` 和 `MHGU_WORLD_STYLE` 均为**启用**状态；
   - 不要禁用 `MHGU_WORLD_STYLE`；
   - 建议暂时禁用 `4K-2K`（IPSwitch 补丁）以及其它替换太刀动作、修改同一批 ARC 的模组。
5. 启动游戏读取存档。若还没有装备世界风格：在道具箱打开「更改风格·狩技」→ 选择「世界风格」→ 确认 → 重新打开风格列表，把光标停在「世界风格」上按 **X** 切换 GU / 世界操作。显示「当前操作：世界」时气刃键为 ZR。

卸载前先把风格切回游戏原生风格并保存，再删除 `MHGU_WORLD_STYLE` 文件夹即可。详细步骤与回滚方法见安装包内 `README_CN.md`。

## 为什么原版在 yuzu 开始任务后会无响应？

原版 NRO 直接调用了 Recomp 内置 Forge 的专用别名：

```c
forge_graphics_isMenuOpen()
```

标准 Forge（Switch / yuzu 使用）导出的名字是 `forge_graphics_isMenuVisible`。原版 NRO 动态导入 `forge_graphics_isMenuOpen` 时，在 Forge 2.0.0 中找不到该符号，导入被解析为地址 0。开始任务后，游戏读取猎人输入会进入 `layout_read_hunter` 钩子，并调用这个空函数指针，程序跳到地址 0。旧日志中的典型记录是：

```text
Core.ARM <Critical> ... Cannot execute instruction at unmapped address 0x000000
Backtrace ... pc=0000000000000004
```

本分支只把调用改成标准 Forge 的 `forge_graphics_isMenuVisible()`（语义相同：Forge 菜单打开时不改键），其余游戏逻辑与数据不变。Forge 2.0.0 的 `forge_patch_*`、`forge_hook_*` 等接口与被测 NRO 的 1.5.0 ABI 兼容，所以不需要修改 Forge。

另一个容易误判的问题：如果 yuzu 的附加项里 `MHGU_WORLD_STYLE` 被禁用，Forge 日志会出现 `Failed to open nativeNX/plugins`，看起来像补丁失效，其实是 yuzu 没有叠加该模组的 RomFS。请按第 4 步确认附加项开启。

## 源码与构建

源码来自上游，本分支的功能性改动只有两处：

- [world_control_layout.inc](01_plugins/mhw_ls_rebuild/c/world_control_layout.inc)：`forge_graphics_isMenuOpen` → `forge_graphics_isMenuVisible`；
- [lib.rs](01_plugins/mhw_ls_rebuild/src/lib.rs)：仅修改加载日志中的分支标识。

仓库保留了上游的 **构建配置与 `BUILD.txt` 说明**：Rust nightly-2026-10-24、`cargo-mhgu-forge 1.5.0`、`rust-src`、ARM GCC（`arm-none-eabi-gcc`）。使用 xPack GCC 可按上游方式直接运行 `build.ps1`。

本次发布的预编译 NRO 是在构建机的 GCC 下载受限时，使用 Zig 0.17.1 的 `cc` 驱动完成交叉编译的；该次编译使用的构建参数适配（`-mcpu=cortex_a8`、关闭 C unwind 表、去掉 `-Wl,-z,text`）完整记录在安装包的 `source_changes.patch` 中，**不属于玩法改动**。无论用哪种工具链，功能修复都只有上述两处源码修改。

构建前需从原版 NRO 恢复动作挂点数据：把匹配的 NRO 放置后运行 `python prepare.py <NRO 或 ZIP>`，再运行 `build.ps1`。NRO 产物应通过 `tools/check_relocations.py` 检查（应无只读页重定位）。

## 已验证范围

- yuzu 1734、MHGU 1.4.0、Forge 2.0.0；
- 本机现有存档：开始任务后不再跳 0、不再出现 `Unmapped WriteBlock` 导致的崩溃；世界风格动作、音效与特效可触发；
- 重定位检查：`58 relative + 22 jump = 80` 处写入，`PASS`；
- 新 NRO 导入表不再包含 `forge_graphics_isMenuOpen`，包含 `forge_graphics_isMenuVisible`。

尚未全面验证：其它 yuzu 分支/版本、实体 Switch、联机、与其它动作 MOD 的组合。

> 日志备注：若将 Forge 日志级别设为 `debug`，使用部分动作时 yuzu 可能打印 `Unmapped Read32 @ 0x88...` 等低地址读取日志。DEBUG 测试中它们没有导致退出或动作失效，但会产生较多日志；`forge/romfs/nativeNX/forge/config.ini` 建议保持默认的 `level = error`。

## 许可与致谢

- 原始项目与素材：CDD0321、Akumi-xu（另见 [NOTICE.md](NOTICE.md)）；
- Forge：Fexty12573（[github.com/Fexty12573/forge](https://github.com/Fexty12573/forge)）；
- 本仓库中可授权的原创代码与修改沿用 MulanPSL-2.0，见 [LICENSE](LICENSE)；
- 游戏及其素材权利归 CAPCOM 所有。本仓库不包含游戏本体、存档或 Forge 本体。
