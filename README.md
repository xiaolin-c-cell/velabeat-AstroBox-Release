# velabeat 触觉节拍器 — AstroBox 资源仓库

Canopus 模块 `velabeat` 的 AstroBox 资源仓库。

| 文件 | 说明 |
| --- | --- |
| `manifest_v2.json` | AstroBox-NG 资源清单（`restype: canopus`，`id: velabeat`） |
| `velabeat-0.1.0.canopus` | 模块包（`xiaomi-band-10-3.1.28` / `xiaomi-band-10-3.1.33` 两个 target 的 ELF + 收据 + manifest） |
| `icon.png` / `cover.png` | 图标 260×260 / 封面 1200×800 |
| `media/icon_192.png` | 192×192 图标 |

- 版本：0.1.0（version_code 1）
- 设备：`xmb10`、`xmb10nfc`（Xiaomi Smart Band 10 / 10 NFC，固件 3.1.28、3.1.33）
- 依赖：`canopus_manager`（Canopus 模块管理器）与 Canopus 框架
- 源码与编译流程：https://github.com/xiaolin-c-cell/velabeat

## 安装

1. 装好 Canopus 模块管理器（资源 `canopus_manager`）
2. AstroBox ≥ 2.2.5 直接安装 `velabeat-0.1.0.canopus`（旧版走安装器表盘流程）
3. 管理器里「安装模块」→ velabeat「启用」→ 重启手环 → 再 Run
4. 管理器 → velabeat →「打开界面」进入触觉节拍器页面

## 功能

5 套节奏模板（脉冲 / 心跳 / 进行曲 / SOS / 风铃），BPM 40–220 可调（±5），开关控制播放，配置存 KV。

> 说明：手环 10 的 Canopus target 目前标注为 static bring-up ABI（EMULATOR-VERIFIED / DEVICE NOT PROBED），本模块已通过编译、打包与 host 逻辑自测，尚无真机运行记录。
