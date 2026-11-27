# 404 Virus Hunter — UE5 音频集成指南 (Unreal Engine 5 Audio Integration)

本指南面向 72 小时 Game Jam 快速开发，针对 `06_Processed_UE5/` 中已统一转换为 **48000 Hz / 16-bit PCM WAV** 的素材，提供可直接落地的导入配置、资产命名、MetaSound / Sound Cue 节点设计与蓝图触发逻辑。

---

## 1. UE5 导入与基础架构建议

### 1.1 Content 目录结构
建议将 `06_Processed_UE5/` 直接拖入 UE5 的 `Content/Audio/Waves/`，并按模块建立逻辑目录：
```text
Content/Audio/
├── Classes/          (SC_Master, SC_Weapons, SC_System, SC_Ambience, SC_Music)
├── Concurrency/      (CON_MouseFire, CON_KeyboardHit, CON_SystemGlitch)
├── MetaSounds/       (MS_Keyboard_Melee, MS_Mouse_Gun, MS_CPU_Fan, MS_BGM_Controller)
└── Waves/            (直接导入 06_Processed_UE5/*.wav)
```

### 1.2 导入与压缩设置
- **单次短音效（Mono SFX）**：保留默认 `ADPCM` 或 `PCM`；`Looping = False`。
- **风扇与环境循环（Stereo Ambience）**：在 Sound Wave 资产中勾选 `Looping = True`。
- **BGM（Stereo Music）**：勾选 `Looping = True`，`Loading Behavior Override = Prime on Load`（避免切换战斗状态时掉帧卡顿），分配至 `SC_Music` Sound Class。

### 1.3 Sound Concurrency（并发限制，防止爆音）
- `CON_MouseFire`: `Max Count = 4`, `Resolution Rule = Stop Oldest`, `Volume Scale Mode = Distance`（鼠标连点扫射不炸麦）。
- `CON_SystemGlitch`: `Max Count = 3`, `Resolution Rule = Prevent New`（防止多个弹窗同时报错导致失真）。

---

## 2. 键盘近战系统 (`MS_Keyboard_Melee` / Sound Cues)

### 2.1 推荐资产命名与绑定
- `SC_Keyboard_Swing`（或 MetaSound `MS_Keyboard_Swing`）
  - 素材池：`SFX_Keyboard_Swing_01..03.wav`
  - 参数：Random Pitch `0.93 – 1.07`，Random Volume `0.90 – 1.00`
- `SC_Keyboard_Hit`
  - 轻/普通攻击池：`SFX_Keyboard_Hit_01.wav`, `SFX_Keyboard_Hit_02.wav`, `SFX_Keyboard_Hit_05.wav`
  - 重击：`SFX_Keyboard_Hit_03.wav`
  - 连续攻击/连打技：`SFX_Keyboard_Hit_04.wav`
- `SC_Keyboard_Critical`
  - 素材池：`SFX_Keyboard_Critical_01..03.wav`

### 2.2 蓝图 / 动画通知触发逻辑
1. **挥动前摇 (`AnimNotify_PlaySound`)**：绑定 `SC_Keyboard_Swing`，在挥拍动画 20% 帧触发。
2. **命中判定 (`OnMeleeHit` 事件)**：
   - 若 `bIsCritical == true`：在命中点调用 `Play Sound at Location` 播放 `SC_Keyboard_Critical`，同时额外叠加一次短促的 `SFX_System_Glitch_02.wav`（`Volume = 0.45`）增强病毒受击故障感。
   - 若 `ComboCount >= 3`：播放 `SFX_Keyboard_Hit_04.wav`（连续敲击反馈）。
   - 否则：根据蓄力/伤害值在普通池与 `SFX_Keyboard_Hit_03.wav` 间切换。

---

## 3. 鼠标枪系统 (`MS_Mouse_Gun`)

### 3.1 MetaSound 推荐结构（极速响应感）
为了兼顾“实体鼠标微动清脆感”与“电子子弹发射感”，提供两种方案：
- **快速方案（直接使用已合成版本）**：
  - `SC_Mouse_Fire` 随机抽取 `SFX_Mouse_Fire_01..03.wav`（均已精确对齐 10–12ms 鼠标微动 + 电子发射层），`Pitch Modulation = 0.96 – 1.04`。
  - 重型右键蓄力射击：使用 `SFX_Mouse_Fire_06.wav`。
- **进阶 MetaSound 分离方案（推荐）**：
  - 输入 `OnPlay` 同时触发两路 `Wave Player`：
    1. **Click 层**：随机播放 `SFX_Mouse_Click_01 / 03 / 04.wav`（0ms 零延迟，保证玩家按下左键瞬间有极脆的物理反馈）。
    2. **Fire 层**：经 `Delay (0.010s)` 后随机播放 `SFX_Mouse_Fire_04 / 05.wav`，随连续射击热度参数 `Heat (0..1)` 将 `Pitch Shift` 从 `0` 线性微升至 `+2.5` 半音。
  - **松开左键 (`OnRelease`)**：播放 `SFX_Mouse_Click_02.wav`（真实鼠标微动抬起声，`Volume = 0.35`）。
- **命中与换弹**：
  - 子弹命中病毒：`Play Sound at Location` -> `SC_Mouse_Impact`（`SFX_Mouse_Impact_01..03.wav`）。
  - 弹匣耗尽/充能换弹：`SC_Mouse_Reload`（`SFX_Mouse_Reload_01..02.wav`）。

---

## 4. 电脑风扇与硬件负载动态系统 (`MS_Ambience_CPU_Fan`)

### 4.1 暴露参数
- `CPU_Load` (`Float`, 范围 `0.0` 到 `1.0`，由游戏内当前病毒数量 / 系统崩溃进度实时驱动)
- `bPowerFluctuating` (`Bool`, 系统濒临崩溃时触发电流闪烁)

### 4.2 MetaSound 图表逻辑
1. 并行常驻 4 个循环 `Wave Player`（`Loop = True`）：
   - `Idle`：`SFX_Fan_Idle_01.wav`
   - `Medium`：`SFX_Fan_Medium_01.wav`
   - `Overload`：`SFX_Fan_Overload_01.wav`
   - `ServerRoar`：`SFX_Fan_Overload_02.wav`
   - `ElectricalHum`：`SFX_Ambience_Electrical_01.wav`
2. **三段交叉淡化 (`Map Range Clamped`)**：
   - `CPU_Load 0.0 -> 0.4`：`Idle` 增益 `1.0 -> 0.2`，`Medium` 增益 `0.0 -> 0.85`
   - `CPU_Load 0.4 -> 0.85`：`Medium` 增益 `0.85 -> 0.3`，`Overload` 增益 `0.0 -> 1.0`
   - `CPU_Load 0.70 -> 1.0`：渐入 `ServerRoar`（`0.0 -> 0.75`）与 `ElectricalHum`（`0.2 -> 0.6`），并将总 `Overload` 轨道的 `Pitch Shift` 从 `0` 缓升至 `+3.0` 半音。
3. **崩溃预警事件**：当 `CPU_Load > 0.90` 时，每 `3–6` 秒随机触发 `SFX_Ambience_Electrical_02.wav` 与 `SFX_System_Glitch_03.wav`。
4. **关卡开场**：玩家进入电脑系统时播放 `SFX_System_Boot_01.wav`（CRT 开机），随后衔接 `SFX_System_Boot_02.wav`（拨号握手）切入战斗。

---

## 5. 404 过载状态与自适应 BGM 系统 (`MS_BGM_SystemState`)

### 5.1 推荐曲目分配（优先零版权摩擦方案）
| 游戏状态 | 首选曲目（零署名 / 无 SA 限制） | 备选曲目 |
| :--- | :--- | :--- |
| **普通战斗 (`Combat`)** | `BGM_Combat_01.wav` (*Noisy Battle*, CC0) 或 `BGM_Combat_03.wav` (*Lo-fi Chiptune Glitch DnB*, CC0) | `BGM_Combat_02.wav` (*Dynamic Glitch*, Pixabay — 注意 YouTube Content ID) |
| **Boss 战 (`Boss`)** | `BGM_Boss_02.wav` (*Caustic Chip*, CC-BY 4.0 — 需署名) | `BGM_Boss_01.wav` (*Digital Rupture*, Pixabay — AI 生成) |
| **系统过载 (`Overload`)** | `BGM_Overload_01.wav` (*Glitch Stairs*, CC0) | `BGM_Overload_02.wav` (*Glitchy Battle Dirty*, CC-BY-SA 3.0 — 需署名与 SA) |

### 5.2 MetaSound 状态切换与“合法 Windows Error Remix”叠层
1. **状态平滑切换**：
   - 使用 `AudioComponent` 挂载 `MS_BGM_SystemState`，暴露 `Int32` 输入 `MusicState`（`0=Combat`, `1=Boss`, `2=Overload`）。
   - 用 `InterpTo`（插值时间 `1.2s`）驱动各轨道 `Stereo Mixer` 增益，实现无缝过渡。
   - 当从 `Combat` 切入 `Overload` 时，触发一次性过渡音效 `SFX_System_Glitch_05.wav`（`glitch-stutter-riser`）或 `SFX_System_Error404_04.wav`（警报）。
2. **404 过载报错节奏叠加器（合法替代 Windows Error Remix）**：
   - 在 `MS_BGM_SystemState` 内添加一个 `Trigger Repeat` 节点，周期设为 `0.214s`（约 140 BPM 十六分/八分律动），通过 `Trigger Filter`（概率 `0.25`，仅在 `MusicState == 2` 时打开）随机触发 `SFX_System_Error404_02.wav`、`SFX_System_Error404_03.wav`、`SFX_System_UI_01.wav`。
   - 经 `Stereo Delay`（1/8 拍回声，Feedback `0.25`，Wet `0.2`）后混入总输出（`-9 dB`），即可实时生成极具辨识度的“404 系统报错 Glitch Breakbeat”高潮段落。
3. **玩家阵亡 / 蓝屏 (BSOD)**：
   - 立即将 `MusicState` 静音（`FadeOut 0.1s`），依次播放 `SFX_System_Crash_02.wav`（卡死缓冲音 0.8s）-> `SFX_System_Crash_01.wav`（系统崩溃）-> `SFX_System_Crash_04.wav`（故障断电）。
