# HitAccuracy —— R5Reloaded 客户端命中率统计插件

> **使用范围**：本插件只在 **1v1 与部分 flowstate 模式**下做过验证。**其他模式请勿使用**——那些模式没有相同的回合边界信号，可能导致报错、弹窗错乱或统计结果完全不准。

一个纯客户端的 R5Reloaded 脚本插件，用来自动统计**本回合 / 整场比赛**里自己每一把枪的命中率，并在回合结束时弹窗、在比赛结束时汇总。

- 插件目录：`HitAccuracy/`
- 唯一脚本：`scripts/vscripts/cl_hit_accuracy.gnut`（`When: CLIENT`）
- 输出：回合结束弹窗 + 控制台 `[HA]` 日志；可用 `hap_print 1` 随时手动 dump
- 文档基准：本文描述的逻辑对应 `cl_hit_accuracy.gnut` **2026-12-12 18:24** 的内容（43357 字节）。之后该文件只补过一轮中文说明性注释（不改逻辑），所以行号会继续漂移；**函数名与常量名是稳定锚点**。

---

## 0. 安装与启用

1. 把整个 `HitAccuracy` 目录放进游戏目录下的 `mods` 文件夹，最终路径是 `…/mods/HitAccuracy/`——进去应当直接看到 `mod.vdf` 和 `scripts/`，不要再套一层同名目录。
2. 打开同级的 `…/mods/mods.vdf`，在 `ModList` 块里加一行：

   ```
   "HitAccuracy" "1"
   ```

3. 启动游戏，在控制台输入 `hap_ready` 检查加载结果：`2` = 已加载且初始化完成；`1` = 入口跑到了但初始化没走完；`0` = 压根没加载（先检查第 2 步那一行）。
4. 停用插件：把那一行改成 `"HitAccuracy" "0"`，或者直接删掉该行。
5. 卸载：删掉 `mods/HitAccuracy/` 目录，并移除 `mods.vdf` 里对应的那一行。

---

## 1. 要解决的问题

对枪训练需要的不是赛后那一个"总命中率"，而是**每一回合、每一把枪**的即时反馈：

1. Apex 自带的赛后统计只有命中数与伤害总量，没有 per-weapon 命中率，也没有回合级粒度。
2. 1v1 / FSDM 这类模式一局会打几十个 duel，需要"这一把 duel 我打得怎么样"的即时结论，而不是整场平均。
3. 客户端能拿到的原始信息很少：没有"这发子弹打中了谁"的事件，只有"本地玩家对某个实体造成了伤害"的事件；而且**该事件不携带伤害数值**。

所以插件的核心不是"读统计"，而是**用几个可观测的代理信号重建命中率**，并且在重建过程中保证不会把不属于本武器的伤害算进来。

---

## 2. 整体设计思路

### 2.1 三个代理指标

| 指标 | 观测来源 | 物理含义 |
| --- | --- | --- |
| 射击次数 `shots` | 主手武器**主弹匣弹药量的减少量** | 一次扣扳机 = 消耗 1 个弹匣单位（霰弹也是 1），所以霰弹的 `shots` 是"发数"而不是"弹丸数" |
| 命中次数 `hits` | **伤害回调的调用次数** | 一次回调 = 一发子弹命中（单发武器语义） |
| 霰弹伤害 `dealt` | 受害者**总血量（health + shield）在采样窗口内的下降量** | 一次扣扳机打出 N 颗弹丸，只能拿到"总共削了多少血" |

### 2.2 四条不能破的不变量

1. **命中必须先有"射击信用"**（shot credit）。只有本回合、本武器、且在 `hap_window_ms`（默认 400ms）之内真的开过枪，才允许记一次命中。这条是防止"敌人被技能 / DoT / 坠落 / 队友 / 我换的另一把枪"打掉血，却吃掉我已经打空的弹药信用。
2. **单发武器每回合命中数不得超过该武器射击数**（`rWHits[w] <= rWShots[w]`）。这是命中率的硬天花板，100% 就是 100%。
3. **霰弹不参与命中计数，单发武器不参与伤害计数**。两套指标各自独立累计，绝不互相折算（见第 5.5 节）。
4. **结算只发生一次，并且发生在"回合真的结束的那一刻"**。回合结束用 `roundActive` 去重，事件（`pendingEnd`）先登记、下一帧再统一结算，避免在遍历采样数组时重入结算。

### 2.3 数据流

```
        引擎回调（事件驱动，一次事件一次调用）
          AddLocalPlayerDidDamageCallback ─→ HA_OnDidDamage ──→ HA_AddHit / 采样表登记
          AddCallback_OnYouDied           ─→ HA_OnYouDied   ──→ HA_EndRound(SELF_DOWN)
          AddCallback_OnYouRespawned      ─→ HA_OnYouRespawned ─→ 结束旧回合 + 开新回合
          AddCallback_GameStateEnter(*)   ─→ HA_OnGameStateEnter ─→ HA_ConsiderGameState

        HA_Watcher（唯一的轮询线程，每帧一次）
          ├─ [0.1s] HA_PollTriggers        convar 触发 hap_print / hap_reset
          ├─ 实体门（GetLocalClientPlayer，一帧取一次，往下传）
          ├─ [1.0s] HA_Beat               心跳 + HA_RefreshSettings（缓存 convar）
          ├─ [0.05s] HA_PollRoundSignals  HA_PollFsdmState / HA_Poll1v1State / HA_PollRoundTimer
          ├─ HA_ConsiderGameState         幂等：与引擎回调共用同一入口
          ├─ HA_PollLifeState             自己血量归零 → pendingEnd = SELF_DOWN
          ├─ HA_AttributeDamage           采样血量差 → 霰弹伤害 / pendingEnd = KILL
          ├─ HA_PollShots                 弹匣差值 → HA_AddShots（发放信用）
          └─ pendingEnd 结算              → HA_EndRound（此刻才弹窗）

        HA_OnDidDamage 里同步完成：过滤 → 计命中 → 登记/刷新受害者采样基线
```

> 只有"必须跟帧"的两件事保留在帧率上：**弹匣差**（射击检测）和**命中结算**（伤害回调）。能容忍晚一个 tick 的（控制台触发、回合信号 net var、convar 缓存）各自挂一个计时器。

---

## 3. 文件与加载

| 文件 | 作用 |
| --- | --- |
| `mod.vdf` | 插件清单：`name` / `id` / `version`，以及**全部 ConVar 的声明**（默认值、范围、`ARCHIVE|RELEASE` 标志） |
| `scripts/vscripts/scripts.rson` | `When: "CLIENT"` + 脚本列表，声明本插件只加载到客户端脚本域 |
| `scripts/vscripts/cl_hit_accuracy.gnut` | 全部实现，整体被 `#if CLIENT … #endif` 包裹 |

入口是 `global function ClientCodeCallback_HitAccuracy_ModInit()`：R5Reloaded 按约定名在客户端 VM 初始化后调用它。该函数只做这几件事：

1. `SetConVarInt("hap_ready", 1)` —— 证明入口被执行过（控制台可读，不依赖 `printt`）。
2. `HA_RefreshSettings(Time())` —— `mod.vdf` 里的 convar 此时都已注册，先把它们缓存进 `file`。
3. 注册 `AddLocalPlayerDidDamageCallback`，并 `thread HA_Watcher()`。
4. 用独立线程注册其余引擎回调（`HA_RegisterLifeCallbacks` / `HA_RegisterGameStateCallbacks`），最后 `hap_ready = 2`。

> `hap_ready` 的两级取值（1 = 进过入口、2 = 初始化完成）是最省事的"插件到底跑没跑起来"探针。

---

## 4. 模块与函数分层

### A. 入口与回调注册

| 函数 | 职责 |
| --- | --- |
| `ClientCodeCallback_HitAccuracy_ModInit` | 引擎约定的客户端 mod 入口；置 `hap_ready`、注册伤害回调、拉起轮询线程 |
| `HA_RegisterLifeCallbacks` | 注册 `AddCallback_OnYouDied` / `AddCallback_OnYouRespawned` |
| `HA_RegisterGameStateCallbacks` | 逐个注册 `AddCallback_GameStateEnter`：`Playing`、`SuddenDeath`、`WinnerDetermined`、`Epilogue`、`Postmatch`、`SwitchingSides`、`Prematch`、`WaitingForPlayers` |
| `HA_OnDidDamage` | **伤害回调本体**：过滤非枪支伤害 → 记命中 → 登记/刷新受害者采样基线 |
| `HA_OnYouDied` | 自己死亡 → `HA_EndRound("SELF_DOWN", true)` |
| `HA_OnYouRespawned` | 重生 → 结束旧回合 + 开始新回合（0.5s 内重复触发忽略） |
| `HA_OnGameStateEnter` | 转调 `HA_ConsiderGameState("callback")` |

### B. 每帧轮询（单线程 + 分级节流）

只有一个轮询线程 `HA_Watcher`，内部按"必须跟帧 / 可以晚一个 tick"分档：

| 函数 | 职责 |
| --- | --- |
| `HA_Watcher` | 主循环。`WaitFrame()` → 取 `Time()` 与本地玩家（一帧一次，往下传） → 按各自计时器调用触发器 / 心跳 / 回合信号 → `HA_ConsiderGameState` / `HA_PollLifeState` / `HA_AttributeDamage` / `HA_PollShots` → 结算 `pendingEnd` |
| `HA_PollTriggers` | 每 `HA_TRIGGER_POLL`（0.1s）读一次 `hap_print` / `hap_reset` 并复位（客户端脚本无法注册控制台命令，只能这样触发） |
| `HA_Beat` | 每 1s 写 `hap_beat` / `hap_gs` 作为心跳；并顺带触发 `HA_RefreshSettings` |
| `HA_RefreshSettings` | 每 `HA_SETTINGS_POLL`（1s）把 `hap_enabled` / `hap_debug` / `hap_window_ms` 拷进 `file.enabled/debug/window`，热路径不再查 convar |
| `HA_PollRoundSignals` | 每 `HA_SIGNAL_POLL`（0.05s）：解锁 net var（一次性）后轮询 FSDM / 1v1 / 回合计时器 |
| `HA_PollFsdmState` | 全局 `FSDM_GameState`（0 = 回合进行中，1 = 进下一回合） |
| `HA_Poll1v1State` | 本地玩家 `FS_1v1_PlayerState`，**任何跳变**都当作边界 |
| `HA_PollRoundTimer` | `flowstate_DMRoundEndTime`（>0 运行中，<0 明确清空，0 忽略） |
| `HA_ConsiderGameState` | 游戏状态转移的**唯一**处理入口，引擎回调与每帧轮询共用，靠 `file.lastGameState` 去重 |
| `HA_PollLifeState` | 记录首次存活时间（给解锁兜底用）；自身 `IsAlive` / 总血量归零 → `pendingEnd = SELF_DOWN` |
| `HA_AttributeDamage` | 倒序遍历采样数组：先 flush 血量差，再剔除失效/死亡/超窗的受害者 |
| `HA_PollShots` | 读主手武器弹匣数，与上一次差值比较，掉弹即 `HA_AddShots`；换枪时在此缓存类名 |

### C. 命中与射击采集

| 函数 | 职责 |
| --- | --- |
| `HA_AddShots` | 结算一次扣扳机：累加 `rWShots` / `mWShots` / `rShots` / `mShots`，刷新"最后开火的武器与时间"，并给该武器充值 `file.credit` |
| `HA_AddHit` | 结算一次命中：三道闸（霰弹排除 / 信用新鲜度 / 每回合射击上限）通过后 `+1` 并扣 1 点信用 |
| `HA_AddShellDamage` | 累加霰弹实测伤害，并记录"单次采样最大下降"用于手改表校准 |
| `HA_AttributionWeapon` | 归因：窗口内最后开火的那把枪；否则退回当前手持武器 |
| `HA_ActiveWeaponName` | 取当前主手武器类名，取不到返回 `"unknown"` |
| `HA_EnsureWeapon` | 惰性建表（`shots` / `hits` 两张表同时建键） |
| `HA_ShellFull` | `HA_ShellFullDamage` 的缓存读取器（每个武器名只做一次字符串比较） |
| `HA_FindWatch` / `HA_AddWatch` / `HA_RemoveWatch` / `HA_ClearWatch` | 受害者采样表（5 个并行数组）的查找、追加、**交换删除**、清空 |
| `HA_FlushWatch` | **采样核心**：把一次血量下降翻译成"霰弹伤害"，血量为 0 时登记 `pendingEnd = KILL`，返回"该条目是否保留" |
| `HA_FlushAllWatch` | 结算前把所有受害者剩余的血量差一次性吃掉 |
| `HA_PlayerHP` | `health + shield`（采样表里只有玩家，所以不再做 `IsPlayer()` 分支） |

### D. 边界判定与结算

| 函数 | 职责 |
| --- | --- |
| `HA_BeginRound` | 开新回合：`roundActive` 去重、`matchEnded` 则重置比赛、清空本回合表、重置弹匣基线（`lastWeapon`/`lastClip` 故意不清，避免把换枪那一帧当射击） |
| `HA_EndRound` | 结束回合：清 `roundActive`、`FlushAllWatch` + `ClearWatch`、不变量自检、空回合回收编号、`HA_PrintRound` |
| `HA_FinishMatch` | 比赛结束：`matchEnded = true`，若还在回合中先收回合（不弹窗），再 `HA_PrintMatch` |
| `HA_ResetMatch` | 清空整场累计（比赛级表 + 回合号归零） |
| `HA_ResetAll` | `hap_reset` 用：比赛累计 + 当前回合 + 采样表全清 |
| `HA_StateIsActive` / `HA_StateIsMatchOver` / `HA_StateName` | 游戏状态分类与可读名（日志与诊断用） |
| `HA_RoundEndPath` / `HA_AliveFlag` | 日志辅助：这次是"直接重生开下一回合"还是"先退回大厅/结算再开"；当前是否存活 |
| `HA_EntitiesReady` / `HA_CanReadNetVars` | 实体门 / net var 门（见第 7.2 节） |

### E. 输出

| 函数 | 职责 |
| --- | --- |
| `HA_Pct` | 整数百分比，`shots <= 0` 返回 `"--"` |
| `HA_DmgPct` | 伤害百分比，`maxDamage <= 0` 返回 `"--"`，**不做 100% 截断** |
| `HA_Breakdown` | **单遍**遍历武器表，同时产出"每把枪一行"的文本与霰弹三个聚合（发数 / 满伤害分母 / 实测伤害分子） |
| `HA_DumpShellCalibration` | 调试专用：打印手改表的校准行（表值 vs 实测最大单次下降） |
| `HA_PrintRound` / `HA_PrintMatch` | 组装标题/副标题/明细，`printt` + 可选弹窗；单发口径用 `总射击数 - 霰弹发数` |
| `HA_Popup` | 公告（sweep 样式）输出，抢占式 |
| `HA_PrintReport` | `hap_print 1` 的诊断 dump：一行状态串（含 FSDM / 1v1 / 计时器 / 心跳 / 回合号）+ 当前回合 + 整场 + 弹窗 |
| `HA_ShellFullDamage` | **手改表**：单次扣扳机的满弹丸伤害（见第 5.4 节） |
| `HA_ShortName` | 去掉 `mp_weapon_` 前缀，仅用于显示（带缓存） |
| `HA_Enabled` / `HA_DebugOn` / `HA_MinShots` / `HA_Dbg` | 设置读取（前两个读缓存字段）与调试打印门 |

### F. 文件顶部的常量（按用途分组）

| 常量 | 值 | 用途 |
| --- | --- | --- |
| `HA_DF_EXPLOSION` / `HA_DF_MELEE` / `HA_DF_DOOMED` | 2048 / 4096 / 268435456 | damage flags，内联以免编译期依赖 `codeconsts_client.txt` |
| `HA_1V1_MATCH_START` / `HA_1V1_SEQUENCE` | 2 / 4 | `e1v1State` 的数值抄本，避免在地图未加载 flowstate 脚本时引用枚举名 |
| `HA_IGNORE_GRACE` | 0.15s | 非枪械伤害后静音血量采样的时长 |
| `HA_UNLOCK_FALLBACK` | 5.0s | 游戏状态永远读不到 `Playing` 时，靠"存活满 5 秒"解锁 net var |
| `HA_SIGNAL_POLL` | 0.05s | 回合信号 net var 的轮询周期 |
| `HA_TRIGGER_POLL` | 0.1s | `hap_print` / `hap_reset` 的轮询周期 |
| `HA_SETTINGS_POLL` | 1.0s | convar → 缓存字段的刷新周期 |

---

## 5. 命中率算法

### 5.1 射击次数：弹匣差

```
HA_PollShots():
    当前武器 != lastWeapon  →  只重定基线（lastWeaponName / lastClip），什么也不记
    同武器：delta = lastClip - 当前弹匣数
    delta > 0  →  HA_AddShots(lastWeaponName, delta, now)
```

要点：

- **换枪 / 捡枪只重定基线**。另一把枪的弹匣数和这一把无关，跨武器做差会凭空产生一大批"射击"。
- 同一帧连掉多颗（射速高于帧率、或一帧内掉线抖动）时按 `delta` 累计，不会丢；**丢失只可能发生在换枪的那一帧**。
- 霰弹扣一次扳机也只掉 1 个弹匣单位，这正是"霰弹 `shots` 是发数"的物理依据，也是后面必须单列一套口径的原因。
- 已知盲区：无弹匣 / 充能型武器、以及"弹匣数被服务器回写"的情况无法用差值区分，插件不处理。

### 5.2 单发命中：按事件计数，而不是按血量采样

`HA_AddHit` 每被调用一次最多 +1，闸门依次是：

1. **霰弹排除**：`HA_ShellFull(weaponName) > 0` 直接 `return`。霰弹的命中由伤害口径统计，绝不吃信用。
2. **信用新鲜度**：`now - creditLast > file.window`（缓存后的 `hap_window_ms`）或 `credit <= 0` → 丢弃并打日志。
3. **每回合射击上限**：`rWShots[w] <= rWHits[w]` → 丢弃并打日志（这是 100% 天花板）。

通过后：`credit--`、`rWHits[w]++`、`rHits++`，并同步到整场累计 `mWHits` / `mHits`。

**为什么按事件而不是按血量下降？** 血量采样是按帧做的，一帧内落两发只会看到一次下降；日志里 332 次伤害回调只产生 253 次可观测下降，就属于这类合并。按事件计数直接消掉了这一整类误差，并且顺手解决"最后一发打死对手、下一帧实体已失效取不到血量"的问题。

**信用的语义**：一次扣扳机给该武器 `credit += bullets`（`delta` 可以是 1，也可以是一帧内的多发）；命中消耗 1；`file.window`（默认 400ms）过期；**换到另一把枪会清零**（`weaponName != creditWeapon`）。它回答的是"我最近这一小段时间里，还有没有未兑现的、属于这把枪的子弹"。

### 5.3 霰弹：`实际伤害 / 满弹丸伤害`，允许超 100%

- 分母 = `发数 × HA_ShellFullDamage(武器)`（固定值，来自手改表）。
- 分子 = 采样期间受害者总血量的下降量之和。
- 输出为 `DMG 59%   210/352 shell damage`，**不做 100% 截断**。

**为什么允许超 100%？** 因为分母是"理论满值"，分子是"实测下降量"，两者量纲相同但来源不同：一旦采样窗口内混进了非本武器的伤害（爆炸溅射、另一把枪补的枪、DoT），分子就会超过分母。超过 100% 本身就是一个**污染信号**，把它钳到 100% 只会把"数据有问题"这件事隐藏掉。校准（第 5.4 节）也正是靠 `max single sample` 与表值的对比来发现口径不对。

**为什么分母不能"自学"？** 如果用"历史最大单次下降"当分母，命中率会永远 ≤ 100%，这个指标就退化成"这把枪我有没有打出过个人最好水平"，失去度量意义。所以分母必须是手写常量，且明示"未确认的值不要当成真值"。

### 5.4 手改表（`HA_ShellFullDamage`）

| 武器 | 满弹丸伤害 | 来源 |
| --- | --- | --- |
| `mastiff` | 8 弹丸 × 11 = **88** | 日志确认（单发扣血恰好 88） |
| `shotgun`（EVA-8） | 8 弹丸 × 7 = **56** | 社区值，**未在本 build 确认** |
| `energy_shotgun` | 10 弹丸 × 11 = **110** | 社区值，**未在本 build 确认** |
| 其它 | `0` | 即"按单发武器处理" |

校准流程：

1. `hap_debug 1`；
2. 用目标霰弹打几下；
3. 回合结束看调试行 `shell  <枪>  full=<表值>  max single sample=<实测最大单次下降>  shells=<发数>`；
4. 若 `max single sample` 明显偏离表值，改表里那个数字。

> 表值经 `HA_ShellFull` 按武器名缓存（每个名字只做一次字符串比较），**改完要重载插件 / 重进对局**才生效。

> ⚠️ **键名口径**：表的参数是 `GetWeaponClassName()` 的返回值，源码注释里写的是短名（`mastiff`）。Apex 平台脚本里武器类名普遍带 `mp_weapon_` 前缀（`mp_weapon_mastiff` / `mp_weapon_shotgun` / `mp_weapon_energy_shotgun`）。若运行时类名带前缀，这里就永远匹配不到、霰弹会落到单发口径。**上线前请用 `hap_debug` 的 `shell` 行确认一次**——这一条只能靠运行时验证，不能靠读代码断言。

### 5.5 两者为什么不混算

| | 单发武器 | 霰弹 |
| --- | --- | --- |
| 分母 | 扣扳机次数 | 发数 × 满弹丸伤害 |
| 分子 | 伤害回调次数 | 实测血量下降总量 |
| 量纲 | 次数 / 次数 | 伤害 / 伤害 |
| 上限 | 100%（硬约束） | 可超 100%（污染信号） |

混算的两条失败路径：

- 把霰弹的"1 次回调 = 1 命中"塞进 `hits/shots`：一次扣扳机最多只能记 1 命中，命中率被系统性高估（打中 1 颗弹丸就等于"全中"）。
- 把单发武器的 `shots` 放进伤害分母：单发武器没有"满弹丸伤害"，分母为 0，整列变成 `--`。

代码层面的隔离点：

- `HA_ShellFull(name) > 0` 是**唯一**的分流判据，出现在 `HA_AddHit`（霰弹直接 return）、`HA_FlushWatch`（要不要记伤害）、`HA_Breakdown`（输出哪种口径 + 聚合分流）。
- 汇总口径用减法而不是加法：`gunShots = rShots - b.shellShots`，`rHits` 天然只含单发武器，所以 `HIT = rHits / gunShots` 自洽。
- 汇总层用**总量聚合**（把每回合的分子分母相加）而不是"对每回合的百分比取平均"，避免短回合与长回合等权。

### 5.6 一轮数字长什么样

```
ROUND 3   HIT 40%
12 / 30 single shot hits
DMG 59%   210/352 shell damage
r301   40%   12/30
mastiff   DMG 59%   210/352   (4 shells)
```

---

## 6. 数据来源与限制

### 6.1 伤害回调不携带伤害数值

`AddLocalPlayerDidDamageCallback` 的回调签名是 `(entity attacker, entity victim, vector damagePosition, int damageType)` —— **没有伤害量参数**。这决定了整个实现的两条路线：

- 命中 → 只能数**事件次数**；
- 伤害 → 只能**对受害者血量做差**（`GetHealth() + GetShieldHealth()`）。

`damageType` 是位标志。插件内联了三个常量（`HA_DF_EXPLOSION 2048`、`HA_DF_MELEE 4096`、`HA_DF_DOOMED 268435456`），不从 `codeconsts_client.txt` 引入，是为了让本文件**不产生编译期文件依赖**：少了那个文件，插件连编译都过不去。爆炸 / 近战 / "已判死扣血"这三类一律不算枪械命中，也不消耗信用。

### 6.2 血量差推算的固有误差

| 误差来源 | 处理方式 |
| --- | --- |
| 一帧内多发子弹合并成一次下降 | 单发武器不依赖它（按事件计数）；霰弹只认总量，合并反而正确 |
| 近战 / 爆炸伤害晚一两帧才落到血量上 | `HA_IGNORE_GRACE`（0.15s）静音窗口：非枪械伤害后重定基线并忽略这段时间的下降 |
| 治疗 / 回盾 | 血量上升即重定基线（"回血不算 miss"） |
| 第三方（队友、环境）伤害混入 | 无法区分，这是霰弹口径可超 100% 的直接原因 |
| 受害者死亡后实体失效 | `IsValid` 检查 + 死亡当帧就 flush 并把 `KILL` 登记进 `pendingEnd` |
| 采样窗口 | 最后一次命中后 `hap_window_ms` 内继续采样，超窗即剔除该受害者 |

### 6.3 射击侧的局限

- 只统计**主手槽**（`eActiveInventorySlot.mainHand`）的弹匣。
- 换枪当帧的弹匣差不计入（换来的一样可能是别的枪的残弹）。
- 手雷 / 技能不消耗弹匣，因此天然不计入 `shots`，也不会产生信用。
- 多人混战里所有敌人的伤害共用同一张武器表（1v1 场景下正好一对一）；`attacker`/`victim` 同队或同实体的伤害被直接丢弃。

---

## 7. 回合边界

### 7.1 全部信号

一个回合在**以下任意条件最先成立时**结束，且只结束一次：

| 终止原因字符串 | 触发点 | 说明 |
| --- | --- | --- |
| `RESPAWN` | `AddCallback_OnYouRespawned` | 本 build 上最可靠的边界，赢下 duel 后也会重生；0.5s 内重复触发忽略，防"双触发把刚开的回合冲掉" |
| `SELF_DOWN` | `HA_OnYouDied` 与每帧 `HA_PollLifeState` | 只表示"我方血量归零"，不推断胜负 |
| `KILL` | `HA_FlushWatch` 里受害者总血量 ≤ 0 | 对手被打死，当帧登记、下一帧结算 |
| `GAMESTATE` | `HA_ConsiderGameState` | `eGameState` 离开 `Playing`/`SuddenDeath` |
| `FSDM_ROUND_END` | `HA_PollFsdmState` | flowstate TDM：`FSDM_GameState` 从 0 变 1 |
| `FSDM_STATE` | 同上（回到 0） | 开新回合 |
| `1V1_STATE` | `HA_Poll1v1State` | 1v1：`FS_1v1_PlayerState` **任意跳变**即"结束旧回合 + 开始新回合"；这是"未死亡而赢下回合"时唯一会响的信号 |
| `ROUND_TIMER_END` | `HA_PollRoundTimer` | `flowstate_DMRoundEndTime` 变为负值（被明确清空） |
| `ROUND_TIMER` | 同上（转为正值） | scenario / CTF 类回合开始 |
| `MATCH_END` | `HA_FinishMatch` | `WinnerDetermined` / `Epilogue` / `Postmatch` / `MapVoting` |

### 7.2 为什么需要这么多信号（以及 net var 的时序坑）

- flowstate 类回合模式**整场都停在 `eGameState.Playing`**，赢一回合不会体现为状态变化，只能靠 `FSDM_GameState` 这个全局 net int。
- 1v1 模式既不驱动 `FSDM_GameState` 也不驱动回合计时器，只能看本地玩家的 `FS_1v1_PlayerState`。
- 但**全局 net var 在实体系统就绪前不可读**：`ModInit` 跑在 `SPAWN` 之后、`FIRSTSNAP` 之前，此时读取会让客户端直接报 `Cannot use global net vars before entity creation`。Squirrel **没有 try/catch**，所以"读失败再重试"是不成立的，只能**不满足前置条件就不调用**：
  - `HA_EntitiesReady()`：只检查本地玩家实体是否有效，作为唯一门（自身不调用任何有同样限制的接口）。
  - `HA_CanReadNetVars()`：在实体门之上再加一道 `netReady`。
- **`netReady` 一次性上锁、整个客户端 VM 内不再撤销**。早期版本是"每帧判断游戏状态是否 active 才读"，结果回合结束恰好发生在游戏状态切换的那一帧，判断把这次转换整个丢掉了。现在只在第一次看到比赛在跑时解锁，之后一直可读；另有 `HA_UNLOCK_FALLBACK`（5s）兜底——某些地图的 `eGameState` 永远不会读成 `Playing`，此时用"玩家已存活超过 5 秒"解锁，保证统计功能本身不依赖游戏状态读得对。

### 7.3 `roundActive` 去重与"单一结算点"

- `HA_BeginRound`：`if (file.roundActive) return` —— 回合已经开始就不再开。
- `HA_EndRound`：`if (!file.roundActive) return` —— 回合已经结束就不再结束。
- `pendingEnd` 是**单槽**，先写者胜（双杀 / 双方同时归零只结算一次），在 `HA_Watcher` 的帧末统一结算，避免在遍历采样数组的过程中重入 `HA_EndRound`（那会把正在遍历的数组清空）。
- `HA_ConsiderGameState` 同样幂等：引擎回调与每帧轮询都调它，靠 `file.lastGameState` 保证一次转移只处理一次。

### 7.4 空回合回收

`1v1` 的状态在两次 duel 之间会来回跳几次，每次跳变都会开一个空回合。所以 `HA_EndRound` 里有一条规定：回合射击数 `<= 0`（或 `< hap_min_shots`）时**不输出**，并把 `roundNum` 减回去 —— 让"ROUND N"里的 N 真的等于实际打过的 duel 数（日志里 63 个回合有 40 个是空的，这条规则就是为它加的）。

### 7.5 时间线示例（1v1，一局三个 duel）

```
[重生] RESPAWN  → BeginRound #1                 shots=0
[对枪] 射击/命中累计 …
[打死对手] 采样血量为 0 → pendingEnd=KILL
[下一帧] pendingEnd 结算 → EndRound("KILL") → 弹窗 ROUND 1
[重生] RESPAWN（roundActive=false，先 BeginRound）→ #2
…
[比赛结束] eGameState=WinnerDetermined → FinishMatch → 弹窗 MATCH AVG
```

注意 `HA_EndRound` 里的顺序：**先 `FlushAllWatch()` + `ClearWatch()`，再结算**。这样回合末尾还在采样窗口里的那点血量差不会被丢掉。

---

## 8. 输出渠道

| 渠道 | 内容 | 何时 |
| --- | --- | --- |
| 弹窗（`Announcement`，sweep 样式） | `ROUND N HIT x%` / `MATCH AVG HIT x%` + 副标题 + 每把枪一行 | 回合结束、比赛结束、`hap_print 1` |
| 控制台 `printt` | `[HA] …` 标题/明细；`hap_debug 1` 时还有 `[HA][DBG]` 的边界决策、每次射击、每次命中、每次血量采样 | 持续 |
| ConVar（不依赖日志文件） | `hap_ready`、`hap_beat`、`hap_gs`、`hap_print`、`hap_reset` | 控制台读取 |

弹窗的两个关键设置（`HA_Popup`）：

- `Announcement_SetPurge(true)` + `Announcement_SetPriority(9999)`：**抢占**当前公告，不排队。否则上一回合的弹窗还在显示时，这一回合的弹窗会排在它后面，等前一个播完才出现——看起来就像"弹窗迟到或者丢了"。
- 标题里带回合号（`ROUND N`）：平台公告队列会按 `messageText` 去重，标题相同的公告在队列里会**被静默丢弃**（见 9.3）。

---

## 9. Squirrel / Vale 客户端脚本域的技术细节与踩过的坑

### 9.1 哪些接口只在服务端 / 只在客户端可见

- 客户端脚本里只能用导出到客户端 VM 的函数。本插件用到的几个"看似通用"的接口实际都在 `platform/scripts/vscripts/client/` 下：
  - `AddLocalPlayerDidDamageCallback` —— `client/cl_utility.gnut`
  - `AnnouncementFromClass` 及 `Announcement_*` —— `client/cl_announcement.gnut`
  - `AddCallback_OnYouDied` / `AddCallback_OnYouRespawned` —— `client/cl_codecallbacks_mp.gnut`
  - `AddCallback_GameStateEnter` —— `client/cl_utility_mp.gnut`
- **客户端脚本无法注册控制台命令**，所以 `hap_print` / `hap_reset` 只能做成 "convar 当按钮"：轮询到非 0 就执行并立刻置回 0。

### 9.2 net var 与实体创建的时序

见 7.2。补充两点：

- 全局 net var（`GetGlobalNetInt` / `GetGlobalNetTime`）和"玩家身上的 net var"（`GetPlayerNetInt`）都要求实体已创建；`ModInit` 之后**第一帧就 `WaitFrame()` 再访问**，不要在线程首行直接读。
- 没有 try/catch 的后果：任何一次越界读取都可能让客户端中止。所以前置条件是"**门**"（`HA_EntitiesReady` / `HA_CanReadNetVars`），而不是"错误处理"。

### 9.3 公告队列：会排队、会丢重复文本

平台实现（`cl_announcement.gnut`）的两个行为必须知道：

1. `AnnouncementFromClass` 在入队前会遍历 `clGlobal.announcementQueue`，**`messageText` 相同的直接 `return`** —— 也就是说"同名公告"会被静默丢弃，连显示都不会。
2. 若 `clGlobal.isAnnouncementActive` 为真，新公告只 `append` 进队列，等当前这条播完由 `AnnouncementProcessQueue` 依次取出。

于是"回合结束弹窗"有两个陷阱：标题固定 → 第二条被去重丢弃；不抢占 → 排在上一回合后面播出，内容和当前对局对不上。解法就是 8 节里的 `SetPurge(true)` + 高 `Priority` + 标题带回合号。

### 9.4 编译器（Vale/Squirrel）的严格性

- **冗余类型转换会报错**：例如对一个已经是 `int` 的表达式再写 `int( x )`，某些编译配置下会被当作错误而不是警告。格式化输出里的 `int( Time() )`、`int( t )` 是为了喂 `format("%d")`，属于必要转换；新增此类转换前先确认目标类型。
- **不支持在函数内定义局部 `struct`**：插件所有的状态都必须塞进**文件级 `struct { … } file`**，这也是 `file.watchEnt` 那 5 个并行数组、`file.credit*` 三个字段存在的原因——**没有类，只能用并行数组模拟"记录"**。
- **枚举只在特定脚本集里存在**：`e1v1State` 只定义在 flowstate 模式的脚本集中，直接引用枚举名在没加载那套脚本的地图上会**编译失败**。所以插件把状态值抄成 `const int`（`HA_1V1_MATCH_START 2`、`HA_1V1_SEQUENCE 4`），同理 damage flags 也抄成常量。
- **`global function` 是导出约定**：只有显式 `global` 的函数名才对外部（引擎）可见；回调注册只接受函数引用，所以回调函数保持顶层、不带状态。
- 整个文件包在 `#if CLIENT … #endif` 里：同一份脚本如果被共享 VM 加载，服务端会直接跳过。

### 9.5 `printt` 不一定看得见

游戏内控制台有时收不到 `printt` 输出。所以既有日志通道（给人看），又有 convar 通道（给机器看）：

- `hap_ready`：0/1/2 三段式，判断插件加载到哪一步；
- `hap_beat`：每秒 +1，判断轮询线程是否还活着；
- `hap_gs`：最后一次看到的 `eGameState` 索引；
- `hap_print 1`：立刻 dump 当前状态 + 回合 + 整场，并弹窗（弹窗是唯一不需要日志文件的反馈通道，最适合"把这张地图上的信号长什么样"回传）。

### 9.6 其他踩过的坑

- **回调只注册一次**：`AddLocalPlayerDidDamageCallback` 内部有 `Assert(!contains(callbackFunc))`，重复注册会在开发构建里直接断言失败。
- **不要在边界回调里直接结算**：引擎回调可能在一个不符合预期的时刻进来（甚至一帧内多次），所以统一走 `pendingEnd` + 帧末结算。
- **实体有效性**：`GetLocalClientPlayer()` 在结算/观战阶段可能失效或指向观战目标，所以诊断 dump 里会退回 `GetLocalViewPlayer()`。
- **并行数组的删除用"交换删除"**：`HA_RemoveWatch` 把待删条目用最后一个元素覆盖再 `pop`，5 个数组各一次移动、一次删除；配合 `HA_AttributeDamage` 的倒序遍历，被移进已访问槽位的元素不会被采样两次。（早期是 `remove(i)` 原地前移，需要严格倒序，且每次删除都要搬动整段数组。）
- **每帧只取一次的东西就传下去**：本地玩家实体、`Time()`、`IsAlive()` 在 `HA_Watcher` 里各取一次，通过参数传给下面四个 poll，避免同一帧重复调用引擎。
- **`1v1` 状态跳变不等于"正在打"**：本 build 上 `FS_1v1_PlayerState` 在两次 duel 之间只出现 5 / 3，从不到达 `MATCH_START`/`SEQUENCE`。因此判定逻辑是"**任何变化都是边界**"，而不是"进入战斗状态才算开始"。

---

## 10. ConVar 参考

| ConVar | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| `hap_enabled` | 1 | 0–1 | 统计总开关（关掉后不再开新回合） |
| `hap_debug` | 0 | 0–1 | 打印每次边界决策 / 射击 / 命中 / 血量采样 |
| `hap_window_ms` | 400 | 0–5000 | 命中后继续采样受害者的时间；同时是"射击信用"的有效期 |
| `hap_popup_time` | 6 | 0–30 | 弹窗持续时间（秒） |
| `hap_min_shots` | 1 | 0–1000 | 射击数低于此值的回合不显示（也不计入回合号） |
| `hap_print` | 0 | 0–1 | 置 1 立即 dump 诊断 + 弹窗，自动复位 |
| `hap_reset` | 0 | 0–1 | 置 1 清零全部计数，自动复位 |
| `hap_ready` | 0 | 0–2 | 加载探针：0 未执行 / 1 进入入口 / 2 初始化完成 |
| `hap_beat` | 0 | 0–100000 | 心跳，每秒 +1 |
| `hap_gs` | 0 | 0–99 | 最近一次看到的 `eGameState` |

---

## 11. 已知局限

1. **只看主手弹匣**：副手武器、充能/无弹匣武器不产生 `shots`。
2. **霰弹伤害分母依赖手写常量**：`shotgun` / `energy_shotgun` 的值未在本 build 确认，且存在"类名是否带 `mp_weapon_` 前缀"的口径风险（见 5.4 的警告）。
3. **霰弹伤害是总量口径**：无法拆分护盾/生命，也无法知道命中了几颗弹丸；只能保证"这一次扣扳机削掉了多少血"。
4. **多人混战未区分目标**：所有敌方伤害共用同一张武器表。
5. **射击以弹匣消耗为准**：只有弹匣数真的减少才算一次射击，"开火但弹匣没掉"的异常情况不计入（宁可少算，也不凭空造 miss）。
6. **回合边界的数据库是经验性的**：不同模式依赖不同信号，新增模式（如新赛季的排位/竞技表）可能需要再加一条轮询信号。

---

## 12. 快速验收清单

1. 进入游戏，控制台 `hap_ready` = 2、`hap_beat` 持续增长 → 插件在跑。
2. `hap_debug 1`，打一回合，日志里应出现 `round N start src=…`、若干 `shot … credit=…`、`hit … hits/shots=…`、以及回合末尾 `round N end reason=…`。
3. 回合结束应弹窗，标题含回合号；若只有日志没有弹窗，检查是否与上一条公告标题相同（被去重丢弃）。
4. `hap_window_ms` 调小（如 150）会让延迟命中更容易被判为"无信用"，调大（如 800）会放宽——这是调参时最先动的旋钮。
5. 用霰弹打几枪后执行 `hap_print 1`，核对 `shell … full / max single sample` 是否与手改表一致（不一致就改表，或者确认类名前缀问题）。

---

> **项目归属**：本项目的代码与文档完全由 AI 编写。

