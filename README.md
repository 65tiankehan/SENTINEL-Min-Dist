# SENTINEL MIN · Dist

本仓库只放**发布产物**，不放源码。

## 命名约定

- 资产文件名随机（`sm-<hash8>.exe`），避免被按名字直接抓取；
- 每个 Release 附 `sha256`，下载后务必校验；
- tag 与版本一致：`min-0.1.0`、`min-0.1.1` …

## 当前版本

| 版本 | 状态 | 说明 |
| --- | --- | --- |
| 0.1.25 | **当前** | **安装器三语**：启动按系统语言自动判定（注册表 `LocaleName`，`ru*`→俄语、`zh*`→中文、其余→英语），标题栏常驻「中 / EN / RU」可手切并记住选择；后端检测/安装/卸载文案同样三语。自 0.1.16 起累计：玩家页五子页签（医疗 / 食品 / 弹药 / 手雷 / 贵重）+「子弹模式」普通 / 冲击 / 吸血；修冲击弹「有动作没效果」（碰撞缓冲 64 截断 → 512 + 回退全量；`DamageInfo` 改由真实 `Shot` 构造）；分段控件 1px 竖线、双击换算、描述两行等 UI 修复 | 继承 0.1.16 全部功能 |
| 0.1.16 | 已被 0.1.25 取代 |' 面板加**设置页**（四页签：保镖 / 玩家 / 维修 / 设置），语言、面板音效、诊断日志搬进去；**中 / 英 / 日 / 俄 四语**切换（设置页第一行，即时生效并存盘）；主按钮两行间隙与语言行分段高度修正；安装器文案对齐四页签四语言、修掉「和 F9 菜单同一处」（完整版是 F8）。全部继承 0.1.15 | 继承 0.1.15 全部修复 |
| 0.1.15 | 已被 0.1.16 取代 | 修「面板点不动」：滚动区命中坐标修正 + 开关整行可点；修「生成保镖失败」：别人家 mod 在 bot 创建回调里抛异常不再截断我们的兜底；修日志把自动 tick 记成手动按下；面板只画 Repaint 一趟 + 新增 `[perf]` 帧耗时；新增兼容台账 `compat-latest.txt`（插件清单 / 热点补丁冲突 / 干扰事件） | 全部继承 0.1.12：生成链路 `PreActive → Active` 修复、进度百分比、600 帧等待 |
| 0.1.12 | 已被 0.1.15 取代 | 修「生成保镖」最后一步卡住（`PreActive → Active`）：补 `WeaponManager.Selector.TakeMainWeapon()` 兜底、等待窗口 300→600 帧；资源加载时显示进度百分比，不再报「请求被拒」 | 全部继承 0.1.9：贵重物品四样 + 发放引擎 + 顶栏/右上角/页脚修复 |
| 0.1.9 | 已被 0.1.15 取代 | 修保镖生成在 4.1.6 上的解析（新增 `IBotGame`/`LocalGame` 路径）+ `auto-spawn` 失败重试 8 次 + 失败提示 8 秒 + 安装器 BigBrain 检测改递归（消除"装了却说没装"误报）；但生成最后一步仍可能卡在 `bot_not_active` | 玩家页新增「贵重物品」四样 + 医疗·贵重共用发放引擎；修 `_resolving` 未复位；顶栏居中、默认右上角、页脚不再被压住 |
| 0.1.8 | 已被 0.1.15 取代 | 玩家页新增贵重物品四样，但模板解析有 bug，实际发不出来 |

## 资产

| 文件 | 大小 | sha256 |
| --- | --- | --- |
| `sm-df4ddb1e.exe`（0.1.25） | 3,545,088 B（3.38 MB） | `df4ddb1e8749513c1aea08a883fa3d0b758ed5d58683697be0f2f0a2f3f70302` |
| `sm-61023ac7.exe`（0.1.16） | 3,089,408 B（2.95 MB） | `61023ac7e584eb8692ebd8ea52dbb1b30dee10be1dc2d20beaf3968531758486` |
| `sm-b3af5665.exe`（0.1.15） | 3,082,240 B（2.94 MB） | `b3af5665dd17f0dc85618d6bc3148f98cb12931a5c2a64fee67b96fe8104f918` |
| `sm-ef3bcd9e.exe`（0.1.12） | 3,076,096 B（2.93 MB） | `ef3bcd9e7d861e4bbc49c51c209e7dfc190a4aab08a9394fda0c481ec82bbb7b` |
| `sm-e18d4f9f.exe`（0.1.0） | 3,065,856 B（2.92 MB） | `e18d4f9ffd15d85c1fab4af9cd4e553031d5d43309c7655cda2b7e6b9ffd40dd` |

下载地址（Release `min-0.1.25`，id `471985398`，已上传 `sm-df4ddb1e.exe`，2026-12-07 16:21 发布）：

- 直连：`https://github.com/65tiankehan/SENTINEL-Min-Dist/releases/download/min-0.1.25/sm-df4ddb1e.exe`
- 镜像：`https://gh-proxy.com/https://github.com/65tiankehan/SENTINEL-Min-Dist/releases/download/min-0.1.25/sm-df4ddb1e.exe`

上一版（Release `min-0.1.16`，id `453796941`，`sm-61023ac7.exe` 3,089,408 B）保留可回滚：

- 直连：`https://github.com/65tiankehan/SENTINEL-Min-Dist/releases/download/min-0.1.16/sm-61023ac7.exe`
- 镜像：`https://gh-proxy.com/https://github.com/65tiankehan/SENTINEL-Min-Dist/releases/download/min-0.1.16/sm-61023ac7.exe`

历史：`min-0.1.15`（`sm-b3af5665.exe`）、`min-0.1.12`（`sm-ef3bcd9e.exe`）、`min-0.1.0`（`sm-e18d4f9f.exe`）。
安装器行为：

1. 双击运行，三页引导（装过一次会自动跳过）；
2. 自动探测 `E:\EFT` → `D:\EFT` → `C:\EFT` → `E:\SPT` → `D:\SPT`，也可手动换目录；
3. 一个按钮装完客户端面板与服务端模组，写 `HKCU\...\Uninstall\SENTINEL MIN`；
4. 卸载走挽留页，`BepInEx\config\SENTINEL-Min.json` 保留，重装读回原开关。

## 校验示例

```powershell
Get-FileHash .\sm-df4ddb1e.exe -Algorithm SHA256
# 应为 DF4DDB1E8749513C1AEA08A883FA3D0B758ED5D58683697BE0F2F0A2F3F70302
```

## 已发布记录

| 版本 | Release | id | 资产 | 复核 |
| --- | --- | --- | --- | --- |
| 0.1.25 | `min-0.1.25` | `471985398` | `sm-df4ddb1e.exe` 3,545,088 B | GitHub 侧 `digest=sha256:df4ddb1e…0302` 与本机一致 |
| 0.1.16 | `min-0.1.16` | `453796941` | `sm-61023ac7.exe` 3,089,408 B | GitHub 侧 `digest=sha256:61023ac7…8486` 与本机一致；直连与 `gh-proxy.com` 镜像均 `200`、长度 3,089,408 |
| 0.1.15 | `min-0.1.15` | `447239347` | `sm-b3af5665.exe` 3,082,240 B | GitHub 侧 `digest=sha256:b3af5665…f918` 与本机哈希一致；镜像 `gh-proxy.com` `200` 且长度 3,082,240 |
| 0.1.12 | `min-0.1.12` | `447154484` | `sm-ef3bcd9e.exe` 3,076,096 B | GitHub 侧 `digest=sha256:ef3bcd9e…bb7b` 与本机哈希一致；镜像 `gh-proxy.com` `200` 且长度 3,076,096 |
| 0.1.9 | `min-0.1.9` | `447061174` | `sm-74530800.exe` 3,075,072 B | 首次上传 `sm-a6ea78ec.exe` 因安装器版本号写死 0.1.0 已撤换为 `sm-74530800.exe` |
| 0.1.0 | `min-0.1.0` | `445323103` | `sm-e18d4f9f.exe` 3,065,856 B | 直连曾 25 s 无响应（CDN 抖动），镜像 `200` 且长度一致 |
