# Field of View（视场）组件详解

## 📋 概述

**Field of View（视场）** 组件用于定义传感器的视场限制和方向。

### 核心功能

1. **视场定义**：定义传感器的视场范围
2. **方向控制**：控制传感器的指向
3. **扫描模式**：定义扫描模式和行为
4. **视场限制**：限制传感器的探测范围

### 重要性

⭐⭐（中等优先级）

---

## 🔧 基本语法

```aer
field_of_view <fov-type>
   # 视场参数
   azimuth_min <angle-value>
   azimuth_max <angle-value>
   elevation_min <angle-value>
   elevation_max <angle-value>
   
   # 扫描参数
   scan_mode <scan-type>
   scan_rate <rate-value>
   
   # 其他参数...
end_field_of_view
```

---

## 💡 使用示例

```aer
add sensor radar WSF_RADAR_SENSOR
   sensor radar
   field_of_view
      azimuth_min -45 deg
      azimuth_max 45 deg
      elevation_min -10 deg
      elevation_max 60 deg
      
      scan_mode sector_scan
      scan_rate 60 deg/sec
   end_field_of_view
end_sensor
```

---

## ⚙️ 主要命令

- **azimuth_min/max**：方位角范围
- **elevation_min/max**：俯仰角范围
- **scan_mode**：扫描模式
- **scan_rate**：扫描速率

---

## 📚 相关文档

- [Sensor 组件](02_sensor.md) - 传感器组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成