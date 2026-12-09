---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

# About Me
<span class='anchor' id='about-me'></span>

I am currently a Ph.D. student at Nanyang Technological University (NTU), Singapore, supervised by Prof. [Tianwei Zhang](https://personal.ntu.edu.sg/tianwei.zhang/index.html). Before that, I received my M.S. degree from Zhejiang University (ZJU) in 2025 and my B.S. degree from the National University of Defense Technology (NUDT) in 2022.

My research interests include Secure Multi-party Computation (MPC), Homomorphic Encryption (HE), and Zero-Knowledge Proofs (ZKP).


<!--
# 🔥 News
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 

-->

# 📝 Publications 
\* denotes corresponding author, # denotes equal contribution

<div class="pub-item">
  <div class="pub-title-row">
    <span class="pub-title">Efficient Fuzzy PSI and Its Extensions from Secret-shared Fuzzy Matching</span>
    <span class="pub-badge conference">USENIX 2027</span>
    <a class="pub-link" href="{{ '/files/papers/27-usenix-1.pdf' | relative_url }}">Paper</a>
    <a class="pub-link" href="https://github.com/Th0masAndy/FPSI">Code</a>
  </div>
  <div class="pub-authors">
    <span class="pub-self-author">Xinpeng Yang</span>, Meng Hao*, Yanxue Jia, Chenkai Weng, Yonggang Wen, Tianwei Zhang
  </div>
</div>

<div class="pub-item">
  <div class="pub-title-row">
    <span class="pub-title">SecDVA: A Maliciously Secure Multi-Party Framework for Data Value Assessment in Modern Machine Learning Data Markets</span>
    <span class="pub-badge conference">ICDE 2027</span>
    <a class="pub-link" href="https://arxiv.org/abs/2611.15373">Paper</a>
    <a class="pub-link" href="">Code</a>
  </div>
  <div class="pub-authors">
    Lixu Wang#, <span class="pub-self-author">Xinpeng Yang</span>#, Meng Hao, Guangyi Zhang, Tianwei Zhang, Wei Dong*, Chenkai Weng
  </div>
</div>

<div class="pub-item">
  <div class="pub-title-row">
    <span class="pub-title">Efficient Fuzzy PSI under One-Sided Assumptions</span>
    <span class="pub-badge conference">CCS 2026</span>
    <a class="pub-link" href="https://arxiv.org/abs/2608.17770">Paper</a>
    <a class="pub-link" href="https://github.com/Th0masAndy/FPSI">Code</a>
  </div>
  <div class="pub-authors">
    <span class="pub-self-author">Xinpeng Yang</span>, Meng Hao*, Yanxue Jia, Chenkai Weng, Yonggang Wen, Tianwei Zhang
  </div>
</div>

<div class="pub-item">
  <div class="pub-title-row">
    <span class="pub-title">Towards Scalable Fuzzy PSI via Efficient Fuzzy Matching</span>
    <span class="pub-badge conference">CCS 2026</span>
    <a class="pub-link" href="https://arxiv.org/abs/2608.11526">Paper</a>
    <a class="pub-link" href="https://github.com/Th0masAndy/Scalable-FPSI">Code</a>
  </div>

  <div class="pub-authors">
    Meng Hao, <span class="pub-self-author">Xinpeng Yang</span>, Hanxiao Chen*, Tianwei Zhang, Haiyang Xue, Guomin Yang, Hongwei Li*, Robert H. Deng
  </div>
</div>

<div class="pub-item">
  <div class="pub-title-row">
    <span class="pub-title">Enhanced Private Set Union from Secret-shared Private Membership Test</span>
    <span class="pub-badge conference">USENIX 2026</span>
    <a class="pub-link" href="{{ '/files/papers/26-usenix-1.pdf' | relative_url }}">Paper</a>
    <a class="pub-link" href="https://github.com/CryptMatrix/ePSU-from-ssPMT">Code</a>
  </div>

  <div class="pub-authors">
    Meng Hao, Guodong Wang, <span class="pub-self-author">Xinpeng Yang</span>, Pengzhi Xing, Hanxiao Chen*, Tianwei Zhang, Haiyang Xue, Guomin Yang, Hongwei Li*, Robert H. Deng
  </div>
</div>

<div class="pub-item">
  <div class="pub-title-row">
    <span class="pub-title">Efficient Fuzzy Private Set Intersection from Secret-shared OPRF</span>
    <span class="pub-badge conference">S&P 2026</span>
    <a class="pub-link" href="https://ieeexplore.ieee.org/abstract/document/11573503">Paper</a>
    <a class="pub-link" href="https://github.com/Th0masAndy/FPSI">Code</a>
  </div>

  <div class="pub-authors">
     <span class="pub-self-author">Xinpeng Yang</span>, Meng Hao*, Chenkai Weng, Robert H. Deng, Yonggang Wen, Tianwei Zhang
  </div>
</div>

<div class="pub-item">
  <div class="pub-title-row">
    <span class="pub-title">Secure Transformer Inference Made Non-interactive</span>
    <span class="pub-badge conference">NDSS 2025</span>
    <a class="pub-link" href="https://eprint.iacr.org/2024/136">Paper</a>
    <a class="pub-link" href="https://github.com/zju-abclab/NEXUS">Code</a>
  </div>

  <div class="pub-authors">
    Jiawen Zhang, <span class="pub-self-author">Xinpeng Yang</span>, Lipeng He, Kejia Chen, Wen-jie Lu, Yinghao Wang, Xiaoyang Hou, Jian Liu*, Kui Ren, Xiaohu Yang
  </div>
</div>

<div class="pub-item">
  <div class="pub-title-row">
    <span class="pub-title">Efficient Unbalanced Quorum PSI from Homomorphic Encryption</span>
    <span class="pub-badge conference">AsiaCCS 2024</span>
    <a class="pub-link" href="https://dl.acm.org/doi/abs/10.1145/3634737.3657001">Paper</a>
    <a class="pub-link" href="https://github.com/Blockchain-Research-Center/APSI-Circuit/tree/memory">Code</a>
  </div>

  <div class="pub-authors">
     <span class="pub-self-author">Xinpeng Yang</span>, Liang Cai, Yinghao Wang, Keting Yin, Lu Sun, Jingwei Hu*
  </div>
</div>

<!--
[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
</div>
</div>

- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020**

# 🎖 Honors and Awards
- *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.09* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.


# 📖 Educations
- *2019.06 - 2022.04 (now)*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2015.09 - 2019.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 

# 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/)
-->

# 💻 Services
Sub-Reviewer:
- CRYPTO 2026, PETS 2027

Artifacts Reviewer:
- S&P 2027
