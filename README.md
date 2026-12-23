# 星轨突破 3.0

**自制 Windows 3D 机甲动作游戏 · Unreal Engine 5.9 · 五关战役**

[GitHub Releases](https://github.com/Kuanglan0019/xinggui-tupo/releases/tag/v3.0) · [Gitee 发布页](https://gitee.com/todjjjjj/xinggui-tupo/releases)

> 当前仓库用于发布说明、校验值和下载入口。`v3.0` 的两份原始附件已原样上传到 GitHub Release；Gitee 另提供 EXE 的分卷副本。

## 下载

GitHub Release `v3.0` 提供两份原始文件。GitHub 会把附件下载名规范化为 ASCII，**文件内容与作者交付的原件逐字节一致**：

| GitHub 下载名 | 对应原始文件 | 大小（字节） | SHA-256 |
|---|---|---:|---|
| `xinggui-tupo-3.0.exe` | `星轨突破3.0.exe` | 662,990,250 | `5F6B1D2FBD7345DB61590B8D26C3D82AFB33347F34D3E6F867657F627E66F5F3` |
| `xinggui-tupo-3.0-dsh-handover.zip` | `星轨突破3.0-DSH工程移交.zip` | 1,447,781,767 | `D8399F8A2136E29A003FF3174F3F2786446CB375EB673A6C5693173D0E7A1E5D` |

- **`xinggui-tupo-3.0.exe`**：独立自解包入口。首次运行会在 `%LOCALAPPDATA%\OrbitFinal\3.0` 下释放约 900 MB，请预留至少 1.2 GB 空间。支持 `--verify` 复核解包文件。
- **`xinggui-tupo-3.0-dsh-handover.zip`**：工程源码、打包成品、资源来源记录和实测材料。解压后可运行 `Windows/Level2Remix.exe`；接手与构建说明首先看压缩包根目录的 `DSH-先读我.md`。

**Gitee 下载提示**：Gitee 社区版限制单个发行版附件不超过 100 MB、单仓库附件总计不超过 1 GB，因此 Gitee Release 将原始 EXE 无损拆为 7 个分卷（另附合并脚本）；工程移交 ZIP 原件超出 Gitee 单仓库限额，请从 GitHub Release 下载。

## 运行

- 平台：Windows 64 位；启动器未签名，依赖 Windows .NET Framework 4.x 与 UE 游戏运行库。
- 直接双击下载的 EXE，或在解压工程移交包后运行 `Windows/Level2Remix.exe`。
- 默认进入五关战役；工程包说明记录 `-Short -Story` 可走原短线。
- 存档位于各自版本的 `Saved/Final30.route`；单文件版和工程版目录独立。2.9 存档保留，不自动迁移。

### 基本操作

| 场景 | 操作 |
|---|---|
| 选择与开始 | `A` / `D` 选机，`Enter` 出击；`Enter` 续玩，`N` 后再按 `Enter` 开新档 |
| 机体移动与战斗 | `F` 变形，`Space` 升空，`W` 前进，`Ctrl` 降落，`Shift` 加速，`2` 回安全点 |
| 瞄准与技能 | 鼠标左键开火，右键格挡，`R` 发动专属技，滚轮切换视角 |

### 五关战役

1. **盲港**：第一站 520 米；光柱附近变回人形，落稳后按住 `C`。
2. **种子库**：人形守塔两波，留意雷达红点。
3. **回声井**：落地后按顺序输入 `Z` / `X`。
4. **逆潮区**：两段穿环，遇到红色预警及时横移。
5. **晨线**：贴近渡船，击退拦截机；之后归城跑酷、击败六臂巨人，再越过终点进入自由探索。

五次二选一决策都会保留：`Z` 支援民生，`X` 增加对巨人伤害。完整流程要求到达归城并击败 Boss；完整机制与验证边界见工程包内说明。

## 工程移交包

压缩包包含四部分：

- `DSH-先读我.md`：运行、操作、接手顺序和已知验证范围。
- `工程/`：Unreal Engine 5.9 工程源码、内容资源、素材工具和来源清单。
- `Windows/`：已打包的 Windows 成品与运行文件。
- `实测/`：自动对局日志、报告和性能记录。

源码入口为 `工程/Level2Remix/Level2Remix.uproject`，主要逻辑在 `Source/Level2Remix/`。工程包亦保留 3.0 制作过程的历史记录，部分文档标题可能仍是 2.8.2；请以根目录 `DSH-先读我.md` 的 3.0 说明为准。

## 验证范围

根据工程移交包中的说明：

- `实测/` 记录同一程序的七项自动测试结果；其中包括对机体、技能、路线、Boss 与选择的验证。
- 未由真人连续玩完全部 32 种决策组合，也未在无开发环境的干净电脑上完整验证。
- 自动测试、历史性能记录和快速试玩不能替代真实手动通关与不同机器的兼容性测试。

本仓库只负责发布原始文件及说明，没有修改游戏源码或重新编译游戏。

## 第三方素材与许可

本作不是全部素材均为原创：工程包含或改编了第三方模型、贴图与素材，其中包括基于既有作品角色的同人模型、现实飞机模型及 CC0 资源。作者、来源、许可与用途限制见工程包内的：

- `工程/机甲资源清单.md`
- `工程/载具资源清单.md`
- `工程/机体署名与历史操作.md`

其中部分素材标注了 CC BY 4.0、CC BY-NC-SA 4.0 或 CC0；原作者标注的许可不当然代表原 IP 权利人的授权，也不代表本项目拥有商用或再分发原始模型的授权。本仓库未另行声明统一的开源许可证；使用、商用、改编或再分发前，请分别核对各素材的原始许可与权利范围。本说明不构成法律意见。

## 校验文件

在 PowerShell 中核对原始 EXE：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\xinggui-tupo-3.0.exe'
```

原始工程 ZIP：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\xinggui-tupo-3.0-dsh-handover.zip'
```

完整校验值在 [`SHA256SUMS.txt`](SHA256SUMS.txt)。
