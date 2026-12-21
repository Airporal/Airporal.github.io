---
layout: default
permalink: /learning/planning/
---
<link rel="stylesheet" href="/assets/learning.css">
<article class="topic-page">
<a class="back" href="/learning/">← 返回学习</a><a class="catalog-return" href="#">← 返回目录</a>
<h1>机器人运动规划</h1>
<p class="lead">从空间表示到路径和轨迹，理解机器人如何在约束下到达目标。</p>
<nav class="topic-nav" aria-label="章节目录"><h2>目录</h2><ol><li><a href="#space">配置空间</a> — 表示状态与障碍。</li><li><a href="#search">路径搜索</a> — 比较搜索与采样方法。</li><li><a href="#trajectory">轨迹生成</a> — 为路径加入时间。</li><li><a href="#execution">执行与重规划</a> — 应对变化和误差。</li></ol></nav>
<section id="space"><h2>配置空间</h2><p>配置空间用一组变量描述机器人的构型，例如机械臂关节角。将障碍物与机器人几何形状一起考虑，可以区分碰撞区域和自由空间；起点与目标都必须满足约束。</p></section>
<section id="search"><h2>路径搜索</h2><p>路径规划寻找连接起点和目标的无碰撞路线。网格上的 A* 利用代价与启发式搜索；RRT 等方法通过采样探索连续空间。方法的效率与结果取决于空间维度、分辨率和碰撞检测。</p></section>
<section id="trajectory"><h2>轨迹生成</h2><p>路径只描述几何路线；轨迹还包含时间、速度和加速度。平滑及时间参数化应考虑关节限位、速度、加速度等约束，使轨迹适合控制器执行。</p></section>
<section id="execution"><h2>执行与重规划</h2><p>真实环境中地图、定位和执行都有误差。应持续检查碰撞与跟踪偏差，在环境变化时更新计划；仿真和实际测试都要覆盖动态障碍与边界情况。</p></section>
</article>
