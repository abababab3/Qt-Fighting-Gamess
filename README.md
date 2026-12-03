# 格斗竞技场 · Qt Fighting Games

基于 **Qt 6 / C++** 的 2D 像素格斗游戏，课程大作业项目。

800×600 逻辑画布、固定 16ms 战斗 tick，支持本地双人对战、与电脑对战、木桩练习三种模式，
4 个可选角色、3 张场景，带护盾/破防、完美格挡反击、瞬身接续和打击顿帧。

---

## 特性

- **4 个角色**，每人一套独立技能与完美格挡反击技，帧图尺寸与突进姿势各不相同
- **护盾 + 破防闭环**：格挡吃削减伤害但不致死，盾被打空进入长硬直且强制松开格挡键
- **完美格挡 → 反击**：举盾瞬间挡下攻击可转入专属反击技
- **瞬身**：双击方向键短距位移，带无敌帧；落地前接攻击=突进追击，接技能=强化版
- **打击反馈**：命中顿帧、震屏、命中火花、击退与受击闪白
- **游戏内选人面板**：覆盖在画布上的自绘界面（不是独立窗口），三种模式共用
- **角色化 AI**：`Personality` 参数表驱动，骑士有专属"防反 + 拆盾"性格，其余角色沿用通用性格
- **可改键位**，保存在 `QSettings`，重开游戏仍生效
- **判定框调试**：`F12` 叠加受击框 / 攻击框 / 技能框

---

## 角色

| 角色 | 帧图 | 技能 | 完美格挡反击 | 定位 |
| --- | --- | --- | --- | --- |
| Martial Hero | 200² | 剑气 | 截刃 | 中距离剑客，远程消耗，起手更快 |
| Hero Knight | 180² | 落雷 | 铁壁震斩 | 拆盾特化，盾碎后一刀吃满伤害 |
| 夜梭（Ninja） | 180² | 留影 | 断线反掷 | 远程牵制，分身换位、留影补投 |
| 青篁（Wind Parasol） | 180² | 借风 | 旋伞挑空 | 短按借风起飞、长按纳风接弹，空中缓降可接斜扫 |

角色的全部差异收敛在三件事：精灵资源、技能系数值表、突进图集的列号与锚点。
换角色本质是重新装配一个 `Fighter` + `PlayerLogic`。

---

## 操作

### 默认键位

| 动作 | 1P | 2P |
| --- | --- | --- |
| 左 / 右移动 | `A` / `D` | `←` / `→` |
| 跳跃 | `W` | `↑` |
| 快速下落 | `S` | `↓` |
| 攻击 | `J` | `1` |
| 格挡（按住） | `K` | `2` |
| 技能 | `L` | `3` |

键位可在主菜单「键位设置」里改，两个玩家共 14 个键位自动查重。

### 通用

| 按键 | 作用 |
| --- | --- |
| 双击左/右 | 瞬身（240ms 内二次按下） |
| `Esc` | 返回主菜单 |
| `F12` | 显示/隐藏判定框 |
| `空格` | 结算界面「再战一局」 |
| `R` | 木桩练习：重开一回合 |
| `T` | 木桩练习：切换木桩行为（站桩 / 举盾 / 还手） |

主菜单与选人面板都可纯键盘操作：`↑↓`/`←→` 切换，`空格`/`回车` 确认，`Esc` 返回。

---

## 玩法机制

### 护盾与破防

- 护盾上限 **100**，HUD 血条下方青色细条
- 格挡时仍吃 **25%** 削减伤害，但永不致死
- 每 **8 tick** 回 1 点，约 12.8s 回满；破防硬直期间不回盾
- 盾归零 → **56 tick（约 0.9s）** 破防硬直，期间完全失防、吃满伤害，并强制清掉格挡键状态
  （按住不放必须松手重按才能再举盾）

### 完美格挡与反击

- 举盾后 **6 tick** 内挡下攻击判定为完美格挡，随后 **36 tick** 内可接专属反击技

### 瞬身

- 双击方向键触发，位移 **108px**，240ms 内二次按键有效
- 冷却 **80 tick**，起手带 **4 tick** 无敌
- 瞬身后 **28 tick** 内：按攻击 = 突进追击，按技能 = 强化技能

### 打击反馈

- 命中顿帧：普通命中 4 帧、技能 7 帧、破防 8 帧，顿帧期间物理逻辑暂停只重绘
- 震屏 1–5px 按伤害强度分级
- 击退初速与破盾值独立于伤害单独标定，重招把人打得更远、拆盾更快

防御闭环的完整设计说明（含判定修复记录与已知问题）见 [`GUARD_AND_HITFEEL.md`](GUARD_AND_HITFEEL.md)。

---

## 模式与场景

| 模式 | 说明 |
| --- | --- |
| 本地双人对战 | 1P / 2P 各自选角色，头顶标红 `1P`、蓝 `2P` |
| 与电脑对战 | 玩家选角色后再选电脑角色。电脑四个角色都能用，其中骑士有一套专属"防反+拆盾"性格，其余角色沿用通用性格 |
| 木桩练习 | 单步选人后直接开练，木桩可切站桩 / 举盾 / 还手三种行为 |

| 场景 | 地形 |
| --- | --- |
| 月夜擂台 | 夜色平地，无平台，纯正面对拼 |
| 竹影栈台 | 三段错落栈台，窄道近身与绕背 |
| 赤岩峡谷 | 左右两段高台，高差明显，利于追击 |

每张场景有独立 BGM，菜单与木桩练习共用一首；音乐可在主菜单静音或调音量。

---

## 构建

### 依赖

- Qt **6.5+**（`Core` / `Widgets` / `Multimedia`）
- CMake **3.19+**
- C++17 编译器（MinGW 11+ 或 MSVC 2019+）

### Windows（MinGW + Ninja）

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_PREFIX_PATH=C:/Qt/6.5.3/mingw_64
cmake --build build
```

生成的 `build/Qt-fighting-games.exe` 还需要 Qt 运行库：

```bash
C:/Qt/6.5.3/mingw_64/bin/windeployqt.exe --release build/Qt-fighting-games.exe
```

> 若 `windeployqt` 报 `Unable to find the platform plugin`，手动确保
> `platforms/qwindows.dll`、`multimedia/`（ffmpeg 或 windows 后端）与 Qt6 的
> `Core/Gui/Widgets/Multimedia/Network` DLL 与 exe 同目录。

### MSVC

```bash
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DCMAKE_PREFIX_PATH=C:/Qt/6.5.3/msvc2019_64
cmake --build build --config Release
```

源文件带中文注释，MSVC 需要 `/utf-8`（已在 `CMakeLists.txt` 里配好）。

### 资源

所有精灵图与音频通过 `qt_add_resources` 编译进可执行文件，**不需要外部素材目录**，
拷贝单个 exe（加 Qt 运行库）即可运行。

---

## 项目结构

| 文件 | 作用 |
| --- | --- |
| `mainwindow.cpp/.h` | 主窗口：状态机、输入映射、战斗主循环、场景合成 |
| `fighter.cpp/.h` | 角色实体：精灵帧、alpha 包围盒、状态与绘制 |
| `hero.cpp/.h` | 角色定义（`HeroKind` / `HeroTraits`）与资源装配 |
| `playerlogic.cpp/.h` | 战斗逻辑：攻击、格挡、破防、反击、瞬身、受击 |
| `combatskill.cpp/.h` | 技能数值表（起手、持续、冷却、伤害、破盾、击退） |
| `ninja.cpp/.h` | 忍者的飞道具与分身 |
| `blink.cpp/.h` | 瞬身判定、拖尾与接续窗口 |
| `stage.cpp/.h` | 场景、平台碰撞与物理 |
| `gameui.cpp/.h` | HUD、菜单、结算、场景背景、特效绘制 |
| `heroselectpanel.cpp/.h` | 选人面板（几何 + 绘制 + 命中测试） |
| `computerplayer.cpp/.h` | 逐角色 AI 与 `Personality` 参数表 |
| `keybindings.cpp/.h`、`keysettingsdialog.cpp/.h` | 键位存储与设置界面 |
| `backgroundmusic.cpp/.h` | BGM 播放与音量 |
| `res/` | 角色精灵图集（200² / 180² 帧） |
| `audio/` | 音效与 BGM，授权见 `audio/MUSIC_CREDITS.md` |

---

## 扩展

### 加一个角色

1. `hero.h` 的 `HeroKind` 加枚举值，同步 `HeroCount`
2. `hero.cpp` 的 `heroTraits()` 加一行（技能系、帧尺寸、突进图集列、资源前缀）
3. `hero.cpp` 的 `loadHeroAssets()` 加资源装配分支
4. `computerplayer.h` 的 `personalityFor()` 加一组 AI 参数

选人面板按 `HeroCount` 自动铺卡片，不需要改布局。

### 调平衡

| 想改什么 | 改哪里 |
| --- | --- |
| 技能伤害 / 破盾 / 击退 / 冷却 | `combatskill.h` 的 `skillSpec()` |
| 普攻伤害、护盾上限、破防时长、回盾速度 | `playerlogic.h` 顶部常量 |
| 瞬身距离、冷却、无敌帧 | `blink.h`、`playerlogic.h` |
| AI 反应速度、举盾概率、拆盾倾向 | `computerplayer.h` 的 `Personality` |
| 角色帧尺寸与站位 | `hero.cpp` 的 `heroTraits().frameSize`（起始高度由它推导） |

> 改「举盾朝向」时注意两处对称：玩家侧在 `MainWindow::gameLoop()` 的 `moveHuman`，
> AI 侧在 `ComputerPlayer::update()`。只改一边会出现"玩家能转身、电脑不能"的漏洞。

---

## 已知限制

- 仅在 Windows + Qt 6.5.3 / MinGW 13.1 上实测；macOS / Linux 未验证
- 仅本地对战，无网络联机
- AI 是规则驱动（反应延迟 + 概率），不是搜索或学习型
- 精灵图为固定帧尺寸的整图，换素材需要保证帧宽一致

---

## 素材与授权

- 背景音乐来自 OpenGameArt / Freesound，逐曲授权与改动说明见 [`audio/MUSIC_CREDITS.md`](audio/MUSIC_CREDITS.md)（CC0 1.0 / CC BY 3.0）
- 角色精灵图、技能特效、界面绘制为项目自制（程序绘制的矢量/位图混合）
- 音效为项目内使用素材

---

## 贡献者

| 账号 | 主要方向 |
| --- | --- |
| [ababab3](https://github.com/abababab3) | 战斗核心、场景、角色与整体架构 |
| [bjxj13c](https://github.com/bjxj13c) | 玩法扩展与界面 |
| [xvxiao30509899](https://github.com/xvxiao30509899) | 护盾/破防、打击感、防御朝向 |
| [AkiraChan86](https://github.com/AkiraChan86) | 角色抽象、选人面板、逐角色 AI、头顶标签与渲染修正 |
