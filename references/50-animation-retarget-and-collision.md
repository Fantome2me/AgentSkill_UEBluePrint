# ROUTE F —— 动画重定向 / IK / 挂点 / 碰撞（运行时，不是图）

> **English abstract**: This route is for *skeletal* work — retargeting an animation onto another
> skeleton, IK chains, attaching a prop to a socket, and collision on attached props. None of it is
> graph authoring; the failures are almost never "the API said no", they are *silently wrong
> transforms* and *silently wrong collision*. The judgment rules below are what let you attribute a
> symptom to the right layer in one step instead of five rebuilds.

一条实测出来的结论先放在最前面：

> **"动画/道具/相机看起来歪了"这一类问题，90% 不是动画数据的问题，而是"某个东西被挂到了错误的
> 空间里"或者"某个碰撞体不该存在"。** 所以这条路线的工作重点不是"改动画"，而是**定位层**。

---

## 0. 为什么要单独一条路线

图操作（A–E）的失败是**响的**：返回 `False`、报错、节点变红。这条路线（F）的失败几乎都是**静的**：

| 静默失败 | 你看到的假象 |
|---|---|
| 插槽名不存在，Attach 仍然"成功" | 道具出现在角色脚底/原点，看起来像"模型坏了" |
| 道具带碰撞 | 角色被持续推向一侧，看起来像"输入方向错了" |
| 共享骨架被登记兼容 | 整个姿态被旋转，看起来像"动画导错了" |
| IK 的 Joint Target 与 Effector 重合 | 膝盖/手肘随机翻转，看起来像"抖动" |
| 用关键帧数推出来的帧率算触发帧 | "动作第 N 帧触发"系统性地早/晚几十帧 |

这些都不能靠"再导一次动画"解决。**它们需要的是归因表 + 二分法。**

---

## 1. 症状 → 归因（先看这张表，再动手）

| 症状 | 最先怀疑 | 第一件要做的事 |
|---|---|---|
| 姿态整体被转了固定角度（比如 90°），位移方向也跟着歪 | 骨架/轴向（重定向层） | 打印 mesh forward 与 actor forward；把重定向临时关掉 |
| 播前进动画但角色往左/往右滑 | 同上，或者 root motion 的空间 | 关掉 root motion 看是否恢复；查 `bRootMotionEnabled` 与动画的 `bEnableRootMotion` |
| 道具位置对但朝向转不过来 | 挂点（Socket）的旋转 vs 道具本地轴 | 打印 socket 世界旋转；用热调命令枚举自转角 |
| 道具根本不在手上（在脚下/原点） | Socket 不存在被静默降级 | `DoesSocketExist` |
| 角色自己往一侧漂 | 挂在身上的道具/胶囊有重叠 | 把道具卸下（二分），再看是否消失 |
| 相机穿过角色身体 | 弹簧臂的碰撞探针撞到了道具 | 同一件事：道具必须无碰撞 |
| 手/脚抖动或反关节 | IK 层 | 把 IK alpha 归零；检查 Joint Target |
| 触发时机系统性偏早/偏晚 | 帧率推算 | 打印动画长度、采样帧数、推出的帧率 |

---

## 2. 动画重定向与 IK

### 2.1 两条重定向路线，选错会污染整个 ABP

| 路线 | 做法 | 代价 |
|---|---|---|
| **显式重定向**（推荐） | 建 IK Retargeter 资产，或在 Play 前把 montage 的 `RetargetSource` 指到源骨架的姿势 | 只影响那一支动画，别的动画不受牵连 |
| **共享骨架登记兼容** | `TargetSkeleton->AddCompatibleSkeleton(SourceSkeleton)` | **整个 ABP 都会把该骨架的动画当成需要重定向**，包括角色自己的 locomotion |

### 2.2 陷阱 F1 —— 登记兼容骨架，把整个角色转歪了 `[实测]`

在 `GhostSamurai` 的刀招（UE4 Mannequin 骨架）要播到 UE5 Manny 角色上时，最"顺手"的做法是给
Manny 的骨架登记 `AddCompatibleSkeleton(GhostSamurai)`。结果是：

```text
按 W 播的是前进动画，但角色整体在往左移动（正确的位移方向被姿态旋转抵消了）
```

**判断依据（这一条很重要）：**

- 动画**剪辑**本身没问题 —— 逐帧看骨骼朝向是对的；
- 出问题的是**整个姿态的朝向** —— 角色、mesh、root 的相对关系被转了一个固定角度；
- 于是"朝向 × 位移"合成后偏向一侧。

**只要"位移方向"和"画面里身体朝向"不一致，就一定是空间层的问题，不是动画曲线的问题。**

**解决**（本项目最终采用的）：

```cpp
// 登记兼容会让 ABP 把 Manny 自己的 locomotion 动画也当成需要重定向，
// 结果整个角色姿态被旋转。所以**不做**这个登记，改为只用那支 montage。
//   TargetSkeleton->AddCompatibleSkeleton(SourceSkeleton);   // ← 禁用
```

要验证"确实是它"，用二分：把登记那行注释掉 → 重启 PIE → 前进方向恢复，即坐实。

### 2.3 陷阱 F2 —— 用关键帧数推帧率，触发帧会系统性偏移 `[实测]`

要"在动作第 N 帧让某件事发生"，必须先知道动画的帧率。UE 的 `AnimSequence` 不直接给你 FPS，
于是很容易写成：

```python
Length   = anim.get_play_length()
NumKeys  = anim.get_number_of_sampled_keys()
FrameRate = (NumKeys - 1) / Length        # 推出来的，不是读出来的
```

这在"源动画是 30 fps、导入时按 30 fps 采样"时是对的；一旦中间做过**压缩/关键帧删减**，
`NumKeys` 就掉了，推出来的帧率随之偏大，`帧号 / 帧率` 得到的秒数偏小 → **触发偏早**。

**检查法**：把三个数一起打出来，和源 DCC 里的数字对比，而不是只打"触发时间"：

```text
Length=7.6s  NumKeys=229  -> FrameRate=30.0  StartFrame=75  Trigger=2.50s
```

本项目里最终把触发点写成"**总帧数 − 倒数帧数**"的形式（`SkyStartFramesFromEnd`），
这样动画被重新导入/长度变化时不会静默错位；再加一个"额外延后 N 帧"的独立字段，
需求变化时只动那个字段，不动推导链。

### 2.4 IK 的四个必查点

| 检查点 | 错的症状 | 怎么查 |
|---|---|---|
| **链根骨骼**（Root / Pelvis） | 手/脚整体偏移一个固定量 | 打印 chain 的 Root 世界位置，和动画起始帧对比 |
| **TwoBoneIK 的 Joint Target** | 膝盖/手肘反向或随机翻转 | 把 Joint Target 移到明显偏离 Effector 的位置，看是否稳定 |
| **Foot IK 开关** | 脚陷进地面 / 悬空 | 角色移动组件的 `bAllowFootIK` + AnimBP 里的 Foot IK 节点权重 |
| **Motion Warping** | 位移方向被"掰"向目标点，看起来像转向错误 | 关掉 warping（或把目标点清空）看是否恢复 |

### 2.5 检查法：一次只关一层

IK / 重定向 / warp 会**叠在一起**。判断"是哪一层的锅"，用权重归零二分，顺序从"最外层"往里：

```text
1. 卸掉道具（AuroraSky.KatanaToggle）       -> 症状消失 = 道具/碰撞层
2. IK alpha 归零                            -> 症状消失 = IK 层
3. Motion Warping 关掉                      -> 症状消失 = warp 层
4. 临时去掉 AddCompatibleSkeleton           -> 症状消失 = 重定向层
5. 换一支同骨架的动画                        -> 仍复现 = 资产/骨架配置，不是这一支动画
```

每步都要**重新进 PIE**，不要在同一次运行里连着改两层 —— 那样你又分不清是哪一层。

---

## 3. 挂点（Socket）与道具朝向

### 3.1 陷阱 F3 —— 插槽不存在时，Attach 会静默降级 `[实测]`

`AttachToComponent(Mesh, Rules, "HandGrip_R")` 在插槽名不存在时**不会失败**，道具会被挂到组件原点。
表现是"道具在角色脚下/两腿之间"，看起来像模型导入坏了。

**必须先查**：

```cpp
if (!Mesh->DoesSocketExist(SocketName)) { /* 记日志并放弃，别硬挂 */ }
```

`DoesSocketExist` 对**骨骼名**也返回 true（骨骼可以当插槽用），所以想区分"真的是插槽"
还得看 `Mesh->GetSocketByName(Name)` 的 `USkeletalMeshSocket` 与 `UBoneSocket`。

### 3.2 朝向不要手填 —— 包围盒三轴法 + 枚举自转角 `[实测]`

手填 `pitch/yaw/roll` 是本项目里最耗时的一类来回（"刀歪了"改了十几轮）。可复现的做法：

1. **刀身轴** = 包围盒最长的那一轴；
2. **刃口轴** = 次长的那一轴 —— 但方向要用**负**：实测把正方向对齐到"下"时，看到的是刀背朝下；
3. 先把刀身轴对齐到"角色正前方"（`FQuat::FindBetweenNormals(BladeLocal, DesiredSocket)`）；
4. 绕刀身轴**枚举** 0/90/180/270 四个自转角，算每个候选下刃口方向与世界 `-Z` 的夹角，
   取最小的那个。

```cpp
const FVector Ext = WeaponMesh->GetBounds().BoxExtent;
const int32 AxisBlade = (Ext.X >= Ext.Y && Ext.X >= Ext.Z) ? 0 : ((Ext.Y >= Ext.Z) ? 1 : 2);
const int32 AxisA = (AxisBlade + 1) % 3;
const int32 AxisB = (AxisBlade + 2) % 3;
const int32 AxisEdge = (Ext[AxisA] >= Ext[AxisB]) ? AxisA : AxisB;

FVector BladeLocal = FVector::ZeroVector; BladeLocal[AxisBlade] =  1.0f;
FVector EdgeLocal  = FVector::ZeroVector; EdgeLocal[AxisEdge]  = -1.0f;   // 负号是实测出来的
```

**为什么枚举而不是解方程**：`FindBetweenNormals` 只固定了两轴，绕刀身的自转角是自由变量；
解析求解要考虑欧拉序、手性、万向锁，而枚举四个 90° 步长只需要 20 行且不会错。

### 3.3 热调闭环 —— 一次 PIE 里试完，而不是一次编译试一个

调朝向时把参数暴露成控制台命令，本地就能扫完整个空间：

```text
AuroraSky.Katana <Pitch> <Yaw> <Roll> [X Y Z]     # 实时改相对旋转/位移
AuroraSky.KatanaToggle                            # 装上/卸下（也是碰撞层的二分开关）
AuroraSky.Status                                  # 当前状态一行日志
```

调好之后再写回设置里的默认值。**没有这个闭环，每改一个数就要重编译一次**，那是十几轮来回的根源。

---

## 4. 碰撞体

### 4.1 陷阱 F4 —— 挂在手上的道具必须**彻底**无碰撞 `[实测]`

道具带碰撞时会同时产生**两个**症状，而且它们看起来毫不相干：

| 症状 | 机理 |
|---|---|
| 按 D 时相机穿进角色身体 | 弹簧臂的碰撞探针撞到了手边的刀，把相机臂压短 |
| 角色被持续往一侧推（像"方向偏了"） | 刀的碰撞体与角色胶囊/场景重叠，物理把它往外挤 |

这两个都很容易被误判成"相机参数错了"和"输入方向错了"。**判断依据**：把道具卸下，两个症状同时消失。

**必须一次关干净**（少一条都可能漏）：

```cpp
Comp->SetCollisionProfileName(TEXT("NoCollision"));
Comp->SetCollisionEnabled(ECollisionEnabled::NoCollision);
Comp->SetGenerateOverlapEvents(false);
Comp->SetCanEverAffectNavigation(false);
Comp->SetSimulatePhysics(false);
```

### 4.2 道具碰撞检查清单

- [ ] `SetCollisionEnabled(NoCollision)` —— 只改 profile 不改 enabled 是不够的
- [ ] `SetGenerateOverlapEvents(false)` —— 有些模板蓝图监听 overlap
- [ ] `SetCanEverAffectNavigation(false)` —— 否则导航网格上会多一个洞
- [ ] `SetSimulatePhysics(false)` —— 运行时 Spawn 的默认值不一定是 false
- [ ] 弹簧臂 `bDoCollisionTest`：真的要贴脸时它不能是 true

### 4.3 相机侧的两个旋钮

| 旋钮 | 作用 | 本项目的取值 |
|---|---|---|
| `TargetArmLength` | 相机离角色多远 | 400 → 266.7（缩短 1/3） |
| `SocketOffset.Z` | 相机相对插槽抬高多少 | 0 → +80（按臂长的 1/5） |

改法建议：**读原值 × 倍率**，而不是写死新数值 —— 这样角色蓝图以后调基础值时，比例仍然成立，
也不需要改蓝图资产（在子系统里每帧对一次即可）。

---

## 5. "方向不对"的通用判断法

### 5.1 先把问题归到三个空间之一

| 空间 | 典型表现 | 打印什么 |
|---|---|---|
| **Actor 空间** | 整体朝向偏了固定角 | `GetActorForwardVector()` vs mesh `GetForwardVector()` |
| **插槽/骨骼空间** | 只有道具歪，人没事 | `GetSocketQuaternion(SocketName)`、插槽世界位置 |
| **世界空间** | 位移/相机/关卡方向错 | 角色位置、相机位置、目标点，三者一起打 |

### 5.2 打印即证据，不要"看起来"

```cpp
UE_LOG(LogTemp, Log, TEXT("socket '%s' world loc=%s rot=%s"),
    *Name.ToString(), *SocketWorld.ToCompactString(), *SocketQuat.Rotator().ToCompactString());
```

一行日志能把"是插槽歪了还是偏移填错了"直接分开 —— 比截图对比快得多。

### 5.3 A/B 二分表（按代价从低到高）

| 开关 | 关掉能排除什么 |
|---|---|
| 道具卸载 | 道具碰撞、挂点、道具朝向 |
| IK alpha = 0 | IK 链、Joint Target、foot IK |
| root motion off | 位移方向、动画根运动 |
| 兼容骨架登记移除 | 重定向层（姿态整体旋转） |
| 换同骨架动画 | 是不是这一支资产的问题 |
| 换骨架（同比例人形） | 是不是骨架/比例的问题 |

### 5.4 手性速查（踩过就记住）

| 事实 | 含义 |
|---|---|
| UE 世界是**左手系**，X 前 / Y 右 / Z 上 | `cross(up, forward)` 得到的是**右**方向 |
| 世界 (X,Y,Z) → Y-up 着色器空间是 `(x, z, -y)` | 行列式 +1，是纯旋转，不会镜像 |
| 反过来是 `(x, -z, y)` | 写错一个符号 → 左右镜像，且只在某些朝向下看得出来 |
| 任何 `det = -1` 的映射（如 `(y, x, z)`）都是**镜像** | 叉乘结果会整体反向，别拿它去算朝向 |

---

## 6. 可复用的验证动作

| 想验证 | 做法 | 判据 |
|---|---|---|
| 重定向层是否污染 | 去掉兼容骨架登记，重启 PIE，按 W | 位移方向与身体朝向一致 |
| 挂点是否正确 | 打插槽世界位置/旋转；再热调 roll | 刀身沿角色正前方，刃口朝下 |
| 道具碰撞是否关干净 | 卸道具 vs 装道具各走一圈 | 相机不再贴脸、角色不再被推 |
| 触发帧是否正确 | 打 `Length / NumKeys / FrameRate / Trigger` 四个数 | 与源 DCC 一致，且误差在 1 帧内 |
| 相机距离/高度是否生效 | 控制台改倍率并截图对比 | 角色在画面里的尺寸按比例变化 |

---

## 7. 这套方法的边界（诚实声明）

- **"好看"验不了**：无头环境只能验证"刀身是否沿正前方、刃口是否朝下"这种**可计算**的判据，
  验不了"这把刀握着自不自然"。后者只能人看。
- **包围盒三轴法有前提**：道具的包围盒必须是"细长"的（至少一个轴明显最长）。
  近似立方体的道具没有可靠的刀身轴，只能退回到"手摆一个 socket + 偏移"。
- **枚举自转角只到 90° 步长**：需要更细的角度时，在最优步长附近做一次 ±45° 的二分即可。
- **`AddCompatibleSkeleton` 的路径**：本项目实测"会污染整个 ABP"；不同引擎小版本的行为可能变，
  所以结论的正确表述是"**不要用它来临时解决某支动画的播放问题**"，而不是"它一定不能用"。
- 本文所有 `[实测]` 标记的结论都来自 UE 5.8 上同一个第三人称项目；换引擎版本/换项目要重新验。
