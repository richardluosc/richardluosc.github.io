---
layout: archive
title: "CV"
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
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
  border-bottom: 1px solid #eee;
  border-top: none;
  border-left: none;
  border-right: none;
}
.cv-info-table td:first-child {
  font-weight: 600;
  width: 160px;
  color: #444;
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
  flex: 0 0 155px; /* 左侧固定宽度，可根据需要微调 */
  text-align: left;
  font-size: 0.88em;
  line-height: 1.5;
}
.cv-date {
  display: inline-block;
  background-color: #f0f4f8;
  color: #1f4e78;
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 4px;
  margin-bottom: 4px;
}
.cv-loc {
  color: #666;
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
  color: #555;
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

## Contact Information

<table class="cv-info-table">
  <tr><td>Name</td><td>Luo Sicheng</td></tr>
  <tr><td>Academic Status</td><td>Undergraduate Student in Automation</td></tr>
  <tr><td>Affiliation</td><td>Xi'an Jiaotong University</td></tr>
  <tr><td>Email</td><td><a href="mailto:your-email@stu.xjtu.edu.cn">your-email@stu.xjtu.edu.cn</a></td></tr>
  <tr><td>Website</td><td><a href="https://richardluosc.github.io">https://richardluosc.github.io</a></td></tr>
</table>

---

## Education

<div class="cv-row">
  <div class="cv-left">
    <span class="cv-date">2025 - Present</span>
    <div class="cv-loc">Xi'an, China</div>
  </div>
  <div class="cv-right">
    <div class="cv-title">B.Eng. in Automation</div>
    <div class="cv-org">Xi'an Jiaotong University</div>
    <ul>
      <li>Relevant Coursework: Linear Algebra, Probability &amp; Statistics, Data Structures, Signals &amp; Systems.</li>
    </ul>
  </div>
</div>

---

## Research Experience

<div class="cv-row">
  <div class="cv-left">
    <span class="cv-date">2026 - Present</span>
    <div class="cv-loc">Xi'an, China</div>
  </div>
  <div class="cv-right">
    <div class="cv-title">Undergraduate Researcher</div>
    <div class="cv-org">School of Automation Science and Engineering, Xi'an Jiaotong University</div>
    <ul>
      <li>Advised by Prof. Haixia Bi.</li>
      <li>Working on power system supply-guarantee risk scenario generation using Physics-informed GANs and MILP/LP optimization on IEEE 118-node test systems.</li>
    </ul>
  </div>
</div>

---

## Publications

<div class="cv-row">
  <div class="cv-left">
    <span class="cv-date">2026</span>
  </div>
  <div class="cv-right">
    <div class="cv-title">Your Paper Title Here</div>
    <div class="cv-org">Under Review / Conference Name, 2026</div>
    <div><strong>Sicheng Luo</strong>, Co-author A, and Co-author B.</div>
  </div>
</div>

---

## Skills

* **Programming:** Python (PyTorch, NumPy, Pandas), C/C++, TypeScript, LaTeX
* **Research Areas:** Multimodal Learning, Deep Learning, Power System Optimization
* **Languages:** Chinese (Native), English (Working Proficiency)
