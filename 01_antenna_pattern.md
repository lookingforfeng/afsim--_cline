# Antenna Pattern（天线方向图）组件详解

## 📋 概述

**Antenna Pattern（天线方向图）** 组件用于定义通信和传感器设备天线的增益特性。天线方向图决定了天线在不同方向上的辐射或接收能力。

### 核心功能

1. **增益定义**：定义天线在不同方向上的增益
2. **方向性**：指定天线的方向特性
3. **波束宽度**：定义主波束的宽度
4. **旁瓣控制**：控制旁瓣电平
5. **频率响应**：支持频率相关的增益调整

### 重要性

⭐⭐⭐⭐⭐（最高优先级）

---

## 🔧 基本语法

```aer
antenna_pattern <pattern-name>
   <pattern-type>
      # 模式特定参数
      ...
      
      # 通用命令
      minimum_gain <db-ratio-value>
      gain_adjustment <db-ratio-value>
      gain_adjustment_table ... end_gain_adjustment_table
   end_antenna_pattern
```

### 参数说明

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `<pattern-name>` | 字符串 | ✅ | 天线方向图的唯一名称 |
| `<pattern-type>` | 模式类型 | ✅ | 天线方向图的类型（见下文） |

---

## 📦 可用的天线方向图类型

### 1. 基本模式类型

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| uniform_pattern | 均匀/恒定模式 | 全向天线 |
| circular_pattern | 圆形 sinc(x)/x 模式 | 圆形对称天线 |
| rectangular_pattern | 矩形 sinc(x)/x 模式 | 矩形孔径天线 |
| cosecant_squared_pattern | 余割平方模式 | 雷达高度覆盖 |
| pattern_table | 方位角/俯仰角表 | 复杂自定义模式 |

### 2. 电子扫描阵列模式类型

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| esa_pattern | 电子扫描阵列 | 相控阵雷达 |
| complex_esa_pattern | 复杂电子扫描阵列 | 多波束相控阵 |
| element_esa_pattern | 元素电子扫描阵列 | 自定义阵列布局 |

### 3. 文件导入模式类型

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| alarm_pattern | ALARM 天线方向图文件 | 外部文件导入 |
| genap_pattern | GENAP 模式 | 通用天线分析系统 |

---

## ⚙️ 通用命令详解

### minimum_gain

```aer
minimum_gain <db-ratio-value>
```
- 指定将返回的最小增益
- 默认值：-300 dB

### gain_adjustment

```aer
gain_adjustment <db-ratio-value>
```
- 应用于原始增益的调整因子
- 特别适用于重用由文件定义的模式并简单地缩放定义
- 默认值：1.0（无调整）
- 注意：`gain_adjustment` 和 `gain_adjustment_table` 可以一起使用，结果在对数空间中是相加的（在线性空间中是相乘的）

### gain_adjustment_table

```aer
gain_adjustment_table
   frequency <frequency-value> <db-ratio-1>
   frequency <frequency-value> <db-ratio-2>
   ...
   frequency <frequency-value> <db-ratio-n>
end_gain_adjustment_table
```
- 提供定义频率相关增益调整的方法
- 点定义曲线，x 轴是频率的 log_10，y 轴是调整因子（dB）
- 使用线性插值推导中间频率的值
- 频率在表范围之外的信号使用适当端点的值（不执行外推）
- 条目必须按频率单调递增的顺序
- 必须至少有两个条目

---

## 💡 使用示例

### 示例 1：均匀模式

```aer
antenna_pattern OMNI_ANTENNA
   uniform_pattern
      peak_gain 1 dB
      azimuth_beamwidth 360 deg
      elevation_beamwidth 180 deg
      
      minimum_gain -10 dB
   end_antenna_pattern
```

### 示例 2：圆形 sinc(x)/x 模式

```aer
antenna_pattern CIRCULAR_BEAM
   circular_pattern
      peak_gain 30 dB
      beamwidth 5 deg
      
      minimum_gain -20 dB
   end_antenna_pattern
```

### 示例 3：矩形 sinc(x)/x 模式

```aer
antenna_pattern RECTANGULAR_BEAM
   rectangular_pattern
      peak_gain 35 dB
      azimuth_beamwidth 10 deg
      elevation_beamwidth 5 deg
      
      minimum_gain -25 dB
   end_antenna_pattern
```

### 示例 4：余割平方模式

```aer
antenna_pattern COSECANT_RADAR
   cosecant_squared_pattern
      peak_gain 30 dB
      azimuth_beamwidth 5 deg
      elevation_beamwidth 10 deg
      minimum_elevation_for_peak_gain 0 deg
      elevation_of_peak/csc2_boundary 5 deg
      maximum_elevation_for_csc2 60 deg
      
      minimum_gain -20 dB
   end_antenna_pattern
```

### 示例 5：电子扫描阵列（ESA）

```aer
antenna_pattern ESA_RADAR
   esa_pattern
      # 阵列几何
      number_elements_x 32
      number_elements_y 16
      element_spacing_x 0.5 lambda
      element_spacing_y 0.5 lambda
      
      # 幅度和相位量化
      amplitude_quantization_bits 8
      phase_quantization_bits 6
      
      # 失效元素比例
      failed_elements_ratio 0.05
      
      # 元素模式
      element_pattern ELEMENT_PATTERN
      
      # 分布类型
      distribution_type taylor
      sidelobe_level_x 30 dB
      sidelobe_level_y 25 dB
      n_bar_x 5
      n_bar_y 4
      
      # 后挡板
      back_baffled true
      
      # 通用命令
      minimum_gain -30 dB
      gain_adjustment 0 dB
   end_antenna_pattern
```

### 示例 6：频率相关增益调整

```aer
antenna_pattern FREQUENCY_ADJUSTED_ANTENNA
   circular_pattern
      peak_gain 25 dB
      beamwidth 10 deg
      
      # 频率相关增益调整
      gain_adjustment_table
         frequency 1e9 Hz -2 dB
         frequency 2e9 Hz 0 dB
         frequency 4e9 Hz -1 dB
         frequency 8e9 Hz -3 dB
      end_gain_adjustment_table
      
      minimum_gain -20 dB
   end_antenna_pattern
```

### 示例 7：复杂 ESA 模式

```aer
antenna_pattern COMPLEX_ESA
   complex_esa_pattern
      # 基本 ESA 参数
      number_elements_x 64
      number_elements_y 32
      element_spacing_x 0.5 lambda
      element_spacing_y 0.5 lambda
      
      # 边缘角
      edge_angle_x 0 deg
      edge_angle_y 90 deg
      
      # 阵列细分表
      array_subdivision_table
         beam_count 1 1.0 1.0
         beam_count 2 0.5 1.0
         beam_count 4 0.5 0.5
      end_array_subdivision_table
      
      minimum_gain -30 dB
   end_antenna_pattern
```

---

## 🔍 模式类型详解

### Uniform Pattern（均匀模式）

定义在指定波束宽度限制内增益为 `peak_gain`，其他地方为 `minimum_gain` 的模式。

**主要参数：**
- **peak_gain**：天线的峰值增益（相对于理想各向同性天线）
- **azimuth_beamwidth**：方位角波束宽度
- **elevation_beamwidth**：俯仰角波束宽度

### Circular Pattern（圆形 sinc(x)/x 模式）

定义具有圆形对称性的 sinc(x)/x 模式。

**主要参数：**
- **peak_gain**：天线的峰值增益
- **beamwidth**：半功率波束宽度（增益变为峰值增益一半的点所张的角度）

### Rectangular Pattern（矩形 sinc(x)/x 模式）

定义方位角和俯仰角波束宽度不必相同的 sinc(x)/x 模式。

**主要参数：**
- **peak_gain**：天线的峰值增益
- **azimuth_beamwidth**：方位角半功率波束宽度
- **elevation_beamwidth**：俯仰角半功率波束宽度

### Cosecant Squared Pattern（余割平方模式）

定义将使用以下模式的天线方向图：
- 对于俯仰角小于 `minimum_elevation_for_peak_gain` 的角度使用 sin(x)/x 模式
- 在 [`minimum_elevation_for_peak_gain`, `elevation_of_peak/csc2_boundary`] 范围内使用峰值增益
- 在 [`elevation_of_peak/csc2_boundary`, `maximum_elevation_for_csc2`] 范围内使用 csc^2 模式
- 对于高于 `maximum_elevation_for_csc2` 的角度使用 sin(x)/x 模式

### ESA Pattern（电子扫描阵列模式）

定义在 x-y 平面（x 是方位角方向，y 是俯仰角方向）中的 MxN 阵列。

**主要参数：**
- **element_spacing_x/y**：阵列的水平/垂直元素间距
- **length_x/y**：阵列的总水平/垂直长度
- **number_elements_x/y**：阵列的水平/垂直方向中的元素数量
- **amplitude_quantization_bits**：用于量化阵列中每个元素的幅度响应的位数
- **phase_quantization_bits**：用于量化阵列中每个元素的相位响应的位数
- **failed_elements_ratio**：阵列中失效元素的比例
- **element_pattern**：通过 antenna_pattern 名称指定所有阵列元素的元素模式
- **back_baffled**：指定天线元件在 [-90 90] 度以外的方位角是否后挡板
- **lattice**：用于定义元件位置的晶格类型（rectangular 或 triangular）
- **distribution_type**：要应用的加权分布（uniform 或 taylor）

**注意：**
- 默认情况下考虑波束转向损失
- 计算复杂度为 N^2，可能不适合时间关键的应用

---

## 🔍 最佳实践

### 1. 选择合适的天线模式类型

| 场景 | 推荐模式 | 理由 |
|------|----------|------|
| 全向通信 | uniform_pattern | 简单高效 |
| 窄波束雷达 | circular_pattern 或 rectangular_pattern | 高增益窄波束 |
| 高度覆盖雷达 | cosecant_squared_pattern | 恒定高度覆盖 |
| 相控阵雷达 | esa_pattern | 电子扫描能力 |
| 自定义模式 | pattern_table | 灵活定义 |

### 2. 合理设置波束宽度

```aer
# 窄波束（高增益）
azimuth_beamwidth 2 deg
elevation_beamwidth 2 deg

# 宽波束（低增益）
azimuth_beamwidth 30 deg
elevation_beamwidth 30 deg
```

### 3. 控制旁瓣电平

```aer
distribution_type taylor
sidelobe_level_x 30 dB
sidelobe_level_y 25 dB
```

### 4. 使用频率相关增益调整

```aer
gain_adjustment_table
   frequency 1e9 Hz -2 dB
   frequency 2e9 Hz 0 dB
   frequency 4e9 Hz -1 dB
end_gain_adjustment_table
```

### 5. 考虑计算性能

- 对于实时应用，避免使用复杂的 ESA 模式
- 使用 `uniform_pattern` 或 `circular_pattern` 等简单模式提高性能

---

## ⚠️ 注意事项

1. **计算复杂度**：ESA 模式具有 N^2 计算复杂度
2. **波束转向损失**：默认考虑波束转向损失
3. **失效元素**：失效元素在仿真初始化期间随机选择
4. **元素模式**：元素模式应相对于各向同性元素
5. **外推**：`gain_adjustment_table` 不执行外推

---

## 📚 相关文档

- [Sensor 组件](02_sensor.md) - 传感器组件
- [Field of View 组件](11_field_of_view.md) - 视场组件

---

**更新日期：** 2026-02-09  
**AFSIM 版本：** 2.9.0  
**文档状态：** ✅ 已完成