---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---



<style>
@import url('https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@0,6..72,400;0,6..72,600;1,6..72,400&family=Inter:wght@400;500;600&display=swap');

.res-ico { height: 1.45em; width: auto; vertical-align: -0.38em; margin: 0 0.25em 0 0; display: inline-block; }
.sec-ico { height: 1.75em; width: auto; vertical-align: -0.5em; margin: -0.3em 0.3em -0.2em 0; display: inline-block; }
.page__content h1[id^="-"] { margin-top: 1.25em; }

.page__content {
  font-family: 'Inter', -apple-system, sans-serif;
  font-size: 0.92rem;
  line-height: 1.55;
  color: #2A2724;
}
.page__content p { margin: 0 0 0.7em; }
.page__content li > em:first-child { font-variant-numeric: tabular-nums; }
.page__content p, .page__content li, .pub-desc { text-align: justify; hyphens: auto; -webkit-hyphens: auto; text-wrap: pretty; }
@media (max-width: 600px) { .sle-row { flex-direction: column; } .sle-row > a { flex-basis: auto !important; } .sle-row > ul { justify-content: flex-start !important; } }


.page__content h1 {
  font-family: 'Newsreader', Georgia, serif;
  font-weight: 600;
  font-size: 1.18rem;
  letter-spacing: -0.005em;
  color: #2A2724;
  margin: 2em 0 0.55em;
  padding-bottom: 0.22em;
  border-bottom: 1px solid #EFEBE3;
}
.page__content h1 .e {
  font-size: 0.78em;
  opacity: 0.9;
  margin-right: 0.15em;
  vertical-align: 0.04em;
}
.page__content h2 {
  font-family: 'Newsreader', Georgia, serif;
  font-weight: 600;
  font-size: 1.02rem;
  color: #6B6558;
  margin: 1.1em 0 0.4em;
}


.page__content a {
  color: #1B6B7A;
  text-decoration: none;
  border-bottom: 1px solid rgba(27, 107, 122, 0.22);
  transition: border-color 0.2s ease;
}
.page__content a:hover { border-bottom-color: #1B6B7A; }


.page__content ul { margin: 0.3em 0 0.7em; padding-left: 1.15em; }
.page__content li { margin-bottom: 0.18em; line-height: 1.5; }
.page__content h1 + ul li { margin-bottom: 0.3em; }
.page__content sub { font-size: 0.8rem; line-height: 1.5; color: #857C6F; }
.page__content .compact { line-height: 1.85; margin: 0.2em 0 0.6em; }

.page__content table { border: none; margin: 0.4em 0 0.9em; }
.page__content table tr { border: none; background: none !important; }
.page__content table td { border: none; padding: 0.25em 0.9em 0.75em 0; line-height: 1.5; }
.page__content img[src*="shields.io"] { height: 17px; width: auto; vertical-align: -3px; }


.projgrid {
  column-count: 2;
  column-gap: 2.8rem;
  margin: 0.9em 0 0.4em;
}
.pg {
  break-inside: avoid;
  -webkit-column-break-inside: avoid;
  padding-bottom: 1.05em;
}
.pg-cat {
  margin-bottom: 0.28em;
  font-size: 0.78rem;
  line-height: 1.35;
  color: #9A9184;
}
.pg-cat svg {
  width: 13px;
  height: 13px;
  vertical-align: -0.15em;
  margin-right: 0.35em;
  opacity: 0.7;
}
.pg-list {
  border-left: 1px solid #EFEBE3;
  padding-left: 0.95rem;
}
.p { line-height: 1.7; }
.page__content .p a {
  font-family: 'Newsreader', Georgia, serif;
  font-weight: 600;
  font-size: 0.98rem;
  letter-spacing: -0.005em;
  color: #2A2724;
  border-bottom: none;
  transition: color 0.18s ease;
}
.page__content .p a:hover { color: #1B6B7A; border-bottom: none; }
.p i {
  font-style: normal;
  font-size: 0.8rem;
  color: #8A8175;
  margin-left: 0.5em;
}
.page__content .p-more { font-size: 0.8rem; line-height: 1.6; color: #8A8175; }
.page__content .p-more a {
  font-family: 'Inter', sans-serif;
  font-size: 0.8rem;
  font-weight: 400;
  color: #8A8175;
  border-bottom: 1px solid rgba(138, 129, 117, 0.3);
}
.page__content .p-more a:hover { color: #1B6B7A; border-bottom-color: #1B6B7A; }

@media (max-width: 700px) {
  .projgrid { column-count: 1; }
}

.page__content .inst {
  font-family: 'Newsreader', Georgia, serif;
  font-weight: 600;
  font-size: 1.02rem;
  letter-spacing: -0.005em;
}
.pub {
  display: flex;
  align-items: center;
  gap: 1.2rem;              /* 图和文字之间的距离，原来 1.6rem */
  padding: 0.65rem 0;       /* 每篇论文上下的留白，原来 1.1rem */
  border-bottom: 1px solid #EFEBE3;
}
.pub:last-of-type { border-bottom: none; }
.pub-fig { flex: 0 0 236px; }
.pub-fig img {
  display: block;
  width: 100%;
  height: 132px;            /* 图片高度，原来 112px */
  object-fit: contain;
}
.pub-body { flex: 1; min-width: 0; }
.page__content .pub-title {
  display: block;
  font-family: 'Newsreader', Georgia, serif;
  font-weight: 600;
  font-size: 1.02rem;
  line-height: 1.35;
  letter-spacing: -0.005em;
  color: #2A2724;
  border-bottom: none;
  margin-bottom: 0.3em;
  transition: color .18s ease;
}
.page__content .pub-title:hover { color: #1B6B7A; border-bottom: none; }
.pub-authors {
  font-size: 0.8rem;
  line-height: 1.5;
  color: #8A8276;
  margin-bottom: 0.3em;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.pub-authors b { font-weight: 600; color: #2A2724; text-decoration: underline; text-underline-offset: 2px; }
.pub-desc {
  font-size: 0.83rem;
  line-height: 1.55;
  color: #7A7266;
  margin-bottom: 0.4em;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.pub-meta { font-size: 0.83rem; line-height: 1.5; color: #9A9184; }
.pub-meta b { font-weight: 600; color: #2A2724; }
.page__content .pub-meta a { color: #6B6558; border-bottom: none; }
.page__content .pub-meta a:hover { color: #1B6B7A; }
.intern { display: flex; gap: 1.1rem; align-items: flex-start; padding: 0.7rem 0; border-bottom: 1px solid #EFEBE3; }
.intern:last-of-type { border-bottom: none; }
.intern-logo { flex: 0 0 52px; width: 52px; height: 52px; border-radius: 12px; object-fit: cover; margin-top: 0.15rem; }
.intern-body { flex: 1; min-width: 0; }
.intern-head { font-family: 'Newsreader', Georgia, serif; font-size: 1.02rem; color: #2A2724; line-height: 1.4; margin-bottom: 0.25em; }
.intern-head b { font-weight: 600; }
.intern-date { float: right; font-family: inherit; font-style: italic; font-size: 0.88rem; color: #9A9184; }
.intern-list { margin: 0 0 0 1.1em; padding: 0; font-size: 0.83rem; line-height: 1.55; color: #7A7266; }
.intern-list li { margin-bottom: 0.2em; }
.intern-list b { font-weight: 600; color: #2A2724; }
@media (max-width: 700px) {
  .pub { flex-direction: column; align-items: flex-start; gap: 0.8rem; }
  .pub-fig {
    flex: none;
    align-self: stretch;
    margin: -1.05rem -1.25rem 0;
    padding: 0.6rem 0;
    min-height: 0;
  }
  .pub-fig img { width: 100%; max-width: 236px; }
}

</style>


{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>



Howdy!<img class="res-ico" src="/images/icons/howdy_hand.svg?v=1" alt="" style="margin:0 0.15em 0 0.2em"> I'm a final-year Statistics Ph.D. candidate at Boston University, advised by [Debarghya Mukherjee](https://debarghya-mukherjee.github.io/) and [Luis Carvalho](https://math.bu.edu/people/lecarval/). I build **transfer and representation learning methods for modern AI systems**, from multimodal foundation models to LLM agents, and I care about methods that come with both a guarantee and a benchmark win.

The question I keep coming back to is **how to reuse what a model already knows when the world won't sit still**:
- <img class="res-ico" src="/images/icons/res_foundation_v2.svg?v=1" alt="">**Foundation models under shift.** Text-conditioned forecasting (TESS, ICML 2026 Oral) and context-aided LLM forecasting; adapting CLIP-style VLMs to noisy, partial and multi-label supervision and to test-time drift; and statistically grounded generative models.
- <img class="res-ico" src="/images/icons/res_transfer.svg?v=1" alt="">**Transfer with guarantees.** Minimax rates and phase transitions for high-dimensional and manifold-structured transfer under distribution shift, plus safe-transfer criteria that tell you when borrowing from a source helps, and when it hurts.
- <img class="res-ico" src="/images/icons/res_alignment.svg?v=1" alt="">**Alignment across heterogeneous structure.** Optimal transport, graph and multimodal methods that align networks, cities and modalities without one-to-one correspondence (GTrans, NeurIPS 2025; SCOT, NeurIPS 2026).

I earned an M.A. in Statistics at Columbia and a B.S. in Mathematics at Shandong University (with joint training at the Academy of Mathematics and Systems Science, Chinese Academy of Sciences). I have been fortunate to collaborate with [Nabarun Deb](https://nabarund.github.io/), [Jun S. Liu](https://statistics.fas.harvard.edu/people/jun-s-liu), [Chengqi Zhang](https://www.polyu.edu.hk/dsai/people/academic-staff/zhang-chengqi/), [Haoliang Sun](https://haolsun.github.io/), [Jinliang Deng](https://scholar.google.com/citations?user=4lqwlQ0AAAAJ&hl=en) and [Yongshun Gong](https://faculty.sdu.edu.cn/gongyongshun/en/). Beyond papers, I also build [LLM and data-science side projects](/projects/).



<!--

I’m a Ph.D. candidate in Statistics at Boston University, co-advised by [Prof. Debarghya Mukherjee](https://debarghya-mukherjee.github.io/) and [Prof. Luis Carvalho](https://math.bu.edu/people/lecarval/), and I also collaborate with [Prof. Nabarun Deb](https://nabarund.github.io/). Before BU, I earned my M.A. in Statistics from Columbia University and my B.S. in Mathematics from Shandong University, including a year of joint training at the Academy of Mathematics and Systems Science (AMSS), Chinese Academy of Sciences. My research sits at the intersection of statistics and machine learning, where I develop theoretically grounded transfer-learning and representation-learning methods—spanning optimal transport, graph mining, multimodal learning for structured, heterogeneous data in low-sample, high-dimensional, and non-IID settings. 

The question that keeps me up (in a good way):

> **How can we reuse past knowledge when the world—and the data—won’t sit still?**

In statistical learning, this is about transferring geometry or smoothness from a well-understood **source** distribution to a smaller, noisier **target** under shift.  In reinforcement learning, the **source** might be prior trajectories, simulators, or related tasks, while the **target** is the evolving environment, so we need principled rules for **what to keep, what to adapt, and what to forget**. And yes! **LLMs/VLMs** make this even more exciting (and tricky): they already contain a lot of cross-domain knowledge, but the real challenge is **extracting and specializing it safely** for downstream tasks without **overfitting, hallucination, or misalignment**.


## What I build
<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/THEORY-0369A1?style=flat-square&labelColor=0369A1" alt="THEORY">&nbsp;<b>Theory that supports practice</b><br>
      Minimax rates · oracle inequalities · regret bounds · safe-transfer criteria under covariate or structural shift.
    </td>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/GRAPHS-7C3AED?style=flat-square&labelColor=7C3AED" alt="GRAPHS">&nbsp;<b>Graph-structured transfer</b><br>
      Aligning and transporting information across graphs and manifolds — robust transfer when correspondence is messy or unknown.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="https://img.shields.io/badge/RL_%26_BANDITS-DB2777?style=flat-square&labelColor=DB2777" alt="RL & BANDITS">&nbsp;<b>RL &amp; bandits under drift</b><br>
      Warm-started policies with uncertainty-aware adaptation for reliable sequential decision-making in changing environments.
    </td>
    <td valign="top">
      <img src="https://img.shields.io/badge/LLMs_%26_VLMs-0D9488?style=flat-square&labelColor=0D9488" alt="LLMs & VLMs">&nbsp;<b>Transfer for LLMs / VLMs</b><br>
      Controlled adaptation · domain grounding · structure-preserving fine-tuning — so models adapt <i>without</i> getting sloppy.
    </td>
  </tr>
</table>


Curious about my research? I've put together beginner-friendly slide decks on my main research directions: **[transfer learning](transfer_learning.pdf)**, **[graph learning](graph_learning.pdf)**, **[optimal transport](optimal_transport.pdf)**, and **[LLMs for time series](llm_time_series.pdf)**.

Along my academic journey, I have been deeply fortunate to study and conduct research under the guidance of inspiring scholars, including [Prof. Zhanxing Zhu](https://zhanxingzhu.github.io/), whose influential work includes *Spatio-Temporal Graph Convolutional Networks (STGCN)* for traffic forecasting, and [Prof. Yongshun Gong](https://faculty.sdu.edu.cn/gongyongshun/en/). Their perspectives on deep learning, representation learning, and structured spatio-temporal systems have profoundly shaped how I think about evolving, heterogeneous data, and have guided my pursuit of principled transfer learning methods.


Beyond theory and modeling, I am drawn to building AI applications that reflect how I see people and the world. I have always felt that human beings are more than their outward forms, that something of the spirit, memory, and inner life exceeds the body that temporarily carries it. That is why I am especially fascinated by cinema, atmosphere, and emotionally resonant digital experiences ✨
-->


<h1 id="-news"><img class="sec-ico" src="/images/icons/news.svg?v=2" alt="">News</h1>

- *2026.11* — My task was selected as the [**official worked example**](https://sciences-last-exam.org/submit?view=example) of [Science's Last Exam](https://sciences-last-exam.org), a benchmark of frontier AI agents.
- *2026.09* — **SCOT** (first author) accepted at [NeurIPS 2026](https://neurips.cc/)!
- *2026.05* — Joined **Amazon** as an Applied Scientist Intern.
- *2026.05* — **TESS** (co-first) got an **Oral** at [ICML 2026](https://icml.cc/), top 0.5% of submissions!
- *2026.05* — "Network Perturbation Aggregation for Graphon Estimation" (co-author) is in at [SLADS](https://slads.scichina.com/).
- *2026.04* — Honored to receive the **Dean's Dissertation Fellowship** from BU's Graduate School of Arts and Sciences.
- *2025.09* — **GTrans** (first author) accepted at [NeurIPS 2025](https://neurips.cc/).
- *2025.08* — "Cross-Domain Hyperspectral Image Classification" (co-author) accepted at [IEEE TGRS](https://ieeexplore.ieee.org/).


<!--
- *2026.05*: 🎉 My co-first-author paper **"From Text to Forecasts: Bridging Modality Gap with Temporal Evolution Semantic Space"** was selected for an **Oral** presentation (**top 0.5%**) at ([ICML 2026](https://icml.cc/))! 
- *2026.05*: 🎉 My co-authored paper **"Network Perturbation Aggregation for Graphon Estimation"** has been accepted by [SLADS](https://slads.scichina.com/)!
- *2026.04*: 🎉 My co-first-author paper **"From Text to Forecasts: Bridging Modality Gap with Temporal Evolution Semantic Space"** is accepted by ([ICML 2026](https://icml.cc/)) and selected as an **Oral**!
- *2026.04*: 🚀 I’ll be joining **Amazon** as an **Applied Scientist** this summer, based in the **Bay Area, California**!
- *2026.04*: 🎉 I am honored to receive the **Dean’s Dissertation Fellowship** from the **Graduate School of Arts and Sciences**!
- *2025.09*: 🎉 My first-author paper **"Transfer Learning on Edge Connecting Probability Estimation Under Graphon Model"** is accepted by ([NeurIPS 2025](https://neurips.cc/))!
- *2025.08*: 🎉 My co-authored paper **"Cross-Domain Hyperspectral Image Classification via Mamba-CNN and Knowledge Distillation"** is accepted by ([IEEE TGRS 2025](https://ieeexplore.ieee.org/))!
-->


<h1 id="-publications"><img class="sec-ico" src="/images/icons/publications.svg?v=2" alt="">Publications</h1>

<p style="font-size:0.85em;opacity:0.7;margin:0 0 0.4em;">* equal contribution</p>

<h2>First author</h2>

<div class="pub">
  <div class="pub-fig"><img src="images/statprior_thumb.png" alt="StatPrior"></div>
  <div class="pub-body">
    <a class="pub-title" href="https://arxiv.org/abs/2611.31856">Start Where the Data Are: Statistical Priors for One-Step Generation on Manifolds</a>
    <div class="pub-authors" title="Yuyao Wang, Haoliang Sun, Xiankai Lu, Xinxin Zhang, Yongshun Gong"><b>Yuyao Wang</b>, Haoliang Sun, Xiankai Lu, Xinxin Zhang, Yongshun Gong</div>
    <div class="pub-desc">One-step generators on manifolds leave spurious samples between data modes. A fitted mixture prior with posterior noise–data coupling, drop-in, cuts distributional error up to 125× and protein Ramachandran outliers from 12.1% to 0.55%.</div>
    <div class="pub-meta"><b>Preprint 2026</b> / <a href="https://arxiv.org/abs/2611.31856">Paper</a> / <a href="https://github.com/olivia3395/olivia3395.github.io/blob/main/_pages/StatPrior.pdf">Slides</a> / <a href="https://github.com/olivia3395/statprior-onestep">Code</a></div>
  </div>
</div>

<div class="pub">
  <div class="pub-fig"><img src="images/scot_v14.png" alt="SCOT"></div>
  <div class="pub-body">
    <a class="pub-title" href="https://arxiv.org/abs/2604.07383">SCOT: Soft Correspondence via Optimal Transport for Multi-Source Cross-City Transfer</a>
    <div class="pub-authors" title="Yuyao Wang, Min Yang, Meng Chen, Weiming Huang, Yilong Yin, Yongshun Gong"><b>Yuyao Wang</b>, Min Yang, Meng Chen, Weiming Huang, Yilong Yin, Yongshun Gong</div>
    <div class="pub-desc">Soft, mass-controlled OT correspondences between cities with incompatible regions and no ground-truth matching, plus an OT-weighted contrastive loss and a shared prototype hub for multi-source transfer: 5–50% lower MAE and MAPE.</div>
    <div class="pub-meta"><b>NeurIPS 2026</b> / <a href="https://arxiv.org/abs/2604.07383">Paper</a> / <a href="https://github.com/olivia3395/SCOT-Multi-Source-Cross-City-Transfer/blob/main/SCOT_poster.pdf">Poster</a> / <a href="https://github.com/olivia3395/olivia3395.github.io/blob/main/_pages/SCOT.pdf">Slides</a> / <a href="https://github.com/olivia3395/SCOT-Multi-Source-Cross-City-Transfer">Code</a></div>
  </div>
</div>



<div class="pub">
  <div class="pub-fig"><img src="images/tess_v3.png?v=1" alt="TESS"></div>
  <div class="pub-body">
    <a class="pub-title" href="https://arxiv.org/pdf/2603.12664">From Text to Forecasts: Bridging Modality Gap with Temporal Evolution Semantic Space</a>
    <div class="pub-authors" title="Lehui Li*, Yuyao Wang*, Jisheng Yan, Wei Zhang, Jinliang Deng, Haoliang Sun, Zhongyi Han, Yongshun Gong">Lehui Li*, <b>Yuyao Wang*</b>, Jisheng Yan, Wei Zhang, Jinliang Deng, Haoliang Sun, Zhongyi Han, Yongshun Gong</div>
    <div class="pub-desc">An LLM translates free-form text into interpretable, numerically grounded temporal primitives (mean shift, volatility, shape, lag), a bottleneck that closes the text–series modality gap and cuts forecasting error by up to 29% on four real datasets.</div>
    <div class="pub-meta"><b>ICML 2026 (Oral)</b> / <a href="https://arxiv.org/pdf/2603.12664">Paper</a> / <a href="https://github.com/olivia3395/TESS/blob/main/TESS_Poster.pdf">Poster</a> / <a href="https://github.com/olivia3395/olivia3395.github.io/blob/main/_pages/TESS.pdf">Slides</a> / <a href="https://github.com/olivia3395/TESS">Code</a></div>
  </div>
</div>

 
<div class="pub">
  <div class="pub-fig"><img src="images/gtrans_v5.png" alt="GTrans"></div>
  <div class="pub-body">
    <a class="pub-title" href="https://openreview.net/pdf?id=i3sWs5614Y">Transfer Learning on Edge Connecting Probability Estimation Under Graphon Model</a>
    <div class="pub-authors" title="Yuyao Wang, Yu-Hung Cheng, Debarghya Mukherjee, Huimin Cheng"><b>Yuyao Wang</b>, Yu-Hung Cheng, Debarghya Mukherjee, Huimin Cheng</div>
    <div class="pub-desc">Graphon-level transfer without node correspondence: aligns graphs via Gromov–Wasserstein, then transfers edge structure nonparametrically, with residual smoothing that unlocks small and sparse targets.</div>
    <div class="pub-meta"><b>NeurIPS 2025</b> / <a href="https://proceedings.neurips.cc/paper_files/paper/2025/hash/30dee0ddc6c0b4907a9d587d3ce87979-Abstract-Conference.html">Paper</a> / <a href="https://github.com/olivia3395/GTrans/blob/main/neurips_poster.pdf">Poster</a> / <a href="https://github.com/olivia3395/GTrans/blob/main/GTrans.pdf">Slides</a> / <a href="https://github.com/olivia3395/GTRANS">Code</a></div>
  </div>
</div>
 
<div class="pub">
  <div class="pub-fig"><img src="images/phase_v6.png" alt="Phase Transition"></div>
  <div class="pub-body">
    <a class="pub-title" href="https://arxiv.org/abs/2507.00889">Phase Transition in Nonparametric Minimax Rates for Covariate Shifts on Approximate Manifolds</a>
    <div class="pub-authors" title="Yuyao Wang, Nabarun Deb, Debarghya Mukherjee"><b>Yuyao Wang</b>, Nabarun Deb, Debarghya Mukherjee</div>
    <div class="pub-desc">When target covariates lie near, not on, a manifold inside the source, density ratios fail. Minimax rates reveal a sharp phase transition in the distance to the manifold; a local polynomial estimator adapts to unknown smoothness and dimension.</div>
    <div class="pub-meta"><b>Preprint 2025</b> / <a href="https://arxiv.org/abs/2507.00889">Paper</a> / <a href="https://github.com/olivia3395/Covariate-Shifts-on-Approximate-Manifolds/blob/main/manifold_poster.pdf">Poster</a> / <a href="https://github.com/olivia3395/Covariate-Shifts-on-Approximate-Manifolds/blob/main/slides_Manifold.pdf">Slides</a> / <a href="https://github.com/olivia3395/Covariate-Shifts-on-Approximate-Manifolds">Code</a></div>
  </div>
</div>
 


<h2>Co-author</h2>
 
<div class="pub">
  <div class="pub-fig"><img src="images/ssgp_workflow.png" alt="SSGP"></div>
  <div class="pub-body">
    <a class="pub-title" href="https://arxiv.org/abs/2603.01801">What Papers Don't Tell You: Recovering Tacit Knowledge for Automated Paper Reproduction</a>
    <div class="pub-authors" title="Lehui Li, Ruining Wang, Zonglin Yang, Yuyao Wang, Haochen Song, Yaoxin Mao, Tong Zhang, Jiayi Fan, Yitong Zhang, Taozhi Chen, Jieping Ye, Chengqi Zhang, Yongshun Gong">Lehui Li, Ruining Wang, Zonglin Yang, <b>Yuyao Wang</b>, Haochen Song, Yaoxin Mao, …, Yongshun Gong</div>
    <div class="pub-desc">Paper reproduction is bottlenecked by tacit knowledge, not retrieval. A graph-based agent recovers it from citation neighbors, execution feedback and paper clusters, improving over the strongest baseline by 24.68%.</div>
    <div class="pub-meta"><b>Preprint 2026</b> / <a href="https://arxiv.org/abs/2603.01801">Paper</a></div>
  </div>
</div>
 
<div class="pub">
  <div class="pub-fig"><img src="images/netpaging_v3.png?v=1" alt="Net-Paging"></div>
  <div class="pub-body">
    <a class="pub-title" href="https://www.sciencedirect.com/science/article/pii/S305139012600005X">Network Perturbation Aggregation for Graphon Estimation</a>
    <div class="pub-authors" title="Da Wang, Jun S. Liu, Yongkai Chen, Yuyao Wang, Huimin Cheng">Da Wang, Jun S. Liu, Yongkai Chen, <b>Yuyao Wang</b>, Huimin Cheng</div>
    <div class="pub-desc">Generates graphon-preserving networks from a single observed graph and aggregates them to cut estimation variance, with a closed-form bias correction and guarantees that the base estimator's convergence is preserved.</div>
    <div class="pub-meta"><b>SLADS 2026</b> / <a href="https://www.sciencedirect.com/science/article/pii/S305139012600005X">Paper</a> / <a href="https://github.com/wd5457/gmixup">Code</a></div>
  </div>
</div>
 
<div class="pub">
  <div class="pub-fig"><img src="images/mkdnet.png" alt="MKDNet"></div>
  <div class="pub-body">
    <a class="pub-title" href="https://ieeexplore.ieee.org/abstract/document/11133483">Cross-Domain Hyperspectral Image Classification via Mamba-CNN and Knowledge Distillation</a>
    <div class="pub-authors" title="Aoyan Du, Guixin Zhao, Mengxin Cao, Yuyao Wang, Aimei Dong, Guohua Lv, Yongbiao Gao, Dongqing Li, Xiangjun Dong">Aoyan Du, Guixin Zhao, Mengxin Cao, <b>Yuyao Wang</b>, Aimei Dong, Guohua Lv, Yongbiao Gao, Dongqing Li, Xiangjun Dong</div>
    <div class="pub-desc">Pairs a Mamba global spectral encoder with CNN local features, then transfers across domains through teacher–student distillation and OT-guided graph consistency under severe spectral mismatch.</div>
    <div class="pub-meta"><b>IEEE TGRS 2025</b> / <a href="https://ieeexplore.ieee.org/abstract/document/11133483">Paper</a> / <a href="/_pages/IEEE%20TRGS%202025.pdf">Slides</a></div>
  </div>
</div>

<!-- <div class="pub">
  <div class="pub-fig"><img src="images/mcsanet_workflow.png" alt="MCSANet"></div>
  <div class="pub-body">
    <a class="pub-title" href="https://ieeexplore.ieee.org/abstract/document/11343384/">Multi-Scale Based Cross-Modal Semantic Alignment Network for Radiology Report Generation</a>
    <div class="pub-desc">Aligns radiology images and reports across scales via sparse local attention at multiple dilation rates, coupled with a gated shared-memory alignment module and a multi-label contrastive objective.</div>
    <div class="pub-meta"><b>IEEE SMC 2025</b> / <a href="https://ieeexplore.ieee.org/abstract/document/11343384/">Paper</a></div>
  </div>
</div> -->



<!--

<table>
<tr>
<td width="50%" valign="top">
<b>LLM Alignment &amp; Evaluation</b><br>
<a href="https://github.com/olivia3395/llm-projects/tree/main/AlignDPO"><img src="https://img.shields.io/badge/AlignDPO-D97757?style=flat-square&logo=huggingface&logoColor=F0EEE6" alt="AlignDPO"></a>
<a href="https://github.com/olivia3395/llm-projects/tree/main/RAGAudit"><img src="https://img.shields.io/badge/RAGAudit-D97757?style=flat-square&logo=huggingface&logoColor=F0EEE6" alt="RAGAudit"></a><br>
<sub>DPO · IPO · KTO · QLoRA — NLI · SelfCheckGPT · semantic entropy</sub>
</td>
<td width="50%" valign="top">
<b>Retrieval &amp; Inference</b><br>
<a href="https://github.com/olivia3395/llm-projects/tree/main/GraphRAG"><img src="https://img.shields.io/badge/GraphRAG-D97757?style=flat-square&logo=python&logoColor=F0EEE6" alt="GraphRAG"></a>
<a href="https://github.com/olivia3395/llm-projects/tree/main/Adaptive-RAG"><img src="https://img.shields.io/badge/Adaptive_RAG-D97757?style=flat-square&logo=fastapi&logoColor=F0EEE6" alt="Adaptive RAG"></a>
<a href="https://github.com/olivia3395/llm-projects/tree/main/DraftVerify"><img src="https://img.shields.io/badge/DraftVerify-D97757?style=flat-square&logo=pytorch&logoColor=F0EEE6" alt="DraftVerify"></a>
<a href="https://github.com/olivia3395/llm-projects/tree/main/HQQ-Quantization"><img src="https://img.shields.io/badge/HQQ-D97757?style=flat-square&logo=pytorch&logoColor=F0EEE6" alt="HQQ"></a><br>
<sub>entity graph + CLIP · query routing — speculative decoding · 1-bit quantization</sub>
</td>
</tr>
<tr>
<td valign="top">
<b>Causal Inference &amp; Experimentation</b><br>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/CausalLens"><img src="https://img.shields.io/badge/CausalLens-D97757?style=flat-square&logo=streamlit&logoColor=F0EEE6" alt="CausalLens"></a>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/Congestion-Pricing"><img src="https://img.shields.io/badge/Congestion_Pricing-D97757?style=flat-square&logo=python&logoColor=F0EEE6" alt="Congestion Pricing"></a>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/AB-Testing"><img src="https://img.shields.io/badge/A%2FB_Testing-D97757?style=flat-square&logo=python&logoColor=F0EEE6" alt="A/B Testing"></a><br>
<sub>DoWhy · Double ML · Causal Forest — CS-DiD · Synthetic DiD · 12M+ NYC TLC</sub>
</td>
<td valign="top">
<b>NLP</b><br>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/nlp/Financial-Sentiment"><img src="https://img.shields.io/badge/Financial_Sentiment-D97757?style=flat-square&logo=huggingface&logoColor=F0EEE6" alt="Financial Sentiment"></a>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/nlp/Spam-Detection"><img src="https://img.shields.io/badge/Spam_Detection-D97757?style=flat-square&logo=scikitlearn&logoColor=F0EEE6" alt="Spam Detection"></a><br>
<sub>DistilBERT fine-tuning · TF-IDF · Naive Bayes</sub>
</td>
</tr>
<tr>
<td valign="top">
<b>Computer Vision</b><br>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/vision/Dog-Breed-Classification"><img src="https://img.shields.io/badge/Dog_Classification-D97757?style=flat-square&logo=keras&logoColor=F0EEE6" alt="Dog Classification"></a>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/vision/Mask-Detection"><img src="https://img.shields.io/badge/Mask_Detection-D97757?style=flat-square&logo=opencv&logoColor=F0EEE6" alt="Mask Detection"></a><br>
<sub>VGG16 · ResNet50 · transfer learning · Grad-CAM</sub>
</td>
<td valign="top">
<b>Statistical Modeling</b><br>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/statistics/Bayesian-Lung-Cancer-Prediction"><img src="https://img.shields.io/badge/Bayesian_Logistic-D97757?style=flat-square&logo=r&logoColor=F0EEE6" alt="Bayesian Logistic"></a>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/apps/Global-Risk-Analysis-USA"><img src="https://img.shields.io/badge/Time_Series-D97757?style=flat-square&logo=plotly&logoColor=F0EEE6" alt="Time Series"></a>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/ml/Credit-Default-Risk"><img src="https://img.shields.io/badge/Credit_Risk-D97757?style=flat-square&logo=python&logoColor=F0EEE6" alt="Credit Risk"></a>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/ml/Customer-Segmentation"><img src="https://img.shields.io/badge/Segmentation-D97757?style=flat-square&logo=scikitlearn&logoColor=F0EEE6" alt="Segmentation"></a>
<a href="https://github.com/olivia3395/Spring2020-Project4-group8"><img src="https://img.shields.io/badge/Recommender-D97757?style=flat-square&logo=apachespark&logoColor=F0EEE6" alt="Recommender"></a>
<a href="https://github.com/olivia3395/data-science-portfolio/tree/main/apps/Airbnb-Shiny-App"><img src="https://img.shields.io/badge/Airbnb_Dashboard-D97757?style=flat-square&logo=rstudioide&logoColor=F0EEE6" alt="Airbnb Dashboard"></a><br>
<sub>RStan · Spike-and-Slab MCMC · SARIMA · XGBoost · R Shiny</sub>
</td>
</tr>
</table>




<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/ALIGN-DB2777?style=flat-square&labelColor=DB2777" alt="ALIGN"> <b><a href="https://github.com/olivia3395/llm-projects/tree/main/AlignDPO">AlignDPO</a></b> <a href="https://github.com/olivia3395/llm-projects/tree/main/AlignDPO"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a> <a href="https://github.com/olivia3395/llm-projects/tree/main/AlignDPO"><img src="https://img.shields.io/badge/PDF-DC2626?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="PDF"></a><br>
      <sub><b>DPO · IPO · KTO</b> · QLoRA · Mistral-7B · HH-RLHF</sub>
    </td>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/RAG-7C3AED?style=flat-square&labelColor=7C3AED" alt="RAG"> <b><a href="https://github.com/olivia3395/llm-projects/tree/main/RAGAudit">RAGAudit: Hallucination Detection</a></b> <a href="https://github.com/olivia3395/llm-projects/tree/main/RAGAudit"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a> <a href="https://github.com/olivia3395/llm-projects/tree/main/RAGAudit"><img src="https://img.shields.io/badge/PDF-DC2626?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="PDF"></a><br>
      <sub>BM25+FAISS · <b>NLI · SelfCheckGPT · sem. entropy</b> · Mistral-7B</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="https://img.shields.io/badge/CAUSAL-0369A1?style=flat-square&labelColor=0369A1" alt="CAUSAL"> <b><a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/Congestion-Pricing">Congestion Pricing Analyzer</a></b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/Congestion-Pricing"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/Congestion-Pricing"><img src="https://img.shields.io/badge/PDF-DC2626?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="PDF"></a><br>
      <sub><b>TWFE · CS-DiD · Synth DiD · Double ML</b> · <b>12M+ NYC TLC</b></sub>
    </td>
    <td valign="top">
      <img src="https://img.shields.io/badge/AGENT-0D9488?style=flat-square&labelColor=0D9488" alt="AGENT"> <b><a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/CausalLens">CausalLens: LLM-Augmented Causal Pipeline</a></b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/CausalLens"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>DoWhy · <b>Double ML · Causal Forest</b> · Claude API · Streamlit</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="https://img.shields.io/badge/RAG-7C3AED?style=flat-square&labelColor=7C3AED" alt="RAG"> <b><a href="https://github.com/olivia3395/llm-projects/tree/main/GraphRAG">GraphRAG: Multimodal RAG</a></b> <a href="https://github.com/olivia3395/llm-projects/tree/main/GraphRAG"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>dense + <b>entity graph</b> + CLIP · FastAPI · ChromaDB</sub>
    </td>
    <td valign="top">
      <img src="https://img.shields.io/badge/RAG-7C3AED?style=flat-square&labelColor=7C3AED" alt="RAG"> <b><a href="https://github.com/olivia3395/llm-projects/tree/main/Adaptive-RAG">Adaptive RAG</a></b> <a href="https://github.com/olivia3395/llm-projects/tree/main/Adaptive-RAG"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub><b>query routing</b> · iterative retrieval · self-check · FastAPI</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="https://img.shields.io/badge/CORE-EA580C?style=flat-square&labelColor=EA580C" alt="CORE"> <b><a href="https://github.com/olivia3395/llm-projects/tree/main/DraftVerify">DraftVerify: Speculative Decoding</a></b> <a href="https://github.com/olivia3395/llm-projects/tree/main/DraftVerify"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub><b>draft + verifier</b> · latency · throughput · acceptance</sub>
    </td>
    <td valign="top">
      <img src="https://img.shields.io/badge/CORE-EA580C?style=flat-square&labelColor=EA580C" alt="CORE"> <b><a href="https://github.com/olivia3395/llm-projects/tree/main/HQQ-Quantization">HQQ: 1-bit Quantization</a></b> <a href="https://github.com/olivia3395/llm-projects/tree/main/HQQ-Quantization"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>1–8 bit · proximal opt · <b>W1G64: 12.7× · &gt;4× speedup</b></sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="https://img.shields.io/badge/CAUSAL-0369A1?style=flat-square&labelColor=0369A1" alt="CAUSAL"> <b><a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/Causal-Promotion-Optimization">Causal Promotion Optimization</a></b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/Causal-Promotion-Optimization"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/Causal-Promotion-Optimization"><img src="https://img.shields.io/badge/PDF-DC2626?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="PDF"></a><br>
      <sub><b>AIPW</b> · LightGBM · <b>DRLearner CATE</b> · OR-Tools · FastAPI</sub>
    </td>
    <td valign="top">
      <img src="https://img.shields.io/badge/ML-16A34A?style=flat-square&labelColor=16A34A" alt="ML"> <b><a href="https://github.com/olivia3395/data-science-portfolio/tree/main/forecasting/Retail-Demand-Forecasting">Demand Forecasting</a></b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/forecasting/Retail-Demand-Forecasting"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/forecasting/Retail-Demand-Forecasting"><img src="https://img.shields.io/badge/PDF-DC2626?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="PDF"></a><br>
      <sub>Seasonal Naive · LightGBM · <b>TFT</b> · <b>M5</b> · 28-day · store-SKU</sub>
    </td>
  </tr>
</table>

-->


<h1 id="-industry-experience"><img class="sec-ico" src="/images/icons/industry.svg?v=2" alt="">Industry Experience</h1>

<div class="intern">
  <img class="intern-logo" src="images/amazon_logo.svg" alt="Amazon">
  <div class="intern-body">
    <div class="intern-head"><b>Applied Scientist Intern</b> · Amazon <span class="intern-date">Summer 2026</span></div>
    <ul class="intern-list">
      <li><b>Label-free detection as calibrated forecasting:</b> an ensemble of time-series and tabular foundation models flags prediction-interval breaches as anomalies, with no labeled attacks needed.</li>
      <li><b>Identifier-free attribution:</b> structural request fingerprints, compressed into similarity sketches, cluster traffic at scale even as IPs rotate, exposing coordinated campaigns that stay under rate-based thresholds.</li>
      <li><b>Human-in-the-loop LLM agent:</b> a tool-calling agent runs the analysis from natural-language queries and proposes evidence-backed actions, gated by backtests and human approval.</li>
    </ul>
  </div>
</div>

<div class="intern">
  <img class="intern-logo" src="images/plymouth_logo.png" alt="Plymouth Rock Assurance">
  <div class="intern-body">
    <div class="intern-head"><b>Data Scientist Intern</b> · Plymouth Rock Insurance <span class="intern-date">Summer 2025</span></div>
    <ul class="intern-list">
      <li><b>Multimodal LLM features:</b> a vision-language model turns street-level imagery into structured property-condition features, with confidence gating and audit-sample QA, and they became among the model's strongest predictors.</li>
      <li><b>Loss-cost modeling:</b> a gradient-boosted Tweedie model fuses LLM, satellite and geospatial features with empirical-Bayes smoothing, improving Gini over the production model.</li>
      <li><b>Production MLOps:</b> SHAP-based feature compression (about 10× fewer features, about 5× lower latency), scheduled retraining with drift monitoring, and model explanations for rate filings.</li>
    </ul>
  </div>
</div>


<h1 id="-ai-benchmarks"><img class="sec-ico" src="/images/icons/benchmarks.svg?v=3" alt="">AI Benchmarks</h1>

<div class="intern">
  <img class="intern-logo" src="images/sle_logo.svg" alt="Science's Last Exam">
  <div class="intern-body">
    <div class="intern-head"><b>Task Designer</b> · <a href="https://sciences-last-exam.org">Science's Last Exam</a> <span class="intern-date">2026</span></div>
    <p style="font-size:0.83rem;color:#7A7266;margin:0 0 0.35em;">A benchmark that evaluates frontier AI agents (GPT, Claude, Gemini, DeepSeek, Qwen and others) on open research problems across the sciences. The leading agent scores 42.6 out of 100 (November 2026).</p>
    <div class="sle-row" style="display:flex;gap:14px;align-items:stretch;margin-top:0.3em;">
      <a href="https://sciences-last-exam.org/submit?view=example" style="border-bottom:none;flex:0 0 34%;"><img src="images/sle_worked_example_hd.jpg" alt="SLE worked-example page presenting my POT task" style="width:100%;border:1px solid #EFEBE3;border-radius:8px;"></a>
    <ul class="intern-list" style="margin-top:0;margin-bottom:0;display:flex;flex-direction:column;justify-content:space-between;">
      <li><b>Official worked example</b> (<a href="https://sciences-last-exam.org/submit?view=example">view on SLE&nbsp;↗</a>)<b>:</b> <i>optimality certification for entropic partial optimal transport (POT).</i> A feasibility-preserving defect passes all 471 unit tests and is detectable only through convex duality; an independent dual solver matches the reference to 5×10<sup>−9</sup>.</li>
      <li><b>Accepted</b> (<a href="https://sciences-last-exam.org/tasks?task=framediff-repair-igso3-diffusion-time-convention">view on SLE&nbsp;↗</a>)<b>:</b> <i>diffusion-time conventions for score-based generative modeling on SO(3) (FrameDiff).</i> A self-consistent but mistimed IGSO(3) parameterization passes every internal check; only simulating Brownian motion on SO(3) exposes it. Released in the public benchmark.</li>
      <li><b>Accepted:</b> <i>end-to-end catalyst scale-up from a lab reactor.</i> The agent designs its own experiments to separate pore diffusion, sintering and a throughput-driven feed poison; none of the three frontier models evaluated met the scoring criteria.</li>
      <li><b>Evaluation design:</b> independent ground truth, affected checks paired with controls, and graders stress-tested against plausible but incorrect repairs, so that scores reflect scientific reasoning.</li>
    </ul>
    </div>
  </div>
</div>


<style>
.oss-sum { font-size:0.83rem; color:#7A7266; margin:0 0 0.45em; }
.oss-sum b { color:#2A2724; font-weight:600; }
.oss-leg { font-size:0.72rem; color:#9A9184; margin:0 0 0.5em; display:flex; gap:1em; flex-wrap:wrap; }
.oss-leg i { width:7px; height:7px; border-radius:50%; display:inline-block; margin-right:0.35em; vertical-align:0.05em; }
.oss-grid { display:grid; grid-template-columns:repeat(7,minmax(0,1fr)); gap:6px; }
.oss-tile { position:relative; display:flex; flex-direction:column; align-items:center; text-align:center; border:1px solid #EFEBE3; border-bottom:2px solid var(--acc); border-radius:8px; background:#FFFDF9; padding:0.5rem 0.35rem 0.4rem; transition:transform .15s, box-shadow .15s; }
.oss-tile:hover { transform:translateY(-1px); box-shadow:0 3px 10px rgba(42,39,36,.08); }
.oss-logo { width:28px; height:28px; border-radius:7px; object-fit:cover; border:1px solid #EFEBE3; }
.page__content a.oss-name { font-family:'Newsreader',Georgia,serif; font-weight:600; font-size:0.76rem; line-height:1.15; margin-top:0.3rem; max-width:100%; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; color:#2A2724; border-bottom:none; }
.oss-star { font-size:0.62rem; color:#B07A10; font-weight:600; font-variant-numeric:tabular-nums; margin-top:0.05rem; }
.page__content p.oss-d { font-size:0.64rem; line-height:1.32; color:#6B6459; margin:0.3rem 0 0.25rem; text-align:center; hyphens:manual; flex:1; }
.oss-pr { font-size:0.62rem; font-variant-numeric:tabular-nums; }
.oss-pr a { border-bottom:none !important; }
.oss-tip { display:none; position:absolute; z-index:5; left:50%; top:calc(100% + 6px); transform:translateX(-50%); width:210px; background:#2A2724; color:#FFFDF9; font-size:0.7rem; line-height:1.4; text-align:left; padding:0.45rem 0.55rem; border-radius:7px; box-shadow:0 4px 14px rgba(0,0,0,.15); }
.oss-tip b { color:#FFD66B; font-weight:600; }
.oss-tile:hover .oss-tip { display:block; }
@media (max-width:900px){ .oss-grid{grid-template-columns:repeat(5,minmax(0,1fr));} }
@media (max-width:640px){ .oss-grid{grid-template-columns:repeat(3,minmax(0,1fr));} }
</style>
<h1 id="-open-source"><img class="sec-ico" src="/images/icons/opensource.svg?v=2" alt="">Open Source Contributions</h1>
<p class="oss-sum"><b>Contributor to 35 open-source libraries</b>, including projects from Hugging Face, Microsoft, Amazon, Meta, Uber, and ModelScope, with 42 merged pull requests, spanning statistical software, graph analytics, forecasting, reinforcement learning, computer vision, and LLM evaluation (★ = GitHub stars).</p>
<div class="oss-leg"><span><i style="background:#1B6B7A"></i>Statistics, optimization &amp; scientific computing</span><span><i style="background:#7A4FB0"></i>LLM &amp; multimodal evaluation</span><span><i style="background:#B07A10"></i>Forecasting, RL &amp; ML systems</span></div><div class="oss-grid">
<div class="oss-tile" style="--acc:#B07A10"><img class="oss-logo" src="/images/oss/huggingface.png" alt=""><a class="oss-name" href="https://github.com/huggingface/pytorch-image-models">timm</a><span class="oss-star">★ 37.4k</span><p class="oss-d">NaFlex crops upsampled images 4×</p><span class="oss-pr"><a href="https://github.com/huggingface/pytorch-image-models/pull/2933">#2933</a></span><span class="oss-tip"><b>Vision models · Hugging Face</b><br>NaFlex crops ignored <code>max_ratio</code> and upsampled 96-px images 4×.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/recommenders-team.png" alt=""><a class="oss-name" href="https://github.com/recommenders-team/recommenders">Recommenders</a><span class="oss-star">★ 22k</span><p class="oss-d">SAR scored 0.75, not 1.0</p><span class="oss-pr"><a href="https://github.com/recommenders-team/recommenders/pull/2497">#2497</a></span><span class="oss-tip"><b>Recommender systems · Microsoft</b><br>SAR time-decay normalization double-counted repeated events, so a perfect match scored 0.75 instead of 1.0.</span></div>
<div class="oss-tile" style="--acc:#7A4FB0"><img class="oss-logo" src="/images/oss/modelscope.png" alt=""><a class="oss-name" href="https://github.com/modelscope/ms-swift">ms-swift</a><span class="oss-star">★ 16.3k</span><p class="oss-d">Phantom ±0.7 GDPO advantages</p><span class="oss-pr"><a href="https://github.com/modelscope/ms-swift/pull/10764">#10764</a></span><span class="oss-tip"><b>LLM post-training</b><br>Phantom ±0.7 GDPO advantages from float32 noise.</span></div>
<div class="oss-tile" style="--acc:#B07A10"><img class="oss-logo" src="/images/oss/x_gradcam.png" alt=""><a class="oss-name" href="https://github.com/jacobgil/pytorch-grad-cam">pytorch-grad-cam</a><span class="oss-star">★ 13k</span><p class="oss-d">ROAD removed 100% of pixels</p><span class="oss-pr"><a href="https://github.com/jacobgil/pytorch-grad-cam/pull/625">#625</a></span><span class="oss-tip"><b>Explainable AI</b><br>ROAD scores removed 100% of pixels instead of the requested fraction.</span></div>
<div class="oss-tile" style="--acc:#B07A10"><img class="oss-logo" src="/images/oss/x_kobold.png" alt=""><a class="oss-name" href="https://github.com/LostRuins/koboldcpp">KoboldCpp</a><span class="oss-star">★ 12.5k</span><p class="oss-d">Mirostat state never reset</p><span class="oss-pr"><a href="https://github.com/LostRuins/koboldcpp/pull/2723">#2723</a>, <a href="https://github.com/LostRuins/koboldcpp/pull/2724">#2724</a></span><span class="oss-tip"><b>Local LLM inference</b><br>Mirostat state never reset per generation; tail-free sampling dropped its cutoff token.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/x_statsmodels.png" alt=""><a class="oss-name" href="https://github.com/statsmodels/statsmodels">statsmodels</a><span class="oss-star">★ 11.8k</span><p class="oss-d">R-validated tests for odds-ratio intervals</p><span class="oss-pr"><a href="https://github.com/statsmodels/statsmodels/pull/11783">#11783</a></span><span class="oss-tip"><b>Statistical modeling</b><br>R-validated tests (to 10<sup>−6</sup>) for odds-ratio score intervals on sparse tables.</span></div>
<div class="oss-tile" style="--acc:#B07A10"><img class="oss-logo" src="/images/oss/thu-ml.png" alt=""><a class="oss-name" href="https://github.com/thu-ml/tianshou">Tianshou</a><span class="oss-star">★ 11.1k</span><p class="oss-d">BDQ priorities cancelled out</p><span class="oss-pr"><a href="https://github.com/thu-ml/tianshou/pull/1361">#1361</a></span><span class="oss-tip"><b>Reinforcement learning</b><br>BDQ priorities summed signed TD errors, so opposite-sign branches were never replayed.</span></div>
<div class="oss-tile" style="--acc:#B07A10"><img class="oss-logo" src="/images/oss/unit8co.png" alt=""><a class="oss-name" href="https://github.com/unit8co/darts">Darts</a><span class="oss-star">★ 9.6k</span><p class="oss-d">ARIMA constraints now configurable</p><span class="oss-pr"><a href="https://github.com/unit8co/darts/pull/3439">#3439</a></span><span class="oss-tip"><b>Time-series forecasting</b><br>ARIMA now exposes the stationarity and invertibility constraints of the underlying model.</span></div>
<div class="oss-tile" style="--acc:#B07A10"><img class="oss-logo" src="/images/oss/blue-yonder.png" alt=""><a class="oss-name" href="https://github.com/blue-yonder/tsfresh">tsfresh</a><span class="oss-star">★ 9.5k</span><p class="oss-d">Sample entropy biased upward</p><span class="oss-pr"><a href="https://github.com/blue-yonder/tsfresh/pull/1153">#1153</a></span><span class="oss-tip"><b>Time-series features</b><br>Sample entropy counted matches over different template sets and was biased upward on short series; aligned with Richman–Moorman.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/x_bayesopt.png" alt=""><a class="oss-name" href="https://github.com/bayesian-optimization/BayesianOptimization">BayesOpt</a><span class="oss-star">★ 8.7k</span><p class="oss-d">Constant Liar crashes on categorical inputs</p><span class="oss-pr"><a href="https://github.com/bayesian-optimization/BayesianOptimization/pull/635">#635</a></span><span class="oss-tip"><b>Bayesian optimization</b><br>Constant Liar crashed on categorical parameters and reused stale integer lies.</span></div>
<div class="oss-tile" style="--acc:#B07A10"><img class="oss-logo" src="/images/oss/amazon-science.png" alt=""><a class="oss-name" href="https://github.com/amazon-science/chronos-forecasting">Chronos</a><span class="oss-star">★ 6.5k</span><p class="oss-d">Downward-biased forecast quantiles</p><span class="oss-pr"><a href="https://github.com/amazon-science/chronos-forecasting/pull/563">#563</a></span><span class="oss-tip"><b>Forecasting foundation model · Amazon</b><br>Long-horizon forecast quantiles were biased downward by half a grid step.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/cvxpy.png" alt=""><a class="oss-name" href="https://github.com/cvxpy/cvxpy">CVXPY</a><span class="oss-star">★ 6.4k</span><p class="oss-d">Zero gradients for 1/<i>x</i> division</p><span class="oss-pr"><a href="https://github.com/cvxpy/cvxpy/pull/3737">#3737</a></span><span class="oss-tip"><b>Convex optimization</b><br>Division gradients (zero for 1/<i>x</i>) broke linearization in sequential convex programming.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/uber.png" alt=""><a class="oss-name" href="https://github.com/uber/causalml">CausalML</a><span class="oss-star">★ 6.1k</span><p class="oss-d">DR-learner CI coverage 81% → 93%</p><span class="oss-pr"><a href="https://github.com/uber/causalml/pull/1110">#1110</a></span><span class="oss-tip"><b>Causal ML · Uber</b><br>DR-learner ATE standard errors were too small; 95% CI coverage 81% → 93%.</span></div>
<div class="oss-tile" style="--acc:#7A4FB0"><img class="oss-logo" src="/images/oss/x_mlxvlm.png" alt=""><a class="oss-name" href="https://github.com/Neywa-Labs/mlx-vlm">MLX-VLM</a><span class="oss-star">★ 6.0k</span><p class="oss-d">Perfect model scored as low as 90%</p><span class="oss-pr"><a href="https://github.com/Neywa-Labs/mlx-vlm/pull/2953">#2953</a>, <a href="https://github.com/Neywa-Labs/mlx-vlm/pull/2954">#2954</a></span><span class="oss-tip"><b>VLMs on Apple silicon</b><br>OCRBench and MMMU scorers gave a perfect model as little as 90%.</span></div>
<div class="oss-tile" style="--acc:#7A4FB0"><img class="oss-logo" src="/images/oss/EvolvingLMMs-Lab.png" alt=""><a class="oss-name" href="https://github.com/EvolvingLMMs-Lab/lmms-eval">LMMs-Eval</a><span class="oss-star">★ 4.5k</span><p class="oss-d">Standard errors understated 100×</p><span class="oss-pr"><a href="https://github.com/EvolvingLMMs-Lab/lmms-eval/pull/1830">#1830</a>, <a href="https://github.com/EvolvingLMMs-Lab/lmms-eval/pull/1831">#1831</a></span><span class="oss-tip"><b>Multimodal evaluation</b><br>Standard errors understated 100×; OCRBench v2 aligned with official scoring.</span></div>
<div class="oss-tile" style="--acc:#B07A10"><img class="oss-logo" src="/images/oss/Nixtla.png" alt=""><a class="oss-name" href="https://github.com/Nixtla/neuralforecast">NeuralForecast</a><span class="oss-star">★ 4.3k</span><p class="oss-d">Paper-faithful N-HiTS/N-BEATS blocks</p><span class="oss-pr"><a href="https://github.com/Nixtla/neuralforecast/pull/1815">#1815</a></span><span class="oss-tip"><b>Neural forecasting · Nixtla</b><br>Restored the papers’ block MLP in N-HiTS/N-BEATS, adopted as the default.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/x_nevergrad.png" alt=""><a class="oss-name" href="https://github.com/facebookresearch/nevergrad">Nevergrad</a><span class="oss-star">★ 4.2k</span><p class="oss-d">Hypervolumes went negative</p><span class="oss-pr"><a href="https://github.com/facebookresearch/nevergrad/pull/1746">#1746</a></span><span class="oss-tip"><b>Black-box optimization · Meta</b><br>Hypervolumes came out wrong, even negative, for points outside the reference box.</span></div>
<div class="oss-tile" style="--acc:#7A4FB0"><img class="oss-logo" src="/images/oss/modelscope.png" alt=""><a class="oss-name" href="https://github.com/modelscope/evalscope">EvalScope</a><span class="oss-star">★ 3.8k</span><p class="oss-d">Recall 1.0, not 0.2, with no verdict</p><span class="oss-pr"><a href="https://github.com/modelscope/evalscope/pull/2397">#2397</a></span><span class="oss-tip"><b>LLM evaluation</b><br>Yes/no scoring reported recall 1.0, not 0.2, for replies with no verdict.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/x_rtb.png" alt=""><a class="oss-name" href="https://github.com/petercorke/robotics-toolbox-python">Robotics Toolbox</a><span class="oss-star">★ 3.6k</span><p class="oss-d">Trajectories ignored a non-zero start time</p><span class="oss-pr"><a href="https://github.com/petercorke/robotics-toolbox-python/pull/1035">#1035</a></span><span class="oss-tip"><b>Robotics</b><br>Joint trajectories ignored a non-zero start time and began off the start pose.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/x_datasketch.png" alt=""><a class="oss-name" href="https://github.com/ekzhu/datasketch">datasketch</a><span class="oss-star">★ 3.0k</span><p class="oss-d">LSH Ensemble: up to 11× false positives</p><span class="oss-pr"><a href="https://github.com/ekzhu/datasketch/pull/357">#357</a></span><span class="oss-tip"><b>MinHash LSH</b><br>LSH Ensemble partitions had up to 11× the optimal expected false positives.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/x_ax.png" alt=""><a class="oss-name" href="https://github.com/facebook/Ax">Ax</a><span class="oss-star">★ 2.9k</span><p class="oss-d">Infeasible arm weighted 0.23, not 0</p><span class="oss-pr"><a href="https://github.com/facebook/Ax/commit/04ec24d9707f65ed4f980d230838031b97c62d1f">#5343</a>, <a href="https://github.com/facebook/Ax/commit/3fc07ab62d6b61dfaa1e7078b306f60c550420ba">#5344</a></span><span class="oss-tip"><b>Adaptive experimentation · Meta</b><br>An infeasible arm got Thompson weight 0.23, not 0; EB-ashr ranking fixed.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/pyro-ppl.png" alt=""><a class="oss-name" href="https://github.com/pyro-ppl/numpyro">NumPyro</a><span class="oss-star">★ 2.8k</span><p class="oss-d">Negative ESS (−69k) on antithetic chains</p><span class="oss-pr"><a href="https://github.com/pyro-ppl/numpyro/pull/2471">#2471</a></span><span class="oss-tip"><b>Probabilistic programming</b><br>MCMC effective sample sizes went negative (−69k) on antithetic chains; now follows Stan.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/scikit-learn-contrib.png" alt=""><a class="oss-name" href="https://github.com/scikit-learn-contrib/category_encoders">category_encoders</a><span class="oss-star">★ 2.5k</span><p class="oss-d">James–Stein fix: 3× lower MSE</p><span class="oss-pr"><a href="https://github.com/scikit-learn-contrib/category_encoders/pull/603">#603</a></span><span class="oss-tip"><b>Categorical encoding</b><br>James–Stein shrinkage double-counted sampling noise; about 3× lower MSE.</span></div>
<div class="oss-tile" style="--acc:#7A4FB0"><img class="oss-logo" src="/images/oss/castorini.png" alt=""><a class="oss-name" href="https://github.com/castorini/pyserini">Pyserini</a><span class="oss-star">★ 2.3k</span><p class="oss-d">Reranked order lost in written runs</p><span class="oss-pr"><a href="https://github.com/castorini/pyserini/pull/2878">#2878</a></span><span class="oss-tip"><b>Retrieval for RAG</b><br>Classifier reranking lost its new order in written runs and rank fusion.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/x_psychopy.png" alt=""><a class="oss-name" href="https://github.com/psychopy/psychopy">PsychoPy</a><span class="oss-star">★ 2.1k</span><p class="oss-d">Gamma offset fit with 1/γ, not γ</p><span class="oss-pr"><a href="https://github.com/psychopy/psychopy/pull/7969">#7969</a></span><span class="oss-tip"><b>Experimental psychology</b><br>Gamma calibration inferred the luminance offset with 1/γ instead of γ.</span></div>
<div class="oss-tile" style="--acc:#B07A10"><img class="oss-logo" src="/images/oss/mlco2.png" alt=""><a class="oss-name" href="https://github.com/mlco2/codecarbon">CodeCarbon</a><span class="oss-star">★ 2.0k</span><p class="oss-d">Raspberry Pi power reported as 0 W</p><span class="oss-pr"><a href="https://github.com/mlco2/codecarbon/pull/1505">#1505</a></span><span class="oss-tip"><b>ML carbon tracking</b><br>Raspberry Pi CPU and RAM power reported as 0 W while energy accrued.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/sunlabuiuc.png" alt=""><a class="oss-name" href="https://github.com/sunlabuiuc/PyHealth">PyHealth</a><span class="oss-star">★ 1.7k</span><p class="oss-d">Survival metrics mishandled ties</p><span class="oss-pr"><a href="https://github.com/sunlabuiuc/PyHealth/pull/1859">#1859</a>, <a href="https://github.com/sunlabuiuc/PyHealth/pull/1860">#1860</a></span><span class="oss-tip"><b>Healthcare ML · UIUC</b><br>Survival metrics mishandled event–censoring ties.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/pycm.png" alt=""><a class="oss-name" href="https://github.com/sepandhaghighi/pycm">PyCM</a><span class="oss-star">★ 1.5k</span><p class="oss-d">Weighted α matched irrCAC</p><span class="oss-pr"><a href="https://github.com/sepandhaghighi/pycm/pull/695">#695</a></span><span class="oss-tip"><b>Classification metrics</b><br>Weighted Krippendorff's alpha used the wrong chance agreement; now matches irrCAC.</span></div>
<div class="oss-tile" style="--acc:#B07A10"><img class="oss-logo" src="/images/oss/x_samplefactory.png" alt=""><a class="oss-name" href="https://github.com/alex-petrenko/sample-factory">Sample Factory</a><span class="oss-star">★ 1.0k</span><p class="oss-d">PPO ratios 0.22 under action masks</p><span class="oss-pr"><a href="https://github.com/alex-petrenko/sample-factory/pull/342">#342</a></span><span class="oss-tip"><b>High-throughput RL</b><br>The learner ignored action masks, so PPO ratios fell to 0.22 at unchanged weights.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/x_networkit.png" alt=""><a class="oss-name" href="https://github.com/networkit/networkit">NetworKit</a><span class="oss-star">★ 0.9k</span><p class="oss-d">ROC AUC changed under node relabeling</p><span class="oss-pr"><a href="https://github.com/networkit/networkit/pull/1720">#1720</a></span><span class="oss-tip"><b>Graph analytics</b><br>Link-prediction ROC AUC shifted by up to 0.1 under node relabeling.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/x_cbandits.png" alt=""><a class="oss-name" href="https://github.com/david-cortes/contextualbandits">contextualbandits</a><span class="oss-star">★ 0.8k</span><p class="oss-d">LinTS regret 8040 → 142</p><span class="oss-pr"><a href="https://github.com/david-cortes/contextualbandits/pull/85">#85</a>, <a href="https://github.com/david-cortes/contextualbandits/pull/86">#86</a>, <a href="https://github.com/david-cortes/contextualbandits/pull/88">#88</a></span><span class="oss-tip"><b>Contextual bandits</b><br>LinTS posterior covariance (regret 8040 → 142) and ridge/intercept fixes.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/x_grakel.png" alt=""><a class="oss-name" href="https://github.com/ysig/GraKeL">GraKeL</a><span class="oss-star">★ 0.6k</span><p class="oss-d">Random-walk kernels crashed</p><span class="oss-pr"><a href="https://github.com/ysig/GraKeL/pull/140">#140</a></span><span class="oss-tip"><b>Graph kernels</b><br>Random-walk kernels crashed for exponential and <i>p</i>-step weights.</span></div>
<div class="oss-tile" style="--acc:#7A4FB0"><img class="oss-logo" src="/images/oss/locuslab.png" alt=""><a class="oss-name" href="https://github.com/locuslab/open-unlearning">OpenUnlearning</a><span class="oss-star">★ 0.6k</span><p class="oss-d">Unextracted answers scored up to 1.0</p><span class="oss-pr"><a href="https://github.com/locuslab/open-unlearning/pull/218">#218</a></span><span class="oss-tip"><b>Unlearning evaluation · CMU</b><br>Extraction strength scored unextracted answers up to 1.0 instead of 0.</span></div>
<div class="oss-tile" style="--acc:#1B6B7A"><img class="oss-logo" src="/images/oss/frazane.png" alt=""><a class="oss-name" href="https://github.com/frazane/scoringrules">scoringrules</a><span class="oss-star">★ 0.1k</span><p class="oss-d">Hypergeometric CRPS returned 0</p><span class="oss-pr"><a href="https://github.com/frazane/scoringrules/pull/189">#189</a></span><span class="oss-tip"><b>Probabilistic forecast evaluation · MeteoSwiss</b><br>The hypergeometric CRPS summed over only part of the support and returned 0 for valid forecasts.</span></div>
<div class="oss-tile" style="--acc:#B07A10"><img class="oss-logo" src="/images/oss/x_utilsforecast.png" alt=""><a class="oss-name" href="https://github.com/Nixtla/utilsforecast">utilsforecast</a><span class="oss-star">★ 0.1k</span><p class="oss-d">1.5× faster shared preprocessing</p><span class="oss-pr"><a href="https://github.com/Nixtla/utilsforecast/pull/384">#384</a></span><span class="oss-tip"><b>Forecasting preprocessing · Nixtla</b><br>1.5× faster preprocessing shared by StatsForecast, MLForecast and NeuralForecast.</span></div>
</div>


<h1 id="-education"><img class="sec-ico" src="/images/icons/education.svg?v=2" alt="">Education</h1>

<b class="inst">Boston University</b> &nbsp;·&nbsp; Ph.D. in Statistics &nbsp;·&nbsp; <i>2021.09 – present</i><br>
<b class="inst">Columbia University</b> &nbsp;·&nbsp; M.A. in Statistics &nbsp;·&nbsp; <i>2019.09 – 2020.05</i><br>
<b class="inst">Shandong University</b> &nbsp;·&nbsp; B.S. in Mathematics (Chinese Academy of Sciences &nbsp;·&nbsp; Jointly Supervised Talent Program) &nbsp;·&nbsp; <i>2015.09 – 2019.06</i>

<!--
- *2021.09 – Now*: Ph.D. in Statistics, Boston University

- *2019.09 – 2020.05*: M.A. in Statistics (Data Science Track), Columbia University

- *2018.05 – 2019.06*: B.S. in Mathematics, Chinese Academy of Sciences
  (Jointly Supervised Talent Program)
  
- *2015.09 – 2019.06*: B.S. in Mathematics, Shandong University
-->


<h1 id="-honors"><img class="sec-ico" src="/images/icons/honors.svg?v=2" alt="">Honors</h1>

<b class="inst">Boston University</b> &nbsp;·&nbsp; Dean's Dissertation Fellowship (2026) · Ralph B. D'Agostino Fellowship (2025) · Outstanding Teaching Award (2025)<br>
<b class="inst">Shandong University</b> &nbsp;·&nbsp; Outstanding Graduate (2019) · First-Class Scholarship (2018) · Outstanding Student Leader (2018)<br>
<b class="inst">National</b> &nbsp;·&nbsp; Hua Loo-Keng Scholarship (2018) · National Gold Award, Internet+ Innovation and Entrepreneurship Competition (2018)



<!--


<b>Boston University</b> &nbsp;·&nbsp; Dean's Dissertation Fellowship (2026) · Ralph B. D'Agostino Fellowship (2025) · Outstanding Teaching Award (2025) 
<b>Shandong University</b> &nbsp;·&nbsp; Outstanding Graduate (2019) · First-Class Scholarship (2018) · Outstanding Student Leader (2018)  
<b>National</b> &nbsp;·&nbsp; Hua Loo-Keng Scholarship (2018) · National Gold Award, Internet+ Innovation & Entrepreneurship Competition (2018)


- *2026*: Dean’s Dissertation Fellowship, Boston University
- *2025*: Student Travel Grant, Boston University  
- *2025*: Ralph B. D’Agostino Endowed Fellowship, Boston University  
- *2025*: Outstanding Teaching Fellow Award, Boston University  

- *2019*: Outstanding Graduate, Shandong University  

- *2018*: Hua Loo-Keng Scholarship, Chinese Academy of Sciences  
- *2018*: National Gold Award, Internet+ Innovation & Entrepreneurship Competition
- *2018*: First-Class Scholarship, Shandong University  
- *2018*: Outstanding Student Leader, Shandong University  

-->




<h1 id="-service--teaching"><img class="sec-ico" src="/images/icons/service.svg?v=2" alt="">Service &amp; Teaching</h1>

<b class="inst">Reviewer (conferences)</b> &nbsp;·&nbsp; NeurIPS, ICML, ICLR, CVPR, AAAI, IJCAI, AISTATS, UAI, KDD, CIKM, ICME<br>
<b class="inst">Reviewer (journals)</b> &nbsp;·&nbsp; TMLR, IEEE Transactions on Neural Networks and Learning Systems, IEEE Transactions on Knowledge and Data Engineering, IEEE Transactions on Big Data, Pattern Recognition, Neural Networks, Knowledge-Based Systems<br>
<b class="inst">Instructor</b>, Boston University &nbsp;·&nbsp; Mathematical Statistics (MA 582), Elementary Statistics (MA 113)<br>
<b class="inst">Teaching Fellow</b> &nbsp;·&nbsp; Generalized Linear Models (MA 575), Data Science in R (MA 415), Applied Statistics (MA 214)

<!--
<b>Presentations</b> &nbsp;·&nbsp; CIKM 2024, NeurIPS 2025, ICML 2026<br>
<b>Reviewer</b> &nbsp;·&nbsp; CIKM 2025, ICME 2026, ICML 2026, KDD 2026, KDD 2027<br>
<b>Instructor</b> @ Boston University &nbsp;·&nbsp; MA 582 <i>Mathematical Statistics</i>, MA 113 <i>Elementary Statistics</i><br>
<b>TA</b> @ Boston University &nbsp;·&nbsp; MA 575 <i>Generalized Linear Models</i>, MA 582, MA 415 <i>Data Science in R</i>, MA 214 <i>Applied Stats</i>
-->




<!--

<table>
  <tr>
    <td align="center" width="20%">
      <a href="/myapps/#wilderness"><img src="images/NationalPark.png" alt="Wilderness" width="100%"></a><br>
      <sub>🌲 <b>Wilderness</b></sub>
    </td>
    <td align="center" width="20%">
      <a href="/myapps/#mbti-vibe"><img src="images/mbti_vibe.png" alt="MBTI Vibe" width="100%"></a><br>
      <sub>✨ <b>MBTI Vibe</b></sub>
    </td>
    <td align="center" width="20%">
      <a href="/myapps/#what-if-cinema"><img src="images/what_if_cinema.png" alt="What If Cinema" width="100%"></a><br>
      <sub>🎬 <b>What If Cinema</b></sub>
    </td>
    <td align="center" width="20%">
      <a href="/myapps/#letters-from-the-screen"><img src="images/letter_from_sceen.png" alt="Letters from the Screen" width="100%"></a><br>
      <sub>✉️ <b>Letters from Screen</b></sub>
    </td>
    <td align="center" width="20%">
      <a href="/myapps/#if-you-disappeared"><img src="images/if_you_disappeared.png" alt="If You Disappeared" width="100%"></a><br>
      <sub>✈️ <b>If You Disappeared</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="20%">
      <a href="/myapps/#souvenirs"><img src="images/souvenir_of_a_life.png" alt="Souvenirs" width="100%"></a><br>
      <sub>🎟️ <b>Souvenirs</b></sub>
    </td>
    <td align="center" width="20%">
      <a href="/myapps/#map-of-me"><img src="images/the_map_of_me.png" alt="The Map of Me" width="100%"></a><br>
      <sub>🗺️ <b>Map of Me</b></sub>
    </td>
    <td align="center" width="20%">
      <a href="/myapps/#macondo"><img src="images/macondo.png" alt="A Room in Macondo" width="100%"></a><br>
      <sub>🦋 <b>A Room in Macondo</b></sub>
    </td>
    <td align="center" width="20%">
      <a href="/myapps/#say-it-like-a-classic"><img src="images/say_it_like_a_classic.png" alt="Say It Like a Classic" width="100%"></a><br>
      <sub>✒️ <b>Say It Like a Classic</b></sub>
    </td>
    <td align="center" width="20%">
      <a href="/myapps/#boston-archive"><img src="images/boston_archive.png" alt="The Boston Archive" width="100%"></a><br>
      <sub>🏛️ <b>Boston Archive</b></sub>
    </td>
  </tr>
</table>


-->








<!--


# 📂 DS Projects

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="https://img.shields.io/badge/CV-7C3AED?style=flat-square&labelColor=7C3AED" alt="CV"> <b>Dog Classification</b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/vision/Dog-Breed-Classification"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>VGG16 · ResNet50 · Flask · <b>75.48%</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="https://img.shields.io/badge/ML-16A34A?style=flat-square&labelColor=16A34A" alt="ML"> <b>Credit Risk</b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/ml/Credit-Default-Risk"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>XGBoost · SMOTE · <b>AUC 0.976</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="https://img.shields.io/badge/CV-7C3AED?style=flat-square&labelColor=7C3AED" alt="CV"> <b>Pedestrian Detection</b> <a href="https://github.com/olivia3395"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>Fast R-CNN · Siamese · few-shot</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="https://img.shields.io/badge/NLP-DB2777?style=flat-square&labelColor=DB2777" alt="NLP"> <b>Financial Sentiment</b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/nlp/Financial-Sentiment"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>DistilBERT · <b>85%</b> · <b>30%↑ speed</b></sub>
    </td>
    <td valign="top">
      <img src="https://img.shields.io/badge/CV-7C3AED?style=flat-square&labelColor=7C3AED" alt="CV"> <b>Mask Detection</b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/vision/Mask-Detection"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>ResNet50 · Grad-CAM · <b>94%</b></sub>
    </td>
    <td valign="top">
      <img src="https://img.shields.io/badge/NLP-DB2777?style=flat-square&labelColor=DB2777" alt="NLP"> <b>Spam Detection</b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/nlp/Spam-Detection"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>TF-IDF · NB · <b>P 96 / R 94</b></sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="https://img.shields.io/badge/APP-0369A1?style=flat-square&labelColor=0369A1" alt="APP"> <b>Airbnb Dashboard</b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/apps/Airbnb-Shiny-App"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a> <a href="https://yuyaowang.shinyapps.io/airbnb_app/"><img src="https://img.shields.io/badge/Demo-22C55E?style=flat-square&logo=rocket&logoColor=white" alt="Demo"></a><br>
      <sub>R Shiny · maps · filtering</sub>
    </td>
    <td valign="top">
      <img src="https://img.shields.io/badge/STATS-EA580C?style=flat-square&labelColor=EA580C" alt="STATS"> <b>Bayesian Logistic</b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/statistics/Bayesian-Lung-Cancer-Prediction"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>RStan · Spike-and-Slab · MCMC</sub>
    </td>
    <td valign="top">
      <img src="https://img.shields.io/badge/STATS-EA580C?style=flat-square&labelColor=EA580C" alt="STATS"> <b>A/B Testing</b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/causal-inference/AB-Testing"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>Bootstrap · power · <b>+15% conv.</b></sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="https://img.shields.io/badge/TS-0D9488?style=flat-square&labelColor=0D9488" alt="TS"> <b>Time Series Forecast</b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/apps/Global-Risk-Analysis-USA"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>SARIMA · ETS · Prophet</sub>
    </td>
    <td valign="top">
      <img src="https://img.shields.io/badge/ML-16A34A?style=flat-square&labelColor=16A34A" alt="ML"> <b>Movie Recommendation</b> <a href="https://github.com/olivia3395/Spring2020-Project4-group8"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>ALS · SVD · <b>+15% / −20%</b></sub>
    </td>
    <td valign="top">
      <img src="https://img.shields.io/badge/ML-16A34A?style=flat-square&labelColor=16A34A" alt="ML"> <b>Customer Segmentation</b> <a href="https://github.com/olivia3395/data-science-portfolio/tree/main/ml/Customer-Segmentation"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"></a><br>
      <sub>K-Means · elbow · silhouette</sub>
    </td>
  </tr>
</table>

-->



<h1 id="-interests"><img class="sec-ico" src="/images/icons/interests.svg?v=2" alt="">Interests</h1>

🎹 Piano & ink painting · 🎧 I make my own [music](/music/) · 🎵 Mandarin R&B — Leehom Wang, David Tao, Khalil Fong 🦋, Dean Ting<br>
✨ Cinematic, story-driven web apps are my side craft; a few are on display in my [Apps](/myapps/) corner<br>
🏞️ National park lover · 🫧 lake admirer · 🌅 opacarophile — welcome to my [Gallery](/gallery/)
