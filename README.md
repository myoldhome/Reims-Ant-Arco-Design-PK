# Reims · Ant · Arco Design 项目工作台风格对比

本仓库包含三个功能等价的「项目工作台」单文件 HTML 页面，分别使用 **Arco Design**、**Ant Design** 与 **Reims Design**（[Reims UI Kit](https://github.com/myoldhome/ReimsUI-Skill)）三套设计体系实现。三者使用相同的示例数据与页面骨架（标题栏、侧栏、任务看板、任务列表、里程碑、成员、设置、状态栏），用于横向对比不同设计体系在视觉语言、信息密度、组件表现与交付体积上的差异。

所有页面均为离线单文件：双击即可在浏览器中打开，无需构建、无需本地服务器，也不会发起任何外部网络请求。

## 效果预览

<table>
  <tr>
    <td align="center"><img src="preview/arco-design.png" width="420" alt="Arco Design 版"><br><sub>Arco Design 版（V1）</sub></td>
    <td align="center"><img src="preview/ant-design.png" width="420" alt="Ant Design 版"><br><sub>Ant Design 版（V2）</sub></td>
    <td align="center"><img src="preview/reims-design.png" width="420" alt="Reims Design 版"><br><sub>Reims Design 版（V2）</sub></td>
  </tr>
</table>

## 文件说明

| 文件 | 设计体系 | 技术实现 | 单文件大小 |
| --- | --- | --- | --- |
| `v1-arco-design.html` | Arco Design | Vue 3.4.38 + Arco Design Vue，运行时与样式全部内联 | 约 1.76 MB |
| `v2-ant-design.html` | Ant Design | React + ReactDOM + Ant Design（`cssVar` 模式）+ dayjs + htm，运行时与样式全部内联 | 约 1.73 MB |
| `v2-reims-design.html` | Reims Design | 原生 JavaScript，内联 Reims UI Kit 样式，无框架运行时 | 约 126 KB |

> 文件名保留 V1 / V2 的迭代标记：V1 为 Arco Design 首版，V2 为后续对 Ant Design 与 Reims Design 的重做版本。

## 功能范围

三个版本覆盖同一套业务流程：

- **任务看板**：待办 / 进行中 / 已完成三列，展示任务标题、优先级、所属项目、负责人、截止日期与操作
- **任务列表**：表格视图，支持按项目、状态、关键词筛选
- **里程碑**：按所属项目展示截止日期、前置任务数与完成进度
- **成员**：展示成员角色、任务总数与进行中数量
- **设置**：主题切换、看板是否显示已完成列、导出任务清单（JSON）、清空已完成任务
- **任务操作**：新建任务、完成任务、恢复任务、删除任务
- **状态栏**：进行中数量与进度、已逾期数量、本周截止数量

## 风格对比

### 视觉语言

| 维度 | Arco Design 版 | Ant Design 版 | Reims Design 版 |
| --- | --- | --- | --- |
| 整体定位 | 通用企业中后台组件库，界面辨识度高 | 通用企业中后台组件库，设计体系成熟 | 桌面系统工具风格，源自 [Reims-Go](https://github.com/Nwflower/Reims-Go) 的界面与设计令牌 |
| 顶部区域 | 顶栏 + 侧栏导航，主色按钮醒目 | 顶栏 + 侧栏导航，视觉更轻 | 40px 标题栏带窗口控制区，224px 侧栏，28px 状态栏 |
| 强调色 | Arco 默认品牌蓝，用于主按钮与选中态 | Ant Design v5 默认主题蓝 | 唯一强调色系统蓝 `#007aff`，仅用于主按钮、聚焦环、选中态与流式光标 |
| 图标 | 组件库内置图标 | 组件库内置图标 | 统一 24 网格、1.75 描边的线性图标 |
| 状态表达 | 彩色标签区分优先级与状态 | 彩色标签区分优先级与状态 | 低饱和语义色 + 形状区分状态点，语义色不作装饰 |
| 密度与圆角 | 标准企业级密度，卡片圆角较明显 | 标准企业级密度，卡片圆角较明显 | 更紧凑的控件与表格行高，控件圆角 6–8px、卡片 12px |

### 主题与数据

| 维度 | Arco Design 版 | Ant Design 版 | Reims Design 版 |
| --- | --- | --- | --- |
| 主题模式 | 浅色 / 深色 / 跟随系统 | 浅色 / 深色 | 浅色 / 深色 / 跟随系统 |
| 主题实现 | Arco 暗色主题切换 `body[arco-theme]` | `ConfigProvider` 切换 `defaultAlgorithm` / `darkAlgorithm`（`cssVar` 模式） | 根节点 `data-theme` 属性，CSS 变量驱动 |
| 数据持久化 | 写入 `localStorage` | 仅保存在内存，刷新后重置 | 写入 `localStorage` |
| 文件体积 | 约 1.76 MB（含框架运行时） | 约 1.73 MB（含框架运行时） | 约 126 KB（无框架运行时，约为前两者的 7%） |

### 取舍说明

- **Arco Design / Ant Design 版**：直接使用成熟组件库，表单校验、表格、弹窗、日期选择等能力开箱即用，适合业务快速交付；代价是单文件需要内联框架与组件库运行时，体积在 1.7 MB 以上。
- **Reims Design 版**：所有组件基于设计令牌与原生 JavaScript 实现，不依赖第三方运行时，交付体积约为前两者的 1/14；视觉上放弃通用组件库的品牌化特征，换取统一的桌面工具观感与更低的接入成本。

## 本地运行

使用 Chrome 或 Edge 直接打开任一 HTML 文件即可。页面中的示例任务基于 2026-12-30 生成，便于查看「已逾期」「本周截止」等状态。

## 许可与归属

- 本仓库中文档与示例页面采用 Apache License 2.0，详见 `LICENSE`。
- 三个 HTML 文件内联了各自的第三方运行时与样式，其版权与许可归原项目所有，详见 `NOTICE.md`。
- Reims Design 版使用的 Reims UI Kit 为 [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) 样式表与设计令牌的衍生素材，遵循 Apache-2.0。