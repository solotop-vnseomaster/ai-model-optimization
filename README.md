# Making heavy software and AI models run on modest hardware

I work on software and AI models that run too slowly or use too much memory. These two case studies show the results, how I checked them, and their limits.

## Case studies

| Project | Result | Quality check |
|---|---|---|
| [Wan2.2 video generation](01-wan22.md) | ComfyUI memory down from 26.6 GB to 23.1 GB | Output bit-identical in 3 test clips |
| [FLUX.1 image generation](02-flux.md) | Model down from 6.81 GB to 5.28 GB, 12% less time per step | 30 blind pairs: 10 wins, 11 losses, 9 ties |

Both were tested on one PC with an RTX 4060 8 GB and 32 GB of RAM.

For a single document covering both, read the [technical report (PDF, 6 pages)](technical-report.pdf).

![Wan2.2 frames: original on the left, optimized version on the right](assets/wan22-frames.jpg)

## Other published work

I also publish [SMEPlan Security Shield](https://wordpress.org/plugins/smeplan-security-shield/), a WordPress security plugin, on WordPress.org.

## How I work

AI does most of the work, automated through a skill I built myself. It researches the problem, designs a solution, writes the code and tests it. I decide what gets built, review the work and check the results.

For each project, I aim to deliver:

- a result measured against the version you use today
- a written explanation of what changed and why
- a clear list of what was not tested

## Contact

Send me the model or repo, your hardware, and the result you need: **phanthanhgiang83@gmail.com**

I work in writing, by email or chat.

## About this repository

It contains the write-ups and sample outputs. It does not include model weights, code, or a description of how the models were modified.
