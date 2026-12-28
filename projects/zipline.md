---
title: "Zipline"
link: "https://zipline.fast"
description: "Hosted Linux runners for GitHub Actions jobs, from 2 to 64 vCPU. Free plan with 12,000 vCPU-minutes a month, no card."
tags: ["devtools", "ci-cd", "free-tier"]
date: "2026-12-28"
---

Zipline runs GitHub Actions jobs on hosted Linux x86-64 machines. The workflow stays on GitHub, and a job moves by changing its `runs-on` line. Each job gets a new virtual machine, which is deleted when the job ends.

## Features

- Nine sizes from 2 to 64 vCPU, with 4 GiB of memory for each vCPU
- Ubuntu 24.04 or 26.04 with the apt packages GitHub installs, Docker with buildx and compose, and passwordless sudo
- `actions/cache` and the caches of the setup actions work as on GitHub, 500 GiB free for each organization
- Live logs and the price of every run in the web app
- Command line tool to list failed runs, search a job's log and rerun failed jobs, with JSON output for scripts and coding agents

## Free tier

12,000 vCPU-minutes a month on any size, no credit card. That is 6,000 minutes on 2 vCPU or 1,500 on 8 vCPU. After that it costs $0.001 per vCPU-minute, billed by the millisecond. Docs: https://zipline.fast/docs
