---
layout: default
permalink: /learning/control/
---
<link rel="stylesheet" href="/assets/learning.css">
<article class="topic-page">
<a class="back" href="/learning/">← 返回学习</a><a class="catalog-return" href="#">← 返回目录</a>
<h1>机器人运动控制</h1>
<p class="lead">从位姿、模型到反馈与状态估计，建立运动控制的基本框架。</p>
<nav class="topic-nav" aria-label="章节目录"><h2>目录</h2><ol><li><a href="#pose">位姿与坐标系</a> — 描述机器人在哪里。</li><li><a href="#models">运动学与动力学</a> — 建立运动与作用力的关系。</li><li><a href="#feedback">反馈控制</a> — 用误差修正动作。</li><li><a href="#estimation">状态估计</a> — 利用传感器推断状态。</li></ol></nav>
<section id="pose"><h2>位姿与坐标系</h2><p>位姿包括位置与姿态。描述运动时需要说明参考坐标系，并保持位置、角度与速度的单位及坐标约定一致。坐标变换将不同参考系中的描述联系起来。</p></section>
<section id="models"><h2>运动学与动力学</h2><p>运动学描述位置、速度和加速度之间的关系；动力学进一步考虑质量、惯性、力和力矩如何影响运动。模型可以帮助分析可达性和设计控制器，但模型误差需要在实践中考虑。</p></section>
<section id="feedback"><h2>反馈控制</h2><p>控制器比较目标与测量状态，根据误差调整执行器输出。PID 的比例项响应当前误差，积分项累积误差，微分项反映误差变化率。实际应用还要考虑噪声、采样周期、饱和与安全限制。</p></section>
<section id="estimation"><h2>状态估计</h2><p>传感器测量存在噪声和偏差。状态估计结合模型与多种传感器信息，推断位置、姿态和速度，再用于控制。可继续参考 <a href="https://modernrobotics.northwestern.edu/">Modern Robotics</a> 与 <a href="https://docs.ros.org/">ROS 文档</a>。</p></section>
</article>
