---
layout: researcher
permalink: /
title: "About me"
excerpt: "Taeung Yoon studies AI transparency and accountability through verifiable systems, training-data auditing, and LLM evaluation. Computer Science Ph.D. student at UIUC."
profile_home: true
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<aside class="profile" id="about" aria-labelledby="name">
  <div class="profile-heading">
    <h1 id="name">{{ site.author.name }}</h1>
    <p class="pronunciation">Pronounced “Teh-oong”</p>
    <figure class="portrait">
      <img src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="{{ site.author.name }}" width="440" height="550">
    </figure>
    <p class="role">Ph.D. student, Computer Science</p>
    <p class="affiliation">University of Illinois Urbana-Champaign</p>
  </div>
  <div class="contact" aria-label="Contact and profiles">
    <a href="mailto:{{ site.author.email }}">Email</a>
    <a href="{{ site.author.googlescholar }}">Scholar</a>
    <a href="https://github.com/{{ site.author.github }}">GitHub</a>
  </div>
</aside>

<div class="research-content">
<section class="introduction" aria-label="About and research">
  <div class="bio">
    <p>I'm a second-year Ph.D. student at the University of Illinois <span class="institution-tail">Urbana-Champaign<img class="institution-logo" src="{{ '/images/institutions/illinois.svg' | relative_url }}" alt="" aria-hidden="true" width="13" height="18"></span>, advised by <a href="https://www.xiaojingliao.com/">Xiaojing Liao</a>.</p>
    <p>My research focuses on making AI models more <i>transparent</i> and <i>accountable</i>. I'm interested in how we can verify what data models were trained on, what computations they actually perform, and what they are capable of doing. To address these questions, I bring together systems security, cryptography, and empirical measurement.</p>
    <p>Previously, I received my M.S. in Computer Science from <span class="institution-tail">KAIST<img class="institution-logo" src="{{ '/images/institutions/kaist.png' | relative_url }}" alt="" aria-hidden="true" width="18" height="18"></span>, where I worked on blockchain security with <a href="https://netsp.kaist.ac.kr/">Min Suk Kang</a> in the Network Security and Privacy Lab. I received my B.S. in Computer Science from <span class="institution-tail">Yonsei University<img class="institution-logo" src="{{ '/images/institutions/yonsei.png' | relative_url }}" alt="" aria-hidden="true" width="23" height="18"></span>.</p>
  </div>
  <div class="research-interests" aria-labelledby="interests-heading">
    <h2 id="interests-heading">Research interests</h2>
    <ul>
      <li><strong>Verifiable AI systems</strong><span>: provable LLM inference, zkML, information-flow control, and GPU-accelerated proving</span></li>
      <li><strong>Training-data provenance</strong><span>: provable data membership inference</span></li>
      <li><strong>LLM evaluation and measurement</strong><span>: developing methods to evaluate benchmarks reliable</span></li>
    </ul>
  </div>
</section>
<section class="section" id="news" aria-labelledby="news-heading">
  <h2 class="section-heading" id="news-heading">News</h2>
  <div>
    <ul class="news">
      <li><time datetime="2026-12">Dec 2026</time><span>Our paper “Bits Under ZK-LLM: Evaluating Zero-Knowledge-Friendly Quantization for Verifiable Private LLM Inference” was accepted to ICLR 2027!</span></li>
      <li><time datetime="2026-10">Oct 2026</time><span>Our paper “Privacy-Preserving Distributed Virtual Network Embedding” was accepted to CSET 2026!</span></li>
      <li><time datetime="2026-10">Oct 2026</time><span>Serving on the Program Committee of CSET 2026.</span></li>
    </ul>
    <details><summary>Earlier updates</summary><ul class="news">
      <li><time datetime="2026-09">Sep 2026</time><span>Our preprint “Bits Under ZK-LLM: Evaluating Zero-Knowledge-Friendly Quantization for Verifiable Private LLM Inference” is available on <a href="https://arxiv.org/abs/2609.36437">arXiv</a>.</span></li>
      <li><time datetime="2026-06">Jun 2026</time><span>Joined the SPHERE project at USC-ISI as a research intern.</span></li>
      <li><time datetime="2025-08">Aug 2025</time><span>Started my Ph.D. at the <a href="https://siebelschool.illinois.edu/">University of Illinois Urbana-Champaign</a>.</span></li>
      <li><time datetime="2025-06">Jun 2025</time><span>Started a research internship at the <a href="https://www.mpi-sp.org/">Max Planck Institute for Security and Privacy</a> in Bochum, Germany.</span></li>
      <li><time datetime="2025-05">May 2025</time><span>“On Frontrunning Risks in Batch-Order Fair Systems for Blockchains” was accepted to <a href="https://www.sigsac.org/ccs/CCS2025/">ACM CCS 2025</a>.</span></li>
    </ul></details>
  </div>
</section>

</div>

<!-- Current Projects
------
- **AI Agents for GPU Optimization in ZK Proving**: Developing a benchmark to evaluate how effectively LLM agents can generate efficient GPU kernels for ZK proving workloads.
- **Security for Multi-Agent AI Systems**: Designing security mechanisms for multi-agent systems, including information-flow control and privacy-preserving verification of whitelisted tool usage using cryptographic proofs. -->
