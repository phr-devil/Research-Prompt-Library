# 11｜算法方框图：三步工作流（Style A）

**科学逻辑、信息筛选与视觉蓝图 → 逻辑驱动的整体设计与矢量原型 → 逻辑强化、精细优化与原生可编辑交付。**

固定默认风格：**Style A / Minimalist Academic Flowchart（简洁学术流程型）**。白底、协调配色、简洁方框、英文短标签、必要公式、清晰箭头和明确视觉主次。科学拓扑决定空间布局，功能关系决定模块组织，科学重要性决定视觉权重；逻辑性和层次感为必要完成标准，配色不限定具体色系。默认不添加装饰性插画；内容表达充分即停止。仅用户明确要求其他风格时例外。

## 三步使用

| 阶段 | 输入与执行 | 必要输出 |
|---|---|---|
| [F11-A｜科学逻辑、信息筛选与视觉蓝图](F11-A_科学结构设计与文字蓝图.md) | 已有科研材料与参考图 → ChatGPT → 用户一次科学确认 | Figure Blueprint：Profile、Message、Content Selection、Scientific Contract、Logic Topology、Functional Hierarchy、Visual Hierarchy、Visual Blueprint、Risks |
| [F11-B｜逻辑驱动的整体设计与矢量原型](F11-B_基础方框图_Codex指令生成.md) | 已确认蓝图 → ChatGPT 自包含指令 → Codex | `figure_base.svg`、`figure_base.html`、`figure_structure.json`；第二步即完成良好构图 |
| [F11-C｜逻辑强化、精细优化与原生可编辑交付](F11-C_设计增强与SVG资产_Codex指令生成.md) | 蓝图、原型、冻结结构、参考图与反馈 → ChatGPT 指令 → Codex | **`figure_final.svg`、`figure_final.html`、`figure_final.drawio`**；保留科学合同 |

## 三个主要 Skill

按任务选择本地已安装版本，不强制全部调用，不自动下载额外 Skill。优先实际复用可执行函数、脚本和示例，不能把阅读说明等同于执行。

| Skill | 用途 |
|---|---|
| [svg-primitives](https://github.com/neuromechanist/research-skills/tree/main/plugins/figures/skills/svg-primitives) | 程序化绘图、文字测量、箭头与几何验证 |
| [svg-figure](https://github.com/neuromechanist/research-skills/tree/main/plugins/figures/skills/svg-figure) | 自由 SVG 实现、排版与编辑兼容 |
| [figure-bible](https://github.com/neuromechanist/research-skills/tree/main/plugins/figures/skills/figure-bible) | 论文级配色、字体和视觉主题 |

同仓库部分脚本依赖共享代码；安装时保留必要依赖，避免孤立复制目录。可按需调用其他已安装资源。Skill 的默认布局不决定图片构图。

## 使用原则

- **科学与视觉解耦：** MUST_SHOW 可见，MUST_PRESERVE 遵守但不必写出，OPTIONAL 按需，OMIT 不画。N/E/F 科学语义冻结，不固定视觉对象数量、坐标或形状。不得虚构因果、数据、公式及评价依赖。
- **逻辑与层级：** 主流程连续，辅助关系归属明确，真实分支、汇聚与反馈清晰；功能层级与 L1/L2/L3 视觉权重独立于科学展示义务。主要结构与关系在灰度下仍可识别。
- **最少但充分：** 核心创新优先，辅助流程弱化，短标签优先；以留白、位置和视觉权重建立层级。避免多层矩形、强制等宽等高、机械标题栏及不必要连线；不以固定方框数量衡量质量。
- **参考图优先：** 正面范例侧重清晰动线、克制配色与必要分组；反面范例为信息堆积、同权重卡片、重复边框和线路交叉。参考图有真实可读路径则读取，否则交接具体 Visual Brief。
- **交接与执行：** B 输出并冻结科学合同，C 复用原型与源码，允许按需重构视觉；只在 A 进行一次科学确认。跨对话不要求重复提交论文。
- **版式网格：** A 明确版式方向、对齐轴线、区域比例及参考图具体设计特征；B 建立并实际使用不可见网格和统一间距体系；C 继承并按需优化。**同级同类规整统一，不同层级合理差异**，不固定行列数量、坐标或颜色。
- **核心机制表达：** 科学节点不必一一对应方框。核心模块按真实科学功能采用短标签、必要公式、简洁科学图形或内部结构，避免文字堆积和虚构示意。
- **视觉设计系统：** B/C 统一字体、字号、边框、箭头、圆角、内边距、间距等级和功能色；实际论文尺寸下可读。局部拥挤、无规律错位、无效留白、同权重平铺及默认软件流程图观感属于视觉否决条件。
- **指令传递：** ChatGPT 生成 B/C 执行指令时必须明确传递适用的版式、设计系统、机制表达和视觉否决要求，不得压缩为抽象审美描述。

- **原生可编辑交付：** 采用唯一视觉实现源派生 SVG/HTML/Draw.io，保留主要对象原生编辑及真实连接绑定；不得将整图作为图片嵌入。参考 [Draw.io 官方生成规范](https://www.drawio.com/docs/reference/diagram-generation/)。
- **验收：** 科学正确、逻辑清晰、层级明确、视觉清楚、几何正确、实际渲染、原生可编辑、跨格式一致。集中修复后停止；未实际执行的检查如实报告，不以文件存在或 XML 合法代替验收。

C 必须实际对照原型、最终渲染图及可访问参考图，解决主要视觉缺陷；科学正确、几何合法、可编辑不等于视觉达标。局部修改范围优先。

已有满意图或用户提供修改标注时，直接使用 F11-C，严格遵守用户指定的局部修改范围，保留其余内容、布局及视觉结构，无须重跑 A/B。不增设 F11-D。

## 保留的配色、素材及示例

- [科研配色 A/B/C 三方案](references/F11-C_科研配色方案_三套.md)：这里的 A/B/C 是配色方案，而非绘图风格选择。论文既定主题优先。
- [完整 manifest](assets/manifest.json) · [版权与使用](assets/README.md) · [通用图标](assets/icons/README.md) · [Robot Toast](assets/robots/robot-toast/README.md)：默认不用装饰性素材，确有科学表达价值时才选用。
- [render_demo.py](examples/render_demo.py)：基础 SVG 线性流程演示，不是完整 F11 实现或最终 Draw.io 交付证明。

本版保留原文件路径以兼容旧链接，三个 Prompt 文件正文采用最新确认的完整原文。绘图效果仍须以实际科研图的新旧对照测试验证。
