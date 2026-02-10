# Network（网络）组件详解

## 📋 概述

**Network（网络）** 组件用于定义通信网络拓扑和连接关系。

### 核心功能

1. **网络拓扑**：定义通信网络的拓扑结构
2. **连接关系**：定义平台之间的通信连接
3. **数据链**：支持 Link 16 等数据链网络
4. **通信延迟**：模拟网络通信延迟

### 重要性

⭐⭐（中等优先级）

---

## 🔧 基本语法

```aer
network <network-name> <network-type>
   # 网络参数
   bandwidth <value>
   latency <time-value>
   packet_loss <probability>
   
   # 连接定义
   add_connection <platform-name>
   
   # 其他参数...
end_network
```

---

## 💡 使用示例

```aer
# 定义 Link 16 网络
network LINK16_NET WSF_LINK16_NETWORK
   slot_size 7.8125 ms
   time_slot_allocation
   
   add_node AWACS_PLATFORM
   add_node FIGHTER_1
   add_node FIGHTER_2
end_network
```

---

## ⚙️ 主要命令

- **bandwidth**：网络带宽
- **latency**：通信延迟
- **packet_loss**：丢包率
- **add_connection**：添加连接
- **add_node**：添加节点

---

## 📚 相关文档

- [Comm 组件](09_comm.md) - 通信组件
- [Processor 组件](03_processor.md) - 处理器组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成