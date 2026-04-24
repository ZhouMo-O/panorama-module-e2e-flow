---
name: panorama-module-e2e-flow
description: "Dota2 Panorama 模块一体化开发 Skill。一次完成分析、Schema&Mapping、UI+DataMgr、本地化、联调和验收，适用于任意模块。"
---

# Panorama Module E2E Flow

## 使用目标

在一次任务中完成完整闭环：分析 -> 设计契约 -> 实现 -> 验收。

## 输入模板（先补齐）

按下面 8 项收集输入，缺失项先标注 Unknown，不中断执行。

- moduleName: 模块名
- designSource: layerData.json / 设计图 / 两者都有
- resourceScope: 可用资源目录与不可改资源名
- businessScope: 功能范围与边界
- serverTables: server_data 表名
- settingTables: setting 表名
- actions: 请求事件名（例如领取、刷新）
- constraints: 兼容性与发布约束

## 固定执行流程（5 步）

### 步骤 1：分析（必须）

输出三段：

- 边界：做什么、不做什么
- 约束：不可改资源、不可破坏行为
- 风险：最可能导致返工的 3 个点

### 步骤 2：Schema & Mapping（必须）

把“图层解析 + DataMgr 设计”合并处理，先定契约再写代码。

必须产出 4 张表：

- UI Schema：容器层 / 装饰层 / 交互层 / 数据层
- ViewModel Schema：UI 消费字段
- Data Mapping：server_data/setting -> normalize -> ViewModel
- Event Mapping：事件名、触发时机、参数

### 步骤 3：实现（UI + DataMgr）

DataMgr 最小模板：

- init listeners
- normalize payload（数组/对象）
- merge setting + runtime
- action methods（toggle/tab/claim/...）
- emit local events

UI 最小模板：

- panel shell
- nav/tabs/list/cards
- local event 驱动状态更新
- 绑定 DataMgr actions

### 步骤 4：本地化与资源

- 展示文本全部 token 化，使用 $.lang(token)
- token 写入本地化 CSV
- 资源路径有效性检查
- 禁止修改用户明确指定的资源名

### 步骤 5：联调与验收（必须）

静态检查：

- 关键文件无 errors

行为检查：

- 模块可开关
- nav/tab 可切换
- 列表与状态正确
- 请求事件触发正确
- 红点/空态正确

视觉检查：

- 与设计对齐（尺寸、间距、层级、对齐）

## Panorama 强制规则

- Button 子装饰层：hittest=false
- 纯展示层：hittest=false
- 可交互层：hittest=true
- 避免 Panorama 不支持或不稳定属性
- 优先显式布局，不依赖不稳定自动换行

## mock 策略（受控）

- 开发期可开，发布期默认关
- mock 与真实数据同结构、同 mapper
- 禁止 mock 专用渲染分支

## 交付输出模板（固定）

每次交付必须输出 4 段：

1. 根因总结
2. 修改清单
3. 验收结果
4. 残余风险与下一步

## 故障速查

- 完全不可点击：先查命中链路与遮罩层
- 点击触发但不切换：查事件监听与本地状态
- 数据有值但 UI 空白：查 normalize 与 mapper
- 文案显示 token 原文：查 CSV token 与编码

## 推荐目录

- content/panorama/src/view/hud/<module>/<module>.tsx
- content/panorama/src/view/hud/<module>/<module>.less
- content/panorama/src/mgr/data/intra_game/<module>_data_mgr.ts
- game/resource/<module>.csv 或共用 CSV
