# hexapod_v1 — Robot Description

![hexapod_v1](images/robot.png)

## Overview

| Property | Value |
|----------|-------|
| Total mass | 10.998 kg |
| Links | 70 |
| Joints | 69 (18 movable) |
| Assemblies | 7 |
| Root link | `base_link` |

## Table of Contents

- [Kinematic Tree](#kinematic-tree)
- [Link Properties](#link-properties)
- [Joint Properties](#joint-properties)
- [Assembly Breakdown](#assembly-breakdown)
- [Quick Start (ROS 2)](#quick-start-ros-2)
- [Files](#files)

## Kinematic Tree

```
base_link [BAKE]
  └─ lb_leg_servo [fixed]
    lb_coxa_servo
      └─ lb_body_coxa_revolute [revolute]
        lb_coxa_horn [BAKE]
          └─ lb_body_coxa_horn [fixed]
            lb_coxa_link
              └─ lb_coxa_femur_servo [fixed]
                lb_femur_servo
                  └─ lb_coxa_femur_revolute [revolute]
                    lb_femur_horn [BAKE]
                      └─ lb_coxa_femur_horn [fixed]
                        lb_femur_link
                          └─ lb_femur_tibia_horn [fixed]
                            lb_tibia_horn
                              └─ lb_femur_tibia_revolute [revolute]
                                lb_tibia_servo [BAKE]
                                  └─ lb_femur_tibia_servo [fixed]
                                    lb_tibia_link
                                      └─ Shield_3 [fixed]
                                        Shield_3
                                      └─ lb_tibia_tip [fixed]
                                        lb_tibia_tip
  └─ lm_leg_servo [fixed]
    lm_coxa_servo
      └─ lm_body_coxa_revolute [revolute]
        lm_coxa_horn [BAKE]
          └─ lm_body_coxa_horn [fixed]
            lm_coxa_link
              └─ lm_coxa_femur_servo [fixed]
                lm_femur_servo
                  └─ lm_coxa_femur_revolute [revolute]
                    lm_femur_horn [BAKE]
                      └─ lm_coxa_femur_horn [fixed]
                        lm_femur_link
                          └─ lm_femur_tibia_horn [fixed]
                            lm_tibia_horn
                              └─ lm_femur_tibia_revolute [revolute]
                                lm_tibia_servo [BAKE]
                                  └─ lm_femur_tibia_servo [fixed]
                                    lm_tibia_link
                                      └─ Shield_2 [fixed]
                                        Shield_2
                                      └─ lm_tibia_tip [fixed]
                                        lm_tibia_tip
  └─ lf_leg_servo [fixed]
    lf_coxa_servo
      └─ lf_body_coxa_revolute [revolute]
        lf_coxa_horn [BAKE]
          └─ lf_body_coxa_horn [fixed]
            lf_coxa_link
              └─ lf_coxa_femur_servo [fixed]
                lf_femur_servo
                  └─ lf_coxa_femur_revolute [revolute]
                    lf_femur_horn [BAKE]
                      └─ lf_coxa_femur_horn [fixed]
                        lf_femur_link
                          └─ lf_femur_tibia_horn [fixed]
                            lf_tibia_horn
                              └─ lf_femur_tibia_revolute [revolute]
                                lf_tibia_servo [BAKE]
                                  └─ lf_femur_tibia_servo [fixed]
                                    lf_tibia_link
                                      └─ Shield_1 [fixed]
                                        Shield_1
                                      └─ lf_tibia_tip [fixed]
                                        lf_tibia_tip
  └─ rf_leg_servo [fixed]
    rf_coxa_servo
      └─ rf_body_coxa_revolute [revolute]
        rf_coxa_horn [BAKE]
          └─ rf_body_coxa_horn [fixed]
            rf_coxa_link
              └─ rf_coxa_femur_servo [fixed]
                rf_femur_servo
                  └─ rf_coxa_femur_revolute [revolute]
                    rf_femur_horn [BAKE]
                      └─ rf_coxa_femur_horn [fixed]
                        rf_femur_link
                          └─ rf_femur_tibia_horn [fixed]
                            rf_tibia_horn
                              └─ rf_femur_tibia_revolute [revolute]
                                rf_tibia_servo [BAKE]
                                  └─ rf_femur_tibia_servo [fixed]
                                    rf_tibia_link
                                      └─ Shield_4 [fixed]
                                        Shield_4
                                      └─ rf_tibia_tip [fixed]
                                        rf_tibia_tip
  └─ rm_leg_servo [fixed]
    rm_coxa_servo
      └─ rm_body_coxa_revolute [revolute]
        rm_coxa_horn [BAKE]
          └─ rm_body_coxa_horn [fixed]
            rm_coxa_link
              └─ rm_coxa_femur_servo [fixed]
                rm_femur_servo
                  └─ rm_coxa_femur_revolute [revolute]
                    rm_femur_horn [BAKE]
                      └─ rm_coxa_femur_horn [fixed]
                        rm_femur_link
                          └─ rm_femur_tibia_horn [fixed]
                            rm_tibia_horn
                              └─ rm_femur_tibia_revolute [revolute]
                                rm_tibia_servo [BAKE]
                                  └─ rm_femur_tibia_servo [fixed]
                                    rm_tibia_link
                                      └─ Shield_5 [fixed]
                                        Shield_5
                                      └─ rm_tibia_tip [fixed]
                                        rm_tibia_tip
  └─ rb_leg_servo [fixed]
    rb_coxa_servo
      └─ rb_body_coxa_revolute [revolute]
        rb_coxa_horn [BAKE]
          └─ rb_body_coxa_horn [fixed]
            rb_coxa_link
              └─ rb_coxa_femur_servo [fixed]
                rb_femur_servo
                  └─ rb_coxa_femur_revolute [revolute]
                    rb_femur_horn [BAKE]
                      └─ rb_coxa_femur_horn [fixed]
                        rb_femur_link
                          └─ rb_femur_tibia_horn [fixed]
                            rb_tibia_horn
                              └─ rb_femur_tibia_revolute [revolute]
                                rb_tibia_servo [BAKE]
                                  └─ rb_femur_tibia_servo [fixed]
                                    rb_tibia_link
                                      └─ Shield_6 [fixed]
                                        Shield_6
                                      └─ rb_tibia_tip [fixed]
                                        rb_tibia_tip
  └─ lsc24_body [fixed]
    lsc24_holder
      └─ lsc24_cap [fixed]
        lsc24_cap
  └─ bottom_body [fixed]
    bottom_body
```

## Link Properties

| Link | Mass (kg) | Material | Collision | Bodies |
|------|-----------|----------|-----------|--------|
| `Shield_1` | 0.1208 | Steel | box | 1 |
| `Shield_2` | 0.1208 | Steel | box | 1 |
| `Shield_3` | 0.1208 | Steel | box | 1 |
| `Shield_4` | 0.1208 | Steel | box | 1 |
| `Shield_5` | 0.1208 | Steel | box | 1 |
| `Shield_6` | 0.1208 | Steel | box | 1 |
| `base_link` | 1.0965 | Steel | box | 1 |
| `bottom_body` | 0.2248 | Steel | box | 1 |
| `lb_coxa_horn` | 0.0051 | Steel | cylinder | 1 |
| `lb_coxa_link` | 0.1628 | Steel | box | 1 |
| `lb_coxa_servo` | 0.2739 | Steel | box | 2 |
| `lb_femur_horn` | 0.0051 | Steel | box | 1 |
| `lb_femur_link` | 0.2134 | Steel | box | 1 |
| `lb_femur_servo` | 0.2739 | Steel | box | 2 |
| `lb_tibia_horn` | 0.0051 | Steel | cylinder | 1 |
| `lb_tibia_link` | 0.1370 | Steel | box | 1 |
| `lb_tibia_servo` | 0.2739 | Steel | box | 2 |
| `lb_tibia_tip` | 0.0531 | Steel | box | 1 |
| `lf_coxa_horn` | 0.0051 | Steel | cylinder | 1 |
| `lf_coxa_link` | 0.1628 | Steel | box | 1 |
| `lf_coxa_servo` | 0.2739 | Steel | box | 2 |
| `lf_femur_horn` | 0.0051 | Steel | box | 1 |
| `lf_femur_link` | 0.2134 | Steel | box | 1 |
| `lf_femur_servo` | 0.2739 | Steel | box | 2 |
| `lf_tibia_horn` | 0.0051 | Steel | cylinder | 1 |
| `lf_tibia_link` | 0.1370 | Steel | box | 1 |
| `lf_tibia_servo` | 0.2739 | Steel | box | 2 |
| `lf_tibia_tip` | 0.0531 | Steel | box | 1 |
| `lm_coxa_horn` | 0.0051 | Steel | cylinder | 1 |
| `lm_coxa_link` | 0.1628 | Steel | box | 1 |
| `lm_coxa_servo` | 0.2739 | Steel | box | 2 |
| `lm_femur_horn` | 0.0051 | Steel | box | 1 |
| `lm_femur_link` | 0.2134 | Steel | box | 1 |
| `lm_femur_servo` | 0.2739 | Steel | box | 2 |
| `lm_tibia_horn` | 0.0051 | Steel | cylinder | 1 |
| `lm_tibia_link` | 0.1370 | Steel | box | 1 |
| `lm_tibia_servo` | 0.2739 | Steel | box | 2 |
| `lm_tibia_tip` | 0.0531 | Steel | box | 1 |
| `lsc24_cap` | 0.0768 | Steel | box | 1 |
| `lsc24_holder` | 0.4547 | Steel | box | 1 |
| `rb_coxa_horn` | 0.0051 | Steel | cylinder | 1 |
| `rb_coxa_link` | 0.1628 | Steel | cylinder | 1 |
| `rb_coxa_servo` | 0.2739 | Steel | box | 2 |
| `rb_femur_horn` | 0.0051 | Steel | box | 1 |
| `rb_femur_link` | 0.2134 | Steel | box | 1 |
| `rb_femur_servo` | 0.2739 | Steel | box | 2 |
| `rb_tibia_horn` | 0.0051 | Steel | cylinder | 1 |
| `rb_tibia_link` | 0.1370 | Steel | box | 1 |
| `rb_tibia_servo` | 0.2739 | Steel | box | 2 |
| `rb_tibia_tip` | 0.0531 | Steel | box | 1 |
| `rf_coxa_horn` | 0.0051 | Steel | cylinder | 1 |
| `rf_coxa_link` | 0.1628 | Steel | cylinder | 1 |
| `rf_coxa_servo` | 0.2739 | Steel | box | 2 |
| `rf_femur_horn` | 0.0051 | Steel | box | 1 |
| `rf_femur_link` | 0.2134 | Steel | box | 1 |
| `rf_femur_servo` | 0.2739 | Steel | box | 2 |
| `rf_tibia_horn` | 0.0051 | Steel | cylinder | 1 |
| `rf_tibia_link` | 0.1370 | Steel | box | 1 |
| `rf_tibia_servo` | 0.2739 | Steel | box | 2 |
| `rf_tibia_tip` | 0.0531 | Steel | box | 1 |
| `rm_coxa_horn` | 0.0051 | Steel | cylinder | 1 |
| `rm_coxa_link` | 0.1628 | Steel | cylinder | 1 |
| `rm_coxa_servo` | 0.2739 | Steel | box | 2 |
| `rm_femur_horn` | 0.0051 | Steel | box | 1 |
| `rm_femur_link` | 0.2134 | Steel | box | 1 |
| `rm_femur_servo` | 0.2739 | Steel | box | 2 |
| `rm_tibia_horn` | 0.0051 | Steel | cylinder | 1 |
| `rm_tibia_link` | 0.1370 | Steel | box | 1 |
| `rm_tibia_servo` | 0.2739 | Steel | box | 2 |
| `rm_tibia_tip` | 0.0531 | Steel | box | 1 |

## Joint Properties

| Joint | Type | Parent → Child | Axis | Limits |
|-------|------|---------------|------|--------|
| `Shield_1` | fixed | `lf_tibia_link` → `Shield_1` | (0,0,1) | — |
| `Shield_2` | fixed | `lm_tibia_link` → `Shield_2` | (0,0,1) | — |
| `Shield_3` | fixed | `lb_tibia_link` → `Shield_3` | (0,0,1) | — |
| `Shield_4` | fixed | `rf_tibia_link` → `Shield_4` | (0,0,1) | — |
| `Shield_5` | fixed | `rm_tibia_link` → `Shield_5` | (0,0,1) | — |
| `Shield_6` | fixed | `rb_tibia_link` → `Shield_6` | (0,0,1) | — |
| `bottom_body` | fixed | `base_link` → `bottom_body` | (0,0,1) | — |
| `lb_body_coxa_horn` | fixed | `lb_coxa_horn` → `lb_coxa_link` | (0,0,1) | — |
| `lb_body_coxa_revolute` | revolute | `lb_coxa_servo` → `lb_coxa_horn` | (0,0,1) | [-45.0°, 45.0°] |
| `lb_coxa_femur_horn` | fixed | `lb_femur_horn` → `lb_femur_link` | (0,0,1) | — |
| `lb_coxa_femur_revolute` | revolute | `lb_femur_servo` → `lb_femur_horn` | (0,0,1) | [-90.0°, 90.0°] |
| `lb_coxa_femur_servo` | fixed | `lb_coxa_link` → `lb_femur_servo` | (0,0,1) | — |
| `lb_femur_tibia_horn` | fixed | `lb_femur_link` → `lb_tibia_horn` | (0,0,1) | — |
| `lb_femur_tibia_revolute` | revolute | `lb_tibia_horn` → `lb_tibia_servo` | (0,0,1) | [-145.0°, 35.0°] |
| `lb_femur_tibia_servo` | fixed | `lb_tibia_servo` → `lb_tibia_link` | (0,0,1) | — |
| `lb_leg_servo` | fixed | `base_link` → `lb_coxa_servo` | (0,0,1) | — |
| `lb_tibia_tip` | fixed | `lb_tibia_link` → `lb_tibia_tip` | (0,0,1) | — |
| `lf_body_coxa_horn` | fixed | `lf_coxa_horn` → `lf_coxa_link` | (0,0,1) | — |
| `lf_body_coxa_revolute` | revolute | `lf_coxa_servo` → `lf_coxa_horn` | (0,0,1) | [-45.0°, 45.0°] |
| `lf_coxa_femur_horn` | fixed | `lf_femur_horn` → `lf_femur_link` | (0,0,1) | — |
| `lf_coxa_femur_revolute` | revolute | `lf_femur_servo` → `lf_femur_horn` | (0,0,1) | [-90.0°, 90.0°] |
| `lf_coxa_femur_servo` | fixed | `lf_coxa_link` → `lf_femur_servo` | (0,0,1) | — |
| `lf_femur_tibia_horn` | fixed | `lf_femur_link` → `lf_tibia_horn` | (0,0,1) | — |
| `lf_femur_tibia_revolute` | revolute | `lf_tibia_horn` → `lf_tibia_servo` | (0,0,1) | [-145.0°, 35.0°] |
| `lf_femur_tibia_servo` | fixed | `lf_tibia_servo` → `lf_tibia_link` | (0,0,1) | — |
| `lf_leg_servo` | fixed | `base_link` → `lf_coxa_servo` | (0,0,1) | — |
| `lf_tibia_tip` | fixed | `lf_tibia_link` → `lf_tibia_tip` | (0,0,1) | — |
| `lm_body_coxa_horn` | fixed | `lm_coxa_horn` → `lm_coxa_link` | (0,0,1) | — |
| `lm_body_coxa_revolute` | revolute | `lm_coxa_servo` → `lm_coxa_horn` | (0,0,1) | [-45.0°, 45.0°] |
| `lm_coxa_femur_horn` | fixed | `lm_femur_horn` → `lm_femur_link` | (0,0,1) | — |
| `lm_coxa_femur_revolute` | revolute | `lm_femur_servo` → `lm_femur_horn` | (0,0,1) | [-90.0°, 90.0°] |
| `lm_coxa_femur_servo` | fixed | `lm_coxa_link` → `lm_femur_servo` | (0,0,1) | — |
| `lm_femur_tibia_horn` | fixed | `lm_femur_link` → `lm_tibia_horn` | (0,0,1) | — |
| `lm_femur_tibia_revolute` | revolute | `lm_tibia_horn` → `lm_tibia_servo` | (0,0,1) | [-145.0°, 35.0°] |
| `lm_femur_tibia_servo` | fixed | `lm_tibia_servo` → `lm_tibia_link` | (0,0,1) | — |
| `lm_leg_servo` | fixed | `base_link` → `lm_coxa_servo` | (0,0,1) | — |
| `lm_tibia_tip` | fixed | `lm_tibia_link` → `lm_tibia_tip` | (0,0,1) | — |
| `lsc24_body` | fixed | `base_link` → `lsc24_holder` | (0,0,1) | — |
| `lsc24_cap` | fixed | `lsc24_holder` → `lsc24_cap` | (0,0,1) | — |
| `rb_body_coxa_horn` | fixed | `rb_coxa_horn` → `rb_coxa_link` | (0,0,1) | — |
| `rb_body_coxa_revolute` | revolute | `rb_coxa_servo` → `rb_coxa_horn` | (0,0,1) | [-45.0°, 45.0°] |
| `rb_coxa_femur_horn` | fixed | `rb_femur_horn` → `rb_femur_link` | (0,0,1) | — |
| `rb_coxa_femur_revolute` | revolute | `rb_femur_servo` → `rb_femur_horn` | (0,0,1) | [-95.0°, 85.0°] |
| `rb_coxa_femur_servo` | fixed | `rb_coxa_link` → `rb_femur_servo` | (0,0,1) | — |
| `rb_femur_tibia_horn` | fixed | `rb_femur_link` → `rb_tibia_horn` | (0,0,1) | — |
| `rb_femur_tibia_revolute` | revolute | `rb_tibia_horn` → `rb_tibia_servo` | (0,0,1) | [-45.0°, 135.0°] |
| `rb_femur_tibia_servo` | fixed | `rb_tibia_servo` → `rb_tibia_link` | (0,0,1) | — |
| `rb_leg_servo` | fixed | `base_link` → `rb_coxa_servo` | (0,0,1) | — |
| `rb_tibia_tip` | fixed | `rb_tibia_link` → `rb_tibia_tip` | (0,0,1) | — |
| `rf_body_coxa_horn` | fixed | `rf_coxa_horn` → `rf_coxa_link` | (0,0,1) | — |
| `rf_body_coxa_revolute` | revolute | `rf_coxa_servo` → `rf_coxa_horn` | (0,0,1) | [-45.0°, 45.0°] |
| `rf_coxa_femur_horn` | fixed | `rf_femur_horn` → `rf_femur_link` | (0,0,1) | — |
| `rf_coxa_femur_revolute` | revolute | `rf_femur_servo` → `rf_femur_horn` | (0,0,1) | [-95.0°, 85.0°] |
| `rf_coxa_femur_servo` | fixed | `rf_coxa_link` → `rf_femur_servo` | (0,0,1) | — |
| `rf_femur_tibia_horn` | fixed | `rf_femur_link` → `rf_tibia_horn` | (0,0,1) | — |
| `rf_femur_tibia_revolute` | revolute | `rf_tibia_horn` → `rf_tibia_servo` | (0,0,1) | [-45.0°, 135.0°] |
| `rf_femur_tibia_servo` | fixed | `rf_tibia_servo` → `rf_tibia_link` | (0,0,1) | — |
| `rf_leg_servo` | fixed | `base_link` → `rf_coxa_servo` | (0,0,1) | — |
| `rf_tibia_tip` | fixed | `rf_tibia_link` → `rf_tibia_tip` | (0,0,1) | — |
| `rm_body_coxa_horn` | fixed | `rm_coxa_horn` → `rm_coxa_link` | (0,0,1) | — |
| `rm_body_coxa_revolute` | revolute | `rm_coxa_servo` → `rm_coxa_horn` | (0,0,1) | [-45.0°, 45.0°] |
| `rm_coxa_femur_horn` | fixed | `rm_femur_horn` → `rm_femur_link` | (0,0,1) | — |
| `rm_coxa_femur_revolute` | revolute | `rm_femur_servo` → `rm_femur_horn` | (0,0,1) | [-95.0°, 85.0°] |
| `rm_coxa_femur_servo` | fixed | `rm_coxa_link` → `rm_femur_servo` | (0,0,1) | — |
| `rm_femur_tibia_horn` | fixed | `rm_femur_link` → `rm_tibia_horn` | (0,0,1) | — |
| `rm_femur_tibia_revolute` | revolute | `rm_tibia_horn` → `rm_tibia_servo` | (0,0,1) | [-45.0°, 135.0°] |
| `rm_femur_tibia_servo` | fixed | `rm_tibia_servo` → `rm_tibia_link` | (0,0,1) | — |
| `rm_leg_servo` | fixed | `base_link` → `rm_coxa_servo` | (0,0,1) | — |
| `rm_tibia_tip` | fixed | `rm_tibia_link` → `rm_tibia_tip` | (0,0,1) | — |

## Assembly Breakdown

### hexapod_v1

- **Links**: base_link, Shield_2, Shield_1, Shield_3, Shield_4, Shield_5, Shield_6, lsc24_cap, lsc24_holder, bottom_body
- **Total mass**: 2.578 kg

### lb_leg

- **Links**: lb_femur_link, lb_coxa_link, lb_femur_servo, lb_coxa_horn, lb_femur_horn, lb_tibia_horn, lb_tibia_link, lb_coxa_servo, lb_tibia_servo, lb_tibia_tip
- **Total mass**: 1.403 kg

### lf_leg

- **Links**: lf_femur_link, lf_coxa_link, lf_femur_servo, lf_coxa_horn, lf_femur_horn, lf_tibia_horn, lf_tibia_link, lf_coxa_servo, lf_tibia_servo, lf_tibia_tip
- **Total mass**: 1.403 kg

### lm_leg

- **Links**: lm_femur_link, lm_coxa_link, lm_femur_servo, lm_coxa_horn, lm_femur_horn, lm_tibia_horn, lm_tibia_link, lm_coxa_servo, lm_tibia_servo, lm_tibia_tip
- **Total mass**: 1.403 kg

### rb_leg

- **Links**: rb_femur_link, rb_coxa_link, rb_femur_servo, rb_coxa_horn, rb_femur_horn, rb_tibia_horn, rb_tibia_link, rb_coxa_servo, rb_tibia_servo, rb_tibia_tip
- **Total mass**: 1.403 kg

### rf_leg

- **Links**: rf_femur_link, rf_coxa_link, rf_femur_servo, rf_coxa_horn, rf_femur_horn, rf_tibia_horn, rf_tibia_link, rf_coxa_servo, rf_tibia_servo, rf_tibia_tip
- **Total mass**: 1.403 kg

### rm_leg

- **Links**: rm_femur_link, rm_coxa_link, rm_femur_servo, rm_coxa_horn, rm_femur_horn, rm_tibia_horn, rm_tibia_link, rm_coxa_servo, rm_tibia_servo, rm_tibia_tip
- **Total mass**: 1.403 kg

## Quick Start (ROS 2)

```bash
# 1. Copy package to your ROS 2 workspace
cp -r hexapod_v1_description ~/ros2_ws/src/

# 2. Build
cd ~/ros2_ws
colcon build --packages-select hexapod_v1_description
source install/setup.bash

# 3. Visualize in RViz2
ros2 launch hexapod_v1_description display.launch.py

# 4. Validate URDF structure
check_urdf install/hexapod_v1_description/share/hexapod_v1_description/urdf/hexapod_v1.urdf

# 5. Print kinematic tree
urdf_to_graphviz install/hexapod_v1_description/share/hexapod_v1_description/urdf/hexapod_v1.urdf
```

**Joint control**: The launch file includes `joint_state_publisher_gui` —
use the sliders to move revolute/prismatic joints in RViz2.

**Topic inspection**:
```bash
# See published joint states
ros2 topic echo /joint_states

# See robot description parameter
ros2 param get /robot_state_publisher robot_description
```

## Files

| Path | Description |
|------|-------------|
| `urdf/hexapod_v1.urdf.xacro` | Top-level xacro (entry point) |
| `urdf/hexapod_v1.urdf` | Flat URDF (for validation) |
| `urdf/assemblies/` | Per-assembly xacro macros |
| `meshes/` | Visual (OBJ) and collision (STL) meshes |
| `launch/display.launch.py` | Launch robot_state_publisher, RViz, and generated controllers |
| `config/joint_state.yaml` | Joint state publisher config |
| `config/ros2_controllers.yaml` | Generated ros2_control controller manager config |
| `robot_data.yaml` | Supplementary data (beyond URDF) |
| `docs/transforms.md` | Transformation matrices (KaTeX) |

## Customizing

Assemblies tagged `!dummy_` are designed to be swapped out. To replace one:

1. Create your replacement as a xacro macro with the same interface
2. Place it in `urdf/assemblies/`
3. Update the `<xacro:include>` in `urdf/hexapod_v1.urdf.xacro`
4. Update meshes in `meshes/<your_assembly>/`

The xacro prefix system (`${prefix}`) ensures link names stay unique
when multiple instances of the same assembly are used.

---
*Generated by Fusion URDF/XACRO Exporter v3.1.1*