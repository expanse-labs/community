---
title: "Why Princeton's GPU cluster sat idle while jobs queued for days"
description: A 10 day, 100 ms study of a 319 GPU research cluster, and why its idle GPUs, wrong time requests and the case for sharing GPUs all come back to the guess every job starts with.
date: 2026-12-04
author: Ismaeel Bashir
github: ismaeelbashir03
tags: [research, hpc, gpu]
images:
  alt: Idle GPUs and a two-day queue. Princeton's GPU cluster averaged 29% GPU compute while the median multi-GPU job waited about two days
  social: images/princeton-gpu-cluster/social.png
  card:
    mobile: images/princeton-gpu-cluster/card-mobile.png
    desktop: images/princeton-gpu-cluster/card-desktop.png
  header:
    mobile: images/princeton-gpu-cluster/header-mobile.png
    desktop: images/princeton-gpu-cluster/header-desktop.png
draft: false
featured: false
---

> **TL;DR**: Some researchers at Princeton measured their GPU cluster (with 319 GPUs) every 100 ms for 10 days [1]. The GPUs ran at 29% utilisation, while the median job asking for more than one GPU waited two days to start. Looking into user requests showed only 1 in 5 jobs asked for a time within 2x of what it ran, and a third were stopped at their limit. Their proposed fix was to share GPUs between jobs. I think this is a valid way to increase utilisation but it won't fix the actual problem from what their data shows: their users guess what every job needs, and sharing a GPU only works once you know what each job will peak at.

I came across a [paper](https://arxiv.org/abs/2610.36329) where some researchers built a monitoring tool on [DCGM](https://developer.nvidia.com/dcgm) (NVIDIA's tool for reading what a GPU is doing) and ran it on their university cluster with 89 nodes and 319 GPUs [1]. The paper looks at 10 days of data: 7,399 jobs from 150 users across 12 departments, with chemistry and chemical engineering using most of the GPU time. They sampled every 100 ms (the finest granularity DCGM gives), and the tool is open source [2]. I was immediately drawn to this paper, as it's one of the most detailed looks at a real research cluster I've seen advertised publicly.

## How can their cluster be both idle and have jobs queued at the same time?

The 10 days of data showed their GPU compute averaged 29% across the cluster, and 16% for GPU memory. CPU usage sat at 21% and host RAM at 17%. This idle capacity was held up by job requests, which led to a median single GPU job wait time of nearly two hours to start, and a median multi GPU job wait time of two days.

<figure class="chart">
<img src="https://raw.githubusercontent.com/expanse-labs/community/main/blog/images/princeton-gpu-cluster/fig-idle.png" alt="The GPUs were mostly idle while jobs waited days to start" loading="lazy">
<figcaption><strong>The GPUs were mostly idle while jobs waited days to start.</strong> Princeton research GPU cluster, 7,399 jobs over 10 days. Sheinberg, Gupta and Li [1], Figures 3b and 4.</figcaption>
</figure>

I made this toy simulator (below) of ten days on a simulated cluster. They didn't release their job data, so the jobs are made up, shaped loosely like theirs: most ask for one GPU and use under a fifth of its memory. It's fascinating to see how even small changes in how much each job asks for drastically increase the throughput of jobs going through the cluster and decrease wait times.

<figure class="chart">
<div data-widget="ClusterSim"><img src="https://raw.githubusercontent.com/expanse-labs/community/main/blog/images/princeton-gpu-cluster/fig-sim.png" alt="Simulated cluster: the queue over ten days when every job takes a whole GPU (pale, median multi GPU wait 2.9 days) against when each asks for 5x its peak (black, median waits under 3 minutes)" loading="lazy"></div>
<figcaption><strong>Same jobs, same GPUs, very different queue.</strong> Simulated data, not the paper's: 64 GPUs, 10 days, 4,500 made-up jobs. Shared GPUs split in sevenths, as an A100 does with MIG.</figcaption>
</figure>

## A small spiel on nvidia-smi usage

I have a nitpick with the way people use nvidia-smi to show GPU utilisation on dashboards; most look at the wrong metric. nvidia-smi counts the share of time any kernel is running, so a job using 1 of an A100's 108 SMs can read as 100% busy. Thankfully the researchers who wrote this paper use DCGM's SM activity instead, which counts how much of the GPU the work is running on.

<figure class="chart">
<div data-widget="SmiActivity"><img src="https://raw.githubusercontent.com/expanse-labs/community/main/blog/images/princeton-gpu-cluster/smi.gif" alt="Animation: a kernel on one of an A100's 108 SMs reads 100% in nvidia-smi and 0.9% in DCGM; spread over all 108 SMs, nvidia-smi still reads 100% while DCGM climbs to 100%" loading="lazy"></div>
<figcaption><strong>nvidia-smi reads 100% whether one SM is busy or all 108 are.</strong> Illustration of the paper's test kernel on an A100 [1], section 2.2 and Figure 1a.</figcaption>
</figure>

## My read on the true problem with this cluster

The paper lists idle GPUs and wrong time requests as separate findings. I think they're the same problem: before a job runs on Slurm, the person submitting it has to say how long it'll run and what it needs in terms of memory, CPUs, and GPUs. Nobody knows this ahead of time, so guessing is the norm, and your guess has to cover the worst case or the job gets killed :(

The data they released shows run times on the Princeton cluster group to a few common time limits, which the authors put down to people reusing predefined configurations. Tsafrir found the same on older HPC logs, where 90% of jobs used the same 20 runtime estimates [3]. Their researchers are falling back on reused configurations instead of knowing what each job needs. And 95% of jobs asked for exactly one GPU, which the authors think is partly because asking for more meant a two day wait.

## Let's break down the headline number they present to find out more

The paper's headline number is that 80% of jobs had a big mismatch between the time they asked for and the time they ran. This can be broken down to two different failures.

**Asking for too little shows up as the 34% of jobs that hit their limit and were stopped.** Some of those are on purpose, such as interactive sessions and jobs that checkpoint and run to the end, and the paper says so. The rest lost whatever they hadn't saved, and the GPU time they'd used went with it.

**Asking for too much doesn't kill anything.** The job finishes early and gives the GPU back. The cost shows up in the queue, because the scheduler plans around the time you asked for. Back in 2001 Mu'alem and Feitelson found padding actually made backfilling look better [4], and Tsafrir later worked out why: it pushes the scheduler towards running short jobs first, so the long jobs wait longer [3].

<figure class="chart">
<img src="https://raw.githubusercontent.com/expanse-labs/community/main/blog/images/princeton-gpu-cluster/fig-time.png" alt="Only 1 in 5 jobs asked for a time within 2x of what it ran" loading="lazy">
<figcaption><strong>Only 1 in 5 jobs asked for a time within 2x of what it ran.</strong> Some jobs hit their limit on purpose, such as interactive sessions and checkpointed runs. [1], Figure 5 and Table 2.</figcaption>
</figure>

For memory, CPUs and GPUs the paper only measures what jobs used, not what they asked for, so the same split can't be made there. The paper doesn't give the GPU hours either, so it's omitted from the above breakdown.

## To share GPUs we need the peak usage first

The paper's main answer to its problems is multitasking: put more than one job on a GPU with NVIDIA's MIG or MPS. And this makes sense, 70% of their jobs used under a fifth of the memory, so there's clearly room to pack these. The catch though is the peaks: two jobs that sit at 15 GB most of the time can share an 80 GB card until both hit a 48 GB peak at the same moment, and then one of them runs out. GPU memory can't be paged out the way host memory can, and the paper points out that Unified Memory's oversubscription can come with big page fault and data migration costs.

<figure class="chart">
<div data-widget="GpuShare"><img src="https://raw.githubusercontent.com/expanse-labs/community/main/blog/images/princeton-gpu-cluster/fig-share.png" alt="Two jobs share a GPU fine until their peaks land together" loading="lazy"></div>
<figcaption><strong>Two jobs share a GPU fine until their peaks land together.</strong> Illustrative numbers: each job sits around 15 GB and peaks at 48 GB.</figcaption>
</figure>

So sharing on its own is overbooking, the same as an airline selling more seats than the plane has (not very nice tbh). It works when people don't show up to their flights (peaks don't line up), but if everyone shows up (peaks overlap) you have to boot someone off. They need to know each job's peak before it starts.

The paper does eventually lead on to this, one of its implications is "Motivation for Automatic Runtime Predictions", and it's careful about how: the history based scheduler it cites assumes job behaviour stays stable, which doesn't hold on a research cluster where people are developing and debugging constantly. Tsafrir, Etsion and Feitelson found the same in 2007, when swapping users' estimates for the average of their last two jobs made the scheduler worse until they fixed the predictions that came in too short [5]. An average of past jobs can only chase, whereas predictions can get ahead of time.

## Do these guys just suck (skill issue) or is this a global problem (world needs to lock in)?

Seems like we need to lock in globally: NERSC's Perlmutter also shows the same on memory: around 64% of jobs used half or less of the host memory, and about half of the GPU jobs used up to a quarter of the GPU memory [6]. This is what happens when we don't have a solution for the guesswork behind every cluster submission.

## Is there hope?

Researchers on these clusters shouldn't have to guess what their job needs, and the people running the clusters shouldn't have to buy more GPUs to cover the guess (especially with today's prices...). The Princeton data shows there's plenty of room in the middle, and getting to it starts with knowing what a job needs before it runs.

> Below is a short pitch of what we do, if you hate those feel free to skip it :)

But if you're curious how we solved this problem, please read below and take a gander throughout our site. My email is [ismaeel@expanse.sh](mailto:ismaeel@expanse.sh) if you have any questions, and if you wanna chat [book time to speak to us here](https://outlook.office.com/book/ExpanseDiscovery@expanse.sh).

I'm one of the founders of Expanse (YC P26). We predict exactly what an AI workload needs before it runs, so teams get as much as twice the work from the same hardware. On a national supercomputer our model, with the cluster's own telemetry, got within 10% error on runtime and 5% error on memory predictions [7].

## References

1. A. Sheinberg, S. Gupta and K. Li, [Plenty of Room in the Middle: Revealing Opportunities on a GPU Cluster via Fine-Grained Monitoring](https://arxiv.org/abs/2610.36329), arXiv:2610.36329, 2026.
2. [gpu_server_monitoring](https://github.com/als244/gpu_server_monitoring), the paper's monitoring tool on GitHub.
3. D. Tsafrir, [Modeling, Evaluating, and Improving the Performance of Supercomputer Scheduling](https://www.cs.huji.ac.il/labs/parallel/stud/Tsafrir-PhD.pdf), PhD thesis, Hebrew University, 2006.
4. A. W. Mu'alem and D. G. Feitelson, [Utilization, predictability, workloads, and user runtime estimates in scheduling the IBM SP2 with backfilling](https://dl.acm.org/doi/10.1109/71.932708), IEEE TPDS, 2001.
5. D. Tsafrir, Y. Etsion and D. G. Feitelson, [Backfilling using system-generated predictions rather than user runtime estimates](https://ieeexplore.ieee.org/document/4180346), IEEE TPDS, 2007.
6. J. Li et al., [Analyzing Resource Utilization in an HPC System: A Case Study of NERSC Perlmutter](https://arxiv.org/abs/2301.05145), 2023.
7. [Built and measured on a national supercomputer](/blog/measured-on-a-national-supercomputer), Expanse blog, 2026.
