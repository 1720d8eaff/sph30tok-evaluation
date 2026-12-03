# Detailed evaluation results

Snapshot: 2026-12-03 20:52 (UTC+8).

Cells show **success rate in percent (number of training seeds)**. Empty cells denote unavailable results. Zero is a measured outcome.

## Normal conditions

Each included seed was evaluated on 50 episodes per method and task.

### GR-1

| Method | Steps | Cup to drawer | Can to drawer | Cutting board to basket |
| --- | --- | --- | --- | --- |
| DDIM-UNet | 10 | 2.0 (1) |  |  |
| Score-UNet | 100 |  | 0.0 (1) |  |
| FM-UNet | 10 | 16.0 (1) | 0.0 (1) |  |
| FM-DiT | 10 | 0.0 (1) | 0.0 (1) |  |
| ACT | 1 |  | 0.0 (1) |  |
| Shortcut | 1 | 1.0 (2) | 24.0 (1) |  |
| MeanFlow | 1 | 0.0 (2) | 0.0 (1) |  |
| VITA | 1 | 12.0 (2) | 0.0 (1) |  |
| VITA | 6 | 21.0 (2) |  |  |
| A2A | 6 | 13.3 (3) | 4.0 (1) | 0.0 (1) |
| A2A-Noise | 6 | 38.0 (5) | 50.7 (3) | 2.0 (1) |
| sph30tok | 1 | 66.7 (3) | 51.3 (3) | 4.0 (1) |

### RoboVerse

No completed results in this snapshot.

### RoboMimic

| Method | Steps | Can | Square | Can-MH | Square-MH | ToolHang | Transport |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DDPM-UNet (DP) | 100 |  | 74.0 (1) | 88.0 (1) | 24.0 (1) |  |  |
| DDPM-DiT | 100 | 92.0 (1) |  |  | 12.0 (1) |  |  |
| DDIM-UNet | 10 | 94.0 (1) | 80.0 (1) | 90.0 (1) |  |  |  |
| Score-UNet | 100 |  |  | 64.0 (1) | 12.0 (1) |  |  |
| FM-UNet | 10 | 92.0 (1) | 78.0 (1) | 58.0 (1) | 12.0 (1) |  |  |
| FM-DiT | 10 | 78.0 (1) | 64.0 (1) | 64.0 (1) | 4.0 (1) |  |  |
| ACT | 1 | 86.0 (1) | 74.0 (1) |  | 0.0 (1) |  |  |
| Shortcut | 1 |  | 0.0 (1) | 0.0 (1) | 0.0 (1) |  |  |
| MeanFlow | 1 | 0.0 (1) | 0.0 (1) |  | 0.0 (1) |  |  |
| A2A | 6 | 85.0 (2) | 69.0 (2) | 56.0 (3) | 0.0 (3) | 0.0 (1) | 6.0 (1) |
| A2A-Noise | 6 | 88.0 (1) | 68.0 (1) | 65.0 (2) | 2.0 (1) | 0.0 (1) | 38.0 (1) |
| sph30tok | 1 | 89.3 (3) | 84.7 (3) | 81.3 (3) | 26.7 (3) | 2.0 (1) | 54.0 (1) |

### MimicGen

| Method | Steps | Coffee | Threading | 3-Piece |
| --- | --- | --- | --- | --- |
| A2A | 6 | 70.0 (1) | 56.0 (1) | 6.0 (1) |
| A2A-Noise | 6 | 66.0 (1) | 48.0 (1) | 4.0 (1) |
| sph30tok | 1 | 80.0 (1) | 54.0 (1) | 16.0 (1) |

## GR-1 disturbance and novel scenes

Task: Cup to drawer. The arm perturbation has magnitude 0.1 rad. Object relocation shifts the cup by 5 cm. Occlusion covers 50% for 24 steps.

### Validation scenes (50 episodes per seed)

| Method | Steps | No disturbance | Arm perturbation at step 40 | Arm perturbation at step 150 | Object relocation at step 30 | Object relocation at step 60 | Occlusion at step 40 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DDIM-UNet | 10 | 4.0 (1) | 8.0 (1) |  | 4.0 (1) |  |  |
| FM-UNet | 10 | 14.0 (1) | 10.0 (1) |  | 2.0 (1) |  |  |
| Shortcut | 1 | 2.0 (1) | 2.0 (1) |  | 2.0 (1) |  |  |
| MeanFlow | 1 | 0.0 (1) | 0.0 (1) |  | 0.0 (1) |  |  |
| VITA | 1 | 16.0 (1) | 12.0 (1) |  | 6.0 (1) |  |  |
| A2A | 6 | 14.0 (3) | 16.0 (1) |  |  |  |  |
| A2A-Noise | 6 | 34.7 (3) | 40.0 (2) |  |  |  |  |
| sph30tok | 1 | 66.7 (3) | 66.7 (3) | 40.0 (1) | 28.0 (3) | 30.0 (1) | 62.0 (1) |

### Novel scenes (150 episodes per seed)

| Method | Steps | No disturbance | Arm perturbation at step 40 | Object relocation at step 30 |
| --- | --- | --- | --- | --- |
| DDIM-UNet | 10 | 7.3 (2) | 12.0 (1) |  |
| FM-UNet | 10 | 6.7 (1) | 14.7 (1) |  |
| VITA | 1 | 9.7 (2) | 14.0 (1) |  |
| A2A | 6 | 16.4 (3) | 18.7 (1) |  |
| A2A-Noise | 6 | 41.6 (3) | 39.3 (1) | 29.0 (2) |
| sph30tok | 1 | 57.6 (3) | 53.1 (3) | 37.3 (3) |

## RoboMimic disturbance

Each seed was evaluated on 50 episodes. The arm perturbation has magnitude 0.1 rad at step 40. Object relocation shifts the object by 3 cm at step 30. Occlusion covers 50% for 24 steps from step 40.

### Can

| Method | Steps | No disturbance | Arm perturbation at step 40 | Object relocation at step 30 | Occlusion at step 40 |
| --- | --- | --- | --- | --- | --- |
| DDIM-UNet | 10 | 94.0 (1) | 44.0 (1) |  | 16.0 (1) |
| FM-UNet | 10 | 94.0 (1) | 50.0 (1) | 40.0 (1) | 20.0 (1) |
| A2A | 6 | 84.0 (2) | 29.0 (2) | 35.0 (2) | 92.0 (1) |
| A2A-Noise | 6 | 92.0 (1) | 28.0 (1) |  | 74.0 (1) |
| sph30tok | 1 | 89.3 (3) | 45.3 (3) | 51.3 (3) | 48.0 (1) |

### Square

| Method | Steps | No disturbance | Arm perturbation at step 40 | Object relocation at step 30 | Occlusion at step 40 |
| --- | --- | --- | --- | --- | --- |
| DDIM-UNet | 10 | 70.0 (1) | 42.0 (1) | 38.0 (1) | 36.0 (1) |
| FM-UNet | 10 | 76.0 (1) | 32.0 (1) |  | 20.0 (1) |
| A2A | 6 | 67.0 (2) | 28.0 (1) | 31.0 (2) | 58.0 (1) |
| A2A-Noise | 6 | 60.0 (1) | 32.0 (1) | 34.0 (1) | 48.0 (1) |
| sph30tok | 1 | 84.0 (3) | 44.0 (2) | 40.0 (1) | 50.0 (1) |

### Can-MH

| Method | Steps | No disturbance | Arm perturbation at step 40 | Object relocation at step 30 | Occlusion at step 40 |
| --- | --- | --- | --- | --- | --- |
| DDIM-UNet | 10 | 90.0 (1) | 80.0 (1) |  | 70.0 (1) |
| FM-UNet | 10 | 62.0 (1) | 52.0 (1) |  | 40.0 (1) |
| A2A | 6 | 54.7 (3) | 16.0 (1) |  | 22.0 (1) |
| A2A-Noise | 6 | 62.0 (2) | 56.0 (1) |  | 52.0 (1) |
| sph30tok | 1 | 80.0 (3) | 50.0 (1) |  | 38.0 (1) |

### Square-MH

| Method | Steps | No disturbance | Arm perturbation at step 40 | Object relocation at step 30 | Occlusion at step 40 |
| --- | --- | --- | --- | --- | --- |
| FM-UNet | 10 | 18.0 (1) | 16.0 (1) |  | 10.0 (1) |
| A2A | 6 | 0.0 (3) | 0.0 (1) |  | 0.0 (1) |
| A2A-Noise | 6 | 2.0 (1) | 10.0 (1) |  | 2.0 (1) |
| sph30tok | 1 | 25.3 (3) | 28.0 (2) |  | 6.0 (1) |
