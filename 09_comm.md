# Comm（通信）组件详解

## 📋 概述

**Comm（通信）** 组件用于定义平台的通信能力，包括无线电、数据链等通信设备。

### 核心功能

1. **通信能力**：定义平台的通信能力
2. **消息发送**：支持向其他平台发送消息
3. **消息接收**：支持接收其他平台的消息
4. **网络连接**：连接到通信网络

### 重要性

⭐⭐（中等优先级）

---

## 🔧 基本语法

```aer
add comm <comm-name> <comm-type>
   # 通信参数
   frequency <frequency-value>
   bandwidth <bandwidth-value>
   transmit_power <power-value>
   receive_sensitivity <power-value>
   
   # 网络连接
   network <network-name>
   
   # 其他参数...
end_comm
```

---

## 💡 使用示例

```aer
platform_type AIRCRAFT WSF_PLATFORM
   add comm radio1 WSF_COMM
      comm radio1
      frequency 225.0 MHz
      transmit_power 50 W
      receive_sensitivity -120 dBm
      
      network LINK16_NET
   end_comm
end_platform_type
```

---

## ⚙️ 主要命令

- **frequency**：通信频率
- **bandwidth**：带宽
- **transmit_power**：发射功率
- **receive_sensitivity**：接收灵敏度
- **network**：连接的网络

---

## 📚 相关文档

- [Network 组件](08_network.md) - 网络组件
- [Processor 组件](03_processor.md) - 处理器组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成