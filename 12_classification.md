# Classification（分类）组件详解

## 📋 概述

**Classification（分类）** 组件用于定义目标分类规则和分类逻辑。

### 核心功能

1. **目标分类**：对检测到的目标进行分类
2. **识别规则**：定义目标识别规则
3. **敌我识别**：支持敌我识别（IFF）
4. **威胁评估**：基于分类进行威胁评估

### 重要性

⭐（低优先级）

---

## 🔧 基本语法

```aer
classification <classification-name> <classification-type>
   # 分类规则
   category <category-name>
   friendly_type <type-name>
   hostile_type <type-name>
   
   # 识别参数
   identification_method <method>
   
   # 其他参数...
end_classification
```

---

## 💡 使用示例

```aer
processor TRACK_PROC WSF_TRACK_PROCESSOR
   classification TARGET_CLASSIFICATION
      category AIR
      friendly_type FRIENDLY_AIRCRAFT
      hostile_type HOSTILE_AIRCRAFT
      
      identification_method iff
   end_classification
end_processor
```

---

## ⚙️ 主要命令

- **category**：目标类别
- **friendly_type**：友好类型
- **hostile_type**：敌对类型
- **identification_method**：识别方法

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成