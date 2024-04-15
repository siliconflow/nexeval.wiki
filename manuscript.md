





OneDiff 是一个开箱即用的扩散模型加速库，值得注意的是，有效评估应用加速技术后生成图片的质量至关重要。

OneDiffGenMetrics 目前基于 [Human Preference Dataset v2 (HPD v2)](https://huggingface.co/datasets/zhwang/HPDv2) 的测试数据（总计 3200 个 prompts），计算了包括 Human Preference Score v2 (HPSv2)，CLIP Score，Aesthetic Score 和 Inception Score (IS) 在内的评估指标。

HPD v2 是一个大规模的文生图数据集，捕获了来自广泛来源的图像上的人类偏好。HPD v2 的制作流程如下图所示：

![img](https://github.com/siliconflow/OneDiffGenMetrics/raw/main/imgs/overview.png)

通过在 HPD v2 的训练数据上微调 CLIP，获得了 HPS v2，一个能够更准确预测文生图上人类偏好的评分模型。关于具体细节，训练集中的每个实例包含一对图像 {x1, x2} 和提示 p，如果图像 x1 比 x2 更受欢迎，则标记为 y = [1, 0]，否则为 y = [0, 1]。CLIP 模型可以视为一个评分函数 s，它计算提示 p 和图像 x 之间的相似性：

![formula](https://latex.codecogs.com/svg.image?\begin{equation}s_\theta(p,x)=\frac{\operatorname{Enc}_{\mathrm{txt}}(p)\cdot\operatorname{Enc}_{\mathrm{img}}(x)}{\tau}\end{equation})

其中 τ 是 CLIP 模型学习得到的温度标量，θ 是 CLIP 中的参数。预测的偏好 $\hat{y}_i$ 计算如下：

![formula](https://latex.codecogs.com/svg.image?\begin{equation}\hat{y}_i=\frac{\exp\left(s_\theta\left(p,x_i\right)\right)}{\sum_{j=1}^2\exp\left(s_\theta\left(p,x_j\right)\right)}\end{equation})

θ 通过最小化 KL 散度来优化：

![formula](https://latex.codecogs.com/svg.image?\begin{equation}L_{\text{pref}}=\sum_{j=1}^2&space;y_i\left(\log&space;y_i-\log\hat{y}_j\right)\end{equation})

最终使用 OpenCLIP 训练的 ViT-H/14，在 HPD v2 上通过优化 Lpref 在 4,000 步内进行微调，训练了 CLIP 图像编码器的后 20 层和 CLIP 文本编码器的后 11 层。超参数由贝叶斯优化决定，目标是在 HPD v2 测试集上的准确率。

使用 HPS v2，OneDiff 编译、DeepCache 和量化的质量评估如下：

| Optimization Technique | Paintings  | Photo | Concept-Art  | Anime | Average Score |
|------------------------|-----------------|-------------|-------------------|-------------|---------------|
| OneDiff Quant + OneDiff DeepCache (EE) | 28.51 ± 0.4962  | 26.91 ± 0.4605 | 28.42 ± 0.3953  | 30.50 ± 0.3470 | 28.58 | 
| OneDiff Quant (EE)  | 30.05 ± 0.3897  | 28.26 ± 0.4339 | 30.04 ± 0.3807  | 31.79 ± 0.3224 | 30.04 | 
| OneDiff DeepCache (CE) | 28.45 ± 0.3816  | 27.03 ± 0.3348 | 28.56 ± 0.3517  | 30.49 ± 0.3626 | 28.63 | 
| OneDiff Compile (CE) | 30.07 ± 0.3789  | 28.42 ± 0.2491 | 30.17 ± 0.2834  | 31.73 ± 0.3485 | 30.10 | 
| Pytorch | 30.07 ± 0.3887  | 28.43 ± 0.2726 | 30.16 ± 0.2686  | 31.74 ± 0.3691 | 30.10 | 

可以发现，OneDiff 的编译加速是几乎无损的，表现为 Average Score 和 Pytorch 对比没有变化。量化和 DeepCache 虽然会带来轻微损失，但推理速度更快。

HPD v2 的训练数据暂时没有公布。但是，基于 HPD v2 的测试数据，OneDiffGenMetrics 还计算了 CLIP Score，Aesthetic Score 和 IS，以更全面评估 OneDiff 加速后的出图质量。

- [CLIP Score](https://github.com/Taited/clip-score)
- [Aesthetic Score](https://github.com/lixiang007666/improved-aesthetic-predictor)
- [IS](https://github.com/lzhbrian/metrics)

在这些指标上，OneDiff Compile 的结果和 Pytorch 仍然保持一致。