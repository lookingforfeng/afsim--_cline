# Acoustic Signature（声学特征）组件详解

## 📋 概述

**Acoustic Signature（声学特征）** 组件用于定义平台的声学特征，主要用于水下声呐仿真。

### 核心功能

1. **声学特征**：定义平台的声音特征
2. **声源级**：设置声源级参数
3. **频率特性**：定义声音的频率特性
4. **被动声呐**：支持被动声呐探测

### 重要性

⭐（低优先级）

---

## 🔧 基本语法

```aer
acoustic_signature <signature-name> <signature-type>
   # 声学参数
   source_level <level-value>
   frequency <frequency-value>
   
   # 其他参数...
end_acoustic_signature
```

---

## 💡 使用示例

```aer
platform_type SUBMARINE WSF_PLATFORM
   mover WSF_SUBSURFACE_MOVER
      # 运动器配置...
   end_mover
   
   acoustic_signature SUBMARINE_ACOUSTIC
      source_level 150 dB
      frequency 1000 Hz
   end_acoustic_signature
end_platform_type
```

---

## ⚙️ 主要命令

- **source_level**：声源级
- **frequency**：频率
- **spectral_density**：频谱密度

---

## 📚 相关文档

- [Mover 组件](10_mover.md) - 运动模型组件
- [Sensor 组件](02_sensor.md) - 传感器组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成