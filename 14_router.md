# Router（路由器）组件详解

## 📋 概述

**Router（路由器）** 组件用于定义网络路由器，管理数据包的路由和转发。

### 核心功能

1. **数据路由**：管理数据包的路由
2. **转发决策**：决定数据包的转发路径
3. **网络连接**：连接多个网络段
4. **协议支持**：支持路由协议

### 重要性

⭐（低优先级）

---

## 🔧 基本语法

```aer
router <router-name> <router-type>
   # 路由参数
   routing_table <table-name>
   
   # 其他参数...
end_router
```

---

## 💡 使用示例

```aer
router NETWORK_ROUTER WSF_ROUTER
   routing_table DEFAULT_ROUTING_TABLE
   
   add_interface interface1
   add_interface interface2
end_router
```

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成