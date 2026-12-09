<div align="center">

# FreeGround

### Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models

[Omar Alama](https://oasisartisan.github.io)<sup>1,2</sup> &nbsp;·&nbsp;
Rajesh Padgilwar<sup>2</sup> &nbsp;·&nbsp;
[Anthony Tan](https://kileb016.github.io/)<sup>1</sup> &nbsp;·&nbsp;
Omid Alizadeh<sup>2</sup> &nbsp;·&nbsp;
[Sebastian Scherer](https://www.ri.cmu.edu/ri-faculty/sebastian-scherer/)<sup>1</sup> &nbsp;·&nbsp;
[Luca Carlone](https://lucacarlone.mit.edu)<sup>2,3</sup>

<p>
  <sup>1</sup>&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="assets/logos/cmu_dark.svg"><img src="assets/logos/cmu.svg" height="22" alt="Carnegie Mellon University"></picture>
  &emsp;&emsp;
  <sup>2</sup>&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="assets/logos/amazon_dark.svg"><img src="assets/logos/amazon.svg" height="26" alt="Amazon"></picture>
  &emsp;&emsp;
  <sup>3</sup>&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="assets/logos/mit_dark.svg"><img src="assets/logos/mit.svg" height="24" alt="Massachusetts Institute of Technology"></picture>
</p>

<p>
  <a href="https://freeground.github.io"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/project_dark.svg"><img src="assets/buttons/project.svg" alt="Project Page"></picture></a>
  <a href="https://arxiv.org/abs/2612.14271"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/arxiv_dark.svg"><img src="assets/buttons/arxiv.svg" alt="arXiv"></picture></a>
  <a href="#"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/code_soon_dark.svg"><img src="assets/buttons/code_soon.svg" alt="Code: soon"></picture></a>
  <a href="#"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/data_soon_dark.svg"><img src="assets/buttons/data_soon.svg" alt="Data: soon"></picture></a>
  <a href="#"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/model_soon_dark.svg"><img src="assets/buttons/model_soon.svg" alt="Model: soon"></picture></a>
</p>

</div>

<p align="center">
  <a href="https://freeground.github.io"><img src="assets/hero.webp" width="100%" alt="FreeGround answers on indoor and outdoor scenes"></a>
</p>

Given multi-view images and a prompt, FreeGround unifies grounding by predicting a **3D density** over the scene, being
the first to ground free volumes and surfaces in addition to 3D objects.

## Highlights

- **First model to ground 3D free space.** 65.9% on FreeGroundQA-test, 22 points above GPT-6 Astra with tools.
- **SOTA in 3D object referring.** 63.5 / 40.4 on ScanRefer and 56.0 / 33.4 on Nr3D (Acc<span>@</span>0.25 / 0.5) from RGB images
  alone, 10+ points above every prior RGB-only method.
- **Strong 2D free-space pointing.** 74.8 on RoboSpatial-Home and 68.0 across three benchmarks, trained at 10–32×
  lower resolution.
- **FreeGroundQA.** 3.2M question–density pairs over 1,312 scenes, plus a curated 1,000-question 3D free-space
  benchmark.

## How it works

<p align="center">
  <img src="assets/architecture.webp" width="100%" alt="FreeGround architecture">
</p>

1. **Encode.** Every view passes through Qwen3-VL's vision encoder and a frozen geometric foundation model; learned
   gates fuse the geometric features into the visual tokens.
2. **Reason.** The LLM reads all views and the question, optionally marked with an observer's view, answers in text,
   and emits a grounding token `<g>`.
3. **Ground.** A decoder turns `<g>` into a 3D Gaussian mixture anchored on the estimated geometry, able to describe a
   volume, a surface, an object, or several candidates at once.

## Citation

```bibtex
@article{alama2026freeground,
  title   = {FreeGround: Unifying 3D Free-Space and Object Grounding
             with Gaussian Mixture Models},
  author  = {Alama, Omar and Padgilwar, Rajesh and Tan, Anthony and
             Alizadeh, Omid and Scherer, Sebastian and Carlone, Luca},
  journal = {arXiv preprint arXiv:2612.14271},
  year    = {2026}
}
```
