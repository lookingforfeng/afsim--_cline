# Route Network（路由网络）组件详解

## 📋 概述

**Route Network（路由网络）** 组件用于定义路由网络拓扑和路径。

### 核心功能

1. **网络拓扑**：定义路由网络的拓扑结构
2. **路由路径**：定义数据包的传输路径
3. **节点管理**：管理网络节点
4. **链路配置**：配置网络链路属性

### 重要性

⭐（低优先级）

---

## 🔧 基本语法

```aer
route_network <network-name> <network-type>
   # 网络参数
   add_node <node-name>
   add_link <source> <destination>
   
   # 其他参数...
end_route_network
```

---

## 💡 使用示例

```aer
route_network DATA_LINK_NETWORK WSF_ROUTE_NETWORK
   add_node AWACS_PLATFORM
   add_node FIGHTER_1
   add_node FIGHTER_2
   
   add_link AWACS_PLATFORM FIGHTER_1
   add_link AWACS_PLATFORM FIGHTER_2
end_route_network
```

---

## ⚙️ 主要命令

- **add_node**：添加节点
- **add_link**：添加链路
- **network_topology**：网络拓扑

---

## 📚 相关文档

- [Network 组件](08_network.md) - 网络组件
- [Router 组件](14_router.md) - 路由器组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成