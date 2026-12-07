# Agent Skill —— Unreal Engine 蓝图 / 材质 / UMG / Niagara 图操作

![UE Graph Skill](docs/social_preview.png)

> 一套给 AI Agent 用的 **Unreal Engine 5.8 图操作技能包**：先用 Python 判断你在操作哪种子系统，
> 再按对应子系统的正确 API 去建图、改图、审计图，最后把图画成**手接线的样子**而不是把节点全丢在原点。

[![UE](https://img.shields.io/badge/Unreal%20Engine-5.8-0E1128)](https://www.unrealengine.com)
[![Kind](https://img.shields.io/badge/Kind-Agent%20Skill-6f42c1)]()
[![Generations](https://img.shields.io/badge/Generations-6-blue)]()
[![Routes](https://img.shields.io/badge/Routes-6-1f6feb)]()
[![Status](https://img.shields.io/badge/Status-v1.1%20current-brightgreen)]()

---

## 这是什么

**给 Agent 读的技能说明 + 参考手册 + 可执行脚本**。
装上之后，Agent 在处理「改一个蓝图」「加个节点」「这图为什么看起来很乱」这类任务时，
会照着这里的规则做，而不是凭印象调 API。

技能的核心假设很朴素：**UE 里"图"有四种，它们长得像、代码几乎不共用**。

```
Material / MaterialFunction / MaterialInstance   →  unreal.MaterialEditingLibrary
NiagaraSystem / NiagaraEmitter                   →  ToolsetRegistry
WidgetBlueprint / UMG                            →  WidgetBlueprintLibrary
Blueprint / 事件图 / 函数图                       →  BlueprintGraphEditor
Level / 地图 / Actor / 配置                       →  EditorActorSubsystem, ini
SkeletalMesh / AnimBP / 挂点 / 吸附道具 / 碰撞     →  运行时 API（不是图，见 ROUTE F）
```

v1.1 补上了第六行。它和上面五条不是一回事：**前五条失败是"响的"（返回 False、节点变红、抛异常），
第六条的失败全是"静的"** —— 道具挂错位置、姿态被转了固定角、角色自己往一侧漂，都只在画面里看得出来。

**走错路的代价极高** —— 用 `BlueprintTools` 去改材质、用 `BlueprintGraphEditor` 去改 UMG，
报错信息通常只有一句 `not a valid object path` 或 `no attribute ...`，看不出是路由错了。
所以 v2 的第一条规则是：**先路由，再动手**。

---

## 执行循环（Step 0 → 9，十步）

```
0. PRE-FLIGHT   编辑器关掉 / 进程干净 / 资产可写 / 有回滚空间
1. BACKUP       把 .uasset 拷出来，记录大小 + SHA256
2. PROBE        探真实的 node id、函数路径、pin 名 —— 绝不猜
3. MUTATE       按路由调对应库；建图、建节点、连 pin
4. LAYOUT       把手接线的排布规则套上去
5. ASSERT       错误节点列表为空 → 编译 → 状态是 BS_UP_TO_DATE
6. SAVE         同一次运行里保存
7. PROVE        磁盘 SHA256 变了 + mtime 变了 + 新开进程读回来还是新的
8. AUDIT        对 dump 跑 scripts/analyze_graph_layout.py
9. REPORT       说清验证了什么，以及明确说清没能验证什么
```

第 4 步和第 8 步是 v2 新增的。**一个能编译但读不懂的图，是次品交付。**

---

## 手接线风格（实测得出，不是拍脑袋）

从本项目里一张真实的 71 节点手接材质图上量出来的：

| 规则 | 实测依据 |
|---|---|
| **HW1** 源节点堆在最左边**一列** | 71 个节点里有 19 个挤在 `x=-4600` 那一列 |
| **HW2** 从左到右流，每列约 1–2 个节点 | 71 个节点铺了 40 列 |
| **HW3** 间距**双向**都有限制 | 相邻列间距 4..300，中位数 88，**没有一个超过 400** |
| **HW4** 坐标零重合 | 实测 0 |
| **HW5** 每个节点都参与流程 | 实测 0 个孤立空节点 |
| **HW6** 非源节点的输入必须接上 | — |
| **HW7** 只有源节点和根引脚节点可以悬空 | — |

### 最容易误判的缺陷：节点铺得太开

两种"长线"看起来一样，但**不是一回事**：

| 连线 | 可接受长度 | 原因 |
|---|---|---|
| 处理节点 → 它的消费者（级到级） | 短，中位数 **296**，别超过 ~300 | 太长说明你漏了一个级位置 |
| 最左源 → 靠后的消费者 | 长是正常的，实测到 **3200** | 源列是刻意做的共享池 |

**所以千万别为了"修长线"把源节点搬出左列** —— 那是拿一个外观问题换一个结构问题。
真正的缺陷是**处理级之间的间距过大**：如果你的级距是 600+，6 级链路就超过 1920 像素视口，
用户读一条链要平移。实测平均是**每级 97 单位**。

配套审计工具 `scripts/analyze_graph_layout.py` 会自动查：坐标重合、孤立空节点、断开的输入、
死端、可达性、列间距，然后给 PASS/FAIL。它做过自测：**把每一种它声称能查的缺陷都注入一遍**，
确认都能抓到（包括一个假阳性守卫：合法的根引脚节点不能误报成"空节点"）。

```
nodes=71 columns=40 widest=19 (at x=-4600)
reachable=71/71 (100.0%)  roots=7
EXACT COLLISIONS=0  empty_isolated=0  broken_inputs=0  dead_ends=0
spacing: median gap=88  max gap=300
VERDICT: PASS (no blocking defect)
```

---

## 动画 / 挂点 / 碰撞：一整类"静默失败"

v1.1 新增的 `ROUTE F`。它没有一个节点可以点，症状却最容易被误判成"模型坏了"或"输入坏了"。

**症状 → 层**（先归因，再动手）：

| 症状 | 实际是哪一层 | 一行验证 |
|---|---|---|
| 姿态整体转了一个固定角，"按 W 播前进却往左滑" | 骨架/重定向 | 去掉 `AddCompatibleSkeleton`，重进 PIE |
| 道具不在手上（在脚下/原点） | 挂点 | `DoesSocketExist` |
| 只有道具歪，人没事 | 插槽空间 | 打插槽的世界旋转 |
| 角色自己往一侧漂 | 道具**碰撞** | 卸下道具看是否消失 |
| 相机穿过角色身体 | 同一件事：弹簧臂撞到了道具 | 同上 |
| 手/脚抖、反关节 | IK | IK alpha 归零 |
| 触发帧系统性偏早/偏晚 | 帧率推算 | 同时打 `Length / NumKeys / FrameRate` |

### 两条实测出来的硬规则

**R14 — 挂在手上的道具必须彻底无碰撞。** 少关一条就漏两种症状，而且它们看起来毫不相干：

| 症状 | 机理 |
|---|---|
| 按 D 时相机穿进角色身体 | 弹簧臂的碰撞探针撞到了手边的刀，把相机臂压短 |
| 角色被持续往一侧推 | 刀的碰撞体与胶囊重叠，物理每帧把它往外挤 |

```cpp
Comp->SetCollisionProfileName(TEXT("NoCollision"));
Comp->SetCollisionEnabled(ECollisionEnabled::NoCollision);
Comp->SetGenerateOverlapEvents(false);
Comp->SetCanEverAffectNavigation(false);
Comp->SetSimulatePhysics(false);
```

**R15 — 不要用"给共享骨架登记兼容"来解决某支动画播不了。**

```cpp
TargetSkeleton->AddCompatibleSkeleton(SourceSkeleton);   // ← 看起来最省事，代价是全局的
```

它会让**整个 AnimBP** 把角色自己的 locomotion 动画也当成需要重定向，于是整个姿态被旋转，
症状是"播的是前进动画、位移却偏向一侧"。这个调用返回 `void`、不写日志，**在代码里完全看不见**。

### 道具朝向也不要手填

手填 `pitch/yaw/roll` 是最容易来回十几轮的地方。可复现的做法是用包围盒：

1. **刀身轴** = 包围盒最长轴；
2. **刃口轴** = 次长轴，但方向取**负**（实测：正方向朝下时看到的是刀背）；
3. 先把刀身对齐到角色正前方，再**枚举** 0/90/180/270 四个自转角，选"刃口最朝下"的那个。

再配一个热调命令（`<Project>.Katana p y r [x y z]`）和"装上/卸下"开关，
朝向和碰撞就都能在一次 PIE 里二分完，而不是一次编译试一个数。

完整版（含 IK 四个必查点、三个空间的判断法、手性速查表）：**`references/50-animation-retarget-and-collision.md`**

---

## 十三条不可妥协的规则

1. **API 返回成功 ≠ 编辑成功。** 每次写入都要用「磁盘哈希变化 + mtime 变化 + 新进程读回」三件套证明。
2. **任何写入都必须先关编辑器。**
3. **破坏性操作前必须备份。** `Saved/` 下的 `<Asset><GUID>.tmp` 是合法包，是你的回滚路径。
4. **绝不用编的 node id、函数路径、pin 名、调色板分类。** 先探。
5. **每次写入后检查错误节点列表**，再编译，再断言 `BS_UP_TO_DATE`。
6. **不要回环绕回**（`write(read(g))`）—— 读回是渲染结果，不是源。
7. **必须在新进程里验证。** 同会话的自检会撒谎。
8. **你建的东西你要排版。** 读不懂的图是次品。
9. **说清你没能验证什么。** 渲染效果、真实输入、已构建的 Slate 控件，在无头环境里是查不了的。
10. **接线前先数通道。** 材质 pin 只有升维是隐式广播，降维必须显式 `ComponentMask`（默认是 R+G）。
11. **材质没编译干净就不算做完。** `recompile_material()` 返回 `True` **并且** 日志干净，才允许保存。
12. **挂在手上的道具必须彻底无碰撞**（profile + enabled + overlap + nav + physics 五条全关），
    否则相机会穿进身体、角色会被推着走 —— 两个症状一个原因。
13. **不要用"给共享骨架登记兼容"去解决某支动画播不了。** 它会旋转整个姿态；
    用显式重定向（IK Retargeter / montage 的 retarget source），别动共享骨架。

---

## 文件说明

| 我想…… | 读这个 |
|---|---|
| 判断我在哪个子系统 | `references/00-router.md` |
| 查 Blueprint 方法的确切签名 | `references/10-api.md`、`references/blueprint_api.json` |
| 把参数格式搞对 | `references/11-parameter-formats.md` |
| 抄一个能跑通的流程 | `references/12-templates.md` |
| 驱动编辑器 / 排查"静默无操作" | `references/13-driver.md` |
| 硬性规则 + 50 条陷阱目录 | `references/20-rules.md` |
| 手接线排布的实测数据 | `references/40-hand-wired-style.md` |
| 材质 / UMG / Niagara 的具体差异 | `references/45-material-and-other-graphs.md` |
| 摸到 Niagara、材质、地图、Actor、C++ 桥 | `references/21-adjacent-systems.md` |
| 判断"姿态歪了 / 道具歪了 / 角色往一侧漂"是哪一层 | `references/50-animation-retarget-and-collision.md` |
| 知道每条结论从哪来 | `references/30-provenance.md` |
| 审计一个图的排版 | `scripts/analyze_graph_layout.py` |
| dump 一张材质图 | `scripts/DumpMaterialGraph.py` |
| 在编辑器里跑单条脚本 | `scripts/run_one.py` |

```
AgentSkill_UEBluePrint/
├─ SKILL.md                      技能入口（Agent 第一个读的文件）
├─ references/
│  ├─ 00-router.md               先路由：**六条**路线 + 走错路的症状表
│  ├─ 10-api.md                  Blueprint 图 API 与签名
│  ├─ 11-parameter-formats.md    参数格式（最容易错的地方）
│  ├─ 12-templates.md            可复制的流程模板
│  ├─ 13-driver.md               编辑器驱动与"静默无操作"排查
│  ├─ 20-rules.md                硬规则（R1–R15）+ 50 条陷阱
│  ├─ 21-adjacent-systems.md     Niagara / 材质 / 地图 / Actor / C++ 桥
│  ├─ 30-provenance.md           每条结论的来源与置信度
│  ├─ 40-hand-wired-style.md     实测手接线排版规则
│  ├─ 45-material-and-other-graphs.md
│  ├─ 50-animation-retarget-and-collision.md   ROUTE F：重定向 / IK / 挂点 / 碰撞
│  └─ blueprint_api.json         机器可读的 API 表（67 KB）
├─ scripts/
│  ├─ analyze_graph_layout.py    图排版审计 + 自测
│  ├─ DumpMaterialGraph.py       材质图 dump 成 JSON
│  └─ run_one.py                 在编辑器里执行单条脚本
└─ research/                     其他 UE MCP 项目的调研笔记（写作时的参考）
```

---

## 版本演进（1.0.0 → 1.1.0）

这个技能不是一次写成的。`v1.0.7` 那个 release 里放了完整的八个版本，每个一个压缩包；
`v1.1.0` 起新增一整条"运行时"路线。

| 版本 | 前身代号 | 文件 | 体积 | 这一版做了什么 |
|---|---|---|---|---|
| **1.0.0** | `UE_BP_Skill_Pre0` | 8 | 49 KB | 第一版，纯散文：`SKILL.md` + `rules.md` + `templates.md`，配单体脚本 `ue_bp.py` |
| **1.0.1** | `UE_BP_Skill_Pre1` | 6 | 44 KB | 拆结构：`SKILL.md` 只留入口，细节进 `references/` |
| **1.0.2** | `UE_BP_Skill_Pre2` | 5 | 87 KB | 引入**机器可读**：`blueprint_api.json`（45 KB） |
| **1.0.3** | `UE_BP_Skill_Pre3` | 4 | 86 KB | 实测扩充，`ue-bp-ops.md` 涨到 26.8 KB |
| **1.0.4** | `ue-bp-skill-test` | 11 | 159 KB | 重新编号组织（`10-api` … `30-provenance`），API 表扩到 67 KB |
| **1.0.5** | `ue-bp-skill-v2` | 16 | 220 KB | **路由器 + 排版纪律**：`00-router`、`40-hand-wired-style`、`analyze_graph_layout.py` |
| **1.0.6** | 提交 `81f2cdf` | 22 | 350 KB | 加仓库封面图、`docs/social_preview.png`，修正"十步循环"计数 |
| **1.0.7** | 提交 `7aa0644` | 22 | 357 KB | **新增 R12 / R13**：材质 pin 的 float/float2/float3/float4 类型规则、`ComponentMask` 三个坑、材质必须编译干净才算完成 |
| **1.1.0** | 提交 `a8bbfdc` 之后 | 23 | ~377 KB | **新增 ROUTE F**：`references/50-animation-retarget-and-collision.md`、R14 / R15、路由器的第六问与五条"走错路"症状、v1.1 的来源与三次自我更正 |

**演进的主线**：散文经验 → 结构化的散文 → 机器可读的表 → 实测数据 → 先分类再动手 + 可审计的排版 → 把重复踩的坑写成硬规则 → **把"静默失败"的那一类也做成一整条可归因的路线**。

### 1.1.0 新增的第六模式

前五个模式（A–E）都是"图"，失败是响的。ROUTE F 是**运行时**：骨骼、重定向、挂点、道具碰撞，
失败**全是静的**。这一版把它做成三张表 + 两条硬规则：

| 新增 | 内容 |
|---|---|
| 症状 → 层 归因表 | 8 种症状各自第一时间该查什么（重定向 / 挂点 / 碰撞 / IK / 帧率） |
| 五个空间的二分顺序 | 卸道具 → IK 归零 → 关 warp → 去兼容骨架 → 换同骨架动画（每步都要重进 PIE） |
| 手性速查 | UE 左手系、`cross(up,fwd)` 是右、`(x,z,-y)` 是旋转不是镜像 |
| **R14** | 挂着的手持道具必须五条全关碰撞，否则相机穿身 + 角色被推（一个原因两个症状） |
| **R15** | 不要用 `AddCompatibleSkeleton` 解决"某支动画播不了"，它旋转整个姿态 |

为什么值得单独一条：这两条规则都是**返回 `void`、不写日志**的调用造成的，
代码 review 看不出来，只有在画面里表现为"模型歪了 / 输入歪了"。

### 1.0.7 新增的两条硬规则

材质编写里反复发生的两类错误，之前完全没覆盖：

**R12 — 接线前必须知道每个 pin 的通道数。** 类型转换不对称，这个不对称就是坑：

| 转换 | 允许 | 结果 |
|---|---|---|
| scalar → 2/3/4 | 隐式 | 广播 |
| 2 → 3/4，3 → 4 | 隐式 | 尾部补 0 |
| 4 → 3 → 2 → 1 | **拒绝** | `Cannot cast from larger float type to smaller float type` |

一句话：**降维必须显式 `ComponentMask`，升维不需要。**
`ComponentMask` 的三个坑：输出宽度 = 启用通道数（不是 1）、默认是 **R+G**（不是 R）、**不能重排通道**。

**R13 — 材质没编译干净就不算做完。**

```
wire → recompile → 断言返回值 → 扫 Saved/Logs → save → prove
```

`recompile_material()` 返回 bool，`False` 是硬失败。不在保存前断言，等于把坏图连同成功报告一起写盘。

---

## 安装 / 使用

这是一个 Agent Skill，不是一个 UE 插件。装到你的 agent 技能目录即可，或直接把 `SKILL.md`
与 `references/` 喂给模型：

```powershell
# 示例：DSH 的技能目录
Copy-Item -Recurse .\* "$env:USERPROFILE\.dsh\skills\ue-bp-skill-v2\"
```

用的时候，Agent 应当：

1. 先读 `SKILL.md`，按 **Step 0** 做路由
2. 按 **Step 1** 的十步循环（Step 0 → 9）执行
3. 遇到具体问题查 `references/` 里对应的文件
4. 改完图之后跑一次排版审计

审计脚本可以独立使用：

```powershell
<python> scripts/analyze_graph_layout.py graph-dump.json
<python> scripts/analyze_graph_layout.py --self-test   # 验证工具本身能抓到每一个缺陷
```

---

## 诚实声明

- **排版数字来自单一样本**（一张 71 节点材质图）。「单列源、从左到右、无重合、无孤立、间距有界」这些**形状**结论是可靠的；`88 / 296 / 300` 这些**具体数值是可校准的**，随着审计更多图应当重新测量。
- **ROUTE F 的结论来自单一个项目**（UE 5.8 + GhostSamurai 骨架 + Manny 角色）。「三条症状各自属于哪一层」的**归因关系**是可靠的；
  具体的相机距离 / 抬高数值、包围盒三轴法对"近似立方体道具"失效，这些边界在 `50-animation-retarget-and-collision.md` 第 7 节写清了。
- **无头环境验不了的东西**：最终渲染、真实输入、已构建的 Slate 控件，以及"这把刀握得自不自然"这类审美判断。技能里明确要求 Agent 说清这一点，而不是含糊过去。
- `research/` 里的文件是写作时对其他 UE MCP 项目的调研笔记，**不是本技能的实现**，版权归各自作者。

---

## 许可

MIT。
