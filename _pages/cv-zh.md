---
layout: archive
title: "简历"
permalink: /zh/cv/
author_profile: false
lang: zh
alt_url: /cv/
---

<style>
/* 基本信息表格去边框美化 */
.cv-info-table {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 1.5em;
  font-size: 0.95em;
}
.cv-info-table td {
  padding: 6px 10px;
  border-bottom: 1px solid var(--global-border-color);
  border-top: none;
  border-left: none;
  border-right: none;
}
.cv-info-table td:first-child {
  font-weight: 600;
  width: 160px;
  color: var(--global-text-color);
}

/* 左时间右内容：双栏网格布局 */
.cv-row {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  margin-bottom: 1.4em;
  gap: 20px;
}
.cv-left {
  flex: 0 0 155px;
  text-align: left;
  font-size: 0.88em;
  line-height: 1.5;
}
.cv-date {
  display: inline-block;
  background-color: var(--badge-bg-color);
  color: var(--badge-text-color);
  border: 1px solid var(--badge-border-color);
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 4px;
  margin-bottom: 4px;
}
.cv-loc {
  color: var(--global-text-color-light);
  font-size: 0.92em;
}
.cv-right {
  flex: 1;
  min-width: 0;
  font-size: 0.95em;
  line-height: 1.6;
}
.cv-title {
  font-weight: 700;
  font-size: 1.02em;
  margin-bottom: 2px;
}
.cv-org {
  color: var(--global-text-color-light);
  font-style: italic;
  margin-bottom: 6px;
}
.cv-right ul {
  margin: 4px 0 0 0;
  padding-left: 1.2em;
}
.cv-right li {
  margin-bottom: 4px;
}

/* 手机端自动切换为上下堆叠，防止挤压 */
@media (max-width: 600px) {
  .cv-row {
    flex-direction: column;
    gap: 6px;
  }
  .cv-left {
    flex: none;
  }
}
</style>

## 联系方式

<table class="cv-info-table">
  <tr><td>姓名</td><td>罗思诚</td></tr>
  <tr><td>身份</td><td>自动化专业本科生</td></tr>
  <tr><td>所属院校</td><td>西安交通大学</td></tr>
  <tr><td>邮箱</td><td><a href="mailto:15172405013@163.com">15172405013@163.com</a></td></tr>
  <tr><td>个人主页</td><td><a href="https://richardluosc.github.io/zh/">https://richardluosc.github.io/zh/</a></td></tr>
</table>

---

## 教育背景

<div class="cv-row">
  <div class="cv-left">
    <span class="cv-date">2025 - 至今</span>
    <div class="cv-loc">中国，西安</div>
  </div>
  <div class="cv-right">
    <div class="cv-title">自动化工学学士</div>
    <div class="cv-org">西安交通大学</div>
    <ul>
      <li>主修课程：线性代数、概率论与数理统计、数据结构、信号与系统。</li>
    </ul>
  </div>
</div>

---

## 科研经历

<div class="cv-row">
  <div class="cv-left">
    <span class="cv-date">2026 - 至今</span>
    <div class="cv-loc">中国，西安</div>
  </div>
  <div class="cv-right">
    <div class="cv-title">本科生研究员</div>
    <div class="cv-org">西安交通大学自动化科学与工程学院</div>
    <ul>
      <li>导师：Yuzhou Zhou 教授。</li>
      <li>基于物理信息生成对抗网络（Physics-informed GANs）与 MILP/LP 优化方法，在 IEEE 118 节点测试系统上开展电力系统保供风险场景生成研究。</li>
    </ul>
  </div>
</div>

---

## 论文发表

敬请期待。

---

## 技能

* **编程语言与工具：** Python（PyTorch、NumPy、Pandas）、C/C++、TypeScript、LaTeX
* **研究方向：** 多模态学习、深度学习、电力系统优化
* **语言能力：** 中文（母语）、英文（工作交流）