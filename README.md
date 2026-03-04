# Anonymous Submission

## Folder Structure

```
├── index.html
├── style.css
├── images/
│   └── method_overview.png
└── videos/
    ├── traj_prediction/
    │   ├── traj_bench/            # Trajectory prediction benchmark results
    │   └── real_zeroshot/        # Real-world zero-shot predictions
    ├── sim_benchmark/
    │   ├── none/                 # In-distribution
    │   ├── lighting/
    │   ├── manip_obj/
    │   ├── bg_texture/
    │   ├── distractors/
    │   └── camera_pose/
    ├── real_world/
    │   ├── pick_place/
    │   │   ├── in_dist/
    │   │   ├── language/
    │   │   ├── spatial/
    │   │   ├── visual/
    │   │   └── multiple/
    │   ├── button_press/
    │   │   ├── in_dist/
    │   │   ├── language/
    │   │   ├── spatial/
    │   │   ├── visual/
    │   │   └── multiple/
    │   └── pouring/
    │       ├── in_dist/
    │       ├── language/
    │       ├── spatial/
    │       ├── visual/
    │       └── multiple/
    ├── rollouts/                 # Execution rollout visualizations
    ├── comparison/               # 2D vs 3D side-by-side
    │   ├── 2d_guidance.mp4
    │   └── 3d_guidance.mp4
    └── failures/                 # Failure cases
```
