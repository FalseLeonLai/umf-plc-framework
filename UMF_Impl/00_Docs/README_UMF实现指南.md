# UMF V1.2 框架实现 — 使用指南

> **版本**：V1.2.0  
> **适用平台**：Codesys 3.x / Beckhoff TwinCAT 3 / Siemens TIA Portal V17+  
> **参考标准**：ISA-88 (IEC 61512) / ISA-TR88.00.02 PackML / IEC 61131-3 / SICAR 架构理念  
> **规范文档**：`../UMF_v1.2.md`

---

## 1. 工程概述

本工程是基于 **UMF V1.2 规范**的完整 PLC 软件框架实现，包含从 HAL 抽象层到协调层的全部 7 层架构代码。

### 1.1 文件清单

```
UMF_Impl/
├── 00_Docs/                             设计文档
│   └── README_UMF实现指南.md            ★ 本文件
│
├── 01_HAL/                              硬件抽象层
│   ├── Interfaces/
│   │   └── IHAL伺服驱动.TcDUT           伺服驱动抽象接口
│   ├── Implementations/
│   │   └── Simulation/
│   │       └── fbHAL仿真伺服.TcPOU      离线仿真实现
│   └── HAL_时间函数.TcPOU               跨平台时间获取封装
│
├── 02_Common/                           通用服务层（平台无关）
│   ├── Types/
│   │   ├── st基础类型.TcDUT             数据类型别名
│   │   ├── e枚举定义.TcDUT              全局枚举
│   │   ├── st接口类型.TcDUT             命令/状态/联锁结构体
│   │   ├── st相位类型.TcDUT             V1.2 新增相位类型
│   │   └── st配置类型.TcDUT             轴/驱动器/主过程配置
│   ├── StateMachine/
│   │   ├── fb设备状态机.TcPOU            8态设备级状态机
│   │   └── fb单元状态机.TcPOU            17态 PackML 单元级状态机
│   ├── Alarm/
│   │   ├── fb报警管理器.TcPOU            全局报警池（环形缓冲）
│   │   └── fb报警通道.TcPOU             单通道报警检测
│   ├── Diagnostic/
│   │   └── fb诊断记录器.TcPOU            状态轨迹记录
│   ├── PhaseEngine/
│   │   └── FC_推进相位.TcPOU            ★ V1.2 步序推进引擎
│   └── Utility/
│       ├── fb边沿检测.TcPOU             R_TRIG/F_TRIG 替代
│       └── fb定时器封装.TcPOU           基于绝对时间戳的定时器
│
├── 03_Devices/                          设备对象层（L3）
│   └── Axis/
│       └── fb轴.TcPOU                   通用轴设备FB ★ 核心
│
├── 04_Units/                            单元层（L4，按需扩展）
├── 05_Coordination/                     协调层（L5）
│   └── fb主过程.TcPOU                   主过程FB（含步序引擎集成）
│
├── 06_HMI_Interface/                    HMI接口层（L6）
│   └── fb_HMI_网关.TcPOU               HMI数据交换网关
│
├── 07_Safety/                           安全层（独立任务）
│   ├── fb安全监视.TcPOU                 急停/安全门监控
│   └── fb联锁生成器.TcPOU              联锁字汇总
│
├── 08_Config/                           配置驱动核心（纯数据）
│   ├── db轴配置.TcGVL                   轴配置数组
│   └── db相位配置.TcGVL               ★ V1.2 相位配置表
│
├── 09_Program/                          主程序组织
│   └── OB_Main.TcPOU                    主扫描周期 ★ 集成入口
│
└── 10_Test/                             测试与仿真（待扩展）
```

---

## 2. 快速开始

### 2.1 平台适配

**步骤 1**：选择目标平台，替换 HAL 实现。

| 平台 | 操作 |
|---|---|
| Codesys 3.x | 替换 `fbHAL仿真伺服` 为 `SM3_Basic` 封装 |
| TwinCAT 3 | 替换为 `Tc2_MC2` 封装，接口签名一致 |
| TIA Portal V17+ | 替换为 `MC_Power/MC_MoveAbsolute` 封装 |

### 2.2 配置适配

**步骤 2**：修改 `08_Config/db轴配置.TcGVL` 中的 `arr轴配置` 数组。

仅需改以下字段：
- `sName` — 轴名称  
- `n硬件通道号` — 驱动器地址  
- `f最大速度/f默认速度/f默认加速度` — 运动参数  
- `f软限位正/f软限位负` — 行程范围  
- `x启用` — 设为 FALSE 即可禁用该轴  

**步骤 3**：修改 `08_Config/db相位配置.TcGVL` 中的 `arr相位` 数组。

根据实际工艺流程重新排列相位步序，调整目标位置、速度和超时阈值。

### 2.3 编译运行

**步骤 4**：编译下载。无需修改任何 FB 逻辑代码。

---

## 3. 框架核心特性

### 3.1 七层分层架构

```
L6  HMI/SCADA 接口层     ← 数据搬运与权限校验
L5  协调与配方层           ← 主过程 + 步序引擎 + 报警汇总
L4  单元/工艺层            ← PackML 17态 完整状态机
L3  设备对象层             ← PackML 8态 裁剪状态机（fb轴）
L2  通用服务层             ← 状态机/报警/诊断/推进引擎（平台无关）
L1  HAL 抽象硬件层         ← IO/通讯/伺服/时间（平台相关）
L0  平台运行时              ← PLC 操作系统层
```

### 3.2 双层状态机

| 层级 | 模型 | 状态数 | 适用范围 |
|---|---|---|---|
| 单元级 | PackML 完整 | 17态 | L4 单元 / L5 主过程 |
| 设备级 | PackML 裁剪 | 8态 | L3 轴/阀/泵/加热器 |

### 3.3 协议头-载荷分离（V1.2 旗舰特性）

步序引擎（`FC_推进相位`）只认协议头（`st命令字 + st状态字`），设备专属业务数据由设备 FB 消费。

**调用方只需三行代码**：

```pascal
CASE n主步序 OF
    10:
        gvl_设备.fb_X轴.stCmd.f目标位置 := refCfg.arr相位[10].f目标位置;
        IF FC_推进相位(n主步序, t软超时, t硬超时, nCmdID,
                        gvl_设备.fb_X轴.stCmd, gvl_设备.fb_X轴.stSts,
                        st锁, refAlarmPool) THEN
            n主步序 := 20;
        END_IF;
END_CASE;
```

### 3.4 配置驱动（零代码适配）

| 场景 | 改动位置 | 是否改代码 |
|---|---|---|
| 丝杆导程 10mm→5mm | `arr轴配置[0].f丝杆导程_mm := 5.0` | ✗ |
| 最大速度降低 | `arr轴配置[0].f最大速度 := 300.0` | ✗ |
| 增加第5条轴 | `n轴数量 := 5` + 追加配置 | ✗ |
| 禁用某条轴 | `x启用 := FALSE` | ✗ |
| 调整相位超时 | `arr相位[10].t硬超时 := T#5S` | ✗ |
| 伺服品牌更换 | 替换 HAL 实现 | **仅 HAL 层** |

---

## 4. 关键数据结构

### 4.1 标准接口三件套

每个 L3 设备 FB 的标准引脚：

```
VAR_IN_OUT  refCfg (配置引用) + refHAL (HAL实例) + refAlarmPool (报警池)
VAR_INPUT   stCmd (st命令字)  + stIlk (st联锁字)
VAR_OUTPUT  stSts (st状态字)
```

### 4.2 报警编码规则

编码格式 `AABBCCDD`（16进制）：
- AA = 区域编号
- BB = 单元编号
- CC = 设备编号
- DD = 故障细项

示例：`16#00011001` = 区域00 / 单元01 / 设备10 / 跟随误差(01)

### 4.3 四级报警体系

| 级别 | 枚举 | 处理 |
|---|---|---|
| INFO | e提示 | 仅记录 |
| WARNING | e警告 | 记录 + HMI提示，不停机 |
| FAULT | e故障 | 触发HOLD，人工确认后Reset |
| CRITICAL | e严重 | 立即ABORT，必须CLEAR + Reset |

---

## 5. 落地建议顺序（严格）

1. 固化 `02_Common/Types/` → **冻结接口**
2. 实现通用服务 FB → **单元测试 ≥ 80%**
3. 选平台实现 HAL → 跑通基础 IO 与伺服
4. 实现 `fb轴` → 以骨架为模板
5. 搭建 `08_Config/` → Excel/JSON 生成初值
6. 扩展阀/泵/加热器等设备 FB
7. 最后进入 L4/L5 工艺与配方层

> ⚠️ **反模式**：从 L5 往下做 — 这是大多数团队框架失败的根本原因。

---

## 6. 兼容性说明

- V1.1 → V1.2：接口结构体只新增字段，**向后兼容**
- V1.0 → V1.2：枚举命名需替换（参考规范文档 §12.2 迁移对照表）
- HAL 接口签名冻结，跨平台实现无需改动

---

## 7. 后续扩展方向

- (a) `fb单元状态机` 的完整 PackML 17 态迁移矩阵 + 决策表
- (b) `fb报警管理器` 的首出记录增强
- (c) TIA Portal 与 CODESYS 的 OOP HAL 实现对比
- (d) 结构化配方树设计
- (e) OPC UA Companion Spec 信息模型映射

---

*文档结束 — UMF V1.2 实现指南*
