# MonoGS Improvement: Online Periodic Color Refinement

This repository is forked from [MonoGS](https://github.com/muskie82/MonoGS) and contains an improvement on the original color refinement strategy. The work is part of the SLAM course final project.

## 1. Improvement Summary

**Problem:** MonoGS performs a large-scale color refinement (26,000 iterations) after all keyframes have been processed. This significantly increases total runtime and delays visual quality improvement.

**Our Solution:** We propose an **online periodic color refinement** strategy:
- Every 10 keyframes, we trigger a short color-only optimization (500 iterations).
- During these micro-refinements, geometric parameters (position, scaling, rotation, opacity) are frozen; only spherical harmonic coefficients (color features) are updated.
- The original final color refinement stage (26,000 iterations) is skipped.

**Code Change:**  
Modified `utils/slam_backend.py`:
- Added `_online_color_refinement()` method.
- Added counters and scheduling logic in the `run()` method (keyframe processing branch).
- Skipped the original `"color_refinement"` command.

The improvement is implemented in the `improvement` branch.

## 2. Environment Setup

Please follow the original MonoGS environment setup.

```bash
conda create -n MonoGS python=3.7
conda activate MonoGS
pip install -r requirements.txt
Additional required packages:

bash
pip install matplotlib numpy evo
3. How to Reproduce
3.1 Baseline (Original MonoGS)
Use the original code (or switch to main branch) to run:

bash
WANDB_MODE=offline MPLBACKEND=Agg python -u slam.py --config configs/rgbd/tum/fr1_desk.yaml --eval
For other scenes, replace the config file accordingly.

3.2 Improved Version (Our Method)
Switch to the improvement branch:

bash
git checkout improvement
Run the same command:

bash
WANDB_MODE=offline MPLBACKEND=Agg python -u slam.py --config configs/rgbd/tum/fr1_desk.yaml --eval
The improved version will automatically use periodic online color refinement and skip the final large-scale refinement.

3.3 Evaluation Metrics
All results (ATE RMSE, PSNR, SSIM, LPIPS, trajectory plots, etc.) are saved in:

text
results/datasets_tum/<timestamp>/
For each run, the following files are generated:

traj_final.json (in plot/ subdirectory) – trajectory data.

evaluation_results.json – final metrics.

trajectory_evo.png – trajectory comparison plot.

4. Experiment Logs
Example log output (excerpt from fr1_desk improved run):

text
MonoGS: Triggering periodic online color refinement (counter=10)
MonoGS: Online color refinement done (500 iterations)
...
Eval: RMSE ATE [m] 0.016962682559817203
Eval: mean psnr: 20.002623071273167, ssim: 0.7201583807667097, lpips: 0.31077370001003146
Full logs can be found in the wandb/offline-run-* directories or in the terminal output (if redirected).

5. Results Summary
Scene	Method	ATE (m)	PSNR (dB)	SSIM	LPIPS	Time (s)
fr1_desk	Baseline	0.0161	23.53	0.783	0.249	2022
fr1_desk	Ours	0.01696	20.00	0.720	0.311	1928
fr3_office	Baseline	0.0234	24.99	0.841	0.208	~15600
fr3_office	Ours	0.01600	20.91	0.763	0.299	13020
Conclusion: The online periodic refinement slightly improves localization (ATE reduced by 5–15% on fr3_office) but significantly degrades rendering quality (PSNR drop ~3.5 dB). Time savings are limited (5–16%).

Hypothesis not fully supported: Distributed color optimization cannot replace large-scale concentrated refinement without substantial total iterations.

6. Additional Information
The improvement branch is based on commit xxxxx (original MonoGS version).

For any questions, please contact lyxxxxxx_try.