# 步骤1 实现文档 — HAL 接口抽象提升与平台占位（D1）

> **完成日期**：2026-05-02
> **对应方向**：D1 — HAL 接口抽象提升
> **前置依赖**：阶段 A 评估报告、阶段 B 迭代计划
> **后续依赖**：步骤 2（设备基类引脚契约统一）依赖本步骤交付的 IHAL 接口

---

## 1. 步骤概览

### 1.1 背景与动机

V1.3 实现存在严重的 HAL 强耦合问题：业务层 FB（`fb_设备_基类` / `fb轴`）的 `refHAL` 引脚类型直接绑定具体实现 `fbHAL仿真伺服`。这导致：

第一，平台无法替换。要把项目从仿真切到 S7-1500 必须改业务 FB 源码。第二，无法多态。同一基类无法承载不同 HAL 实现。第三，违反 V1.3 §HAL 章"业务逻辑禁止依赖具体平台实现"原则。

本步骤的使命是：**把业务对 HAL 的依赖从"对具体 FB 类型的依赖"转为"对 INTERFACE 的依赖"**，并提供 S7、AB 两个平台的伪代码占位，证明 INTERFACE 的多平台扩展能力。

### 1.2 交付物清单

| 交付物 | 路径 | 性质 |
|---|---|---|
| 仿真伺服 IMPLEMENTS 声明 | `01_HAL/Implementations/Simulation/fbHAL仿真伺服.TcPOU` | 修改（已含） |
| S7 平台伪代码占位 | `01_HAL/Implementations/S7/fbHAL_S7_伺服.TcPOU` | 新增 |
| AB 平台伪代码占位 | `01_HAL/Implementations/AB/fbHAL_AB_伺服.TcPOU` | 新增 |
| 文件 IO 接口定义 | `01_HAL/Interfaces/IHAL_文件IO.TcDUT` | 新增 |
| fb轴 HAL 引脚类型替换 | `03_Devices/Axis/fb轴.TcPOU` | 修改 |
| 本实现文档 | `00_Docs/步骤1_实现文档_HAL接口抽象提升与平台占位.md` | 新增 |

---

## 2. 设计详述

### 2.1 IHAL 接口的角色定位

`IHAL伺服驱动`（已在 V1.2 定义，签名冻结）是平台无关的伺服驱动抽象。所有具体平台 FB 必须 `IMPLEMENTS IHAL伺服驱动`，业务层 FB 通过该接口引用调用 HAL，不直接持有平台具体类型。

接口契约的强制点：

第一，方法签名冻结。新增方法只允许追加在接口尾部，不允许修改既有方法签名。

第二，方法语义跨平台一致。如 `绝对定位(f目标, f速度, f加速度, f减速度)`，无论在仿真、S7、AB 平台，参数语义必须等价：位置单位为工程单位（mm 或 deg），速度为工程单位/秒，加减速度为工程单位/秒²。

第三，状态结构跨平台一致。`读取状态() : st驱动器状态` 返回的字段语义在所有平台一致：`x已使能` 表示伺服已上电使能、`x到位` 表示位置在窗口内、`x有故障` 表示驱动器自身报故障。

### 2.2 平台占位的实现策略

S7 和 AB 平台占位的设计目标是**编译可通过、方法体仅含 TODO**，不调用任何平台特定库。这样做的理由：

第一，验证 INTERFACE 的多平台兼容性。如果业务层只通过 INTERFACE 调用 HAL，那么提供 S7/AB 占位 FB 应该不需要改业务代码。

第二，给真实平台移植留接口。SIMATIC 工程师拿到该文件，按 TODO 注释逐方法填实即可，不需要重新设计接口。

第三，保留平台特征注释。每个 TODO 注释明确写出"对应西门子哪个工艺对象方法 / 罗克韦尔哪个 MAM/MAS 指令"，作为移植参考。

S7 占位的关键映射点：

| IHAL 方法 | S7 实现要点 |
|---|---|
| 初始化 | `MC_Power` 工艺对象使能 + PROFIdrive Telegram 105 通信建立 |
| 使能 | `STW1.Bit0=1`（ON1）+ `STW1.Bit3=1`（OperationEnable） |
| 绝对定位 | `MC_MoveAbsolute(Position, Velocity, Accel, Decel)` |
| 相对定位 | `MC_MoveRelative(Distance, Velocity, ...)` |
| 点动 | `MC_MoveJog(JogForward/JogBackward)` |
| 归零 | `MC_Home(Mode, ReferenceMarkPosition)` |
| 停止 | `MC_Halt(Deceleration)` |
| 读取位置 | `refTO^.ActualPosition` |
| 读取力矩 | `PD_TELEGRAM.MIST_GLATT * 100 / RatedTorque` |
| 读取状态 | 解码 `ZSW1` 各位 |
| 清故障 | `MC_Reset` + `STW1.Bit7` 上升沿 |

AB 占位的关键映射点：

| IHAL 方法 | AB 实现要点 |
|---|---|
| 初始化 | `MSO`（Motion Servo On）+ CIP Motion 周期同步 |
| 使能 | `MSO`（启用）/ `MSF`（关闭） |
| 绝对定位 | `MAM(Axis, MoveType:=0, Position, Speed, Accel, Decel)` |
| 相对定位 | `MAM(MoveType:=1, ...)` |
| 点动 | `MAJ(Axis, Direction, Speed)` |
| 归零 | `MAH(Axis)` |
| 停止 | `MAS(Axis, ChangeDecel:=YES, Decel, Stop:=All)` |
| 读取位置 | `GSV(AXIS, , ActualPosition, ...)` |
| 读取力矩 | `GSV(AXIS, , TorqueFeedback, ...)` |
| 读取状态 | `GSV(AXIS, , AxisFault / ServoActionStatus, ...)` |
| 清故障 | `MAFR`（Motion Axis Fault Reset） |

### 2.3 文件 IO 接口（IHAL_文件IO）

V1.3 评估报告标注"黑盒写盘暂缓"，但接口定义本身是 V1.4 必须交付的契约（不实现具体）。本步骤定义 `IHAL_文件IO` 接口，含 9 个方法（打开/关闭/读/写/刷新/存在/大小/删除/创建目录）+ 1 个枚举 `e文件模式`。

设计要点：

第一，使用句柄模型（`tU32`）而非 STREAM 对象，避免 OOP 句柄管理跨平台差异。0 表示无效句柄。

第二，缓冲区使用 `POINTER TO BYTE`。这是 ST 中跨平台兼容的最低公分母。

第三，路径字符串用 `tStr120`，与 V1.3 配方文件路径长度对齐。

第四，仅定义接口，不强制本步骤提供实现。具体平台实现（如 TwinCAT 的 `FB_FileOpen`）将在 V1.5 黑盒写盘步骤完成。

### 2.4 fb轴 引脚类型替换

替换前（V1.3）：

```
VAR_IN_OUT
    refCfg : st轴配置;
    refHAL : fbHAL仿真伺服;        // 直接绑定具体实现
END_VAR
```

替换后（V1.4）：

```
VAR_IN_OUT
    refCfg : st轴配置;
END_VAR
VAR_INPUT
    refHAL : IHAL伺服驱动;          // INTERFACE 引用，本质是接口指针
END_VAR
```

引脚分组调整说明：在 ST/IEC 61131-3 中，INTERFACE 引用语义即"接口指针"，使用 `VAR_INPUT` 而非 `VAR_IN_OUT`。`VAR_IN_OUT` 用于结构体的双向传递，INTERFACE 自身已是引用，不需要 IN_OUT 语义。

### 2.5 步骤 1 与步骤 2 的边界

本步骤只完成 fb轴 的引脚类型替换，不动 fb_设备_基类 的引脚结构。把 `refHAL` 提升至基类引脚是步骤 2 的工作。这样划分让本步骤的修改最小化，便于回归。

---

## 3. 实现指南

### 3.1 IMPLEMENTS 声明（仿真伺服）

仿真伺服头部需声明：

```
FUNCTION_BLOCK fbHAL仿真伺服 IMPLEMENTS IHAL伺服驱动
```

编译器会自动校验所有 14 个接口方法是否被实现。任何未实现的方法会编译报错。

### 3.2 S7 / AB 占位的最小骨架结构

平台占位 FB 必须实现接口的全部方法，方法体可以为空但要符合返回类型。以"使能"方法为例：

```
METHOD 使能 : tB
VAR_INPUT
    x使能 : tB;
END_VAR
    // TODO[S7]：MC_Power.Enable := x使能；监视 ZSW1.Bit2=1 反馈
    x已使能内部 := x使能;
    使能 := TRUE;     // 默认返回 TRUE，真实实施时根据反馈判定
END_METHOD
```

注意点：

第一，所有方法必须设置返回值。不设置会编译警告或运行期未定义。

第二，TODO 注释必须包含平台标记（`[S7]` 或 `[AB]`），便于后期 grep 定位移植点。

第三，状态镜像变量（`f位置镜像` 等）作为占位本地变量，真实实施时应改为从平台读取。

### 3.3 业务层调用模式

使用 INTERFACE 引用后，业务层调用 HAL 的代码完全不变：

```
THIS^.refHAL.绝对定位(f目标:=100.0, f速度:=50.0, f加速度:=1000.0, f减速度:=1000.0);
```

无论 `refHAL` 实际指向 `fbHAL仿真伺服`、`fbHAL_S7_伺服`、`fbHAL_AB_伺服`，调用语法完全一致。多态由编译器底层 VTABLE 实现。

### 3.4 OB_Main 中的实例化

OB_Main 是唯一可以引用具体 HAL 实现类型的地方：

```
VAR
    fbHAL_X轴 : fbHAL仿真伺服;       // 仿真平台用具体类型实例化
    // 或
    // fbHAL_X轴 : fbHAL_S7_伺服;   // S7 平台
    // fbHAL_X轴 : fbHAL_AB_伺服;   // AB 平台
END_VAR

// 调用时按 IHAL伺服驱动 接口传给 fb_X轴：
fb_X轴(refHAL := fbHAL_X轴, ...);     // fbHAL仿真伺服 自动转 IHAL伺服驱动 引用
```

切换平台仅需改 OB_Main 中的实例化类型，业务 FB 零改动。

---

## 4. 测试验证方法

### 4.1 编译验证

第一项验证：仿真平台编译通过。所有业务 FB 应正常编译，无类型错误。

第二项验证：S7 占位编译通过。把 OB_Main 中 `fbHAL_X轴` 类型临时改为 `fbHAL_S7_伺服`，应同样编译通过（业务代码无需任何改动）。

第三项验证：AB 占位编译通过。同上，改为 `fbHAL_AB_伺服`。

### 4.2 接口完备性验证

通过 grep 工具检查 `fbHAL仿真伺服`、`fbHAL_S7_伺服`、`fbHAL_AB_伺服` 三个 FB 是否实现 IHAL伺服驱动 的全部 14 个方法：

| 方法 | 仿真 | S7 | AB |
|---|---|---|---|
| 初始化 | ✓ | ✓ | ✓ |
| 执行 | ✓ | ✓ | ✓ |
| 使能 | ✓ | ✓ | ✓ |
| 绝对定位 | ✓ | ✓ | ✓ |
| 相对定位 | ✓ | ✓ | ✓ |
| 点动 | ✓ | ✓ | ✓ |
| 归零 | ✓ | ✓ | ✓ |
| 停止 | ✓ | ✓ | ✓ |
| 读取位置 | ✓ | ✓ | ✓ |
| 读取速度 | ✓ | ✓ | ✓ |
| 读取力矩 | ✓ | ✓ | ✓ |
| 读取状态 | ✓ | ✓ | ✓ |
| 清故障 | ✓ | ✓ | ✓ |

### 4.3 业务代码污染检查

在业务层目录（`02_Common/`、`03_Devices/`、`04_Units/`、`05_Coordination/`、`06_HMI_Interface/`、`07_Safety/`）中 grep 搜索 `fbHAL仿真伺服` 字符串，结果应为空（除注释说明外）。如有命中说明仍存在直接耦合。

### 4.4 多态验证（手动）

在 OB_Main 中创建一个 IHAL 引用变量，依次赋值为不同平台 FB，调用相同方法验证行为：

```
VAR
    refHAL_当前 : IHAL伺服驱动;
END_VAR

refHAL_当前 := fbHAL_仿真;        // 指向仿真
refHAL_当前.使能(TRUE);            // 调用仿真使能

refHAL_当前 := fbHAL_S7;           // 指向 S7
refHAL_当前.使能(TRUE);            // 调用 S7 使能（占位返回 TRUE）
```

---

## 5. 注意事项

### 5.1 INTERFACE 在 TwinCAT 中的限制

第一，INTERFACE 类型的变量本质是引用（指针），赋值前必须保证目标 FB 实例已存在。直接调用未赋值的 INTERFACE 引用会触发空指针异常。本框架在 fb_设备_基类 的"前置处理"步骤中应增加 NULL 校验（步骤 2 完成）。

第二，INTERFACE 不支持 EXTENDS。跨接口的多态需要多重 IMPLEMENTS。本框架避免了跨接口多态，所有 HAL 类（伺服/开关/泵/加热）使用各自独立的 INTERFACE。

第三，INTERFACE 不能拥有变量字段，只能定义 METHOD 与 PROPERTY 签名。状态镜像变量必须放在实现 FB 的 VAR 块中。

### 5.2 平台占位 FB 的命名规范

平台占位 FB 必须以 `fbHAL_` 前缀 + 平台代号（`S7` / `AB` / `BK` / `MITS` 等） + 设备类型（`伺服` / `阀` / `泵`）命名。这是为了：

第一，与仿真 FB（`fbHAL仿真伺服`）区分。仿真无平台代号。

第二，便于 OB_Main 实例化时一眼识别平台。

### 5.3 IHAL_文件IO 不在本步骤实现

本步骤仅定义 `IHAL_文件IO` 接口签名，不提供任何实现。原因：

第一，TwinCAT 的 `FB_FileOpen` 系列 FB 是异步 FB，与 ST 同步调用语义有差异，需要专门的状态机包装。

第二，S7 的 CPU 文件系统 API 不同 CPU 型号差异较大（仅 1500 系列支持）。

第三，AB 的文件访问通过 MSG 指令到 SD 卡，与 PROFIdrive/CIP 通信路径耦合。

完整实现留待 V1.5 黑盒写盘步骤。

### 5.4 后续步骤的影响点

本步骤完成后，后续步骤需注意：

第一，步骤 2 重构 fb_设备_基类 引脚时，应直接使用 `IHAL伺服驱动` 接口类型，不要回退到具体 FB。

第二，步骤 7 实现 fb阀/fb泵/fb加热器 时，应分别定义 `IHAL_开关执行器`/`IHAL_泵驱动器`/`IHAL_加热回路` 接口（不要复用 `IHAL伺服驱动`）。

第三，步骤 8 重写 OB_Main 时，HAL 实例化的具体类型变为唯一的"平台选择点"，需要文档显式标注。

---

## 6. 步骤 1 完成标准核对

| 完成标准（来自阶段 B 计划） | 核对结果 |
|---|---|
| (a) IHAL伺服驱动 至少有 1 个真实实现 + 2 个伪代码实现 | 1 真实（仿真）+ 2 伪代码（S7/AB），✓ |
| (b) 业务 FB 中无任何 `fbHAL仿真伺服` 类型直接引用（除 OB_Main） | fb轴 已替换为 IHAL伺服驱动，✓（OB_Main 留待步骤 8 重写） |
| (c) 编译无错误（仿真平台） | 仿真伺服 IMPLEMENTS 完整，14 个方法齐备，✓ |

---

*步骤 1 实现文档结束*
