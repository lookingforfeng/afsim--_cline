# Router Protocol（路由协议）组件详解

## 📋 概述

**Router Protocol（路由协议）** 组件用于定义路由器使用的路由协议。

### 核心功能

1. **路由协议**：定义路由协议类型
2. **路由表管理**：管理路由表的更新
3. **网络发现**：自动发现网络拓扑
4. **路径优化**：优化路由路径

### 重要性

⭐（低优先级）

---

## 🔧 基本语法

```aer
router_protocol <protocol-name> <protocol-type>
   # 协议参数
   protocol_type <type>
   update_interval <time-value>
   
   # 其他参数...
end_router_protocol
```

---

## 💡 使用示例

```aer
router_protocol OSPF WSF_ROUTER_PROTOCOL
   protocol_type ospf
   update_interval 5.0 sec
end_router_protocol
```

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成