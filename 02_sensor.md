# Sensor（传感器）组件详解

## 📋 概述

**Sensor（传感器）** 组件用于定义平台的探测能力，使平台能够检测其他平台或其组成部分。传感器是 AFSIM 中最重要的组件之一，用于仿真各种类型的传感器系统。

### 核心功能

1. **目标探测**：探测和识别其他平台或目标
2. **多模式支持**：支持多种工作模式
3. **航迹生成**：生成和维护目标航迹
4. **探测调度**：管理探测尝试的时机
5. **错误模型**：模拟传感器测量误差
6. **数据报告**：控制报告的数据类型和质量

### 重要性

⭐⭐⭐⭐⭐（最高优先级）

---

## 🔧 基本语法

### 单模式传感器

```aer
sensor <sensor-name> <base-type>
   ... 平台部件命令 ...
   ... 关节部件命令 ...
   ... 通用脚本接口 ...
   
   # 忽略设置
   ignore <category-name>
   ignore_domain [ land | air | surface | subsurface | space ]
   ignore_side <side>
   ignore_same_side
   ignore_nothing
   
   # 消息设置
   message_length <data-size-value>
   message_priority <integer-priority>
   modifier_category <category-name>
   
   # 模式设置
   mode_template ... end_mode_template
   mode <mode-name> ... end_mode
   selection_mode [ single | multiple ]
   initial_mode <mode-name>
   mode_select_delay <time-value>
   
   script bool OnSensorDetectionAttempt(WsfPlatform aTarget, WsfSensorInteraction aInteraction)
      ...
   end_script
   
   # 滤波器命令
   ... Filter Commands ...
   
   # 通用模式命令
   ... Common Mode Commands ...
   
   # 探测调度命令
   ... Detection Scheduling Commands ...
   
   # 航迹生成命令
   ... Track Formation Commands ...
   
   # 航迹信息报告命令
   ... Track Information Reporting Commands ...
   
   # 传感器特定模式命令
   ... sensor-specific mode commands ...
end_sensor
```

### 多模式传感器

```aer
sensor <sensor-name> <base-type>
   ... 传感器命令 ...
   
   mode_template
      # 所有模式共用的命令
      ... Common Mode Commands ...
      # 传感器特定模式命令
      ... sensor-specific mode commands ...
   end_mode_template
   
   mode <mode-name-1>
      # 模式1 特定命令
      ... Common Mode Commands ...
      ... sensor-specific mode commands ...
   end_mode
   
   mode <mode-name-2>
      # 模式2 特定命令
      ... Common Mode Commands ...
      ... sensor-specific mode commands ...
   end_mode
   
   # 额外的模式定义...
end_sensor
```

### 参数说明

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `<sensor-name>` | 字符串 | ✅ | 传感器的唯一名称 |
| `<base-type>` | 传感器类型 | ✅ | 传感器的基类型 |

---

## 📦 预定义传感器类型

AFSIM 提供了丰富的预定义传感器类型，按功能分类如下：

### 1. 基础传感器类型

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_RADAR_SENSOR | 雷达传感器 | 主/被动雷达系统 |
| WSF_PASSIVE_SENSOR | 被动传感器 | 无源探测系统 |
| WSF_IR_SENSOR | 红外传感器 | 红外探测系统 |
| WSF_IRST_SENSOR | 红外搜索跟踪 | 红外搜索和跟踪 |
| WSF_ESM_SENSOR | 电子支援措施 | 电子信号测量 |
| WSF_ACOUSTIC_SENSOR | 声学传感器 | 水下声呐系统 |
| WSF_GEOMETRIC_SENSOR | 几何传感器 | 基于几何的探测 |
| WSF_OPTICAL_SENSOR | 光学传感器 | 可见光探测 |

### 2. 复合传感器类型

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_COMPOSITE_SENSOR | 复合传感器 | 多传感器融合 |
| WSF_MULTIREOLUTION_SENSOR | 多分辨率传感器 | 多分辨率探测 |

### 3. 专用传感器类型

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_LADAR_SENSOR | 激光雷达 | 激光探测系统 |
| WSF_SAR_SENSOR | 合成孔径雷达 | 高分辨率成像 |
| WSF_EOIR_SENSOR | 电子光学红外 | 光电红外系统 |
| WSF_OTHR_RADAR_SENSOR | 超视距雷达 | 超视距探测 |

---

## ⚙️ 主要命令详解

### 1. 忽略控制命令

**ignore**
```aer
ignore <category-name>
```
- 指示传感器应忽略对指定类别成员的探测尝试
- 可多次指定以忽略多个类别

**ignore_domain**
```aer
ignore_domain [ land | air | surface | subsurface | space ]
```
- 指示传感器应忽略对指定空间域中平台或包含在平台上的对象的探测尝试

**ignore_side**
```aer
ignore_side <side>
```
- 指示传感器应忽略对指定方平台或包含在平台上的对象的探测尝试

**ignore_same_side**
```aer
ignore_same_side
```
- 指示传感器应忽略对与其附加平台同方的平台或对象的探测尝试

**ignore_nothing**
```aer
ignore_nothing
```
- 取消任何之前的 `ignore`、`ignore_domain`、`ignore_side` 和 `ignore_same_side` 命令的效果

### 2. 消息设置命令

**message_length**
```aer
message_length <data-size-value>
```
- 指定从传感器创建的航迹消息的分配逻辑长度
- 默认值：0

**message_priority**
```aer
message_priority <integer-priority>
```
- 指定从传感器创建的航迹消息的分配优先级
- 默认值：0

### 3. 模式控制命令

**mode_template**
```aer
mode_template ... end_mode_template
```
- 定义传感器模式的默认值
- 必须在任何 `mode` 命令之前定义

**mode**
```aer
mode <mode-name> ... end_mode
```
- 定义一个模式，即可选的参数集
- 初始或默认值由 `mode_template`（如果提供）定义

**selection_mode**
```aer
selection_mode [ single | multiple ]
```
- 指示传感器是否支持多模式的同时操作
- 默认值：single

**initial_mode**
```aer
initial_mode <mode-name>
```
- 如果 `selection_mode` 为 `single`：定义传感器第一次打开时选择的模式
- 如果 `selection_mode` 为 `multiple`：定义传感器从 'off' 状态变为 'on' 状态时选择的模式
- 默认值：第一个定义的模式

**mode_select_delay**
```aer
mode_select_delay <time-value>
```
- 指定选择模式时的延迟
- 仅适用于 WSF_AGILITY_EFFECT 的 `mode_changing` 功能
- 默认值：0.0 秒

### 4. 脚本接口

**OnSensorDetectionAttempt**
```aer
script bool OnSensorDetectionAttempt(WsfPlatform aTarget, WsfSensorInteraction aInteraction)
   # 自定义探测约束逻辑
   return true;  // 接受探测
end_script
```
- 定义一个可选脚本，对传感器模型施加额外的探测约束
- 必须返回布尔值，指示是否接受传感器探测

---

## 💡 使用示例

### 示例 1：单模式雷达传感器

```aer
sensor radar_sensor WSF_RADAR_SENSOR
   sensor radar_sensor
   
   mode SEARCH_MODE
      frame_time 5.0 sec
      
      scheduler default
         # 调度器配置
      end_scheduler
      
      reports_range
      reports_bearing
      reports_elevation
      reports_velocity
      
      track_quality 0.5
   end_mode
   
   initial_mode SEARCH_MODE
end_sensor

# 在平台中使用
platform_type FIGHTER WSF_PLATFORM
   add sensor radar_sensor WSF_RADAR_SENSOR
      sensor radar_sensor
   end_sensor
end_platform_type
```

### 示例 2：多模式传感器

```aer
sensor multi_mode_radar WSF_RADAR_SENSOR
   sensor multi_mode_radar
   
   mode_template
      reports_range
      reports_bearing
      reports_elevation
      reports_velocity
      track_quality 0.5
   end_mode_template
   
   mode SEARCH_MODE
      frame_time 10.0 sec
      update_interval 0.5 sec
      
      scheduler physical_scan
         # 调度器配置
      end_scheduler
   end_mode
   
   mode TRACK_MODE
      frame_time 1.0 sec
      
      scheduler default
         # 调度器配置
      end_scheduler
      
      maximum_request_count 10
      revisit_time 1.0 sec
      dwell_time 0.5 sec
   end_mode
   
   selection_mode multiple
   initial_mode SEARCH_MODE
end_sensor
```

### 示例 3：被动红外传感器

```aer
sensor irst_sensor WSF_IRST_SENSOR
   sensor irst_sensor
   
   mode PASSIVE_IR_MODE
      frame_time 2.0 sec
      
      # 太阳约束
      solar_exclusion_angle 5 deg
      target_solar_illumination_angle 10 80 deg
      solar_elevation_at_target 10 90 deg
      
      reports_range
      reports_bearing
      reports_elevation
      reports_type
      reports_side
      
      track_quality 0.4
   end_mode
   
   ignore_same_side
end_sensor
```

### 示例 4：声学传感器

```aer
sensor sonar WSF_ACOUSTIC_SENSOR
   sensor sonar
   
   mode ACTIVE_MODE
      frame_time 5.0 sec
      
      reports_range
      reports_bearing
      reports_range_rate
      
      # 航迹误差
      range_error_sigma 10 m
      bearing_error_sigma 2 deg
      
      # 航迹建立/维护
      hits_to_establish_track 2 3
      hits_to_maintain_track 1 3
      establish_track_probability 0.8
      maintain_track_probability 0.9
   end_mode
   
   ignore_domain surface
end_sensor
```

### 示例 5：ESM 传感器

```aer
sensor esm_sensor WSF_ESM_SENSOR
   sensor esm_sensor
   
   mode INTERCEPT_MODE
      frame_time 1.0 sec
      
      reports_range
      reports_bearing
      reports_frequency
      reports_signal_to_noise
      reports_type
      
      # 方位角误差
      azimuth_error_sigma 1 deg
      
      track_quality 0.3
   end_mode
   
   ignore_same_side
end_sensor
```

---

## 🔍 模式命令详解

### 通用模式命令

**required_pd**
```aer
required_pd (0..1)
```
- 指定要使用的恒定 'required_pd' 值（如果全局仿真命令 `use_constant_required_pd` 指定为 true）
- 仅适用于实现概率检测器的传感器（如 WSF_RADAR_SENSOR 中的可选 Marcum-Swerling 检测器）
- 默认值：0.5

**cue_mode**
```aer
cue_mode [ fixed | azimuth | elevation | both | azimuth_and_elevation ]
```
- 限制特定模式的指示能力
- **fixed**：传感器不能被指示
- **azimuth**：传感器只能在方位角上被指示
- **elevation**：传感器只能在俯仰角上被指示
- **both** 或 **azimuth_and_elevation**：传感器可以在方位角和俯仰角上被指示

**azimuth_cue_limits**
```aer
azimuth_cue_limits <angle-min> <angle-max>
```
- 指定传感器可以在方位角上被指示的最小和最大角度
- 仅当 `cue_mode` 为 `azimuth` 或 `both` 时适用

**elevation_cue_limits**
```aer
elevation_cue_limits <angle-min> <angle-max>
```
- 指定传感器可以在俯仰角上被指示的最小和最大角度
- 仅当 `cue_mode` 为 `elevation` 或 `both` 时适用

**error_model**
```aer
error_model <base-name>
   # 错误模型命令
end_error_model
```
- 指定误差模型
- 默认值：none（无误差模型）

### 探测调度命令

**update_interval**
```aer
update_interval <time-value>
```
- 当调度器分配了 `physical_scan` 或 `sector_scan` 类型时需要此值
- 与 `frame_time` 值一起用于计算和物理扫描扇区以进行雷达探测

**frame_time**
```aer
frame_time <time-value>
```
- 指定传感器执行一次其搜索体积扫描所需的时间
- 也指示传感器探测报告的频率

**maximum_request_count**
```aer
maximum_request_count <integer>
```
- 如果值大于零，则此模式仅响应由 `WsfTaskManager::StartTracking` 发起的显式请求

**revisit_time**
```aer
revisit_time <time-value>
```
- 如果 `maximum_request_count` 非零，则指定应重新访问请求的频率

**dwell_time**
```aer
dwell_time <time-value>
```
- 如果 `maximum_request_count` 非零，则指定传感器执行与请求关联的探测尝试所花费的时间

**search_while_track**
```aer
search_while_track
```
- 如果 `maximum_request_count` 非零，指示可以继续处理搜索模式请求

**disables_search**
```aer
disables_search
```
- 如果 `maximum_request_count` 非零，指示如果选择此模式，则任何搜索模式的探测尝试都将被阻止

### 航迹生成命令

**azimuth_error_sigma**
```aer
azimuth_error_sigma <angle-value> | <real-value> percent_of_true_range
```
- 指定应用于传感器方位角测量误差的高斯分布的标准差

**elevation_error_sigma**
```aer
elevation_error_sigma <angle-value> | <real-value> percent_of_true_range
```
- 指定应用于传感器俯仰角测量误差的高斯分布的标准差

**range_error_sigma**
```aer
range_error_sigma <length-value> | <real-value> percent_of_true_range
```
- 指定应用于传感器距离测量误差的高斯分布的标准差

**range_rate_error_sigma**
```aer
range_rate_error_sigma <speed-value>
```
- 指定应用于传感器距离变化率测量误差的高斯分布的标准差

**hits_to_establish_track**
```aer
hits_to_establish_track <M> <N>
```
- 指示在最后 <N> 次尝试中必须有 <M> 次成功才能建立航迹
- 默认值：M 和 N 都为 1

**hits_to_maintain_track**
```aer
hits_to_maintain_track <M> <N>
```
- 一旦建立了航迹，在最后 <N> 次尝试中必须有 <M> 次成功才能维护航迹
- 默认值：M 和 N 都为 1

**establish_track_probability**
```aer
establish_track_probability [0 .. 1]
```
- 当满足 M/N 建立航迹标准时，这是建立航迹的概率
- 默认值：1.0

**maintain_track_probability**
```aer
maintain_track_probability [0 .. 1]
```
- 只要满足 M/N 维护航迹标准，这就是维护航迹的概率
- 默认值：1.0

### 航迹信息报告命令

**reports_range**
```aer
reports_range
```
- 报告从传感器到目标的斜距

**reports_bearing**
```aer
reports_bearing
```
- 报告从传感器到目标的方位角（弧度，范围 {-π, π}）

**reports_elevation**
```aer
reports_elevation
```
- 报告从传感器到目标的俯仰角

**reports_location**
```aer
reports_location
```
- 报告目标的位置（纬度、经度、高度）

**reports_velocity**
```aer
reports_velocity
```
- 报告目标的速度

**reports_range_rate**
```aer
reports_range_rate
```
- 报告目标的距离变化率

**reports_iff**
```aer
reports_iff
```
- 报告敌我识别（IFF）状态

**reports_side**
```aer
reports_side
```
- 报告目标的方别

**reports_type**
```aer
reports_type
```
- 报告目标的类型

**reports_signal_to_noise**
```aer
reports_signal_to_noise
```
- 报告信噪比

**reports_frequency**
```aer
reports_frequency
```
- 报告检测信号的频率

**reports_pulsewidth**
```aer
reports_pulsewidth | reports_pw
```
- 报告信号的脉冲宽度（也设置 reports_frequency）

**reports_pulse_repetition_interval**
```aer
reports_pulse_repetition_interval | reports_pri
```
- 报告信号的脉冲重复间隔（也设置 reports_frequency）

**track_quality**
```aer
track_quality [0 .. 1]
```
- 指定从此模式产生的航迹的'质量'
- 默认值：0.5

**send_track_drop_on_turn_off**
```aer
send_track_drop_on_turn_off <boolean-value>
```
- 指示当传感器关闭时是否应为每个活动航迹发送'航迹丢弃'消息
- 默认值：off

**reports_other**
```aer
reports_other
```
- 指定将在此传感器的航迹中报告哪些数据元素

**reports_nothing**
```aer
reports_nothing
```
- 不报告任何内容，取消任何之前的 'reports_' 命令的效果

---

## 🔍 最佳实践

### 1. 合理设置帧时间和更新间隔

```aer
# 搜索模式
frame_time 10.0 sec
update_interval 1.0 sec
scheduler physical_scan
   # 调度器配置
end_scheduler

# 跟踪模式
frame_time 1.0 sec
scheduler default
   # 调度器配置
end_scheduler
```

### 2. 控制航迹质量

```aer
track_quality 0.5  # 中等质量
hits_to_establish_track 2 3  # 需要更多探测确认
establish_track_probability 0.8  # 80% 建立概率
```

### 3. 设置测量误差

```aer
range_error_sigma 50 m
bearing_error_sigma 1 deg
elevation_error_sigma 0.5 deg
```

### 4. 使用多模式传感器

```aer
selection_mode multiple
initial_mode SEARCH_MODE

mode SEARCH_MODE
   # 搜索模式配置...
end_mode

mode TRACK_MODE
   # 跟踪模式配置...
end_mode
```

### 5. 合理设置忽略规则

```aer
ignore_same_side  # 不探测友方
ignore_domain land   # 不探测地面目标
```

---

## ⚠️ 注意事项

1. **命令兼容性**：并非所有传感器都支持所有命令
2. **模式支持**：大多数（但不是全部）传感器支持模式概念
3. **调度器要求**：某些调度器类型需要 `update_interval`
4. **计算复杂度**：复合传感器可能具有较高的计算复杂度
5. **报告控制**：报告命令不适用于不产生航迹的传感器

---

## 📚 相关文档

- [Antenna Pattern 组件](01_antenna_pattern.md) - 天线方向图组件
- [Processor 组件](03_processor.md) - 处理器组件
- [Field of View 组件](11_field_of_view.md) - 视场组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成