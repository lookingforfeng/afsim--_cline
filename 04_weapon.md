# Weapon（武器）组件详解

## 📋 概述

**Weapon（武器）** 是 AFSIM 中用于定义平台攻击能力的组件。武器的目的是摧毁或干扰敌方平台和系统。炸弹是旨在摧毁的武器示例，而雷达干扰器是旨在干扰的武器示例。

### 核心功能

1. **武器发射**：控制武器的发射过程和时机
2. **弹药管理**：管理武器的数量、装填和补给
3. **目标指示**：支持目标指示和预测拦截点
4. **武器效果**：定义武器对目标的破坏或干扰效果
5. **发射控制**：控制发射间隔、齐射和重装填

### 重要性

⭐⭐⭐⭐（高优先级）

---

## 🔧 基本语法

```aer
weapon <并发 <name> <type>
   ... 平台部件命令 ...
   ... 关节部件命令 ...
   
   on | off
   
   update_interval <time-reference>
   
   launch_computer <type>
      # launch_computer 子命令
   end_launch_computer
   
   quantity <real-reference>
   maximum_quantity <real-reference>
   
   firing_delay <random-time-reference>
   firing_interval <random-time-reference>
   salvo_interval <random-time-reference>
   maximum_request_count <integer-value>
   
   automatic_target_cueing <boolean-value>
   cue_to_predicted_intercept <boolean-value>
   
   unknown_target_range <length-reference>
   unknown_target_altitude <length-reference> [agl | msl | relative]
   
   reload_increment <real-reference>
   reload_inventory <real-reference>
   reload_threshold <real-reference>
   reload_time <random-time-reference>
   inhibit_while_reloading <boolean-value>
   
   weapon_effects <string-reference>
end_weapon
```

### 参数说明

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `<name>` | 字符串 | ✅ | 武器的唯一名称 |
| `<type>` | 武器类型 | ✅ | 武器的基类型（见下文预定义类型） |

---

## 📦 预定义武器类型

AFSIM 提供了多种预定义武器类型，按功能分类如下：

### 1. 基础武器类型

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_EXPLICIT_WEAPON | 显式武器 | 需要显式定义轨迹的武器（导弹、炸弹等） |
| WSF_IMPLICIT_WEAPON | 隐式武器 | 不需要显式轨迹的武器（直接命中武器） |
| WSF_LASER_WEAPON | 激光武器 | 激光制导武器 |
| WSF_CUED_LASER_WEAPON | 指示激光武器 | 需要外部指示的激光武器 |
| WSF_RF_JAMMER | 射频干扰器 | 电子战干扰武器 |

### 2. 高保真武器eba武器类型

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_SIX_DOF_EXPLICIT_WEAPON | 六自由度显式武器 | 高保真六自由度导弹仿真 |
| WSF_P6DOF_EXPLICIT_WEAPON | P6DOF显式武器 | 精确六自由度导弹仿真 |

### 3. 专用武器类型

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_CHAFF_WEAPON | 诱饵武器 | 释放诱饵（箔条等） |

---

## ⚙️ 主要命令详解

### 1. 状态控制

**on | off**
```aer
on
# 或
off
```
- 定义武器引入仿真时的初始状态
- 默认值：
  - `WSF_EXPLICIT_WEAPON`：on
  - `WSF_RF_JAMMER`：off

### 2. 更新间隔

**update_interval**
```aer
update_interval <time-reference>
```
- 指定需要它的武器类型的更新间隔
- 默认值：0 sec

### 3. 发射计算机

**launch_computer**
```aer
launch_computer <type>
   # launch_computer 子命令
end_launch_computer
```
- 指定需要它的武器类型的发射计算机
- 第一种形式：当武器上尚未定义发射计算机时使用
- 第二种形式：当武器上已经实例化发射计算机时使用

### 4. 弹药管理

**quantity**
```aer
quantity <real-reference>
```
- 指定初始可用的弹药数量
- 默认值：0.0

**maximum_quantity**
```aer
maximum_quantity <real-reference>
```
- 指定武器上可能存在的最大弹药数量
- 用于约束武器重装填
- 默认值：无限

### 5. 发射控制

**firing_delay**
```aer
firing_delay <random-time-reference>
```
- 仅适用于由 `WsfWeapon.FireSalvo` 或 `WsfTaskManager.FireAt` 发起的发射请求
- 指定从请求发出到第一发（或唯一一发）发射之间经过的时间
- 可能导致武器向不存在的航迹发射（即目标平台在 Fire 命令发出后从仿真中移除）
- 默认值：0.0 sec

**firing_interval**
```aer
firing_interval <random-time-reference>
```
- 指定武器上次完成发射请求与下次发射之间必须经过的时间
- 与 `salvo_interval` 不同，此值指定另一个 Fire() 请求可以执行之前发生的最小时间延迟
- 默认值：0.0 sec

**salvo_interval**
```aer
salvo_interval <random-time-reference>
```
- 仅适用于由 `WsfWeapon.FireSalvo` 或 `WsfTaskManager.FireAt` 发起的发射请求
- 指定多发请求中各发之间经过的时间量
- 齐射中每发的时间为：
  - T₁ = T + firing_delay
  - T₂ = T并发₁ + salvo_interval
  - Tₙ = Tₙ₋₁ + salvo_interval
- 默认值：0.0 sec

**maximum_request_count**
```aer
maximum_request_count <integer-value>
```
- 指定可能同时活动的齐射发射请求（`WsfWeapon.FireSalvo` 或 `WsfTaskManager.FireAt`）的最大数量
- 默认值：1

### 6. 目标指示

**automatic_target_cueing**
```aer
automatic_target_cueing <boolean-value>
```
- 仅适用于由 `WsfWeapon.FireSalvo` 或 `WsfTaskManager.FireAt` 发起的发射请求
- 如果为 true 且武器支持指示，武器将被指示到请求中指定的航迹
- 如果为 false，武器将不会被指示
- 默认值：true

**cue_to_predicted_intercept**
```aer
cue_to_predicted_intercept <boolean-value>
```
- 如果 `automatic_target_cueing` 为 true，指定武器应指示到航迹位置（false）还是预测拦截位置（true）
- 默认值：false

### 7. 未知目标处理

**unknown_target_range**
```aer
unknown_target_range <length-reference>
```
- 指定用于推导目标位置的范围，如果：
  - 发射请求上未指定目标航迹，或
  - 指定了目标航迹但不包含足够的信息来推导位置
- 如果需要推导位置，将使用以下值组成：
  - 此命令的值
  - `unknown_target_altitude` 命令的值
  - 提供的目标航迹的方位角（如果可用）或发射平台的航向
- 默认值：无

**unknown_target_altitude**
```aer
unknown_target_altitude <length-reference> [agl | msl | relative]
```
- 指定推导目标位置时使用的海拔高度
- 仅当 `unknown_target_range` 也被指定时此命令才有效
- 默认值：1 m agl

### 8. 重装填管理

**reload_increment**
```aer
reload_increment <real-reference>
```
- 指定从外部补给弹舱（ERM）获取并添加到武器的弹药数量，当发生重装填事件时
- 默认值：0

**reload_inventory**
```aer
reload_inventory <real-reference>
```
- 指定从外部补给弹舱（ERM）可用的弹药数量，这是武器重装填的有限来源
- 默认值：0（禁用任何重装填能力）

**reload_threshold**
```aer
reload_threshold <real-reference>
```
- 指定开始重装填事件的弹药数量
- 仅在成功的武器 Fire() 之后评估重装填潜力
- 默认值：0

**reload_time**
```aer
reload_time <random-time-reference>
```
- 指定从武器重装填开始到重装填完成之间经过的时间
- 默认值：0 s

**inhibit_while_reloading**
```aer
inhibit_while_reloading <boolean-value>
```
- 指示重装填进行时是否禁止发射
- 如果为 false，发射将继续进行，直到可用数量为 0
- 如果为 true，任何请求都将被忽略
- 如果提交齐射请求（`WsfWeapon.FireSalvo` 或 `WsfTaskManager.FireAt`），齐射中的每发都是独立处理的。如果以下情况，部分齐射可能会中止：
  - 此命令的值为 false 且在齐射期间遇到 `reload_threshold`
  - 此命令的值为 true 且剩余数量在齐射完成之前变为零
- 默认值：false

### 9. 武器效果

**weapon_effects**
```aer
weapon_effects <string-reference>
```
- 指定用于确定武器有效性的 weapon_effects 类型
- 有关更多详细信息，请参阅 weapon_effects 页面

**注意：** 对于 `WSF_EXPLICIT_WEAPON`，通常将 `weapon_effects` 命令放在代表发射武器的平台定义中。

---

## 💡 使用示例

### 示例 1：基本导弹武器

```aer
# 定义一个基本的导弹武器
weapon AIM_120 WSF_EXPLICIT_WEAPON
   on
   
   # 弹药管理
   quantity 4
   maximum_quantity 4
   
   # 发射计算机
   launch_computer AIR_TO_AIR_LC
      # launch_computer 子命令
   end_launch_computer
   
   # 发射控制
   firing_delay 0.5 sec
   firing_interval 2.0 sec
   maximum_request_count 2
   
   # 目标指示
   automatic_target_cueing on
   cue_to_predicted_intercept true
   
   # 武器效果（通常在发射武器平台中定义）
end_weapon

# 在平台中使用
platform_type F16 WSF_PLATFORM
   add weapon AIM_120 WSF_EXPLICIT_WEAPON
      weapon AIM_120
      quantity 4
   end_weapon
end_platform_type
```

### 示例 2：干扰器武器

```aer
# 定义一个干扰器
weapon RF_JAMMER WSF_RF_JAMMER
   off  # 初始状态为关闭
   
   # 干扰器特定参数
   update_interval 0.1 sec
   
   # 武器效果
   weapon_effects JAMMING_EFFECT
end_weapon

# 在平台中使用
platform_type EW_AIRCRAFT WSF_PLATFORM
   add weapon RF_JAMMER WSF_RF_JAMMER
      weapon RF_JAMMER
   end_weapon
end_platform_type
```

### 示例 3：带重装填的火炮

```aer
# 定义一个带重装填功能的火炮
weapon ARTILLERY WSF_EXPLICIT_WEAPON
   on
   
   # 弹药管理
   quantity 20
   maximum_quantity 40
   
   # 重装填设置
   reload_increment 10
   reload_inventory 50
   reload_threshold 10
   reload_time 30.0 sec
   inhibit_while_reloading true
   
   # 发射控制
   firing_interval 5.0 sec
   salvo_interval 1.0 sec
   maximum_request_count 5
   
   # 发射计算机
   launch_computer ARTILLERY_LC
      # launch_computer 子命令
   end_launch_computer
end_weapon
```

### 示例 4：激光武器

```aer
# 定义一个激光武器
weapon LASER_WEAPON WSF_LASER_WEAPON
   on
   
   # 激光武器参数
   update_interval 0.01 sec
   
   # 发射控制
   firing_delay 0.0 sec
   firing_interval 0.5 sec
   
   # 目标指示
   automatic_target_cueing on
   cue_to_predicted_intercept false
end_weapon
```

### 示例 5：高保真导弹

```aer
# 定义一个高保真六自由度导弹
weapon ADVANCED_MISSILE WSF_SIX_DOF_EXPLICIT_WEAPON
   on
   
   # 弹药管理
   quantity 2
   maximum_quantity 2
   
   # 发射计算机
   launch_computer SIX_DOF_LC
      # 六自由度发射计算机设置
   end_launch_computer
   
   # 武器效果
   weapon_effects HIGH_EXPLOSIVE_EFFECT
end_weapon

# 定义发射导弹平台
platform_type MISSILE WSF_PLATFORM
   # 发射武器的平台定义
   weapon_effects HIGH_EXPLOSIVE_EFFECT
   
   mover WSF_SIX_DOF_MOVER
      # 六自由度运动模型
   end_mover
end_platform_type
```

---

## 🔍 最佳实践

### 1. 合理设置弹药数量

```aer
quantity 6
maximum_quantity 6
```
- 根据实际武器系统设置合理的初始和最大弹药数量
- 使用 `maximum_quantity` 防止重装填超过实际容量

### 2. 配置适当的发射间隔

```aer
firing_interval 2.0 sec
salvo_interval 0.5 sec
```
- `firing_interval`：控制连续发射请求之间的最小时间
- `salvo_interval`：控制齐射内各发之间的时间间隔

### 3. 启用目标指示

```aer
automatic_target_cueing on
cue_to_predicted_intercept true
```
- 对于需要瞄准的武器（如导弹），启用自动目标指示
- 使用预测拦截点提高命中率

### 4. 合理配置重装填

```aer
reload_threshold 10
reload_time 30.0 sec
inhibit_while_reloading true
```
- 设置合理的重装填阈值和时间
- 根据需求决定是否在重装填时禁止发射

### 5. 处理未知目标

```aer
unknown_target_range 10000 m
unknown_target_altitude 5000 m msl
```
- 为可能缺乏完整信息的目标提供默认位置参数

---

## ⚠️ 注意事项

1. **命令兼容性**：某些武器命令与特定武器模型不兼容
2. **武器效果位置**：对于 `WSF_EXPLICIT_WEAPON`，通常将 `weapon_effects` 放在发射武器平台的定义中
3. **发射请求限制**：`maximum_request_count` 限制同时活动的齐射请求数量
4. **重装填逻辑**：重装填仅在成功的 Fire() 之后评估
5. **齐射中止**：部分齐射可能在重装填期间中止

---

## 📚 相关文档

- [Weapon Effects 组件](05_weapon_effects.md) - 武器效果组件
- [Processor 组件](03_processor.md) - 处理器组件
- [Sensor 组件](02_sensor.md) - 传感器组件
- [Launch Computer](#) - 发射计算机

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成
