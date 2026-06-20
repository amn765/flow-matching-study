# 阶段 0 · 启程:生成模型全貌与环境(约 3 天)

> 目标:先用最少的数学,搞清楚"生成模型在干嘛"、flow matching 在大家族里坐第几把交椅,把环境搭好,并**亲手跑通一个现成的玩具 demo**——先看到终点长什么样,后面学起来才有方向感。
> (梯度提示:这一阶段几乎不需要公式,只要会点 Python。)

主线资料:[Flow Matching Guide and Code (Meta)](https://github.com/facebookresearch/flow_matching) 的 README + 任意一篇生成模型科普。

## 任务清单

### ☐ 0-1 看懂"生成模型到底在做什么"
- 一句话理解:我们有一堆真实数据(比如很多张人脸),想让计算机学会**自己造出**新的、像样的数据。
- 换个说法:真实数据其实服从某个复杂的概率分布,我们想从这个分布里**采样**出新样本。
- 思考题:为什么不能"把训练集背下来再随机抽一张"?(提示:那不叫生成,叫记忆,且无法产生没见过的新样本。)
- **完成标志**:能用大白话向朋友解释"生成模型 = 学会从数据分布里采样"。

### ☐ 0-2 给四大生成范式排个座次
- 认识四类主流方法,先建立地图,不求深懂:

| 范式 | 一句话直觉 | 代表 |
|------|-----------|------|
| VAE | 学一个"压缩-解压"的编码器解码器 | VAE |
| GAN | 造假者和鉴别者互相对抗 | StyleGAN |
| Diffusion | 给数据一点点加噪、再学着一点点去噪 | DDPM、Stable Diffusion |
| Flow Matching | 学一个"速度场",把噪声平滑地流成数据 | Rectified Flow、SD3 |
- 记住一个关键印象:flow matching 和 diffusion 是近亲,但训练目标更直接、更"干净"。
- **完成标志**:能说出这四类各自最核心的一句话直觉。

### ☐ 0-3 搭好 Python + PyTorch 环境
- 安装 `python`(3.10+)、`pytorch`、`numpy`、`matplotlib`。建议用 conda 或 venv 建一个独立环境。
- 跑通下面这段,确认 PyTorch 能用:
  ```python
  import torch
  print(torch.__version__)
  print("CUDA 可用:", torch.cuda.is_available())  # 没显卡也没关系,玩具实验 CPU 够用
  x = torch.randn(3, 2)
  print(x, x.mean())
  ```
- **完成标志**:上面三行都能正常输出,不报错。

### ☐ 0-4 ⭐ 跑通一个现成的玩具 demo,先看到终点
- 找一个最小的 2D flow matching 例子(下一阶段你会自己造一个,这里先"白嫖"别人的看效果)。可以用 [torchcfm](https://github.com/atong01/conditional-flow-matching) 的入门 notebook,或任意 "flow matching two moons" 的示例。
- 你只需要做到:把示例代码跑起来,看到**一团高斯噪声**经过模型,最后变成了**两个月牙形**(或别的目标形状)的点云动画/散点图。
- 思考题:动画里每个点是怎么"知道"该往哪走的?(留个悬念,这正是后面要学的"速度场"。)
- **完成标志**:你亲眼看到噪声被"流"成了目标形状,并截图存下来作为本阶段纪念。

## 完成标志
- 能讲清生成模型的目标,以及 flow matching 在生成模型家族里的位置。
- 环境可用,且亲手跑通过一个噪声→数据的玩具动画。

<!--
约定:每个任务标题用 "### ☐ N-M 标题"(☐ 前缀是网页识别复选框的标志)。
本文件里 ### ☐ 的数量(4)必须等于 index.html 该阶段 count 与 tracker 的 tasks.length。
-->
