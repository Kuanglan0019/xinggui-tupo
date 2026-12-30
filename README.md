# 星轨突破 3.3.1

**机体调校 · Windows RTX 版 · Unreal Engine 5.9 · D3D12 SM6**

[GitHub Releases v3.3.1](https://github.com/Kuanglan0019/xinggui-tupo/releases/tag/v3.3.1) · [Gitee 3.3.1 发布页](https://gitee.com/todjjjjj/xinggui-tupo-3-3-1/releases/tag/v3.3.1) · [上一版 v3.0](https://github.com/Kuanglan0019/xinggui-tupo/releases/tag/v3.0)

> 当前仓库用于发布说明、校验值和下载入口。`v3.3.1` 的两份更新附件已原样上传到 GitHub Release；附件显示名使用 ASCII，文件字节与作者交付原件一致。Gitee 新仓库提供 RTX EXE 的分卷副本。

## 下载

GitHub Release `v3.3.1` 提供两份原始交付文件：

| GitHub 下载名 | 对应原始文件 | 大小（字节） | SHA-256 |
|---|---|---:|---|
| `xinggui-tupo-3.3.1-rtx.exe` | `星轨突破3.3.1-RTX.exe` | 909,914,027 | `3BC24588787ED124EE62E56CCB0B20E393413F0DE9981A042BC18AEB4755B798` |
| `xinggui-tupo-3.3.1-dsh-handover.zip` | `星轨突破3.3.1-DSH工程移交.zip` | 1,224,739,401 | `016640F7666E80D5DEF2DCA246DD1BD944D9E87A70BFF5381C7346E747D786E6` |

- **`xinggui-tupo-3.3.1-rtx.exe`**：3.3.1 RTX 独立自解包入口。首次运行会释放到 `%LOCALAPPDATA%\OrbitFinal\3.3.1-RTX`，需要至少 1.2 GB 可用空间；支持 `--verify` 校验解包文件。
- **`xinggui-tupo-3.3.1-dsh-handover.zip`**：工程源码与测试证据摘要。包含 `工程/`（Unreal Engine 5.9 工程、源码、资产与 DLSS/NGX 工程文件）以及 `实测/` 下的两份 `evidence.json`。接手与重建先读 `工程/DSH/交接.md`；完整 Windows 构建与实测画面由本 Release 的 EXE 和作者交付目录提供。

**Gitee 下载提示**：Gitee 社区版限制单个发行版附件不超过 100 MB、单仓库附件总计不超过 1 GB。3.3.1 的 RTX EXE 为 909,914,027 字节，因此 Gitee 新仓库将它无损拆为 10 个分卷（另附合并脚本）；1.22 GB 的工程移交 ZIP 仅在 GitHub Release 原样提供。请从 [GitHub Release v3.3.1](https://github.com/Kuanglan0019/xinggui-tupo/releases/tag/v3.3.1) 下载完整原件。

## 3.3.1 更新要点

- **RTX / D3D12 构建**：Windows 键鼠，Unreal Engine 5.9，D3D12 SM6；保留 NVIDIA 开发插件和原资产署名，属于开发测试版。
- **机体组合与武装**：以 03（cosmos28 自由高达 GLB）机身分件搭配 04（VoonHongLiang 强袭自由 FBX）的 NRail、NWing 左右各四件；第三人称与座舱加载新背部武装，保留 C33Rail 长枪源资产供回退。机库 `G` 查看武装，按住右键拖动查看背包，`R` 发射八翼。擎天柱保留 G1 离子炮。
- **挑战者与过渡**：主角按 `F` 变形为 Quaternius 蓝色挑战者，机库按住 `F` 可预览。03 与挑战者原件为静态模型，过渡采用分件收折、缩放与换装；舰体按原网格分为六组，并非原厂骨骼动画。
- **机体调校**：`Esc` 第 13–16 页可调整材质、机型、变形时间和首领参数。粗糙度、金属度以贴图原值为零点；`Home` 重置当前项，`R` 重置本页。
- **第一人称推进**：滚轮前进七格进入第一人称，反向七格退出；调校页的滚轮只改数值。

## 运行

- 平台：Windows 64 位；启动器未签名，依赖 Windows .NET Framework 4.x 与 UE 游戏运行库。
- 直接双击下载的 EXE，或解压后运行 `Windows/Level2Remix/Binaries/Win64/Level2Remix.exe`。
- 自解包入口默认使用：`-Story -Ember -NoSplash -windowed -ResX=2560 -ResY=1440 -ForceRes -highdpi -d3d12`。
- 1080p 全屏可用：`-Story -Ember -d3d12 -NoSplash -highdpi -fullscreen -ResX=1920 -ResY=1080`。
- 2K 窗口可用：`-Story -Ember -d3d12 -NoSplash -highdpi -ResX=2560 -ResY=1440 -windowed -ForceRes`。
- 存档与解包目录独立；自解包入口的程序文件位于 `%LOCALAPPDATA%\OrbitFinal\3.3.1-RTX`。

## 验证范围

工程包内两份 `evidence.json` 记录的是 **Windows 固定时间步行为测试，无声，不代表真实帧率或手感**：

- `JetStory`：`pass=1`，记录 16 张截图与步态/支撑/落地等项目指标。
- `Notches`：`pass=1`、`stops=15`，记录 15 张滚轮停格截图。

以上是作者交付的测试证据摘要。本次发布未重新运行游戏或重新编译工程，也不把这两项自动测试表述为对所有机型、手工操作和硬件配置的完整验收。

## 第三方素材与许可

本作不是全部素材均为原创：工程包含或改编了第三方模型、贴图、插件与素材，包括基于既有作品角色的同人模型、现实飞机模型、NVIDIA DLSS/NGX 文件及 CC0 资源。作者、来源、许可与用途限制主要见：

- `工程/机甲资源清单.md`
- `工程/载具资源清单.md`
- `工程/机体署名与历史操作.md`
- `工程/Level2Remix/Plugins/DLSS/` 与 `SourceAssets/` 内各自的许可、来源文件

其中部分素材标注了 CC BY 4.0、CC BY-NC-SA 4.0 或 CC0；原作者标注的许可不当然代表原 IP 权利人的授权，也不代表本项目拥有商用或再分发原始模型的授权。本仓库未另行声明统一的开源许可证；使用、商用、改编或再分发前，请分别核对各素材的原始许可与权利范围。本说明不构成法律意见。

## 校验文件

PowerShell 核对 EXE 与工程 ZIP：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\xinggui-tupo-3.3.1-rtx.exe'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\xinggui-tupo-3.3.1-dsh-handover.zip'
```

完整校验值见 [`SHA256SUMS.txt`](SHA256SUMS.txt)。
