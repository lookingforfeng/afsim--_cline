# Mover（运动模型）组件详解

## 📋 概述

**Mover（运动模型）** 是 AFSIM 中定义平台运动域和运动方式的平台子系统。每个运动器类型定义定义平台在仿真运行时的移动行为。平台只能定义一种类型的运动器。

### 核心功能

1. **运动域定义**：定义平台可以在哪个域中移动（空中、地面、水面、水下、太空等）
2. **运动行为**：定义平台如何在域内移动
3. **航路跟随**：支持航路点导航和路径规划
4. **物理仿真**：基于物理属性（空气动力学、质量、推力等）进行高保真仿真
5. **平台跟踪**：支持跟踪其他平台或目标

### 重要性

⭐⭐⭐⭐⭐（最高优先级）

---

## 🔧 基本语法

### 全局定义（可复用）

```aer
mover <mover-name> <mover-type>
   ... 平台部件命令 ...
   
   update_interval <time-reference>
   update_time_tolerance <time-reference>
end_mover
```

### 在平台中定义

```aer
platform_type <platform-name> WSF_PLATFORM
   mover <mover-type>
      ... 运动器命令 ...
   end_mover
end_platform_type
```

### 参数说明

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `<mover-name>` | 字符串 | ✅（全局定义） | 运动器的唯一名称 |
| `<mover-type>` | 运动器类型 | ✅ | 运动器的类型（见下文） |

---

## 📦 预定义运动器类型

AFSIM 提供了多种预定义运动器类型，按功能分类如下：

### 1. 航路型运动器（Route Type Movers）

这些运动器是简化的运动器，可以通过定义航路点使它们在仿真期间从一个位置移动到另一个位置。

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_SUBSURFACE_MOVER | 水下运动器 | 潜艇、水下无人航行器 |
| WSF_SPACE_MOVER | 空间运动器 | 卫星、空间站 |
| WSF_AIR_MOVER | 空中运动器 | 飞机、无人机 |
| WSF_SURFACE_MOVER | 水面运动器 | 舰船、水面艇 |
| WSF_GROUND_MOVER | 地面运动器 | 车辆、地面机器人 |

**特点：**
- 平台移动基于数学计算，不一定基于平台的空气动力学或质量属性
- 在平台上定义的限制约束其移动
- 支持航路点导航

### 2. 跟随型运动器（Follower Type Movers）

这些运动器"附加"到航路型运动器上，用于使平台实例"跟随"其他平台。

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_FORMATION_FLYER | 编队飞行运动器 | 飞机编队飞行 |
| WSF_TOWED_MOVER | 拖曳运动器 | 被拖曳的平台 |

**特点：**
- 跟随其他平台移动
- 保持相对位置和姿态

### 3. 跟踪型运动器（Track Type Movers）

这些运动器引导到航迹，移动基于平台的空气动力学和质量属性。此类型的运动器通常用于武器上，以定义其在仿真中的移动。

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_GUIDED_MOVER | 制导运动器 | 制导导弹 |
| WSF_UNGUIDED_MOVER | 非制导运动器 | 非制导弹药 |
| WSF_STRAIGHT_LINE_MOVER | 直线运动器 | 直线飞行武器 |

**特点：**
- 除了 WSF_STRAIGHT_LINE_MOVER，必须知道平台的质量属性、空气动力学、推力和推力持续时间
- 对于试图拦截的航迹，即使范围或速度值有微小变化，运行结果也可能显著不同
- 三个运动器类型是外部定义的

### 4. 简化弹道型运动器（Simplified Ballistic Type Movers）

这些运动器提供了一种为平台定义抛物线或弹道轨迹的方法。

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_FIRES_MOVER | 火炮运动器 | 火炮、迫击炮 |
| WSF_PARABOLIC_MOVER | 抛物线运动器 | 抛射物 |
| WSF_TBM_MOVER | 弹道导弹运动器 | 弹道导弹 |

**特点：**
- 定义抛物线或弹道轨迹
- 简化的物理模型

### 5. 高保真型运动器（High-Fidelity Type Movers）

这些运动器是详细的运动器，支持基于物理的运动学，包括姿态（航向、俯仰和横滚）以及高度效应。

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| WSF_P6DOF_MOVER | P6DOF 运动器 | 高保真导弹仿真 |
| WSF_SIX_DOF_MOVER | 六自由度运动器 | 高保真飞行仿真 |

**特点：**
- 平台移动完全基于数学，包括平台的详细空气动力学、推进和质量属性
- 通常可以跟随航路点，但也提供其他控制选项
- 支持姿态控制

---

## ⚙️ 主要命令详解

### 1. 更新间隔

**update_interval**
```aer
update_interval <time-reference>
```
- 如果非零，指定仿真将调用运动器的周期性时间间隔
- 如果为零，则仅在需要确定包含平台的位置时才会调用运动器
- 默认值：0 秒，除非被特定运动器实现覆盖

**使用场景：**
- 需要频繁更新的平台（如高速飞机）
- 需要精确控制的平台（如导弹）
- 节省计算资源（设置为较大的值）

### 2. 更新时间容差

**update_time_tolerance**
```aer
update_time_tolerance <time-reference>
```
- 当仿真请求位置更新时，如果自上次更新以来的时间小于或等于此值，则运动器将忽略更新
- 默认值：大多数运动器实现将其定义为以适当于实现的标称速度移动 1 米所需的时间
- 注意：运动器实现可能会选择忽略此命令

**使用场景：**
- 减少不必要的计算
- 平衡仿真精度和性能

---

## 💡 使用示例

### 示例 1：全局定义的运动器

```aer
# 全局定义一个战斗机运动器
mover FIGHTER_MOVER WSF_AIR_MOVER
   maximum_speed 600 m/sec
   minimum_speed 100 m/sec
   default_radial_acceleration 9.0 g
   
   update_interval 0.1 sec
   update_time_tolerance 0.05 sec
end_mover

# 在多个平台类型中复用
platform_type F16 WSF_PLATFORM
   mover FIGHTER_MOVER
   # 其他平台配置...
end_platform_type

platform_type F15 WSF_PLATFORM
   mover FIGHTER_MOVER
   # 其他平台配置...
end_platform_type
```

### 示例 2：在平台中直接定义运动器

```aer
# 直接在平台类型中定义运动器（推荐做法）
platform_type FIGHTER WSF_PLATFORM
   mover WSF_AIR_MOVER
      maximum_speed 600 m/sec
      minimum_speed 100 m/sec
      default_radial_acceleration 9.0 g
      cruise_speed 400 m/sec
      climb_rate 100 m/sec
      descent_rate -50 m/sec
      
      update_interval 0.1 sec
   end_mover
   
   # 其他组件...
   add sensor radar WSF_RADAR_SENSOR
      # 传感器配置...
   end_sensor
end_platform_type
```

### 示例 3：制导导弹运动器

```aer
# 定义导弹运动器
platform_type MISSILE WSF_PLATFORM
   mover WSF_GUIDED_MOVER
      # 制导运动器特定参数
      maximum_g 30.0
      guidance_law proportional_navigation
      
      update_interval 0.01 sec
   end_mover
   
   # 空气动力学数据
   aero AERO_DATA
      # 空气动力学参数...
   end_aero
   
   # 武器效果
   weapon_effects MISSILE_EFFECT
end_platform_type
```

### 示例 4：潜艇运动器

```aer
# 定义潜艇运动器
platform_type SUBMARINE WSF_PLATFORM
   mover WSF_SUBSURFACE_MOVER
      maximum_speed 30 knots
      minimum_speed 0 knots
      maximum_depth 500 m
      cruise_speed 15 knots
      
      update_interval 0.5 sec
   end_mover
   
   # 声学特征
   acoustic_signature ACOUSTIC_SIG
      # 声学特征参数...
   end_acoustic_signature
end_platform_type
```

### 示例 5：高保真导弹运动器

```aer
# 定义高保真 P6DOF 导弹运动器
platform_type ADVANCED_MISSILE WSF_PLATFORM
   mover WSF_P6DOF_MOVER
      # P6DOF 运动器特定参数
      mass_properties
         mass 500 kg
         # 其他质量属性...
      end_mass_properties
      
      propulsion
         thrust 50000 N
         burn_time 10 sec
         # 其他推进参数...
      end_propulsion
      
      aero_data
         # 详细空气动力学数据...
      end_aero_data
      
      update_interval 0.001 sec
   end_mover
   
   weapon_effects HIGH_EXPLOSIVE_EFFECT
end_platform_type
```

### 示例 6：地面车辆运动器

```aer
# 定义地面车辆运动器
platform_type TANK WSF_PLATFORM
   mover WSF_GROUND_MOVER
      maximum_speed 60 km/h
      minimum_speed 0 km/h
      maximum_grade 30 degrees
      
      update_interval 0.2 sec
   end_mover
   
   # 其他组件...
end_platform_type
```

### 示例 7：编队飞行运动器

```aer
# 定义编队飞行运动器
platform_type WINGMAN WSF_PLATFORM
   mover WSF_FORMATION_FLYER
      # 编队飞行参数
      leader LEADER_PLATFORM
      relative_position 100 m 0 m -100 m
      
      update_interval 0.1 sec
   end_mover
end_platform_type
```

---

## 🔍 最佳实践

### 1. 运动器定义方式选择

**推荐：直接在平台类型中定义**
```aer
platform_type FIGHTER WSF_PLATFORM
   mover WSF_AIR_MOVER
      # 运动器参数
   end_mover
end_platform_type
```

**理由：**
- 不同平台的运动特性通常差异很大
- 直接定义更清晰、更易维护
- 减少全局命名空间污染

**何时使用全局定义：**
- 多个平台共享完全相同的运动特性
- 需要统一管理运动参数
- 进行参数化研究（批量修改运动特性）

### 2. 合理设置更新间隔

```aer
# 高速平台
update_interval 0.1 sec

# 低速平台
update_interval 0.5 sec

# 高保真仿真
update_interval 0.001 sec
```
- 根据平台速度和仿真精度要求设置
- 平衡仿真精度和计算性能

### 3. 使用航路点导航

```aer
platform_type AIRCRAFT WSF_PLATFORM
   mover WSF_AIR_MOVER
      # 运动器参数...
   end_mover
   
   # 定义航路
   route
      waypoint 1
         position 30.0 -120.0 10000.0 m
         speed 400 m/sec
      end_waypoint
      
      waypoint 2
         position 31.0 -121.0 12000.0 m
         speed 450 m/sec
      end_waypoint
   end_route
end_platform_type
```

### 4. 选择合适的运动器类型

| 场景 | 推荐运动器 | 理由 |
|------|-----------|------|
| 普通飞机 | WSF_AIR_MOVER | 简化模型，性能好 |
| 高保真导弹 | WSF_P6DOF_MOVER | 高精度，详细物理 |
| 潜艇 | WSF_SUBSURFACE_MOVER | 专用水下运动 |
| 车辆 | WSF_GROUND_MOVER | 地面运动优化 |
| 卫星 | WSF_SPACE_MOVER | 轨道力学 |

### 5. 运动器与其他组件的集成

```aer
platform_type FIGHTER WSF_PLATFORM
   mover WSF_AIR_MOVER
      # 运动器参数...
   end_mover
   
   add sensor radar WSF_RADAR_SENSOR
      # 传感器配置...
   end_sensor
   
   add weapon missile WSF_EXPLICIT_WEAPON
      # 武器配置...
   end_weapon
   
   processor TRACK_PROC WSF_TRACK_PROCESSOR
      # 处理器配置...
   end_processor
end_platform_type
```

---

## ⚠️ 注意事项

1. **运动器唯一性**：平台只能定义一种类型的运动器
2. **命令兼容性**：某些运动器命令与特定运动器模型不兼容
3. **更新间隔**：不是所有运动器都支持周期性更新
4. **物理属性**：跟踪型运动器通常需要详细的质量和空气动力学属性
5. **仿真性能**：高保真运动器（如 P6DOF）计算成本高

---

## 🔄 运动器类型对比

### 航路型 vs 跟踪型 vs 高保真型

| 特性 | 航路型 | 跟踪型 | 高保真型 |
|------|--------|--------|----------|
| 物理模型 | 简化 | 中等 | 详细 |
| 计算成本 | 低 | 中 | 高 |
| 精度 | 低-中 | 中 | 高 |
| 适用场景 | 一般平台 | 武器 | 高精度仿真 |
| 航路点支持 | ✅ | ❌ | ✅ |
| 姿态控制 | ❌ | ❌ | ✅ |
| 空气动力学 | ❌ | ✅ | ✅ |

---

## 📚 相关文档

- [Aero 组件](06_aero.md) - 空气动力学组件
- [Route 组件](07_route.md) - 航路组件
- [Sensor 组件](02_sensor.md) - 传感器组件
- [Weapon 组件](04_weapon.md) - 武器组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成