---
title: When is it worth shrinking a Kubernetes pod?
description: One hour, two memory peaks, and the cost of asking for the memory back early.
date: 2026-12-14
author: Ismaeel Bashir
github: ismaeelbashir03
tags: [hpc]
images:
  alt: An orange bellows tries to expand against a heavy block occupying the rail.
  social: images/shrinking-a-kubernetes-pod/social.png
  card:
    mobile: images/shrinking-a-kubernetes-pod/card-mobile.png
    desktop: images/shrinking-a-kubernetes-pod/card-desktop.png
  header:
    mobile: images/shrinking-a-kubernetes-pod/header-mobile.png
    desktop: images/shrinking-a-kubernetes-pod/header-desktop.png
draft: false
featured: false
---

> **TL;DR:** Dynamically sizing a pod in Kubernetes can use predictions during runtime. This helps you work out how much to size up or down by and for how long. Asking for the resources a little early also gives Kubernetes time to grant the resize, so you’re less likely to end up gambling on bursting above your request.

Let’s start with a simple example: you have a job that runs for an hour. It uses 8 GiB of RAM for the first and last ten minutes. For the 40 minutes in between it’s steady at 2 GiB.

If I request 8 GiB for the entire run, that’s **8 GiB-hours reserved** (more on how this is calculated in [Counting the Retry](/blog/counting-the-retry)). If my request follows the two peaks, it would be **4 GiB-hours** instead. We’ve done the same work while reserving less memory. For those 40 minutes, another job could use the 6 GiB we gave back.

## What do I ask for before the job starts?

Kubernetes uses the request to place the pod, and at that point I’ve got no usage from the run to base it on. In the example above, the first phase needs 8 GiB straight away. A prediction at submission time can help me choose that starting request.

## When do I shrink?

Once usage drops to 2 GiB, you might think to immediately size the pod down. But how much do we size it down by? Is it going to go lower than 2 GiB? And for how long?

If the job only dips to 2 GiB for 40 seconds, we release at most 0.067 GiB-hours. If it lasts 40 minutes instead, we could release 4 GiB-hours. The data I have from the initial drop is the same for both scenarios. A prediction of the next phase could help me tell which is more likely.

## When do I grow it back?

If we expect the job to need 8 GiB again at minute 50, we should ask a little early to give it time to get the space on the node. If Kubernetes grants the extra 6 GiB two minutes early, that costs 0.2 GiB-hours, bringing the run to **4.2 GiB-hours reserved**. You’d still release 3.8 GiB-hours compared with reserving 8 GiB for the whole hour.

[Kubernetes might not always give you the space immediately](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/#pod-resize-status). If there’s no space at the time of the request, you may have to wait. If your job spikes while you’re waiting and your limit is still 8 GiB, you’re gambling on there being enough free memory to burst above your 2 GiB request. If the node runs low on memory, your pod could be [evicted](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/#pod-selection-for-kubelet-eviction). If you sized the [limit](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#requests-and-limits) down to 2 GiB as well, your container could get OOM-killed when it tries to use more.

In [Counting the Retry](/blog/counting-the-retry), I looked at how the cost of a job must include the failed attempt and its retries. We can do the same for resizing, but I’ll leave extending those formulae for another blog.

If you’re looking at when to grow or shrink pods on your cluster, we’d be happy to talk through how we predict what a job will need and how that could work with your setup.
