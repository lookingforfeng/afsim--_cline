# Aero（空气动力学）组件详解

## 📋 概述

**Aero（空气动力学）** 组件用于定义平台的空气动力学特性，主要用于高保真飞行仿真和导弹仿真。

### 核心功能

1. **气动数据定义**：定义升力、阻力、力矩等气动特性
2. **飞行包线**：定义平台的飞行性能包线
3. **气动系数**：提供详细的气动系数表
4. **高保真仿真**：支持基于物理的精确飞行仿真

### 重要性

⭐⭐⭐（中高优先级）

---

## 🔧 基本语法

```aer
aero <aero-name> <aero-type>
   # 空气动力学参数
   lift_coefficient <value>
   drag_coefficient <value>
   
   # 气动系数表
   cl_alpha_table
      # 升力系数随攻角变化
   end_cl_alpha_table
   
   cd_mach_table
      # 阻力系数随马赫数变化
   end_cd_mach_table
   
   # 其他气动参数...
end_aero
```

### 参数说明

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `<aero-name>` | 字符串 | ✅ | 空气动力学配置的名称 |
| `<aero-type>` | 气动类型 | ✅ | 空气动力学的类型 |

---

## 📦 主要使用场景

### 1. 高保真飞行仿真

```aer
platform_type ADVANCED_FIGHTER WSF_PLATFORM
   mover WSF_P6DOF_MOVER
      # 运动器配置...
   end_mover
   
   aero FIGHTER_AERO_DATA
      lift_coefficient 1.2
      drag_coefficient 0.05
      
      cl_alpha_table
         # 升力系数表数据...
      end_cl_alpha_table
   end_aero
end_platform_type
```

### 2. 导弹仿真

```aer
platform_type MISSILE WSF_PLATFORM
   mover WSF_GUIDED_MOVER
      # 运动器配置...
   end_mover
   
   aero MISSILE_AERO
      # 导弹气动数据
   end_aero
end_platform_type
```

---

## ⚙️ 主要参数

- **lift_coefficient**：升力系数
- **drag_coefficient**：阻力系数
- **cl_alpha_table**：升力系数-攻角表
- **cd_mach_table**：阻力系数-马赫数表
- **cm_alpha_table**：俯仰力矩系数-攻角表

---

## ⚠️ 注意事项

1. **适用性**：主要用于高保真运动器（如 P6DOF、SIX_DOF）
2. **数据要求**：需要详细的气动数据
3. **计算成本**：高保真气动模型计算成本高

---

## 📚 相关文档

- [Mover 组件](10_mover.md) - 运动模型组件
- [Weapon 组件](04_weapon.md) - 武器组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成