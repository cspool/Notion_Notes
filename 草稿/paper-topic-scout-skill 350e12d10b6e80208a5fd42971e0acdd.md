# paper-topic-scout-skill

## 任务背景

用户提供一组论文标题或包含目标论文标题的文件，你需要通过 Web Search 或学术 MCP（如 arXiv/Semantic Scholar）获取信息，对每篇文章进行深度技术解构。

## 核心提取维度

1. **核心创新 (Innovation)**：
    - 提出了什么样的新负载场景、新模型架构、新算法pipeline或新硬件原语？（例如：引入了 PIM/PNM结构，新的稀疏或量化方式，激活或权重的在线稀疏，GPU加速kernel和pipeline设计或特定硬件pipeline加速）。
2. **核心贡献 (Core Contribution vs. Baseline)**：
    - **痛点识别 (Problem addressed)**：指出 Baseline 存在的具体技术缺陷（如：Baseline 在处理大模型 KV-Cache 时存在冗余搬运，不支持在线激活或权重稀疏pipeline，不支持动态精度或动态稀疏等）。
    - **设计对冲 (Methodological Design)**：论文通过什么具体的设计手段解决了上述痛点？（例如：通过硬件层面的位宽重构或细粒度稀疏化）。
3. **扩展和深入研究的潜力**：
    - 从新的负载场景、新的模型架构、算法pipeline、新的量化、稀疏方法的角度分析其解决问题和创新贡献，并分析使用特殊硬件扩展或协同设计的优化空间。

## 输出格式

| 论文标题 | 核心创新点 | 相对 Baseline 解决的问题与设计方法 | 扩展和深入分析 |
| --- | --- | --- | --- |
| [Title] | [创新描述] | **问题：** [缺陷描述]**方法：** [具体设计手段] | [分析结果] |