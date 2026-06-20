# 🌊 Flow Matching 学习计划

> 目标:从「只会基本微积分、对 flow matching 一无所知」到「能读懂论文、能从零实现、能做科研实验」。
> 总时长:约 11~13 周(每天约 2 小时即可,宁慢勿断)。

## 设计思路

Flow matching 看着公式吓人,其实主线很短:**学一个"速度场",把一团噪声平滑地"流"成数据**。
这套计划刻意把学习曲线压平——

1. **先看到终点**(阶段 0):跑通别人的玩具 demo,亲眼看到噪声变成数据,带着目标感学。
2. **补数学直觉**(阶段 1-2):从基本微积分起步,用点云、箭头、ODE 把"概率分布""向量场""流"讲成图像,几乎不碰硬核证明。
3. **吃透核心**(阶段 3):只啃一个真正关键的点子——条件流匹配,把"算不出的损失"换成"采样就能算的损失"。
4. **亲手实现**(阶段 4):把公式写成自己能跑的代码,跑出第一个生成模型。
5. **由表及里**(阶段 5-7):rectified flow / 最优传输 → 条件生成与图像 → 读源码与科研前沿。

每个阶段难度只比上一个高一点点,每个任务都是**可勾选、有完成标志**的小目标——这就是「看得见进步」和「梯度不陡峭」的来源。

## 学习路线总览

| 阶段 | 主题 | 时长 | 里程碑 |
|------|------|------|--------|
| 0 | [启程:生成模型全貌与环境](plan/stage0-启程与全貌.md) | 约 3 天 | 跑通玩具 demo,看到噪声→数据 |
| 1 | [数学直觉:概率、向量场与 ODE](plan/stage1-数学直觉.md) | 约 1.5 周 | 会用欧拉法把向量场积分成轨迹 |
| 2 | [概率路径:从噪声到数据的流](plan/stage2-概率路径与流.md) | 约 1 周 | 讲清概率路径 / 流 / 向量场三者关系 |
| 3 | [Flow Matching 核心:条件流匹配](plan/stage3-条件流匹配.md) | 约 1.5 周 | 默写并讲清 CFM 训练目标 |
| 4 | [亲手实现:2D 玩具 Flow Matching](plan/stage4-亲手实现玩具.md) | 约 1.5 周 | 自己写的模型把噪声生成成目标分布 |
| 5 | [Rectified Flow 与最优传输](plan/stage5-RectifiedFlow与最优传输.md) | 约 1.5 周 | 理解"拉直轨迹 → 少步采样" |
| 6 | [条件生成、图像与采样器](plan/stage6-条件生成图像与采样器.md) | 约 2 周 | 在 MNIST 上生成可辨认数字 |
| 7 | [读源码与科研前沿](plan/stage7-读源码与科研前沿.md) | 约 2 周 | 复现示例 + 提出自己的研究问题 |

## 在线访问(手机也能学)

> 目前仅本地生成,尚未部署。部署到 GitHub Pages 后,把下面的 `<ONLINE_URL>` 换成实际网址即可手机访问。

| 入口 | 网址 |
|------|------|
| 📖 学习站(阅读文档 + 勾选任务) | `<ONLINE_URL>` |
| 📊 打卡面板(进度 / 热力图 / 连续天数) | `<ONLINE_URL>tracker/` |

## 怎么使用这套计划

1. **打开进度面板**:用浏览器打开本地 `tracker/index.html`(双击即可)。每完成一个任务就勾选,进度条、热力图、连续天数会实时更新。进度存在浏览器 localStorage 里,换浏览器/电脑前记得用「导出进度」备份。
2. **阅读学习文档**:用浏览器打开 `index.html` 读各阶段内容、在文档里直接勾任务。
   - ⚠️ 本地双击 `index.html` 时,浏览器禁止它读取本地 `plan/*.md`(CORS 限制),正文会加载失败。两个办法:① 直接看 `plan/` 文件夹里的 markdown 文件;② 在本目录起个本地服务器再访问,例如 `python -m http.server` 然后浏览器开 `http://localhost:8000`。
   - 面板 `tracker/index.html` 不读 markdown,本地双击完全正常。
3. **每天的节奏**:打开当前阶段的 markdown → 挑 1~2 个任务 → 动手验证 → 回面板打勾。即使某天没空,也点一下「今日打卡」保住连续天数。
4. **黄金法则**:
   - 所有代码**亲手敲一遍**,不要复制粘贴。
   - 每个任务做完后,合上资料**口述一遍学到了什么**——讲不出来就是没懂。
   - 卡住超过 1 小时就先跳过、做标记,往往学到后面会自然解开。

## 推荐资料(全程通用)

- [Flow Matching for Generative Modeling (Lipman et al., ICLR 2023)](https://arxiv.org/abs/2210.02747) —— 奠基论文
- [Flow Matching Guide and Code (Meta)](https://github.com/facebookresearch/flow_matching) —— 系统教程 + 代码
- [Flow Straight and Fast: Rectified Flow (Liu et al.)](https://arxiv.org/abs/2209.03003)
- [torchcfm: Conditional Flow Matching](https://github.com/atong01/conditional-flow-matching) —— 易读的实现与示例
- [3Blue1Brown 微分方程系列](https://www.youtube.com/playlist?list=PLZHQObOWTQDNPOjrT6KVlfJuKtYTftqH6) —— 补 ODE 直觉
