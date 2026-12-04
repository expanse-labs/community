---
title: 1% of 10 PB is 100 TB
description: Ten jobs and two memory reservations show why I changed how I compare allocations on a cluster.
date: 2026-12-07
author: Ismaeel Bashir
github: ismaeelbashir03
tags: [hpc, scheduling, memory]
images:
  alt: Asking for less cost more. Ten 1-hour jobs where reserving 8 GB triggers 3 OOM retries (128 GB-hours total) compared to 120 GB-hours when reserving 12 GB.
  social: images/counting-the-retry/social.png
  card:
    mobile: images/counting-the-retry/card-mobile.png
    desktop: images/counting-the-retry/card-desktop.png
  header:
    mobile: images/counting-the-retry/header-mobile.png
    desktop: images/counting-the-retry/header-desktop.png
draft: false
featured: false
---

That was the reasoning behind why I decided to redefine the metric I was using to track how well my jobs were running on an HPC/GPU cluster. For context on how I got here, I’m going to start a little further back, when I was researching resource predictions for scheduling at university (or ‘school’ for my fellow Americans) :)

> To simplify things, I’m going to talk about memory as the main resource we’re trying to evaluate usage for until we get to the end, where I define the formula and reasoning for the rest of the resource types.

I wanted to know how far off a prediction could be from the actual usage. Initially I started with a simple absolute error percentage. But this doesn’t show me directionality: am I wrong over or under the peak? Are jobs taking idle compute or wasting allocations on failed runs?! So I then looked at resource-hours.

If I reserve 12 GB for an hour, that’s 12 GB-hours. If I reserve 8 GB for the same hour, it looks like I’ve given 4 GB-hours back to the cluster. What bothered me with this was that I could keep making that number look better by asking for less memory, even after I’d asked for too little to finish the job.

## Retrying jobs after failures changes things

Say I have ten one-hour jobs. Seven need 8 GB of memory (medium jobs) and three need 12 GB (large jobs). If we give each job 8 GB to run, in aggregate they will take up 80 GB-hours in my cluster vs 120 GB-hours if we gave them 12 GB. If we use just these figures, what seems like the most optimal allocation strategy?

<figure class="chart"><div data-widget="RetryJobs">At 8 GB the seven medium jobs fit. At 12 GB all ten fit.</div><figcaption>Move the reservation across the ten jobs. Their peaks stay put.</figcaption></figure>

In the example above, I gave you a misinformed choice. If 8 GB is also the hard limit, then the three large jobs that don’t get enough memory for their peak usage fail (classic OOM) :( However, we can be more informed by including the cost of these failures, including the cost of rerunning each job to get it to completion. For this example, suppose they fail at the end of the hour. Each retry gets twice the original memory request for an hour as a bumped-up guess.

<figure class="chart"><div data-widget="RetryCost">Three one-hour retries at 16 GB take the 8 GB policy from 80 to 128 GB-hours. The 12 GB policy stays at 120.</div><figcaption>Same jobs, now with retries. Change how many are large jobs.</figcaption></figure>

Let’s say instead only two of the jobs above were large jobs. Now allocating 8 GB across all jobs (with retries modelled) actually might make more sense? The total usage is now 112 GB-hours vs 120 GB-hours for allocating all jobs 12 GB. The third retry tilts things.

We need a formal definition for this: the economic usage of memory. It would let us compare the capacity each resource allocation option would have reserved for the same work (including what it would cost to rerun a failed job).

The 128 GB-hours count everything I reserved. For the [economic score](https://docs.expanse.sh/how-it-works#how-a-prediction-is-scored), I only count what sat idle on the jobs that finished, plus what I lost on the attempts that failed.

<figure class="chart"><div data-widget="MemoryEquation">Economic cost = idle + lost. At 8 GB per job, three retries leave 12 GB-hours idle and lose 24 GB-hours on failed attempts.</div><figcaption>Same allocation, with idle and lost shown separately.</figcaption></figure>

Now we also have to be careful, as in [Kubernetes](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) environments a recorded peak usage can be above the initial request, but it doesn’t prove the job died. Even without autoscaling, a container can burst above its request if the node happens to have free memory at that time (if there is no space it gets evicted if neighbours need that RAM). This means when you are looking back at a historical job and asking what would have happened at a smaller request, you can’t guarantee the node would have had room for it to burst, so you model it probabilistically (weighting the burst and retry paths by how often jobs above their request finish globally on the cluster). For Kubernetes jobs we can model this as:

<figure class="chart"><div data-widget="PodEquation">An 8 GB request can use 12 GB without reserving 12 GB. If the outcome is unknown, weight the burst and retry costs by how often jobs above their request finished.</div><figcaption>The burst takes real RAM. It doesn’t change what the scheduler reserved.</figcaption></figure>

## How do we accurately model retries?

In the above examples I modelled retries with a fixed number, but in reality this isn’t really how jobs get rerun. For example, a user may get frustrated the job died and just put 2x the initial request and keep doing this until they get a successful job.

<figure class="chart"><div data-widget="BumpLab">Starting at 8 GB, doubling gives a 16 GB retry. Fitting the peak gives a 12 GB retry.</div><figcaption>Change the retry size for the same jobs.</figcaption></figure>

In the example above, if instead I sized the retry at 12 GB instead of 16 GB, the economic usage would be lower (80 + 36 = 116 GB-hours) and it would be more favourable to have retries to maximise usage of your cluster.

Now what number do you choose? Is it really 2x the initial request? Or some other magic number? Instead of doing magic, I suggest just modelling the bump rate **b** from your historical job data. We can then define **b**, the average bump rate for this job type: for each failed job that was retried, divide the next request by the failed request, then average those ratios. Two historical bumps of 8 → 12 and 8 → 16 GB give b = (1.5 + 2) / 2 = 1.75.

<figure class="chart"><div data-widget="RetryEquation">For an 8 GB request and a 12 GB peak, a historical bump of 1.75 gives a 14 GB retry. If each attempt lasts one hour, usage is 22 GB-hours and cost is 10 GB-hours.</div></figure>

## Extending this principle: core-hours

Memory has a nice clean cliff (run out and the job dies). CPU cores don’t work like that, so charging a job for a retry just because it tried to use more cores than we gave it would be wrong. If a job hits its CPU quota, it doesn’t OOM, it just throttles. On Kubernetes it’s even looser: CPU above the request borrows idle node capacity up to the limit, and only gets throttled back towards its request when neighbours need their share.

So before we write a formula for cores, we need to be clear on what peak busy cores actually means. Say a job gets four cores and each core is 50% busy in the same sample: that’s two busy core-equivalents. If that’s the busiest sample in the whole run, its measured peak is two. When we give that job three cores next time, we know it won’t throttle (because even at its busiest point it only needed two), and the gap sitting spare is idle core-hours.

To score idle core-hours on a run that stayed above peak, we use the job’s **mean** busy cores (the actual work it did across the hour), not the peak. And if we allocate *below* peak busy cores (say 2 cores for a job that peaked at 4), we can’t just charge a retry or subtract the gap: once a job hits [its CPU quota](https://docs.kernel.org/admin-guide/cgroup-v2.html#cpu), it throttles and takes longer to finish (running slower by some slowdown multiplier). If all four cores were already maxed out and throttling in the original trace, four is only a lower bound on what it wanted. You can’t guess that slowdown multiplier off a trace alone, you have to rerun the job at the smaller core count and measure how much longer it took (and check if it’s still fast enough for any deadline you care about).

<figure class="chart"><div data-widget="CpuEquation">At or above peak: idle core-hours = (allocated cores − mean busy cores) × runtime. Below peak: core usage = allocated cores × (runtime × slowdown).</div><figcaption>Hover or tap any term to match it to the example job. Switch between above peak and throttled.</figcaption></figure>

<figure class="chart"><div data-widget="CpuLab">Ten jobs showing peak busy cores and mean busy cores. Move the core request below peak to see throttling replace retries.</div><figcaption>The same calculator, now with CPU cores added.</figcaption></figure>

## Extending this principle: GPU-hours

GPUs are trickier because you have two different walls on the same card (compute via SMs and memory via VRAM), and they aren’t independent. You can’t score SM-hours in one bucket and VRAM GB-hours in another and call it a day, because they both sit on the same clock and the same scheduled unit:

- If a job runs out of **VRAM**, it OOMs and retries, which loses **whole GPU-hours** (the failed attempt on every card it held, plus the entire retry).
- If a job runs short on **SMs**, it doesn’t OOM, it slows down, which makes the job run longer and pushes up **both GPU-hours and VRAM GB-hours** by that same slowdown multiplier.

First, for GPU compute, we can do the same trick we did for CPU cores using [DCGM’s SM activity](https://docs.nvidia.com/datacenter/dcgm/latest/user-guide/feature-overview.html#profiling-metrics) (not `nvidia-smi`, which as I went on about in the [Princeton post](/blog/princeton-gpu-cluster) can read 100% when a single SM is busy). If you know how many SMs sit on each card (say 108 SMs on an A100), you can convert SM activity straight into active GPU-equivalents. Two cards each sitting at 50% SM activity is 108 active SM-equivalents, which is 1.0 active GPU-equivalent out of the 2 cards reserved.

Now how you actually score the economic cost depends on whether you schedule **whole GPUs** or **MIG slices**.

### Without MIG (whole GPUs)

Without MIG, the scheduler only hands out whole cards (1, 2, 4, 8), each with a fixed amount of SMs and VRAM.

If your card count and per-card VRAM fit the job’s VRAM peak, the job finishes without a retry. Notice why the slowdown term matters so much: if two cards finish a job in 1 hour (2.0 GPU-hours), dropping to one card only wins if it finishes in under 2 hours. If it throttles to 2.4 hours, that single card just cost you 2.4 GPU-hours (and held its VRAM for 2.4 hours too), even though it looked 100% busy the whole time.

If any single card runs out of VRAM, the whole job OOMs (even if the other cards had spare memory). You lose the failed attempt across every card in the job plus the full retry on the bumped allocation, and the same bump rate **b** applies to VRAM when you model retries.

### With MIG (hardware slicing)

With [MIG](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/), one physical GPU gets cut into fixed hardware profiles that bundle SMs and VRAM together (for example on an 80 GB card: `1g.10gb`, `2g.20gb`, `3g.40gb`, `4g.40gb`, and the full `7g.80gb` card). You can’t mix and match 7 slices of compute with 10 GB of VRAM, so every profile tests both walls at once:

- **Pick too small for VRAM** (say a job needing 14 GB on `1g.10gb`): it OOMs, loses that slice’s GPU-hours, and retries on the next fitting profile (or worse, the user gets annoyed with MIG and falls back to a whole `7g.80gb` card, taking more than a full GPU-hour on a small job).
- **Fit VRAM, but sit under peak SMs** (say 14 GB fits on `2g.20gb`, while the job peaks at 4 slices of SMs): it won’t OOM, it slows down. If `2g.20gb` (`2/7` of a card) slows down by `1.5×`, it costs `0.43` GPU-hours, beating `4g.40gb` (`0.57` GPU-hours). If it slows down by `2.5×`, it costs `0.71` GPU-hours and loses to the bigger slice without ever failing.
- **Play it safe on a full card (`7g.80gb`)**: zero OOMs and zero throttling, but most of the SMs and VRAM sit idle.

That’s why you have to score GPU-hours with both walls coupled together (and still keep MIG profile-hours labelled by profile when you test live, because half the compute slice doesn’t mean double the runtime or half the VRAM):

<figure class="chart"><div data-widget="GpuEquation">Fits VRAM: GPU-hours = allocated card-equivalents × (runtime × slowdown). OOMs VRAM: failed attempt + bumped retry.</div><figcaption>Switch between whole GPUs and MIG slices, or between fits, throttles, and VRAM OOM.</figcaption></figure>

<figure class="chart"><div data-widget="ResourceLab">Switch between Whole GPUs and MIG slices to see how VRAM OOM retries and SM slowdown both hit GPU-hours and VRAM GB-hours together.</div><figcaption>Now with GPU-hours added (both whole GPUs and MIG slices), alongside RAM and CPU.</figcaption></figure>

## Using economic usage on your own cluster

Let’s say you have a 64 GB node in your cluster, and users are submitting four jobs reserving 16 GB each (filling the entire thing) at one time. If those user jobs only needed 12 GB each, then they leave 16 GB free: an entire whole other job could have run on that node for free! Now if the job needed other resources not available on the node, like cores and GPUs, it may have to use another node, but you can see here how if this is layered properly we can create extra capacity by minimising economic cost.

<figure class="chart"><div data-widget="NodePlacement">Four 16 GB requests fill a 64 GB node. Trimming them to 12 GB frees 16 GB so a fifth 12 GB job fits on the same hardware, unless another resource like GPUs is already full.</div><figcaption>How tighter reservations open space on the same node, and when another resource still gets in the way.</figcaption></figure>

On fixed hardware (or an average pool of cloud nodes) I’d use economic usage to push for more jobs finishing per hour on the same kit. If you have node autoscaling turned on, I’d also count how long each node stayed provisioned. For horizontal pod scaling, add up the request-hours across every replica while it’s running (and don’t count an extra replica as another completed job unless it actually produced another result). For vertical scaling, just split a replica’s run whenever its request changes.

Here is a cool simulator to test around with the numbers we’ve discussed so far and see this in practice.

<figure class="chart"><div data-widget="ClusterReplay">Compare the same ten jobs under a 12 GB baseline and your own allocation. Track successful jobs per node-hour alongside failed attempts and time to success.</div><figcaption>Illustrative workloads and runtime assumptions, not a replay of a customer cluster.</figcaption></figure>

> Below is a short pitch of what we do, if you hate those feel free to skip it :)

If you want to look more into how you can actually minimise your economic cost on a real cluster (without making every researcher guess memory, cores, GPUs, or MIG slices by hand), please read below and have a look around our site. My email is [ismaeel@expanse.sh](mailto:ismaeel@expanse.sh) if you have any questions or want to argue about the formula, and if you want to see what your own cluster’s economic cost looks like you can [book time to speak to us here](https://outlook.office.com/book/ExpanseDiscovery@expanse.sh).

I’m one of the founders of Expanse (YC P26). We predict exactly what an AI workload needs before it runs, so teams get as much as twice the work from the same hardware. On a [national supercomputer](/blog/measured-on-a-national-supercomputer) our model, with the cluster’s own telemetry, got within 10% error on runtime and 5% error on memory predictions.
