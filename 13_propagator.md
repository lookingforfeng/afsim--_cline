# Propagator（传播模型）组件详解

## 📋 概述

**Propagator（传播模型）** 组件用于定义电磁波或声波的传播模型。

### 核心功能

1. **信号传播**：模拟信号在介质中的传播
2. **路径损耗**：计算信号传播路径损耗
3. **多径效应**：模拟多径传播效应
4. **衰减模型**：定义信号衰减模型

### 重要性

⭐（低优先级）

---

## 🔧 基本语法

```aer
propagator <propagator-name> <propagator-type>
   # 传播参数
   propagation_model <model-name>
   terrain_data <terrain-file>
   
   # 其他参数...
end_propagator
```

---

## 💡 使用示例

```aer
add sensor radar WSF_RADAR_SENSOR
   sensor radar
   propagator RADAR_PROPAGATOR
      propagation_model free_space
      terrain_data terrain.dat
   end_propagator
end_sensor
```

---

## ⚙️ 主要命令

- **propagation_model**：传播模型类型
- **terrain_data**：地形数据文件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成