---
layout: default
permalink: /learning/rl/
---
<link rel="stylesheet" href="/assets/learning.css">
<article class="topic-page">
<a class="back" href="/learning/">← 返回学习</a><a class="catalog-return" href="#">← 返回目录</a>
<h1>深度强化学习</h1>
<p class="lead">认识智能体如何通过与环境交互学习策略，以及深度网络在其中的作用。</p>
<nav class="topic-nav" aria-label="章节目录"><h2>目录</h2><ol><li><a href="#loop">交互与回报</a> — 状态、动作和奖励。</li><li><a href="#value">策略与价值</a> — 如何评价和选择行为。</li><li><a href="#deep">深度强化学习</a> — 用网络近似策略或价值。</li><li><a href="#practice">训练与评估</a> — 探索、泛化和仿真迁移。</li></ol></nav>
<section id="loop"><h2>交互与回报</h2><p>智能体根据观察选择动作，环境转移到新状态并给出奖励。目标通常是优化长期累积回报，而不是只追求即时奖励；折扣因子体现对未来的重视程度。</p></section>
<section id="value"><h2>策略与价值</h2><p>策略描述在状态下如何选动作；价值函数估计从状态或状态动作对出发的预期回报。探索帮助发现更好的行为，利用则使用已有经验，两者需要平衡。</p></section>
<section id="deep"><h2>深度强化学习</h2><p>深度网络可近似价值函数或策略，以处理复杂输入。DQN 是价值方法的例子，策略梯度直接优化策略；不同算法对数据效率、稳定性和动作空间有不同要求。</p></section>
<section id="practice"><h2>训练与评估</h2><p>奖励设计、随机种子、训练预算和测试环境都会影响结果。应在独立场景中评估成功率和安全约束，并关注仿真与现实的差异。入门可参考 <a href="http://incompleteideas.net/book/the-book-2nd.html">Sutton 与 Barto 的教材</a>。</p></section>
</article>
