# AFSIM 可复用组件完整清单 - 补充说明

## 📋 完整组件列表（经过核对）

根据 AFSIM 2.9.0 官方文档的系统核对，以下是**所有**可以在全局定义的可复用组件：

### ✅ 核心组件（已文档化）

| 序号 | 组件类型 | 中文名称 | 状态 | 重要性 |
|-----|---------|---------|------|--------|
| 1 | `antenna_pattern` | 天线方向图 | ✅ 已完成 | ⭐⭐⭐⭐⭐ |
| 2 | `sensor` | 传感器 | ✅ 已完成 | ⭐⭐⭐⭐⭐ |
| 3 | `processor` | 处理器 | 📝 待完成 | ⭐⭐⭐⭐⭐ |
| 4 | `weapon` | 武器 | 📝 待完成 | ⭐⭐⭐⭐ |
| 5 | `weapon_effects` | 武器效果 | 📝 待完成 | ⭐⭐⭐⭐ |

### ✅ 运动和导航组件

| 序号 | 组件类型 | 中文名称 | 状态 | 重要性 |
|-----|---------|---------|------|--------|
| 6 | `mover` | 运动模型 | 📝 待完成 | ⭐⭐⭐⭐⭐ |
| 7 | `aero` | 气动数据 | 📝 待完成 | ⭐⭐⭐ |
| 8 | `route` | 路径 | 📝 待完成 | ⭐⭐⭐ |

### ✅ 通信和网络组件

| 序号 | 组件类型 | 中文名称 | 状态 | 重要性 |
|-----|---------|---------|------|--------|
| 9 | `network` | 网络 | 📝 待完成 | ⭐⭐ |
| 10 | `comm` | 通信系统 | 📝 待完成 | ⭐⭐ |
| 11 | `router` | 路由器 | 📝 待完成 | ⭐ |
| 12 | `router_protocol` | 路由协议 | 📝 待完成 | ⭐ |
| 13 | `route_network` | 路由网络 | 📝 待完成 | ⭐ |

### ✅ 其他专用组件

| 序号 | 组件类型 | 中文名称 | 状态 | 重要性 |
|-----|---------|---------|------|--------|
| 14 | `field_of_view` | 视场 | 📝 待完成 | ⭐⭐ |
| 15 | `classification` | 分类 | 📝 待完成 | ⭐ |
| 16 | `propagator` | 传播模型 | 📝 待完成 | ⭐ |
| 17 | `acoustic_signature` | 声学特征 | 📝 待完成 | ⭐ |
| 18 | `sensor_mode` | 传感器模式 | 📝 待完成 | ⭐ |

---

## 🔍 关键发现

### 1. mover 是可复用组件！

**重要发现：** `mover` 确实可以在全局定义为可复用组件，然后在多个平台类型中引用。

**语法：**
```
# 全局定义 mover
mover <mover-name> <mover-type>
   # mover 参数
end_mover

# 在平台类型中引用
platform_type FIGHTER WSF_PLATFORM
   mover <mover-name>  # 引用全局定义的 mover
end_platform_type
```

**示例：**
```
# 定义一个通用战斗机运动模型
mover FIGHTER_MOVER WSF_AIR_MOVER
   maximum_speed 600 m/sec
   minimum_speed 100 m/sec
   default_radial_acceleration 9.0 g
end_mover

# 在多个平台类型中复用
platform_type F16 WSF_PLATFORM
   mover FIGHTER_MOVER
end_platform_type

platform_type F15 WSF_PLATFORM
   mover FIGHTER_MOVER
end_platform_type
```

**注意：** 虽然 mover 可以全局定义，但在实际使用中，更常见的做法是直接在 `platform_type` 内部定义 mover，因为不同平台的运动特性通常差异较大。

---

### 2. 网络相关组件

发现了多个网络相关的可复用组件：

- **network** - 定义通信网络（如 Link 16）
- **router** - 定义网络路由器
- **router_protocol** - 定义路由协议
- **route_network** - 定义路由网络拓扑

这些组件用于复杂的网络通信仿真。

---

### 3. 特殊组件

- **acoustic_signature** - 定义平台的声学特征（用于水下声呐仿真）
- **sensor_mode** - 定义传感器的工作模式（用于多模式传感器）

---

## 📊 组件分类统计

### 按使用频率分类

**必需组件（⭐⭐⭐⭐⭐）：**
- sensor
- antenna_pattern
- processor
- mover

**常用组件（⭐⭐⭐⭐）：**
- weapon
- weapon_effects

**进阶组件（⭐⭐⭐）：**
- aero
- route

**专用组件（⭐⭐）：**
- field_of_view
- network
- comm

**高级组件（⭐）：**
- classification
- propagator
- router
- router_protocol
- acoustic_signature
- sensor_mode

---

## 🎯 使用建议

### 初学者应该掌握的组件（前5个）

1. **sensor** - 传感器是平台感知环境的核心
2. **antenna_pattern** - 雷达场景必需
3. **processor** - 定义平台行为逻辑
4. **mover** - 定义平台如何移动（虽然通常在平台内部定义）
5. **weapon** - 攻击场景需要

### 中级用户应该掌握的组件（6-10个）

6. **weapon_effects** - 与武器配套
7. **aero** - 高保真飞行模拟
8. **route** - 复杂航路规划
9. **field_of_view** - 传感器视场限制
10. **network** - 通信网络

### 高级用户可选组件（11+个）

11. **comm** - 通信设备
12. **classification** - 目标分类
13. **propagator** - 信号传播模型
14. **router** - 网络路由
15. **acoustic_signature** - 声学特征
16. **sensor_mode** - 传感器模式

---

## ⚠️ 重要说明

### mover 的特殊性

虽然 `mover` 可以作为可复用组件在全局定义，但在实际使用中：

**✅ 推荐做法：** 直接在 `platform_type` 内部定义 mover
```
platform_type FIGHTER WSF_PLATFORM
   mover WSF_AIR_MOVER
      maximum_speed 600 m/sec
      # ... 其他参数
   end_mover
end_platform_type
```

**原因：**
1. 不同平台的运动特性差异很大
2. 直接定义更清晰、更易维护
3. 减少全局命名空间污染

**❓ 何时使用全局 mover：**
- 多个平台共享完全相同的运动特性
- 需要统一管理运动参数
- 进行参数化研究（批量修改运动特性）

---

## 📝 文档完成度

### 已完成文档（2/18）
- ✅ 01_antenna_pattern.md
- ✅ 02_sensor.md

### 待完成文档（16/18）
- 📝 03_processor.md（最重要！）
- 📝 04_weapon.md
- 📝 05_weapon_effects.md
- 📝 06_aero.md
- 📝 07_route.md
- 📝 08_network.md
- 📝 09_comm.md
- 📝 10_mover.md（重要！）
- 📝 11_field_of_view.md
- 📝 12_classification.md
- 📝 13_propagator.md
- 📝 14_router.md
- 📝 15_router_protocol.md
- 📝 16_acoustic_signature.md
- 📝 17_sensor_mode.md
- 📝 18_route_network.md

---

## 🔗 参考资料

- AFSIM 2.9.0 官方文档：`D:\Program Files\afsim2.9.0\documentation\html\docs`
- 命令索引：`wsf-commandindex.html`
- 各组件详细文档：`docs/<component>.html`

---

**更新日期：** 2026-02-09
**核对状态：** ✅ 已完成系统核对
**总组件数：** 18 个可复用组件
