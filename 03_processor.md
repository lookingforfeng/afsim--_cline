# Processor（处理器）组件详解

## 📋 概述

**Processor（处理器）** 是 AFSIM 中最重要的组件之一，用于定义平台的行为逻辑和决策能力。处理器负责接收、处理和发送消息，实现平台的智能行为。

### 核心功能

1. **消息处理**：接收和处理来自传感器、武器、通信系统等组件的消息
2. **决策逻辑**：根据接收到的信息做出决策（如目标识别、威胁评估、武器分配等）
3. **消息发送**：向其他平台或组件发送控制消息和状态信息
4. **状态管理**：维护平台的内部状态和跟踪信息

### 重要性

⭐⭐⭐⭐⭐（最高优先级）

---

## 🔧 基本语法

```aer
processor <name> <base-type>
   ... 平台部件命令 ...
   
   update_interval <time-reference>
   
   # 特定处理器类型的命令
   ...
end_processor
```

### 参数说明

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `<name>` | 字符串 | ✅ | 处理器的唯一名称 |
| `<base-type>` | 处理器类型 | ✅ | 处理器的基类型（见下文预定义类型） |

---

## 📦 预定义处理器类型

AFSIM 提供了丰富的预定义处理器类型，按功能分类如下：

### 1. 核心跟踪处理器

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| ` reap_track_processor | 航迹处理器 | 处理航迹相关、融合和报告 |
| WSF_TRACK_STATE_CONTROLLER | 航迹状态控制器 | 管理航迹状态转换 |
| WSF_PERFECT_TRACKER | 完美跟踪器 | 理想化的跟踪（无误差） |
| WSF_FUSION_CENTER | 融合中心 | 多源数据融合 |

### 2. 消息和通信处理器

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_MESSAGE_PROCESSOR | 消息处理器 | 处理通用消息 |
| WSF_EXCHANGE_PROCESSOR | 交换处理器 | 数据交换和协调 |
| WSF_LINK16_COMPUTER | Link16 计算机 | Link16 数据链通信 |

### 3. 脚本和状态机处理器

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_SCRIPT_PROCESSOR | 脚本处理器 | 使用脚本定义自定义行为 |
| WSF_STATE_MACHINE | 状态机 | 基于状态的行为逻辑 |

### 4. 战斗管理处理器

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_BATTLE_MANAGER | 战斗管理器 | 战术决策和任务分配 |
| WSF_SENSORS_MANAGER_FOV | 传感器管理器（视场） | 管理传感器视场 |
| WSF_SIMPLE_SENSORS_MANAGER | 简单传感器管理器 | 简化的传感器管理 |
| WSF_WEAPONS_MANAGER_AI | 武器管理器（AI） | AI 武器分配 |
| WSF_WEAPONS_MANAGER_SAM | 武器管理器（SAM） | 地空导弹武器管理 |

### 5. 未分类处理器

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_UNCLASS_ASSET_MANAGER | 未分类资产管理器 | 资源管理 |
| WSF_UNCLASS_BM | 未分类战斗管理器 | 战斗管理 |
| WSF_UNCLASS_DISSEMINATE_C2 | 未分类C2传播 | 指挥控制信息传播 |

### 6. 传感器专用处理器

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_COHERENT_SENSOR_PROCESSOR | 相干传感器处理器 | 相干雷达处理 |
| WSF_DIRECTION_FINDER_PROCESSOR | 测向处理器 | 测向定位 |
| WSF_TRIMSIM_PROCESSOR | 配平仿真处理器 | 飞行配平仿真 |

### 7. 轨道和空间处理器

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_ORBITAL_CONJUNCTION_PROCESSOR | 轨道交会处理器 | 轨道交会检测 |

### 8. 制导和武器处理器

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_SIX_DOF_GUIDANCE_COMPUTER | 六自由度制导计算机 | 高保真制导 |
| WSF_P6DOF_GUIDANCE_COMPUTER | P6DOF制导计算机 | 精确制导 |
| WSF_WEAPON_FUSE | 武器引信 | 武器引信控制 |
| WSF_WEAPON_TRACK_PROCESSOR | 武器航迹处理器 | 武器目标跟踪 |
| WSF_AIR_TARGET_FUSE | 空中目标引信 | 空中目标引信 |
| WSF_GROUND_TARGET_FUSE | 地面目标引信 | 地面目标引信 |

### 9. 感知和任务处理器

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_PERCEPTION_PROCESSOR | 感知处理器 | 目标感知和识别 |
| WSF_TASK_PROCESSOR | 任务处理器 | 任务管理 |
| WSF_THREAT_PROCESSOR | 威胁处理器 | 威胁评估 |
| WSF_QUANTUM_TASKER_PROCESSOR | 量子任务处理器 | 高级任务调度 |
| WSF_IMAGE_PROCESSOR | 图像处理器 | 图像数据处理 |
| WSF_INTERSECT_PROCESSOR | 交叉处理器 | 几何交叉计算 |

### 10. 其他专用处理器

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_SA_PROCESSOR | 态势感知处理器 | 态势感知 |
| WSF_RIPR_PROCESSOR | RIPR处理器 | RIPR协议处理 |
| WSF_UPLINK_PROCESSOR | 上行链路处理器 | 上行链路通信 |
| WSF_BRAWLER_PROCESSOR | 战斗处理器 | 战斗仿真 |

---

## ⚙️ 通用命令

### update_interval

指定处理器的周期性更新间隔。

```aer
update_interval <time-reference>
```

**参数：**
- `<time-reference>`：时间值（如 `1.0 sec`、`5.0 sec`）

**说明：**
- 如果非零，仿真将按指定间隔周期性调用处理器
- 如果为零，处理器仅响应显式消息
- 默认值：`0.0`

**注意：** 并非所有处理器都支持周期性更新。

---

## 🎯 WSF_TRACK_PROCESSOR 详细说明

`WSF_TRACK_PROCESSOR` 是最常用的处理器类型之一，用于航迹管理。

### 概述

`WSF_TRACK_PROCESSOR` 实现了 track_manager 的处理器接口，负责两个主要功能：

1. **接收报告**：从本地和外部源接收报告，并将其提供给 track_manager 进行相关和融合
2.，发送更新**：将更新的航迹发送给相关方

### 基本语法

```aer
processor <name> WSF_TRACK_PROCESSOR
   # 通用处理器命令
   update_interval <time-reference>
   
   # 主/非主航迹处理器设置
   master_track_processor
   # 或
   non_master_track_processor
   
   # 航迹管理器设置（仅非主处理器）
   track_manager
      # track_manager 子命令
   end_track_manager
   
   # 航迹清理命令
   purge_interval <time-value>
   drop_after_inactive <time-value>
   track_history_retention_interval <time-value>
   
   # 报告命令
   external_link <link-name>
   report_to <platform-name>
   report_interval <time-value>
   report_method [batch | cyclic | on_update | on_update_fused]
   fused_track_reporting <boolean-value>
   raw_track_reporting <boolean-value>
   pass_through_reporting <boolean-value>
   candidate_track_reporting <boolean-value>
   unchanged_track_reporting <boolean-value>
   update_on_report <boolean-value>
   
   # 接收报告同化命令
   circular_report_rejection <boolean-value>
   inbound_filter
      reject non_sensor_reports
   end_inbound_filter
   
   # 脚本接口
   on_initialize
      # 初始化脚本
   end_on_initialize
   
   script bool is_track_reportable(WsfTrack aTrack)
      # 自定义报告逻辑
   end_script
   
end_processor
```

### 主要命令详解

#### 1. 主/非主航迹处理器

**master_track_processor**
```aer
master_track_processor
```
- 指示此处理器应作为平台的主航迹处理器
- 直接访问平台的主管理器对象和主航迹列表
- 这是默认行为

**non_master_track_processor**
```aer
non_master_track_processor
```
- 指示此处理器不作为平台的主航迹处理器
- 创建自己的 track_manager 对象
- 维护与平台主航迹列表分离的航迹列表

#### 2. 航迹清理命令

**purge_interval**
```aer
purge_interval <time-value>
```
- 指定航迹清理的时间间隔

**drop_after_inactive**
```aer
drop_after_inactive <time-value>
```
- 指定航迹在超过指定时间无d更新后将被丢弃
- 如果报告融合航迹，将通过外部链路发送 WsfTrackDropMessage
- 默认值：无限（不清理航迹）

**track_history_retention_interval**
```aer
track_history_retention_interval <time-value>
```
- 指定航迹历史应保留的时间间隔
- 仅当关联的 track_manager 中设置了 retain_track_history 时有效
- 默认值：1 小时

#### 3. 报告控制命令

**report_interval**
```aer
report_interval <time-value>
```
- 按给定间隔报告航迹（原始或融合）
- 每个航迹将在每个报告间隔向外部连接实体发送一次
- 默认值：10 秒（如果定义了外部链路）

**report_method**
```aer
report_method [batch | cyclic | on_update | on_update_fused]
```
指定报告航迹的策略：

- **batch**：在报告间隔开始时报告所有航迹。新航迹将立即报告
- **cyclic**：在整个报告间隔内报告航迹。报告间隔为 T/(N-1)，其中 T 是报告间隔，N 是主航迹列表中的航迹数
- **on_update**：航迹在更新时报告
- **on_update_fused**：等同于 `report_method on_update` + `fused_track_reporting on` + `circular_report_rejection on` + `unchanged_track_reporting off`

默认值：**batch**

**fused_track_reporting**
```aer
fused_track_reporting <boolean-value>
```
- 指示是否应向外部连接实体报告融合（本地）航迹
- 默认值：off

**raw_track_reporting**
```aer
raw_track_reporting <boolean-value>
```
- 指示是否应向外部连接实体报告非本地（'原始'）航迹
- 默认值：on

**pass_through_reporting**
```aer
pass_through_reporting <boolean-value>
```
- 指示任何非本地（'原始'）航迹应立即报告给外部连接实体
- 与 raw_track_reporting 相同，但报告是'透传'模式，而不是基于间隔

**candidate_track_reporting**
```aer
candidate_track_reporting <boolean-value>
```
- 指示是否应报告'候选航迹'（即滤波器尚未稳定的过滤传感器测量值）

**unchanged_track_reporting**
```aer
unchanged_track_reporting <boolean-value>
```
- 指示自上次报告间隔以来数据未更改的航迹是否应再次报告
- 默认值：on

**update_on_report**
```aer
update_on_report <boolean-value>
```
- 指定是否将航迹信息更新到报告时间
- 如果启用，航迹位置和位置不确定性将在发送航迹报告之前更新
- 默认值：true（如果启用了 quantitative_track_quality）

#### 4. 接收报告同化命令

**circular_report_rejection**
```aer
circular_report_rejection <boolean-value>
```
- 指示如何处理被确定为'循环'的接收航迹报告
- 默认值：off

**inbound_filter**
```aer
inbound_filter
   reject non_sensor_reports
end_inbound_filter
```
- 控制接收报告的处理
- `reject non_sensor_reports`：忽略非直接传感器报告

### 脚本接口

**is_track_reportable**
```aer
script bool is_track_reportable(WsfTrack aTrack)
   bool isReportable = true;
   if (aTrack.TimeSinceUpdated() > 60.0) isReportable = false;
   return isReportable;
end_script
```
- 提供对报告哪些航迹的额外控制级别
- 如果定义，将在标准融合或原始航迹报告导致航迹报告时调用
- 返回 true 表示应报告，false 表示不应报告

---

## 💡 使用示例

### 示例 1：基本航迹处理器

```aer
# 定义一个基本的航迹处理器
processor TRACK_PROC WSF_TRACK_PROCESSOR
   master_track_processor
   
   # 报告设置
   report_interval 5.0 sec
   report_method batch
   fused_track_reporting on
   raw_track_reporting off
   
   # 航迹清理
   drop_after_inactive 300.0 sec
   track_history_retention_interval 3600.0 sec
   
   # 外部链路
   external_link comm1
   report_to AWACS_PLATFORM
end_processor

# 在平台中使用
platform_type FIGHTER WSF_PLATFORM
   processor TRACK_PROC
   add sensor radar WSF_RADAR_SENSOR
      sensor radar
   end_sensor
   add comm comm1 WSF_COMM
      comm comm1
   end_comm
end_platform_type
```

### 示例 2：脚本处理器

```aer
# 定义一个脚本处理器
processor SCRIPT_PROC WSF_SCRIPT_PROCESSOR
   update_interval 1.0 sec
   
   on_initialize
      PRINT "Script processor initialized"
   end_on_initialize
   
   on_update
      # 自定义更新逻辑
      PRINT "Processor update at " + SIMTIME
   end_on_update
end_processor
```

### 示例 3：战斗管理器

```aer
# 定义一个战斗管理器
processor BATTLE_MGR WSF_BATTLE_MANAGER
   update_interval 0.5 sec
   
   # 战斗管理器特定设置
   # （具体命令取决于 WSF_BATTLE_MANAGER 的实现）
end_processor

# 在平台中使用
platform_type COMMAND_POST WSF_PLATFORM
   processor BATTLE_MGR
   add comm radio WSF_COMM
      comm radio
   end_comm
end_platform_type
```

### 示例 4：非主航迹处理器

```aer
# 定义一个非主航迹处理器（用于特殊目的）
processor SPECIAL_TRACKER WSF_TRACK_PROCESSOR
   non_master并发_track_processor
   
   track_manager
      # 自定义 track_manager 设置
      retain_track_history on
      track_history_retention_interval 1800.0 sec
   end_track_manager
   
   # 仅报告原始航迹
   raw_track_reporting on
   fused_track_reporting off
   report_interval 2.0 sec
end_processor
```

---

## 🔍 最佳实践

### 1. 选择合适的处理器类型

- **简单场景**：使用 `WSF_TRACK_PROCESSOR` 或 `WSF_SCRIPT_PROCESSOR`
- **复杂决策**：使用 `WSF_BATTLE_MANAGER` 或 `WSF_STATE_MACHINE`
- **多源融合**：使用 `WSF_FUSION_CENTER`
- **武器管理**：使用 `WSF_WEAPONS_MANAGER_AI` 或 `WSF_WEAPONS_MANAGER_SAM`

### 2. 合理设置报告间隔

- **实时场景**：使用较短的报告间隔（1-5 秒）
- **批量处理**：使用较长的报告间隔（10-30 秒）
- **网络受限**：使用 `on_update` 方法减少网络流量

### 3. 启用循环报告拒绝

```aer
circular_report_rejection on
```
避免航迹在网络中循环传播。

### 4. 使用脚本接口自定义行为

```aer
script bool is_track_reportable(WsfTrack aTrack)
   # 自定义报告逻辑
   return aTrack.TimeSinceUpdated() < 60.0;
end_script
```

### 5. 合理管理航迹历史

```aer
track_history_retention_interval 3600.0 sec  # 1小时
```
根据仿真需求设置合适的历史保留时间。

---

## ⚠️ 注意事项

1. **处理器性能**：复杂的处理器逻辑可能影响仿真性能
2. **消息循环**：避免创建消息循环（A→B→A）
3. **更新间隔**：不是所有处理器都支持周期性更新
4. **主/非主处理器**：非主处理器维护独立的航迹列表
5. **外部链路**：报告功能需要定义外部链路

---

## 📚 相关文档

- [Sensor 组件](02_sensor.md) - 传感器组件
- [Weapon 组件](04_weapon.md) - 武器组件
- [Comm 组件](09_comm.md) - 通信组件
- [Network 组件](08_network.md) - 网络组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成