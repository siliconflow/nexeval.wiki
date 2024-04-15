





OneDiff 是一个开箱即用的扩散模型加速库，值得注意的是，有效评估应用加速技术后生成图片的质量至关重要。

OneDiffGenMetrics 目前基于 [Human Preference Dataset v2 (HPD v2)](https://huggingface.co/datasets/zhwang/HPDv2) 的测试数据，计算了包括 Human Preference Score v2 (HPSv2)，CLIP Score，Aesthetic Score 和 Inception Score (IS) 在内的评估指标。

HPD v2 是一个大规模的文生图数据集，捕获了来自广泛来源的图像上的人类偏好。HPD v2 的制作流程如下图所示：

![img](https://github.com/siliconflow/OneDiffGenMetrics/raw/main/imgs/overview.png)

通过在 HPD v2 的训练数据上微调 CLIP，获得了 HPS v2，一个能够更准确预测文生图上人类偏好的评分模型。具体细节如下：



HPD v2 的训练数据暂时没有公布。但是，基于 HPD v2 的测试数据，OneDiffGenMetrics 还计算了 CLIP Score，Aesthetic Score 和 IS，以更全面评估 OneDiff 加速后的出图质量。

- CLIP Score
- Aesthetic Score 
- IS

