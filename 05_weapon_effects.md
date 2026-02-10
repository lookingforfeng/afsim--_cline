# Weapon Effects（武器效果）组件详解

## 📋 概述

**Weapon Effects（武器效果）** 定义武器在使敌方目标平台失效或中和方面的有效性。对目标平台的影响可能是概率性的，或基于物理的（脱靶距离、入射角、撞击速度等），或两者的结合。

### 核心功能

1. **杀伤概率计算**：基于发射条件或终端条件计算杀伤概率（Pk）
2. **目标伤害评估**：评估武器对目标的破坏效果
3. **附带伤害控制**：控制是否允许对非目标平台的附带伤害
4. **自定义脚本接口**：支持通过脚本自定义武器效果行为
5. **飞行中故障模拟**：模拟飞行过程中的灾难性事件

### 重要性

⭐⭐⭐⭐（高优先级）

---

## 🔧 基本语法

```aer
weapon_effects <name> <base-type>
   
   debug
   draw_endgame_pk
   excluded_category <category-name>
   incidental_damage_allowed <boolean-value>
   intercept_pk <pk-value>
   launch_pk <pk-value>
   remove_weapon_platform <boolean-value>
   use_intercept_pk
   use_launch_pk
   
   # 脚本接口
   
   on_target_damaged
      ... script commands ...
   end_on_target_damaged
   
   on_target_killed
      ... script commands ...
   end_on_target_killed
   
   script void on_weapon_detonation()
      ... script commands ...
   end_script
   
   script void on_weapon_target_engagement(WsfPlatform aTarget)
      ... script commands ...
   end_script
   
end_weapon_effects
```

### 参数说明

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `<name>` | 字符串 | ✅ | 武器效果的唯一名称 |
| `<base-type>` | 效果类型 | ✅ | 武器效果的基类型 |

---

## ⚙️ 主要命令详解

### 1. 调试和显示

**debug**
```aer
debug
```
- 将调试信息发送到标准输出

**draw_endgame_pk**
```aer
draw_endgame_pk
```
- 强制在终局时在目标上绘制杀伤概率（Pk），无论目标是否不可摧毁，或是内部或外部控制的

### 2. 目标过滤

**excluded_category**
```aer
excluded_category <category-name>
```
- 定义武器不会影响的平台类别
- 如果考虑伤害的目标平台属于此类别，则不可能产生中和效果

**incidental_damage_allowed**
```aer
incidental_damage_allowed <boolean-value>
```
- 定义是否可能发生任何"附带"平台伤害
- 附带伤害是对非预定平台的伤害
- 默认值：false

**示例：**
- 空对空导弹交战：导弹通常会杀死预定目标，或者根本不会杀死目标（无附带伤害）
- 炸弹投掷以摧毁火车站但未命中：可能摧毁相邻建筑物（附带伤害）

### 3. 杀伤概率控制

**intercept_pk**
```aer
intercept_pk <pk-value>
```
- 拦截条件下的杀伤概率
- 如果启用 `use_intercept_pk`，则将忽略 `launch_pk`

**launch_pk**
```aer
launch_pk <pk-value>
```
- 假定有效拦截的杀伤概率
- 如果启用 `use_launch_pk`，则将忽略 `intercept_pk`
- 如果存在并启用了 PkTable，则 `intercept_pk` 值将被从表中获取的 pk 覆盖

**use_intercept_pk**
```aer
use_intercept_pk
```
- 设置内部标志，指示将使用 `intercept_pk` 值（作为用户输入或内部计算）来确定对目标的最终效果

**use_launch_pk**
```aer
use_launch_pk
```
- 设置内部标志，指示将使用 `launch_pk` 值（作为用户输入或内部计算）来确定对目标的最终效果

### 4. 武器平台移除

**remove_weapon_platform**
```aer
remove_weapon_platform <boolean-value>
```
- 确定引起效果的显式武器平台在交战完成时是否被移除
- 此设置对于隐式交战被忽略
- 设置为 'false' 允许平台在交战完成后保持存在
- 默认值：true（武器平台在交战完成时被移除）

---

## 💻 脚本接口

weapon_effects 支持脚本接口，允许用户定义在交战终止期间调用的自定义处理。

### 注意事项

1. **使用 WsfWeaponEngagement 对象时要非常小心**
2. **发射平台可能不再存在**
3. **DIS 接口可能不使用 weapon_effects**

### 脚本事件

#### on_target_damaged
```aer
on_target_damaged
   # 自定义脚本命令
end_on_target_damaged
```
- 当 weapon_effects 算法确定目标平台已受损时执行自定义脚本操作
- 此操作代替默认操作（向目标平台分配数值伤害值）
- 变量 `DAMAGE`（表示伤害的数值）在执行此脚本时可用

#### on_target_killed
```aer
on_target_killed
   # 自定义脚本命令
end_on_target_killed
```
- 当 weapon_effects 算法确定目标平台已被杀死时执行自定义脚本操作
- 此操作代替默认操作（如果可能，从仿真中移除平台）
- 变量 `DAMAGE` 在执行此脚本时可用；但此值应等于 1.0

#### on_weapon_detonation
```aer
script void on_weapon_detonation()
   # 脚本命令
end_script
```
- 在确定武器已引爆时调用，但在对任何目标采取行动之前
- 调用时，`WsfWeaponEngagement` 中定义的任何方法都可用

#### on_weapon_target_engagement
```aer
script void on_weapon_target_engagement(WsfPlatform aTarget)
   # 脚本命令
end_script
```
- 此脚本可能会为单个武器引爆重复调用
- 它为每个可能受武器影响的目标调用一次
- 调用时，`WsfWeaponEngagement` 中定义的任何方法都可用
- `aTarget` 指的是当前考虑的目标平台

**此脚本通常用于：**
- 根据拦截时存在的条件降低杀伤概率（Pk）
- 实现非致命效果
- 显示关于拦截的信息
- 以其他方式影响目标平台，而不仅仅是杀死它

---

## 💡 使用示例

### 示例 1：设置伤害和外观

```aer
weapon_effects MISSILE_EFFECT WSF_GRADUATED_LETHALITY
   radius_and_pk 100 m 0.7
   
   on_target_damaged
      # 以下行复制默认武器效果行为
      TargetPlatform().SetDamageFactor(DAMAGE);
      
      # 将实体外观设置为"冒烟"
      # LSB = 5, 2 bits, value = 2
      TargetPlatform().SetAppearance(5, 2, 2);
   end_on_target_damaged
end_weapon_effects
```

### 示例 2：机动杀伤

```aer
on_target_killed
   TargetPlatform().Mover().SetDamageFactor(DAMAGE);  # 在运动器上反映伤害
   # 机动杀伤的外观：
   # LSB=1, size=1, value=1.
   TargetPlatform().SetAppearance(1, 1, 1);
end_on_target_killed
```

### 示例 3：定向能量交战 - 部分目标损坏

```aer
on_target_killed
   WsfPlatform target = TargetPlatform();
   if ((target.Type()   == "SU-37") &&
       (TargetOffsetName() == "IRST"))
   {
      # 设置传感器上的伤害，之后它不可用
      target.Sensor("irst").SetDamageFactor(1.0);
   }
end_on_target_killed
```

### 示例 4：根据条件降低 Pk

```aer
weapon_effects SAM_LETHALITY WSF_GRADUATED_LETHALITY
   # 默认杀伤力
   radius_and_pk 100 m 0.7
   
   script void on_weapon_target_engagement(WsfPlatform aTarget)
      WsfPlatform weapon = WeaponPlatform();
      if (! (aTarget.IsValid() && weapon.IsValid())) return;
      if (weapon.Speed() < 300)
      {
         SetPkDegrade(0.5);
      }
   end_script
end_weapon_effects
```

### 示例 5：打印交战信息

```aer
weapon_effects SAM_LETHALITY WSF_GRADUATED_LETHALITY
   radius_and_pk 100 m 0.7
   
   script void on_weapon_target_engagement(WsfPlatform aTarget)
      writeln("Weapon Engagement Info:")
      WsfPlatform target = aTarget;
      WsfPlatform weapon = WeaponPlatform();
      
      writeln("Weapon Name: ", weapon.Name());
      writeln("Target Name: ", target.Name());
      writeln("Miss Distance: ", MissDistance());
      writeln("Pk: ", Pk());
      writeln("Pk Degrade: ", PkDegrade());
      writeln("Range: ", weapon.SlantRangeTo(target));
   end_script
end_weapon_effects
```

---

## 🔍 最佳实践

### 1. 合理设置杀伤概率

```aer
intercept_pk 0.8
use_intercept_pk
```
- 根据实际武器性能设置合理的 Pk 值
- 选择适当的 Pk 计算时机（发射或拦截）

### 2. 控制附带伤害

```aer
incidental_damage_allowed false
excluded_category FRIENDLY
```
- 对于精确制导武器，禁用附带伤害
- 设置排除类别以避免误伤

### 3. 使用脚本自定义行为

```aer
on_target_killed
   # 自定义杀伤逻辑
end_on_target_killed
```
- 利用脚本接口实现复杂的伤害逻辑
- 可以实现非致命效果和部分损坏

### 4. 调试和验证

```aer
debug
```
- 在开发阶段启用调试输出
- 验证武器效果是否符合预期

### 5. 移除武器平台

```aer
remove_weapon_platform true
```
- 对于消耗性武器（导弹），在交战完成后移除
- 对于可重复使用的武器，保留武器平台

---

## ⚠️ 注意事项

1. **命令兼容性**：某些 weapon_effects 基类型不兼容所有命令
2. **脚本安全**：使用 WsfWeaponEngagement 对象时要非常小心
3. **平台存在性**：发射平台可能不再存在
4. **DIS 接口**：DIS 接口可能不使用 weapon_effects
5. **Pk 计算**：Pk 值可能被 PkTable 覆盖

---

## 📚 相关文档

- [Weapon 组件](04_weapon.md) - 武器组件
- [Processor 组件](03_processor.md) - 处理器组件
- [WsfWeaponEngagement 类](#) - 武器交战类

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成