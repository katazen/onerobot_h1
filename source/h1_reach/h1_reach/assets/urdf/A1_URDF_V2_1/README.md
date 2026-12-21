# OneRobotics A1 V2.1 — bimanual source with two grippers

Open [A1_URDF_V2_1.urdf](urdf/A1_URDF_V2_1.urdf) with `meshes/` next to
`urdf/`. No ROS package lookup is needed. This version is independent of the
[gripper-free A1_2026 models](https://github.com/katazen/onerobot_h1/tree/3db6f614c8443bd9396fcd9304cf64a519f98f2a/source/h1_reach/h1_reach/assets/urdf/A1_2026)
pinned by [Isaac Lab PR #7446](https://github.com/isaac-sim/IsaacLab/pull/7446).

## Joint map

| Part | Joint names | Count |
| --- | --- | ---: |
| Arms | `joint1-r` … `joint7-r`, `joint1-l` … `joint7-l` | 14 |
| Gripper drivers | `right_gripper_left_finger_joint`, `left_gripper_left_finger_joint` | 2 |
| Coupled fingers | Seven mimic joints per gripper | 14 |
| Rigid mounts and load frames | Two shoulder mounts, two gripper mounts, two load frames | 6 |

The tree has 37 links and 36 joints. With URDF mimic relations enabled,
16 positions are independent. Preserve the negative driver range
(−1.53198293581 to 0 rad); the coupled joints use signed multipliers.
The `left_load` and `right_load` frames each sit 0.16 m along the local Z axis
of their respective Link7. They are empty frames, not installed payloads.

## Simulation notes

- All 30 revolute joints specify zero effort and velocity limits in the export.
  Treat them as unspecified ratings. Supply verified actuator parameters for
  this revision before training. Do not copy the previous arm limits onto the grippers.
- Fix the base as appropriate for the application. At zero joint angles the
  fingers extend about 0.406 m below the root origin. Give the fingers ground
  clearance or select a raised starting pose.
- Joint names, limits, inertias, meshes and collision geometry differ from the
  previous bimanual source. Existing Reach configurations still target that
  source. Importers that ignore mimic tags require separate coupling logic.

## Provenance and checks

From this directory, run `sha256sum --check --strict SHA256SUMS` to verify
the URDF and all 35 STL files. The input URDF SHA-256 was
`df6fb7ae8dba6fddafe72b0a6a866ee5f1fe2d577b065cdcf7d4b37f65ee8133`.
Only `package://A1_URDF_V2_1/meshes/` was replaced with `../meshes/`.
All model parameters and mesh bytes are intact. The distribution contains
only the model, its meshes and documentation; it is not a ROS package.

OneRobotics A1 robot assets © 2026 OneRobotics, licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
[Source](https://github.com/katazen/onerobot_h1). No SimReady USD validation
or NVIDIA approval is claimed.
