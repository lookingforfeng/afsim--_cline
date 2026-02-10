# Sensor Mode（传感器模式）组件详解

## 📋 概述

**Sensor Mode（传感器模式）** 组件用于定义多模式传感器的工作模式。

### 核心功能

1. **工作模式**：定义传感器的工作模式
2. **模式切换**：支持不同模式之间的切换
3. **参数配置**：为每个模式配置特定参数
4. **模式优先级**：设置模式的优先级

### 重要性

⭐（低优先级）

---

## 🔧 基本语法

```aer
sensor_mode <mode-name> <mode-type>
   # 模式参数
   scan_mode <scan-type>
   dwell_time <time-value>
   update_rate <rate-value>
   
   # 其他参数...
end_sensor_mode
```

---

## 💡 使用示例

```aer
add sensor radar WSF_RADAR_SENSOR
   sensor radar
   
   sensor_mode SEARCH_MODE
      scan_mode volume_scan
      dwell_time 0.1 sec
      update_rate 10 Hz
   end_sensor_mode
   
   sensor_mode TRACK_MODE
      scan_mode single_target_track
      dwell_time 0.05 sec
      update_rate 20 Hz
   end_sensor_mode
end_sensor
```

---

## ⚙️ 主要命令

- **scan_mode**：扫描模式
- **dwell_time**：驻留时间
- **update_rate**：更新速率

---

## 📚 相关文档

- [Sensor 组件](02_sensor.md) - 传感器组件
- [Field of View 组件](11_field_of_view.md) - 视场组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成