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

<span class='anchor' id='about-me'></span>

Hi, I'm Tianyu. I am a 2-nd year Ph.D. student at Dartmouth College. I have the great honor of being advised by [Prof. Yaoqing Yang](https://sites.google.com/site/yangyaoqingcmu/).

I am passionate about model diagnostics and LLM optimization. My  current research is focused on

- understanding the mechanisms, optimization, dynamics and generalization of LLMs  from the perspective of random matrix theory, high-dimensional statistics and loss landscape;
- leveraging  model/data diagnostics and interpretability insights to improve the transparency, robustness and efficiency  of (automated) machine learning and RSI.

# 📖 Educations

- *2025.09 - present*, Ph.D. in Machine Learning, Department of Computer Science, Dartmouth College.
- *2022.09 - 2025.06*, M.S. in Mathematics, Department of Mathematics, Nanjing University. 
- *2018.09 - 2022.06*, B.S. in Statistics, Kuang Yaming Honors School, Nanjing University. 


# 🔥 News
- *2026.12*: One paper is accepted by [ICLR 2027](https://iclr.cc/Conferences/2027).
- *2026.10*:  Happy to serve as a SPC Member for IJCAI 2027 .
- *2026.09*: One paper is accepted by [NeurIPS 2026](https://neurips.cc/Conferences/2026).
- *2026.04*:  Three Papers are accepted by [ICML 2026](https://icml.cc/) . 
- *2026.04*:  Two Papers are accepted by [ACL 2026](https://2026.aclweb.org/) .  
- *2026.03*: Our work“Depth, Not Data: An Analysis of Hessian Spectral Bifurcation”  is accepted by [ISIT 2026](https://2026.ieee-isit.org/) .  
- *2026.02*: Our work“Suspicious Alignment of SGD:A Fine-Grained Step Size Condition Analysis”  was awarded the **Best Student Paper Award** at [ALT 2026](https://algorithmiclearningtheory.org/alt2026/accepted-papers/) .  

<details markdown="1">
<summary>News before 2026</summary>

- *2025.07*: Our work“From Spikes to Heavy Tails: Unveiling the Spectral Evolution of Neural Networks”  is accepted by [TMLR](https://openreview.net/forum?id=DJHB8eBUnt&referrer=%5BAuthor%20Console%5D(%2Fgroup%3Fid%3DTMLR%2FAuthors%23your-submissions)).
- *2025.05*: Our work “LIFT the Veil for the Truth: Principal Weights Emerge after Rank Reduction for Reasoning-Focused Supervised Fine-Tuning” is accepted by [ICML 2025](https://icml.cc/) as **Poster**!
- *2024.10*: &nbsp;😁 Completing a wonderful three-month visiting at Dartmouth College.
- *2024.09*: Our work “Model Balancing Helps Low-data Training and Fine-tuning” is accepted by [EMNLP 2024](https://2024.emnlp.org) as **Oral Presentation**!
- *2023.09*: Our work “Temperature Balancing, Layer-wise Weight Analysis, and Neural Network Training” is accepted by [NeurIPS 2023](https://neurips.cc/Conferences/2023) as **Spotlight**!

</details>

# 📝 Publications 

（# denotes equal contribution）



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026 </div><img src='images/ICML2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">



**Balancing Learning Rates Across Layers: Exact Two-Step Dynamics and Optimal Scaling in Linear Neural Networks** 

**Tianyu Pang**, [Vignesh Kothapalli](https://kvignesh1420.github.io/),  [Shenyang Deng](https://dsyforever.github.io/), [Haohui Wang](https://wanghh7.github.io/),  [Dawei Zhou](https://sites.google.com/view/dawei-zhou/home), [Yaoqing Yang](https://sites.google.com/site/yangyaoqingcmu/)

[Code](https://github.com/TDCSZ327/Layer-Balancing)\|[Paper](https://arxiv.org/pdf/2606.00340)

**ICML 2026**

</div>
</div>  

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2026 Findings</div><img src='images/HTMuon.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">



**HTMuon: Improving Muon via Heavy-Tailed Spectral Correction** 

**Tianyu Pang**#, [Yujie Fang](https://openreview.net/profile?id=~Yujie_Fang7)#, [Zihang Liu](https://zihanghliu.github.io/), [Shenyang Deng](https://dsyforever.github.io/), [Lei Hsiung](https://hsiung.cc/),  [Shuhua Yu](https://shuhuayu.github.io/), [Yaoqing Yang](https://sites.google.com/site/yangyaoqingcmu/)

[Code](https://github.com/TDCSZ327/HTmuon)\|[Paper](https://arxiv.org/pdf/2603.10067)

**ACL 2026 Findings**

</div>
</div>  

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2023</div><img src='images/NeurIPS_2023_1.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**Temperature Balancing, Layer-wise Weight Analysis, and Neural Network Training** 

[Yefan Zhou](https://yefanzhou.github.io)#, **Tianyu Pang**#, [Keqin Liu](https://scholar.xjtlu.edu.cn/en/persons/kevin-liu), [Charles H. Martin](https://www.linkedin.com/in/charlesmartin14/), [Michael Mahoney](https://www.stat.berkeley.edu/~mmahoney/), [Yaoqing Yang](https://sites.google.com/site/yangyaoqingcmu/)

[Code](https://github.com/YefanZhou/TempBalance)\|[Paper](https://arxiv.org/abs/2312.00359)\|[Video](https://recorder-v3.slideslive.com/?share=87192&s=14ff4069-14ea-4f19-bf8b-368a2db26dfd)

**NeurIPS 2023  Spotlight**

</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2025</div><img src='images/ICML2025.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">



**LIFT the Veil for the Truth: Principal Weights Emerge after Rank Reduction for Reasoning-Focused Supervised Fine-Tuning**

[Zihang Liu](https://zihanghliu.github.io/), **Tianyu Pang**, [Oleg Balabanov](https://obalabanov.github.io/), [Chaoqun Yang](https://openreview.net/profile?id=~Chaoqun_Yang2), [Tianjin Huang](https://tianjinyellow.github.io/),  [Lu Yin](https://luuyin.com/), [Yaoqing Yang](https://sites.google.com/site/yangyaoqingcmu/), [Shiwei Liu](https://shiweiliuiiiiiii.github.io/)

[Code](https://github.com/zihanghliu/LIFT)\|[Paper](https://arxiv.org/abs/2506.00772)

**ICML 2025**



</div>
</div>





<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ALT 2026</div><img src='images/ALT2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">



**Suspicious Alignment of SGD:A Fine-Grained Step Size Condition Analysis**

[Shenyang Deng](https://dsyforever.github.io/), [Boyao Liao](https://openreview.net/profile?id=~Boyao_Liao1), [Zhuoli OuYang](https://openreview.net/profile?id=~Zhuoli_Ouyang1), **Tianyu Pang**, [Minhak Song](https://songminhak.github.io/),  [Yaoqing Yang](https://sites.google.com/site/yangyaoqingcmu/)

[Code](https://github.com/xuan-lgbq/Suspicious-Alignment-of-SGD)\|[Paper](https://arxiv.org/pdf/2601.11789)

**ALT 2026 Best Student Paper** 



</div>
</div>
