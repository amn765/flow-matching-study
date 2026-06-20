# 阶段 4 · 亲手实现:2D 玩具 Flow Matching(约 1.5 周)⭐ 第一次跑出自己的生成模型

> 目标:把阶段 3 的公式变成**自己写的、能跑的代码**。在一个 2D 玩具数据集上,从零实现条件流匹配的训练与采样,亲眼看到噪声被你的网络流成目标形状。代码量不大,但每一行都要懂。
> (梯度提示:理论已经备齐,这一阶段是"动手把它落地",难度主要在工程细节而非新概念。)

主线资料:[torchcfm 示例](https://github.com/atong01/conditional-flow-matching) 可作对照,但**先自己写,卡住再看**。

## 任务清单

### ☐ 4-1 准备玩具数据集
- 造一个好看又好验证的 2D 目标分布,比如"8 个高斯"或"two moons"(`sklearn.datasets.make_moons`)。
  ```python
  import torch
  def sample_data(n):
      # 8 个高斯组成一个环
      import math
      centers = torch.tensor([[math.cos(a), math.sin(a)] for a in
                              [i*math.pi/4 for i in range(8)]]) * 4
      idx = torch.randint(0, 8, (n,))
      return centers[idx] + torch.randn(n, 2) * 0.2
  ```
- 画出来确认形状对。这就是你的 `x₁ ~ data`。
- **完成标志**:能稳定采样目标点云并可视化。

### ☐ 4-2 写一个时间条件的速度网络(MLP)
- 网络输入是"位置 `x`(2 维)+ 时间 `t`(1 维)",输出是"速度"(2 维)。最简单做法:把 `t` 拼到 `x` 后面喂 MLP。
  ```python
  import torch.nn as nn
  class VelocityNet(nn.Module):
      def __init__(self, h=128):
          super().__init__()
          self.net = nn.Sequential(
              nn.Linear(3, h), nn.SiLU(),
              nn.Linear(h, h), nn.SiLU(),
              nn.Linear(h, h), nn.SiLU(),
              nn.Linear(h, 2))
      def forward(self, x, t):
          return self.net(torch.cat([x, t], dim=-1))   # t 形状 (B,1)
  ```
- 思考题:为什么必须把 `t` 也喂进去?(提示:速度场是随时间变化的 `v(x,t)`。)
- **完成标志**:网络能 forward,输出形状是 `(B, 2)`。

### ☐ 4-3 ⭐ 写 CFM 训练循环:采样 → 算目标速度 → MSE
- 直接照搬阶段 3 的线性插值路径。核心就几行:
  ```python
  net = VelocityNet(); opt = torch.optim.Adam(net.parameters(), 1e-3)
  for step in range(5000):
      x1 = sample_data(512)              # 数据
      x0 = torch.randn_like(x1)          # 噪声起点
      t  = torch.rand(x1.size(0), 1)     # 每个样本一个随机 t∈[0,1]
      xt = (1 - t) * x0 + t * x1         # 路径上的点
      target = x1 - x0                   # 目标速度(常数方向)
      loss = ((net(xt, t) - target) ** 2).mean()
      opt.zero_grad(); loss.backward(); opt.step()
      if step % 500 == 0: print(step, loss.item())
  ```
- 对照阶段 3-4,逐行确认:这就是 `L_CFM` 的蒙特卡洛估计。
- **完成标志**:能逐行讲出每行对应公式里的哪一项。

### ☐ 4-4 训练并监控 loss
- 跑起来,观察 loss 是否平稳下降(玩具数据上几千步即可)。
- 思考题:loss 不会降到 0,为什么?(提示:同一个 `x_t` 可能来自不同的 `(x₀,x₁)` 配对,目标速度有内在随机性,网络学到的是它们的**平均**——这恰恰对应阶段 3-5 的"条件期望"。)
- **完成标志**:loss 明显下降并趋于平稳,且能解释它为何不归零。

### ☐ 4-5 采样:用欧拉法积分 ODE 从噪声生成样本
- 训练完,生成就是"从噪声出发,跟着网络的速度场积分到 t=1":
  ```python
  @torch.no_grad()
  def sample(net, n=2000, steps=100):
      x = torch.randn(n, 2)
      dt = 1.0 / steps
      for i in range(steps):
          t = torch.full((n, 1), i * dt)
          x = x + net(x, t) * dt          # 欧拉法一步
      return x
  ```
- 这正是阶段 1-5 学的欧拉法,只不过向量场换成了训练好的网络。
- **完成标志**:`sample()` 能返回一团点云,不报错。

### ☐ 4-6 可视化:画出生成点云与流动轨迹
- 把生成的点云和真实数据画在一起对比形状是否吻合。
- 进阶:保留中间每一步的位置,画出几条点的**流动轨迹**,直观看到"噪声怎么一步步流到数据"。
- **完成标志**:生成点云在视觉上贴合目标分布(8 团/月牙形状能认出来)。

### ☐ 4-7 消融实验:步数、网络大小对生成质量的影响
- 做几组小实验,把结论记下来:
  - 采样步数 `steps` = 2 / 10 / 100 分别什么效果?
  - 隐藏层宽度 `h` 调小/调大有何变化?
  - 训练步数太少会怎样?
- 思考题:为什么步数太少时点云会"糊"或跑偏?(为阶段 5 的 rectified flow 埋下伏笔——把轨迹拉直就能少走几步。)
- **完成标志**:有一份自己的小实验记录,能说出每个超参的影响趋势。

## 完成标志
- 拥有一份**自己从零写的** flow matching 训练+采样脚本,能稳定把噪声生成成目标 2D 分布。
- 能脱稿讲清训练循环的每一行,以及采样如何对应 ODE 积分。

<!-- 本文件 ### ☐ 数量 = 7 -->
