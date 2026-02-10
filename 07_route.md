# Route（航路）组件详解

## 📋 概述

**Route（航路）** 组件用于定义平台的运动路径，由一系列航路点组成。

### 核心功能

1. **航路点定义**：定义路径上的关键点
2. **速度控制**：在每个航路点设置速度
3. **路径规划**：规划平台的运动轨迹
4. **任务执行**：在航路点上执行特定任务

### 重要性

⭐⭐⭐（中高优先级）

---

## 🔧 基本语法

```aer
route
   waypoint <waypoint-number>
      position <lat> <lon> <altitude> [agl | msl | relative]
      speed <speed-value>
      altitude <altitude-value> [agl | msl | relative]
      
      # 任务选项
      loiter
      loiter_duration <time-value>
      loiter_radius <length-value>
      
      # 其他参数...
   end_waypoint
end_route
```

---

## 💡 使用示例

```aer
platform_type AIRCRAFT WSF_PLATFORM
   mover WSF_AIR_MOVER
      # 运动器配置...
   end_mover
   
   route
      waypoint 1
         position 30.0 -120.0 10000.0 m msl
         speed 400 m/sec
      end_waypoint
      
      waypoint 2
         position 31.0 -121.0 12000.0 m msl
         speed 450 m/sec
         loiter
         loiter_duration 60.0 sec
      end_waypoint
      
      waypoint 3
         position 32.0 -122.0 11000.0 m msl
         speed 400 m/sec
      end_waypoint
   end_route
end_platform_type
```

---

## ⚙️ 主要命令

- **position**：航路点位置
- **speed**：航路点速度
- **altitude**：航路点高度
- **loiter**：盘旋
- **loiter_duration**：盘旋持续时间
- **loiter_radius**：盘旋半径

---

## ⚠️ 注意事项

1. **运动器支持**：需要支持航路点的运动器类型
2. **顺序执行**：航路点按顺序执行
3. **速度约束**：速度必须在平台的可接受范围内

---

## 📚 相关文档

- [Mover 组件](10_mover.md) - 运动模型组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成