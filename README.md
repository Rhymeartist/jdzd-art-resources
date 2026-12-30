# 机动战队大作战 2.50.0 美术资源包

《机动战队大作战》bilibili 渠道服 **2.50.0**（`com.gameduchy.jdzd.bilibili`）的客户端美术资源整理与还原，共 **22,736 个文件 / 约 7.40 GiB**。

本仓库只包含**美术资源**（人物立绘/插画、图集贴图 PNG、Spine 骨骼数据、界面加载图、视频、BGM/音效、索引），**不包含** APK、游戏程序、反编译源码或服务器数据。

> 资源来自本人设备上已安装客户端的本地解包整理；原美术、音频、视频与数据的权利归原游戏开发/发行及相应权利人所有，仅供个人学习、研究与互操作分析。

## 预览

### 人物立绘与插画

![人物立绘与插画抽样](previews/01_characters_and_illustrations.jpg)

### 动态 UI 与背景

![动态背景抽样](previews/02_dynamic_ui_and_backgrounds.jpg)

### 特效与机体部件

![特效抽样](previews/03_effects_fx.jpg)

![皮肤与机体部件抽样](previews/04_skins_mecha_parts.jpg)

## 下载完整资源

完整资源以 5 个独立 ZIP 分卷放在本仓库的 **Release `v2.50.0-art`**：

👉 https://github.com/Rhymeartist/jdzd-art-resources/releases/tag/v2.50.0-art

每个分卷都是独立可解压的 ZIP（仅存储、无额外压缩，PNG/MP3 本身已压缩），全部解压到同一目录会自动合并成 `机动战队大作战_2.50.0_美术资源/`。

| 分卷 | 内容 | 文件数 | 大小 | SHA-256 |
|---|---|---:|---:|---|
| `jdzd-art-2.50.0-part1-illustrations.zip` | 人物立绘/整图插画 `ex.image` 1,832 张 + 总览说明 | 1,833 | 1,389,210,116 B（1.294 GiB） | `981e5536d07d583da37873921875197ad823a89e6e44f3e9d72ee99f32472e85` |
| `jdzd-art-2.50.0-part2-dynamic-ui-video.zip` | 动态 UI/背景 4,077 张、界面加载图 32、视频动画 13、界面动画 JSON 3、`res` 小图 514 | 4,639 | 1,278,742,006 B（1.191 GiB） | `97efeec976b7ecbb48334a4c929fc1c1f614a049bbc26c2dcb06f2b88673f080` |
| `jdzd-art-2.50.0-part3-effects.zip` | 特效图集 4,885 张、表情 29、杂项图标 5 | 4,919 | 1,932,601,206 B（1.800 GiB） | `6a22109b3ac9faabf9056c6d22c0cf3a7711c39e82cade9a5eac80c8aa786c64` |
| `jdzd-art-2.50.0-part4-skins-units-bullets.zip` | 皮肤与机体部件 773、机体单位 243、炮塔 171、炮管 763、子弹/弹幕 1,435 | 3,385 | 1,952,811,139 B（1.819 GiB） | `56bbf238b78054bb97964c497f0bcf304d836c15011a6649083b132ae6939fc9` |
| `jdzd-art-2.50.0-part5-spine-audio-icons-maps-index.zip` | Spine 骨骼数据 997、BGM/音效 1,087、技能图标 442、道具图标 1,516、缩略图 3,089、地图块 568、地图 241、综合图集 5、准星 10、`_索引` 5 | 7,960 | 1,395,352,644 B（1.300 GiB） | `b29aac40796a71ebb3ae98e143b67bef295b7f31bb59260212f0f620cbff2abc` |
| **合计** | | **22,736** | **7,948,717,111 B（7.403 GiB）** | 见 [`release-assets.sha256`](release-assets.sha256) |

### 用 GitHub CLI 下载

```bash
gh release download v2.50.0-art --repo Rhymeartist/jdzd-art-resources --dir jdzd-art-2.50.0
cd jdzd-art-2.50.0
sha256sum -c ../release-assets.sha256   # 或把 release-assets.sha256 放在当前目录
```

### 解压

Linux / macOS / Git Bash：

```bash
for z in jdzd-art-2.50.0-part*.zip; do unzip -q "$z" -d extracted; done
```

Windows 可用资源管理器逐个“全部解压缩”，或用 7-Zip / PowerShell：

```powershell
Get-ChildItem jdzd-art-2.50.0-part*.zip | ForEach-Object { Expand-Archive $_ -DestinationPath .\extracted -Force }
```

解压后得到统一目录 `机动战队大作战_2.50.0_美术资源/`。

## 资源目录

| 目录 | 内容 | 文件数 | 大小 |
|---|---|---:|---:|
| `01_贴图PNG/` | 20,084 张 PNG，按用途分 19 个子目录（见下表） | 20,084 | 6,931.9 MiB |
| `02_Spine骨骼数据/` | 499 个骨骼/动画 `.json` + 498 个 `.atlas` 图集定义 | 997 | 240.0 MiB |
| `03_界面与加载图/` | `loading*.png`、`share_*.png`、`patchAsset` 等明文界面图 | 32 | 27.8 MiB |
| `04_视频动画/` | 12 个切入/大招 `.mp4` + 开场动画 `.flv` | 13 | 50.0 MiB |
| `05_音频BGM与音效/` | 1,087 个 MP3，保留原 `BeiJingYinLe/CV1/CV2/QiTa/...` 子目录 | 1,087 | 306.9 MiB |
| `06_界面动画定义/` | 3 个 Lottie 风格 JSON | 3 | 0.1 MiB |
| `99_APK附带资源_res/` | APK `res/` 中零散小图标（非核心美术） | 514 | 3.2 MiB |
| `_索引/` | 贴图索引、其他资源索引（CSV + JSON，含原路径/尺寸/SHA-256） | 5 | 14.5 MiB |
| `开始这里_资源总览.md` | 桌面原始总览说明与破解方法 | 1 | 6.5 KiB |

### 贴图分类（`01_贴图PNG/`）

| 子目录 | 张数 | 说明 |
|---|---:|---|
| `01_整图插画_ex.image` | 1,832 | 人物/机体立绘、插画、CG、节日皮肤 |
| `02_动态UI与背景_ex.dynamic` | 4,077 | 动态界面、活动背景、标题/卡片底图 |
| `03_特效_ex.effect` | 4,885 | 技能/爆炸/光效图集（含 `spineEffect` 2 张） |
| `04_皮肤与机体部件_ex.skins` | 773 | 皮肤、机体部件图集 |
| `05_机体单位_ex.unit` | 243 | 机体单位贴图 |
| `06_炮塔_ex.turret` | 171 | 炮塔 |
| `07_炮管_ex.barrel` | 763 | 武器炮管 |
| `08_子弹_ex.bullet` | 1,435 | 子弹/弹幕（含 `bulletl`、`spinebullet`） |
| `09_技能图标_ex.skillIcon` | 442 | 技能图标 |
| `10_道具图标_ex.itemIcon` | 1,516 | 道具/活动代币图标（图集页） |
| `11_缩略图_ex.thumb` | 3,089 | 角色/机体/道具缩略图，含表情动画帧表 |
| `12_地图块_ex.tileMap` | 568 | 可拼接地形/家具瓦片 |
| `13_地图_map` | 241 | 拼好的地图页 |
| `14_表情_ex.like` | 29 | 点赞/表情 |
| `15_准星_ex.mouseAimer / ex.godAimer` | 10 | 准星 |
| `16_杂项图标_ex.i / ex.decorate` | 5 | 小游戏入口、装饰物 |
| `17_综合图集_atlas` | 5 | `spAsset/tankAsset/terrainAsset/uiAsset/fontAsset` |

## 还原技术说明

- 原包 `assets/texture/bigMapEncEtc/*.enc` 共 20,084 个，原始 `.enc` 合计 10,387,621,968 字节，已全部解密并解码为 20,084 张 RGBA/RGB PNG（7,268,670,459 字节，0 失败）。
- `.enc` 为自定义加密的 Adobe ATF v3 容器：先由 `firstRun.gs` 的 `enc` 字节码做头部/索引 18 字节扰动恢复（`buf[38]+=buf[1]`、`buf[44..47]+=buf[2..5]`，再对 13 对字节计算 `idx=b*m+a+32; buf[idx]+=m`），得到标准 ATF v3。
- ATF 中实际唯一非空块为 **ETC2**：20,048 张 ETC2 RGBA8（format 5）+ 36 张 ETC2 RGB（format 3）。format 5 是平面存储（前一半整张 RGB 色块，后一半整张 EAC Alpha 块），需要先按每个 4×4 块重排成 `[Alpha 8B][Color 8B]` 交错再交给 `texture2ddecoder.decode_etc2a8`；format 3 直接 `decode_etc2`。
- PNG 是**原始图集页**尺寸（32×32 至 2048×4096 等，均为2的幂）。同一页里可能拼有多个图标/动画帧/不同状态；`_索引/贴图索引.csv` 记录每页原资源名、尺寸、编码与 SHA-256。逐帧矩形请参考原包 `desc.txt` 或 `开始这里_资源总览.md`。
- `sk.bin` 的 20,220 条 JSON 记录拆分在索引/原总览中有记录；本仓库 Release 的 `02_Spine骨骼数据` 是 `assets/spine` 原始明文 Spine JSON/atlas。

## 索引文件

- [`index/贴图索引.csv`](index/贴图索引.csv)：UTF-8 BOM，Excel 可直接打开；列 `分类, 原始资源路径, 宽, 高, 编码, 输出PNG, PNG字节, SHA256, 加密字节`，20,084 行与 PNG 一一对应。
- [`index/贴图索引.json`](index/贴图索引.json)：机器可读版本。
- [`index/其他资源索引.csv`](index/其他资源索引.csv) / `.json`：Spine/界面图/视频/BGM/res 共 2,646 条原路径→输出路径→SHA-256。
- [`release-assets.sha256`](release-assets.sha256)：5 个 Release ZIP 的 SHA-256。
- [`开始这里_资源总览.md`](开始这里_资源总览.md)：原完整包使用说明（桌面/手机版本）。

## 版本

- 游戏版本：`2.50.0`（versionCode 2050000），哔哩哔哩渠道服
- 美术包整理日期：2026-12-30
- 预览图：`previews/`（仅抽样缩略展示，完整内容在 Release 分卷中）
