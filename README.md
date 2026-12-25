# OV100_MEDS_MAS_IVA

面向 **KSP 1.12.5 + Shuttle Orbiter Construction Kit (OV-100)** 的原生 **7 座 MEDS + IFMS 顶级玻璃座舱**（DE+MAS 终极版）。

## 核心特性
- **保留原生 `OV_shuttleIVA.mu` 舱壳**：完整保留 **7 个乘员座位**、全部 **19 个舷窗/后舱/中甲板视角相机** 以及 **FreeIVA 全舱自由漫游与气闸/扶手兼容性**。
- **前舱 9 屏 MEDS 现代仪表板**（基于 `.mu` 二进制网格精确测距贴合）：
  - `C1 / C2 / P1 / P2`：4× `MAS_ALCOR_MFD2` 主飞行显示器
  - `M1 / M4`：2× **`MAS_IFMS_MFD`**（1024×1024 综合飞行管理系统高分屏）
  - `M2 / M5`：2× `MAS_APEx_MFD40x20` 高对比度多功能屏
  - `M3`：1× `MAS_MFD_Touch1` 中央触控屏
- **双前风挡玻璃平显（Dual HUD）**：正副驾驶各 1 台 `MAS_ASET_HUD`。
- **遮光罩顶部航电区**：`MAS_IFMS_MainCompUnit`（配 `MAS` / `MechJeb` 选择与复位键）、`MAS_ASET_ClockTimer`、双 `MAS_RWL_MasterAlarm` 主警告灯、背光调节旋钮 `MAS_ASET_B-Knob-LD_Backlight`。
- **中央 27° 斜台控制台**：
  - 双三轴姿态球：`MAS_ASET_FDAI-01` & `MAS_ASET_FDAI-02`
  - `MAS_IFMS_Terminal`（1024×672 综合飞管终端，配对 `MAS_IFMS_MFD`）+ `MAS_ASET_DSKY` 导航键盘
  - 完整 SAS 模式按键排、MechJeb 自动化序列按键排、FDAI 电源与倍率开关
- **后舱货舱/机械臂/对接工作站**：操作员左侧 **`MAS_ALCOR_MFD2`**（高清摄像机画面 + 交会对接，全中文）、右侧 **`MAS_APEx_MFD40x20`**（DPAI 对接对准十字 + 切换参考控制点 + VesselView + MechJeb）、`MAS_ASET_FDAI-01` 对接姿态球与快捷对接控制条（`Target` / `AntiTarget` / `KILLROT` / `ClearTarget`）。
- **Reviva 四槽位实时切换**（VAB/SPH 或飞行中随时切换）：
  1. `OV-100 MEDS 顶级玻璃座舱 (7座)`（默认）
  2. `DE_MK3 + MAS 玻璃座舱 (4座)`
  3. `OV-100 原版 (7座)`
  4. `DE_MK3 (RPM) 座舱 (4座)`

## 依赖
- ModuleManager
- Shuttle Orbiter Construction Kit (`Benjee10_shuttleOrbiter`)
- AvionicsSystems (`MOARdV`) + ASET Props / Avionics
- Reviva + B9PartSwitch
- （可选）DE_IVAExtension（用于 `DE_MK3` 备选槽位）、RasterPropMonitor、FreeIva

## 安装
将 `GameData/OV100_MEDS_MAS_IVA` 复制到 KSP 安装目录的 `GameData/` 下即可（如果曾安装 `JNSQ_ShuttleBalance/zz_OV100_Reviva_DE_MAS.cfg`，请将其删除以避免冲突）。

## 许可证
[STARM Noncommercial License 1.0](LICENSE)。第三方 mod（SOCK、MOARdV/MAS、ASET、DE_IVAExtension、Reviva）保留其原有许可证，本仓库不包含第三方二进制或模型资产。
