# Transformation Matrices - hexapod_v1

Homogeneous transformation matrices between consecutive frames.
Convention: URDF RPY (XYZ extrinsic / ZYX intrinsic).

## Notation

### Frames

| Index | Link |
|-------|------|
| $L_{0}$ | base_link |
| $L_{1}$ | lb_coxa_servo |
| $L_{2}$ | lm_coxa_servo |
| $L_{3}$ | lf_coxa_servo |
| $L_{4}$ | rf_coxa_servo |
| $L_{5}$ | rm_coxa_servo |
| $L_{6}$ | rb_coxa_servo |
| $L_{7}$ | lsc24_holder |
| $L_{8}$ | bottom_body |
| $L_{9}$ | lb_coxa_horn |
| $L_{10}$ | lm_coxa_horn |
| $L_{11}$ | lf_coxa_horn |
| $L_{12}$ | rf_coxa_horn |
| $L_{13}$ | rm_coxa_horn |
| $L_{14}$ | rb_coxa_horn |
| $L_{15}$ | lsc24_cap |
| $L_{16}$ | lb_coxa_link |
| $L_{17}$ | lm_coxa_link |
| $L_{18}$ | lf_coxa_link |
| $L_{19}$ | rf_coxa_link |
| $L_{20}$ | rm_coxa_link |
| $L_{21}$ | rb_coxa_link |
| $L_{22}$ | lb_femur_servo |
| $L_{23}$ | lm_femur_servo |
| $L_{24}$ | lf_femur_servo |
| $L_{25}$ | rf_femur_servo |
| $L_{26}$ | rm_femur_servo |
| $L_{27}$ | rb_femur_servo |
| $L_{28}$ | lb_femur_horn |
| $L_{29}$ | lm_femur_horn |
| $L_{30}$ | lf_femur_horn |
| $L_{31}$ | rf_femur_horn |
| $L_{32}$ | rm_femur_horn |
| $L_{33}$ | rb_femur_horn |
| $L_{34}$ | lb_femur_link |
| $L_{35}$ | lm_femur_link |
| $L_{36}$ | lf_femur_link |
| $L_{37}$ | rf_femur_link |
| $L_{38}$ | rm_femur_link |
| $L_{39}$ | rb_femur_link |
| $L_{40}$ | lb_tibia_horn |
| $L_{41}$ | lm_tibia_horn |
| $L_{42}$ | lf_tibia_horn |
| $L_{43}$ | rf_tibia_horn |
| $L_{44}$ | rm_tibia_horn |
| $L_{45}$ | rb_tibia_horn |
| $L_{46}$ | lb_tibia_servo |
| $L_{47}$ | lm_tibia_servo |
| $L_{48}$ | lf_tibia_servo |
| $L_{49}$ | rf_tibia_servo |
| $L_{50}$ | rm_tibia_servo |
| $L_{51}$ | rb_tibia_servo |
| $L_{52}$ | lb_tibia_link |
| $L_{53}$ | lm_tibia_link |
| $L_{54}$ | lf_tibia_link |
| $L_{55}$ | rf_tibia_link |
| $L_{56}$ | rm_tibia_link |
| $L_{57}$ | rb_tibia_link |
| $L_{58}$ | Shield_3 |
| $L_{59}$ | lb_tibia_tip |
| $L_{60}$ | Shield_2 |
| $L_{61}$ | lm_tibia_tip |
| $L_{62}$ | Shield_1 |
| $L_{63}$ | lf_tibia_tip |
| $L_{64}$ | Shield_4 |
| $L_{65}$ | rf_tibia_tip |
| $L_{66}$ | Shield_5 |
| $L_{67}$ | rm_tibia_tip |
| $L_{68}$ | Shield_6 |
| $L_{69}$ | rb_tibia_tip |

### Joint Variables

| Variable | Joint | Type | From | To |
|----------|-------|------|------|----|
| $q_{1}$ | lb_body_coxa_revolute | revolute (rad) | $L_{1}$ | $L_{9}$ |
| $q_{2}$ | lm_body_coxa_revolute | revolute (rad) | $L_{2}$ | $L_{10}$ |
| $q_{3}$ | lf_body_coxa_revolute | revolute (rad) | $L_{3}$ | $L_{11}$ |
| $q_{4}$ | rf_body_coxa_revolute | revolute (rad) | $L_{4}$ | $L_{12}$ |
| $q_{5}$ | rm_body_coxa_revolute | revolute (rad) | $L_{5}$ | $L_{13}$ |
| $q_{6}$ | rb_body_coxa_revolute | revolute (rad) | $L_{6}$ | $L_{14}$ |
| $q_{7}$ | lb_coxa_femur_revolute | revolute (rad) | $L_{22}$ | $L_{28}$ |
| $q_{8}$ | lm_coxa_femur_revolute | revolute (rad) | $L_{23}$ | $L_{29}$ |
| $q_{9}$ | lf_coxa_femur_revolute | revolute (rad) | $L_{24}$ | $L_{30}$ |
| $q_{10}$ | rf_coxa_femur_revolute | revolute (rad) | $L_{25}$ | $L_{31}$ |
| $q_{11}$ | rm_coxa_femur_revolute | revolute (rad) | $L_{26}$ | $L_{32}$ |
| $q_{12}$ | rb_coxa_femur_revolute | revolute (rad) | $L_{27}$ | $L_{33}$ |
| $q_{13}$ | lb_femur_tibia_revolute | revolute (rad) | $L_{40}$ | $L_{46}$ |
| $q_{14}$ | lm_femur_tibia_revolute | revolute (rad) | $L_{41}$ | $L_{47}$ |
| $q_{15}$ | lf_femur_tibia_revolute | revolute (rad) | $L_{42}$ | $L_{48}$ |
| $q_{16}$ | rf_femur_tibia_revolute | revolute (rad) | $L_{43}$ | $L_{49}$ |
| $q_{17}$ | rm_femur_tibia_revolute | revolute (rad) | $L_{44}$ | $L_{50}$ |
| $q_{18}$ | rb_femur_tibia_revolute | revolute (rad) | $L_{45}$ | $L_{51}$ |

Shorthand: $c_i = \cos(q_i)$, $s_i = \sin(q_i)$

### Kinematic Tree

```
L0: base_link
  |-- [fixed] lb_leg_servo
  |   L1: lb_coxa_servo
  |     +-- [revolute] lb_body_coxa_revolute (q1)
  |         L9: lb_coxa_horn
  |           +-- [fixed] lb_body_coxa_horn
  |               L16: lb_coxa_link
  |                 +-- [fixed] lb_coxa_femur_servo
  |                     L22: lb_femur_servo
  |                       +-- [revolute] lb_coxa_femur_revolute (q7)
  |                           L28: lb_femur_horn
  |                             +-- [fixed] lb_coxa_femur_horn
  |                                 L34: lb_femur_link
  |                                   +-- [fixed] lb_femur_tibia_horn
  |                                       L40: lb_tibia_horn
  |                                         +-- [revolute] lb_femur_tibia_revolute (q13)
  |                                             L46: lb_tibia_servo
  |                                               +-- [fixed] lb_femur_tibia_servo
  |                                                   L52: lb_tibia_link
  |                                                     |-- [fixed] Shield_3
  |                                                     |   L58: Shield_3
  |                                                     +-- [fixed] lb_tibia_tip
  |                                                         L59: lb_tibia_tip
  |-- [fixed] lm_leg_servo
  |   L2: lm_coxa_servo
  |     +-- [revolute] lm_body_coxa_revolute (q2)
  |         L10: lm_coxa_horn
  |           +-- [fixed] lm_body_coxa_horn
  |               L17: lm_coxa_link
  |                 +-- [fixed] lm_coxa_femur_servo
  |                     L23: lm_femur_servo
  |                       +-- [revolute] lm_coxa_femur_revolute (q8)
  |                           L29: lm_femur_horn
  |                             +-- [fixed] lm_coxa_femur_horn
  |                                 L35: lm_femur_link
  |                                   +-- [fixed] lm_femur_tibia_horn
  |                                       L41: lm_tibia_horn
  |                                         +-- [revolute] lm_femur_tibia_revolute (q14)
  |                                             L47: lm_tibia_servo
  |                                               +-- [fixed] lm_femur_tibia_servo
  |                                                   L53: lm_tibia_link
  |                                                     |-- [fixed] Shield_2
  |                                                     |   L60: Shield_2
  |                                                     +-- [fixed] lm_tibia_tip
  |                                                         L61: lm_tibia_tip
  |-- [fixed] lf_leg_servo
  |   L3: lf_coxa_servo
  |     +-- [revolute] lf_body_coxa_revolute (q3)
  |         L11: lf_coxa_horn
  |           +-- [fixed] lf_body_coxa_horn
  |               L18: lf_coxa_link
  |                 +-- [fixed] lf_coxa_femur_servo
  |                     L24: lf_femur_servo
  |                       +-- [revolute] lf_coxa_femur_revolute (q9)
  |                           L30: lf_femur_horn
  |                             +-- [fixed] lf_coxa_femur_horn
  |                                 L36: lf_femur_link
  |                                   +-- [fixed] lf_femur_tibia_horn
  |                                       L42: lf_tibia_horn
  |                                         +-- [revolute] lf_femur_tibia_revolute (q15)
  |                                             L48: lf_tibia_servo
  |                                               +-- [fixed] lf_femur_tibia_servo
  |                                                   L54: lf_tibia_link
  |                                                     |-- [fixed] Shield_1
  |                                                     |   L62: Shield_1
  |                                                     +-- [fixed] lf_tibia_tip
  |                                                         L63: lf_tibia_tip
  |-- [fixed] rf_leg_servo
  |   L4: rf_coxa_servo
  |     +-- [revolute] rf_body_coxa_revolute (q4)
  |         L12: rf_coxa_horn
  |           +-- [fixed] rf_body_coxa_horn
  |               L19: rf_coxa_link
  |                 +-- [fixed] rf_coxa_femur_servo
  |                     L25: rf_femur_servo
  |                       +-- [revolute] rf_coxa_femur_revolute (q10)
  |                           L31: rf_femur_horn
  |                             +-- [fixed] rf_coxa_femur_horn
  |                                 L37: rf_femur_link
  |                                   +-- [fixed] rf_femur_tibia_horn
  |                                       L43: rf_tibia_horn
  |                                         +-- [revolute] rf_femur_tibia_revolute (q16)
  |                                             L49: rf_tibia_servo
  |                                               +-- [fixed] rf_femur_tibia_servo
  |                                                   L55: rf_tibia_link
  |                                                     |-- [fixed] Shield_4
  |                                                     |   L64: Shield_4
  |                                                     +-- [fixed] rf_tibia_tip
  |                                                         L65: rf_tibia_tip
  |-- [fixed] rm_leg_servo
  |   L5: rm_coxa_servo
  |     +-- [revolute] rm_body_coxa_revolute (q5)
  |         L13: rm_coxa_horn
  |           +-- [fixed] rm_body_coxa_horn
  |               L20: rm_coxa_link
  |                 +-- [fixed] rm_coxa_femur_servo
  |                     L26: rm_femur_servo
  |                       +-- [revolute] rm_coxa_femur_revolute (q11)
  |                           L32: rm_femur_horn
  |                             +-- [fixed] rm_coxa_femur_horn
  |                                 L38: rm_femur_link
  |                                   +-- [fixed] rm_femur_tibia_horn
  |                                       L44: rm_tibia_horn
  |                                         +-- [revolute] rm_femur_tibia_revolute (q17)
  |                                             L50: rm_tibia_servo
  |                                               +-- [fixed] rm_femur_tibia_servo
  |                                                   L56: rm_tibia_link
  |                                                     |-- [fixed] Shield_5
  |                                                     |   L66: Shield_5
  |                                                     +-- [fixed] rm_tibia_tip
  |                                                         L67: rm_tibia_tip
  |-- [fixed] rb_leg_servo
  |   L6: rb_coxa_servo
  |     +-- [revolute] rb_body_coxa_revolute (q6)
  |         L14: rb_coxa_horn
  |           +-- [fixed] rb_body_coxa_horn
  |               L21: rb_coxa_link
  |                 +-- [fixed] rb_coxa_femur_servo
  |                     L27: rb_femur_servo
  |                       +-- [revolute] rb_coxa_femur_revolute (q12)
  |                           L33: rb_femur_horn
  |                             +-- [fixed] rb_coxa_femur_horn
  |                                 L39: rb_femur_link
  |                                   +-- [fixed] rb_femur_tibia_horn
  |                                       L45: rb_tibia_horn
  |                                         +-- [revolute] rb_femur_tibia_revolute (q18)
  |                                             L51: rb_tibia_servo
  |                                               +-- [fixed] rb_femur_tibia_servo
  |                                                   L57: rb_tibia_link
  |                                                     |-- [fixed] Shield_6
  |                                                     |   L68: Shield_6
  |                                                     +-- [fixed] rb_tibia_tip
  |                                                         L69: rb_tibia_tip
  |-- [fixed] lsc24_body
  |   L7: lsc24_holder
  |     +-- [fixed] lsc24_cap
  |         L15: lsc24_cap
  +-- [fixed] bottom_body
      L8: bottom_body
```

## Transforms

## lb_leg_servo

$L_{0}$ **base_link** -> $L_{1}$ **lb_coxa_servo** (fixed)

- **origin xyz**: (0.178977, -0.04815, 0.008956) m
- **origin rpy**: (1.574582, -0.003541, 0.959931) rad

### Local Transform

$$
T^{0}_{1} = \begin{bmatrix}
0.573573 & 0.00107 & 0.819154 & 0.178977 \\
0.819147 & -0.005072 & -0.573561 & -0.04815 \\
0.003541 & 0.999987 & -0.003785 & 0.008956 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lm_leg_servo

$L_{0}$ **base_link** -> $L_{2}$ **lm_coxa_servo** (fixed)

- **origin xyz**: (0.0866, -0.034317, 0.008956) m
- **origin rpy**: (1.574582, -0.003541, 0.174533) rad

### Local Transform

$$
T^{0}_{2} = \begin{bmatrix}
0.984802 & -0.00283 & 0.17366 & 0.0866 \\
0.173647 & -0.004343 & -0.984798 & -0.034317 \\
0.003541 & 0.999987 & -0.003785 & 0.008956 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lf_leg_servo

$L_{0}$ **base_link** -> $L_{3}$ **lf_coxa_servo** (fixed)

- **origin xyz**: (0.004302, 0.051776, 0.008956) m
- **origin rpy**: (1.574582, -0.003541, -0.610865) rad

### Local Transform

$$
T^{0}_{3} = \begin{bmatrix}
0.819147 & -0.005072 & -0.573561 & 0.004302 \\
-0.573573 & -0.00107 & -0.819154 & 0.051776 \\
0.003541 & 0.999987 & -0.003785 & 0.008956 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rf_leg_servo

$L_{0}$ **base_link** -> $L_{4}$ **rf_coxa_servo** (fixed)

- **origin xyz**: (0.063967, 0.22629, 0.008956) m
- **origin rpy**: (1.574582, -0.003541, -2.181662) rad

### Local Transform

$$
T^{0}_{4} = \begin{bmatrix}
-0.573573 & -0.00107 & -0.819154 & 0.063967 \\
-0.819147 & 0.005072 & 0.573561 & 0.22629 \\
0.003541 & 0.999987 & -0.003785 & 0.008956 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rm_leg_servo

$L_{0}$ **base_link** -> $L_{5}$ **rm_coxa_servo** (fixed)

- **origin xyz**: (0.156321, 0.212433, 0.008956) m
- **origin rpy**: (1.574582, -0.003541, -2.96706) rad

### Local Transform

$$
T^{0}_{5} = \begin{bmatrix}
-0.984802 & 0.00283 & -0.17366 & 0.156321 \\
-0.173647 & 0.004343 & 0.984798 & 0.212433 \\
0.003541 & 0.999987 & -0.003785 & 0.008956 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rb_leg_servo

$L_{0}$ **base_link** -> $L_{6}$ **rb_coxa_servo** (fixed)

- **origin xyz**: (0.238597, 0.126364, 0.008956) m
- **origin rpy**: (1.574582, -0.003541, 2.530727) rad

### Local Transform

$$
T^{0}_{6} = \begin{bmatrix}
-0.819147 & 0.005072 & 0.573561 & 0.238597 \\
0.573573 & 0.00107 & 0.819154 & 0.126364 \\
0.003541 & 0.999987 & -0.003785 & 0.008956 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lsc24_body

$L_{0}$ **base_link** -> $L_{7}$ **lsc24_holder** (fixed)

- **origin xyz**: (0.121323, 0.08921, 0.031411) m
- **origin rpy**: (0, 0, 0) rad

### Local Transform

$$
T^{0}_{7} = \begin{bmatrix}
1 & 0 & 0 & 0.121323 \\
0 & 1 & 0 & 0.08921 \\
0 & 0 & 1 & 0.031411 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## bottom_body

$L_{0}$ **base_link** -> $L_{8}$ **bottom_body** (fixed)

- **origin xyz**: (0.127245, 0.087461, 0.114654) m
- **origin rpy**: (0, 0, -3.141593) rad

### Local Transform

$$
T^{0}_{8} = \begin{bmatrix}
-1 & 0 & 0 & 0.127245 \\
0 & -1 & 0 & 0.087461 \\
0 & 0 & 1 & 0.114654 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lb_body_coxa_revolute

$L_{1}$ **lb_coxa_servo** -> $L_{9}$ **lb_coxa_horn** (revolute)
  Variable: $q_{1}$

- **origin xyz**: (-0.025201, 0.039854, -0.129611) m
- **origin rpy**: (-1.577396, -0.959934, 0.001865) rad
- **axis**: (0, 0, 1)
- **limits**: [-0.785398, 0.785398] rad ([-45deg, 45deg])

### Local Transform

$T^{1}_{9}(q_{1}) = T_{fixed} \cdot R_{axis}(q_{1})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.573573 & 0.819147 & 0.003541 & -0.025201 \\
0.00107 & -0.005072 & 0.999987 & 0.039854 \\
0.819154 & -0.573561 & -0.003785 & -0.129611 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{1}) = \begin{bmatrix}
c_{1} & -s_{1} & 0 & 0 \\
s_{1} & c_{1} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lm_body_coxa_revolute

$L_{2}$ **lm_coxa_servo** -> $L_{10}$ **lm_coxa_horn** (revolute)
  Variable: $q_{2}$

- **origin xyz**: (-0.025201, 0.039854, -0.129611) m
- **origin rpy**: (-1.57464, -0.174545, -0.002874) rad
- **axis**: (0, 0, 1)
- **limits**: [-0.785398, 0.785398] rad ([-45deg, 45deg])

### Local Transform

$T^{2}_{10}(q_{2}) = T_{fixed} \cdot R_{axis}(q_{2})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.984802 & 0.173647 & 0.003541 & -0.025201 \\
-0.00283 & -0.004343 & 0.999987 & 0.039854 \\
0.17366 & -0.984798 & -0.003785 & -0.129611 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{2}) = \begin{bmatrix}
c_{2} & -s_{2} & 0 & 0 \\
s_{2} & c_{2} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lf_body_coxa_revolute

$L_{3}$ **lf_coxa_servo** -> $L_{11}$ **lf_coxa_horn** (revolute)
  Variable: $q_{3}$

- **origin xyz**: (-0.025201, 0.039854, -0.129611) m
- **origin rpy**: (-1.575417, 0.610847, -0.006192) rad
- **axis**: (0, 0, 1)
- **limits**: [-0.785398, 0.785398] rad ([-45deg, 45deg])

### Local Transform

$T^{3}_{11}(q_{3}) = T_{fixed} \cdot R_{axis}(q_{3})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.819147 & -0.573573 & 0.003541 & -0.025201 \\
-0.005072 & -0.00107 & 0.999987 & 0.039854 \\
-0.573561 & -0.819154 & -0.003785 & -0.129611 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{3}) = \begin{bmatrix}
c_{3} & -s_{3} & 0 & 0 \\
s_{3} & c_{3} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rf_body_coxa_revolute

$L_{4}$ **rf_coxa_servo** -> $L_{12}$ **rf_coxa_horn** (revolute)
  Variable: $q_{4}$

- **origin xyz**: (-0.025201, 0.039854, -0.129611) m
- **origin rpy**: (1.577396, 0.959934, -3.139728) rad
- **axis**: (0, 0, 1)
- **limits**: [-0.785398, 0.785398] rad ([-45deg, 45deg])

### Local Transform

$T^{4}_{12}(q_{4}) = T_{fixed} \cdot R_{axis}(q_{4})$ where:

$$
T_{fixed} = \begin{bmatrix}
-0.573573 & -0.819147 & 0.003541 & -0.025201 \\
-0.00107 & 0.005072 & 0.999987 & 0.039854 \\
-0.819154 & 0.573561 & -0.003785 & -0.129611 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{4}) = \begin{bmatrix}
c_{4} & -s_{4} & 0 & 0 \\
s_{4} & c_{4} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rm_body_coxa_revolute

$L_{5}$ **rm_coxa_servo** -> $L_{13}$ **rm_coxa_horn** (revolute)
  Variable: $q_{5}$

- **origin xyz**: (-0.025201, 0.039854, -0.129611) m
- **origin rpy**: (1.57464, 0.174545, 3.138719) rad
- **axis**: (0, 0, 1)
- **limits**: [-0.785398, 0.785398] rad ([-45deg, 45deg])

### Local Transform

$T^{5}_{13}(q_{5}) = T_{fixed} \cdot R_{axis}(q_{5})$ where:

$$
T_{fixed} = \begin{bmatrix}
-0.984802 & -0.173647 & 0.003541 & -0.025201 \\
0.00283 & 0.004343 & 0.999987 & 0.039854 \\
-0.17366 & 0.984798 & -0.003785 & -0.129611 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{5}) = \begin{bmatrix}
c_{5} & -s_{5} & 0 & 0 \\
s_{5} & c_{5} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rb_body_coxa_revolute

$L_{6}$ **rb_coxa_servo** -> $L_{14}$ **rb_coxa_horn** (revolute)
  Variable: $q_{6}$

- **origin xyz**: (-0.025201, 0.039854, -0.129611) m
- **origin rpy**: (1.575417, -0.610847, 3.135401) rad
- **axis**: (0, 0, 1)
- **limits**: [-0.785398, 0.785398] rad ([-45deg, 45deg])

### Local Transform

$T^{6}_{14}(q_{6}) = T_{fixed} \cdot R_{axis}(q_{6})$ where:

$$
T_{fixed} = \begin{bmatrix}
-0.819147 & 0.573573 & 0.003541 & -0.025201 \\
0.005072 & 0.00107 & 0.999987 & 0.039854 \\
0.573561 & 0.819154 & -0.003785 & -0.129611 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{6}) = \begin{bmatrix}
c_{6} & -s_{6} & 0 & 0 \\
s_{6} & c_{6} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lsc24_cap

$L_{7}$ **lsc24_holder** -> $L_{15}$ **lsc24_cap** (fixed)

- **origin xyz**: (0, 0, 0.010257) m
- **origin rpy**: (0, 0, 0) rad

### Local Transform

$$
T^{7}_{15} = \begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0.010257 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lb_body_coxa_horn

$L_{9}$ **lb_coxa_horn** -> $L_{16}$ **lb_coxa_link** (fixed)

- **origin xyz**: (0.109148, -0.04159, -0.051532) m
- **origin rpy**: (1.567011, 0.003541, -2.181662) rad

### Local Transform

$$
T^{9}_{16} = \begin{bmatrix}
-0.573573 & 0.00107 & -0.819154 & 0.109148 \\
-0.819147 & -0.005072 & 0.573561 & -0.04159 \\
-0.003541 & 0.999987 & 0.003785 & -0.051532 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lm_body_coxa_horn

$L_{10}$ **lm_coxa_horn** -> $L_{17}$ **lm_coxa_link** (fixed)

- **origin xyz**: (0.04777, -0.106588, -0.051532) m
- **origin rpy**: (1.567011, 0.003541, -2.96706) rad

### Local Transform

$$
T^{10}_{17} = \begin{bmatrix}
-0.984802 & -0.00283 & -0.17366 & 0.04777 \\
-0.173647 & -0.004343 & 0.984798 & -0.106588 \\
-0.003541 & 0.999987 & 0.003785 & -0.051532 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lf_body_coxa_horn

$L_{11}$ **lf_coxa_horn** -> $L_{18}$ **lf_coxa_link** (fixed)

- **origin xyz**: (-0.04159, -0.109148, -0.051532) m
- **origin rpy**: (1.567011, 0.003541, 2.530727) rad

### Local Transform

$$
T^{11}_{18} = \begin{bmatrix}
-0.819147 & -0.005072 & 0.573561 & -0.04159 \\
0.573573 & -0.00107 & 0.819154 & -0.109148 \\
-0.003541 & 0.999987 & 0.003785 & -0.051532 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rf_body_coxa_horn

$L_{12}$ **rf_coxa_horn** -> $L_{19}$ **rf_coxa_link** (fixed)

- **origin xyz**: (0.016545, -0.049346, -0.096442) m
- **origin rpy**: (1.564274, -0.001507, 0.959931) rad

### Local Transform

$$
T^{12}_{19} = \begin{bmatrix}
0.573576 & -0.006207 & 0.819129 & 0.016545 \\
0.819151 & 0.002507 & -0.573572 & -0.049346 \\
0.001507 & 0.999978 & 0.006523 & -0.096442 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rm_body_coxa_horn

$L_{13}$ **rm_coxa_horn** -> $L_{20}$ **rm_coxa_link** (fixed)

- **origin xyz**: (-0.023193, -0.046592, -0.096442) m
- **origin rpy**: (1.564274, -0.001507, 0.174533) rad

### Local Transform

$$
T^{13}_{20} = \begin{bmatrix}
0.984807 & -0.002617 & 0.173635 & -0.023193 \\
0.173648 & 0.006162 & -0.984789 & -0.046592 \\
0.001507 & 0.999978 & 0.006523 & -0.096442 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rb_body_coxa_horn

$L_{14}$ **rb_coxa_horn** -> $L_{21}$ **rb_coxa_link** (fixed)

- **origin xyz**: (-0.049346, -0.016545, -0.096442) m
- **origin rpy**: (1.564274, -0.001507, -0.610865) rad

### Local Transform

$$
T^{14}_{21} = \begin{bmatrix}
0.819151 & 0.002507 & -0.573572 & -0.049346 \\
-0.573576 & 0.006207 & -0.819129 & -0.016545 \\
0.001507 & 0.999978 & 0.006523 & -0.096442 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lb_coxa_femur_servo

$L_{16}$ **lb_coxa_link** -> $L_{22}$ **lb_femur_servo** (fixed)

- **origin xyz**: (0.055007, 0.026783, 0.023301) m
- **origin rpy**: (-3.116324, 1.570735, -1.545175) rad

### Local Transform

$$
T^{16}_{22} = \begin{bmatrix}
0.000002 & -1 & -0.000352 & 0.055007 \\
-0.000061 & -0.000352 & 1 & 0.026783 \\
-1 & -0.000002 & -0.000061 & 0.023301 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lm_coxa_femur_servo

$L_{17}$ **lm_coxa_link** -> $L_{23}$ **lm_femur_servo** (fixed)

- **origin xyz**: (0.055007, 0.026783, 0.023301) m
- **origin rpy**: (-3.116324, 1.570735, -1.545175) rad

### Local Transform

$$
T^{17}_{23} = \begin{bmatrix}
0.000002 & -1 & -0.000352 & 0.055007 \\
-0.000061 & -0.000352 & 1 & 0.026783 \\
-1 & -0.000002 & -0.000061 & 0.023301 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lf_coxa_femur_servo

$L_{18}$ **lf_coxa_link** -> $L_{24}$ **lf_femur_servo** (fixed)

- **origin xyz**: (0.055007, 0.026783, 0.023301) m
- **origin rpy**: (-3.116324, 1.570735, -1.545175) rad

### Local Transform

$$
T^{18}_{24} = \begin{bmatrix}
0.000002 & -1 & -0.000352 & 0.055007 \\
-0.000061 & -0.000352 & 1 & 0.026783 \\
-1 & -0.000002 & -0.000061 & 0.023301 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rf_coxa_femur_servo

$L_{19}$ **rf_coxa_link** -> $L_{25}$ **rf_femur_servo** (fixed)

- **origin xyz**: (0.127533, 0.070813, 0.070684) m
- **origin rpy**: (0.571648, -1.558059, -2.142803) rad

### Local Transform

$$
T^{19}_{25} = \begin{bmatrix}
-0.006895 & 0.999976 & 0.000322 & 0.127533 \\
-0.010709 & -0.000395 & 0.999943 & 0.070813 \\
0.999919 & 0.006891 & 0.010712 & 0.070684 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rm_coxa_femur_servo

$L_{20}$ **rm_coxa_link** -> $L_{26}$ **rm_femur_servo** (fixed)

- **origin xyz**: (0.127533, 0.070813, 0.070684) m
- **origin rpy**: (0.571648, -1.558059, -2.142803) rad

### Local Transform

$$
T^{20}_{26} = \begin{bmatrix}
-0.006895 & 0.999976 & 0.000322 & 0.127533 \\
-0.010709 & -0.000395 & 0.999943 & 0.070813 \\
0.999919 & 0.006891 & 0.010712 & 0.070684 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rb_coxa_femur_servo

$L_{21}$ **rb_coxa_link** -> $L_{27}$ **rb_femur_servo** (fixed)

- **origin xyz**: (0.127533, 0.070813, 0.070684) m
- **origin rpy**: (0.571648, -1.558059, -2.142803) rad

### Local Transform

$$
T^{21}_{27} = \begin{bmatrix}
-0.006895 & 0.999976 & 0.000322 & 0.127533 \\
-0.010709 & -0.000395 & 0.999943 & 0.070813 \\
0.999919 & 0.006891 & 0.010712 & 0.070684 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lb_coxa_femur_revolute

$L_{22}$ **lb_femur_servo** -> $L_{28}$ **lb_femur_horn** (revolute)
  Variable: $q_{7}$

- **origin xyz**: (-0.126136, -0.03103, -0.014328) m
- **origin rpy**: (-1.575129, 0.002487, 1.399698) rad
- **axis**: (0, 0, 1)
- **limits**: [-1.570796, 1.570796] rad ([-90deg, 90deg])

### Local Transform

$T^{22}_{28}(q_{7}) = T_{fixed} \cdot R_{axis}(q_{7})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.170265 & 0.003846 & -0.985391 & -0.126136 \\
0.985395 & -0.003189 & 0.170253 & -0.03103 \\
-0.002487 & -0.999988 & -0.004333 & -0.014328 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{7}) = \begin{bmatrix}
c_{7} & -s_{7} & 0 & 0 \\
s_{7} & c_{7} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lm_coxa_femur_revolute

$L_{23}$ **lm_femur_servo** -> $L_{29}$ **lm_femur_horn** (revolute)
  Variable: $q_{8}$

- **origin xyz**: (-0.126136, -0.03103, -0.014328) m
- **origin rpy**: (-1.575129, 0.002487, 1.399698) rad
- **axis**: (0, 0, 1)
- **limits**: [-1.570796, 1.570796] rad ([-90deg, 90deg])

### Local Transform

$T^{23}_{29}(q_{8}) = T_{fixed} \cdot R_{axis}(q_{8})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.170265 & 0.003846 & -0.985391 & -0.126136 \\
0.985395 & -0.003189 & 0.170253 & -0.03103 \\
-0.002487 & -0.999988 & -0.004333 & -0.014328 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{8}) = \begin{bmatrix}
c_{8} & -s_{8} & 0 & 0 \\
s_{8} & c_{8} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lf_coxa_femur_revolute

$L_{24}$ **lf_femur_servo** -> $L_{30}$ **lf_femur_horn** (revolute)
  Variable: $q_{9}$

- **origin xyz**: (-0.126136, -0.03103, -0.014328) m
- **origin rpy**: (-1.575129, 0.002487, 1.399698) rad
- **axis**: (0, 0, 1)
- **limits**: [-1.570796, 1.570796] rad ([-90deg, 90deg])

### Local Transform

$T^{24}_{30}(q_{9}) = T_{fixed} \cdot R_{axis}(q_{9})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.170265 & 0.003846 & -0.985391 & -0.126136 \\
0.985395 & -0.003189 & 0.170253 & -0.03103 \\
-0.002487 & -0.999988 & -0.004333 & -0.014328 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{9}) = \begin{bmatrix}
c_{9} & -s_{9} & 0 & 0 \\
s_{9} & c_{9} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rf_coxa_femur_revolute

$L_{25}$ **rf_femur_servo** -> $L_{31}$ **rf_femur_horn** (revolute)
  Variable: $q_{10}$

- **origin xyz**: (-0.126136, -0.03103, -0.014328) m
- **origin rpy**: (-1.575129, 0.000425, 1.399707) rad
- **axis**: (0, 0, 1)
- **limits**: [-1.658063, 1.48353] rad ([-95deg, 85deg])

### Local Transform

$T^{25}_{31}(q_{10}) = T_{fixed} \cdot R_{axis}(q_{10})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.170256 & 0.004197 & -0.985391 & -0.126136 \\
0.9854 & -0.001156 & 0.170253 & -0.03103 \\
-0.000425 & -0.999991 & -0.004333 & -0.014328 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{10}) = \begin{bmatrix}
c_{10} & -s_{10} & 0 & 0 \\
s_{10} & c_{10} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rm_coxa_femur_revolute

$L_{26}$ **rm_femur_servo** -> $L_{32}$ **rm_femur_horn** (revolute)
  Variable: $q_{11}$

- **origin xyz**: (-0.126136, -0.03103, -0.014328) m
- **origin rpy**: (-1.575129, 0.000425, 1.399707) rad
- **axis**: (0, 0, 1)
- **limits**: [-1.658063, 1.48353] rad ([-95deg, 85deg])

### Local Transform

$T^{26}_{32}(q_{11}) = T_{fixed} \cdot R_{axis}(q_{11})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.170256 & 0.004197 & -0.985391 & -0.126136 \\
0.9854 & -0.001156 & 0.170253 & -0.03103 \\
-0.000425 & -0.999991 & -0.004333 & -0.014328 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{11}) = \begin{bmatrix}
c_{11} & -s_{11} & 0 & 0 \\
s_{11} & c_{11} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rb_coxa_femur_revolute

$L_{27}$ **rb_femur_servo** -> $L_{33}$ **rb_femur_horn** (revolute)
  Variable: $q_{12}$

- **origin xyz**: (-0.126136, -0.03103, -0.014328) m
- **origin rpy**: (-1.575129, 0.000425, 1.399707) rad
- **axis**: (0, 0, 1)
- **limits**: [-1.658063, 1.48353] rad ([-95deg, 85deg])

### Local Transform

$T^{27}_{33}(q_{12}) = T_{fixed} \cdot R_{axis}(q_{12})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.170256 & 0.004197 & -0.985391 & -0.126136 \\
0.9854 & -0.001156 & 0.170253 & -0.03103 \\
-0.000425 & -0.999991 & -0.004333 & -0.014328 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{12}) = \begin{bmatrix}
c_{12} & -s_{12} & 0 & 0 \\
s_{12} & c_{12} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lb_coxa_femur_horn

$L_{28}$ **lb_femur_horn** -> $L_{34}$ **lb_femur_link** (fixed)

- **origin xyz**: (0.032516, 0.02162, -0.111995) m
- **origin rpy**: (1.563205, -0.963363, -1.984542) rad

### Local Transform

$$
T^{28}_{34} = \begin{bmatrix}
-0.22947 & 0.337065 & -0.913089 & 0.032516 \\
-0.522602 & 0.748757 & 0.407738 & 0.02162 \\
0.821115 & 0.570746 & 0.004333 & -0.111995 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lm_coxa_femur_horn

$L_{29}$ **lm_femur_horn** -> $L_{35}$ **lm_femur_link** (fixed)

- **origin xyz**: (0.032516, 0.02162, -0.111995) m
- **origin rpy**: (1.563205, -0.963363, -1.984542) rad

### Local Transform

$$
T^{29}_{35} = \begin{bmatrix}
-0.22947 & 0.337065 & -0.913089 & 0.032516 \\
-0.522602 & 0.748757 & 0.407738 & 0.02162 \\
0.821115 & 0.570746 & 0.004333 & -0.111995 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lf_coxa_femur_horn

$L_{30}$ **lf_femur_horn** -> $L_{36}$ **lf_femur_link** (fixed)

- **origin xyz**: (0.032516, 0.02162, -0.111995) m
- **origin rpy**: (1.563205, -0.963363, -1.984542) rad

### Local Transform

$$
T^{30}_{36} = \begin{bmatrix}
-0.22947 & 0.337065 & -0.913089 & 0.032516 \\
-0.522602 & 0.748757 & 0.407738 & 0.02162 \\
0.821115 & 0.570746 & 0.004333 & -0.111995 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rf_coxa_femur_horn

$L_{31}$ **rf_femur_horn** -> $L_{37}$ **rf_femur_link** (fixed)

- **origin xyz**: (-0.032472, -0.021687, -0.111995) m
- **origin rpy**: (1.563205, -0.963363, 1.159113) rad

### Local Transform

$$
T^{31}_{37} = \begin{bmatrix}
0.228392 & -0.33552 & 0.913928 & -0.032472 \\
0.523074 & -0.74945 & -0.405854 & -0.021687 \\
0.821115 & 0.570746 & 0.004333 & -0.111995 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rm_coxa_femur_horn

$L_{32}$ **rm_femur_horn** -> $L_{38}$ **rm_femur_link** (fixed)

- **origin xyz**: (-0.032472, -0.021687, -0.111995) m
- **origin rpy**: (1.563205, -0.963363, 1.159113) rad

### Local Transform

$$
T^{32}_{38} = \begin{bmatrix}
0.228392 & -0.33552 & 0.913928 & -0.032472 \\
0.523074 & -0.74945 & -0.405854 & -0.021687 \\
0.821115 & 0.570746 & 0.004333 & -0.111995 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rb_coxa_femur_horn

$L_{33}$ **rb_femur_horn** -> $L_{39}$ **rb_femur_link** (fixed)

- **origin xyz**: (-0.032472, -0.021687, -0.111995) m
- **origin rpy**: (1.563205, -0.963363, 1.159113) rad

### Local Transform

$$
T^{33}_{39} = \begin{bmatrix}
0.228392 & -0.33552 & 0.913928 & -0.032472 \\
0.523074 & -0.74945 & -0.405854 & -0.021687 \\
0.821115 & 0.570746 & 0.004333 & -0.111995 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lb_femur_tibia_horn

$L_{34}$ **lb_femur_link** -> $L_{40}$ **lb_tibia_horn** (fixed)

- **origin xyz**: (0.082474, 0.001384, 0.005179) m
- **origin rpy**: (1.570775, -0.006219, 2.181689) rad

### Local Transform

$$
T^{34}_{40} = \begin{bmatrix}
-0.573587 & 0.003549 & 0.819137 & 0.082474 \\
0.819121 & -0.005106 & 0.573598 & 0.001384 \\
0.006219 & 0.999981 & 0.000022 & 0.005179 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lm_femur_tibia_horn

$L_{35}$ **lm_femur_link** -> $L_{41}$ **lm_tibia_horn** (fixed)

- **origin xyz**: (0.082474, 0.001384, 0.005179) m
- **origin rpy**: (1.570775, -0.006219, 2.181689) rad

### Local Transform

$$
T^{35}_{41} = \begin{bmatrix}
-0.573587 & 0.003549 & 0.819137 & 0.082474 \\
0.819121 & -0.005106 & 0.573598 & 0.001384 \\
0.006219 & 0.999981 & 0.000022 & 0.005179 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lf_femur_tibia_horn

$L_{36}$ **lf_femur_link** -> $L_{42}$ **lf_tibia_horn** (fixed)

- **origin xyz**: (0.082474, 0.001384, 0.005179) m
- **origin rpy**: (1.570775, -0.006219, 2.181689) rad

### Local Transform

$$
T^{36}_{42} = \begin{bmatrix}
-0.573587 & 0.003549 & 0.819137 & 0.082474 \\
0.819121 & -0.005106 & 0.573598 & 0.001384 \\
0.006219 & 0.999981 & 0.000022 & 0.005179 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rf_femur_tibia_horn

$L_{37}$ **rf_femur_link** -> $L_{43}$ **rf_tibia_horn** (fixed)

- **origin xyz**: (0.039324, 0.062472, 0.135699) m
- **origin rpy**: (-0.671294, -1.560828, -1.858542) rad

### Local Transform

$$
T^{37}_{43} = \begin{bmatrix}
-0.002829 & 0.574315 & 0.81863 & 0.039324 \\
-0.009558 & -0.818611 & 0.574269 & 0.062472 \\
0.99995 & -0.0062 & 0.007805 & 0.135699 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rm_femur_tibia_horn

$L_{38}$ **rm_femur_link** -> $L_{44}$ **rm_tibia_horn** (fixed)

- **origin xyz**: (0.039324, 0.062472, 0.135699) m
- **origin rpy**: (-0.671294, -1.560828, -1.858542) rad

### Local Transform

$$
T^{38}_{44} = \begin{bmatrix}
-0.002829 & 0.574315 & 0.81863 & 0.039324 \\
-0.009558 & -0.818611 & 0.574269 & 0.062472 \\
0.99995 & -0.0062 & 0.007805 & 0.135699 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rb_femur_tibia_horn

$L_{39}$ **rb_femur_link** -> $L_{45}$ **rb_tibia_horn** (fixed)

- **origin xyz**: (0.039324, 0.062472, 0.135699) m
- **origin rpy**: (-0.671294, -1.560828, -1.858542) rad

### Local Transform

$$
T^{39}_{45} = \begin{bmatrix}
-0.002829 & 0.574315 & 0.81863 & 0.039324 \\
-0.009558 & -0.818611 & 0.574269 & 0.062472 \\
0.99995 & -0.0062 & 0.007805 & 0.135699 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lb_femur_tibia_revolute

$L_{40}$ **lb_tibia_horn** -> $L_{46}$ **lb_tibia_servo** (revolute)
  Variable: $q_{13}$

- **origin xyz**: (-0.027445, 0.102874, 0.042922) m
- **origin rpy**: (0.001412, -0.005353, -1.157047) rad
- **axis**: (0, 0, 1)
- **limits**: [-2.530727, 0.610865] rad ([-145deg, 35deg])

### Local Transform

$T^{40}_{46}(q_{13}) = T_{fixed} \cdot R_{axis}(q_{13})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.40204 & 0.915616 & -0.003445 & -0.027445 \\
-0.915607 & 0.402052 & 0.004333 & 0.102874 \\
0.005352 & 0.001412 & 0.999985 & 0.042922 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{13}) = \begin{bmatrix}
c_{13} & -s_{13} & 0 & 0 \\
s_{13} & c_{13} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lm_femur_tibia_revolute

$L_{41}$ **lm_tibia_horn** -> $L_{47}$ **lm_tibia_servo** (revolute)
  Variable: $q_{14}$

- **origin xyz**: (-0.027445, 0.102874, 0.042922) m
- **origin rpy**: (0.001412, -0.005353, -1.157047) rad
- **axis**: (0, 0, 1)
- **limits**: [-2.530727, 0.610865] rad ([-145deg, 35deg])

### Local Transform

$T^{41}_{47}(q_{14}) = T_{fixed} \cdot R_{axis}(q_{14})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.40204 & 0.915616 & -0.003445 & -0.027445 \\
-0.915607 & 0.402052 & 0.004333 & 0.102874 \\
0.005352 & 0.001412 & 0.999985 & 0.042922 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{14}) = \begin{bmatrix}
c_{14} & -s_{14} & 0 & 0 \\
s_{14} & c_{14} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lf_femur_tibia_revolute

$L_{42}$ **lf_tibia_horn** -> $L_{48}$ **lf_tibia_servo** (revolute)
  Variable: $q_{15}$

- **origin xyz**: (-0.027445, 0.102874, 0.042922) m
- **origin rpy**: (0.001412, -0.005353, -1.157047) rad
- **axis**: (0, 0, 1)
- **limits**: [-2.530727, 0.610865] rad ([-145deg, 35deg])

### Local Transform

$T^{42}_{48}(q_{15}) = T_{fixed} \cdot R_{axis}(q_{15})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.40204 & 0.915616 & -0.003445 & -0.027445 \\
-0.915607 & 0.402052 & 0.004333 & 0.102874 \\
0.005352 & 0.001412 & 0.999985 & 0.042922 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{15}) = \begin{bmatrix}
c_{15} & -s_{15} & 0 & 0 \\
s_{15} & c_{15} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rf_femur_tibia_revolute

$L_{43}$ **rf_tibia_horn** -> $L_{49}$ **rf_tibia_servo** (revolute)
  Variable: $q_{16}$

- **origin xyz**: (-0.027445, 0.102874, 0.042922) m
- **origin rpy**: (-0.00535, -0.001423, 0.411695) rad
- **axis**: (0, 0, 1)
- **limits**: [-0.785398, 2.356194] rad ([-45deg, 135deg])

### Local Transform

$T^{43}_{49}(q_{16}) = T_{fixed} \cdot R_{axis}(q_{16})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.916443 & -0.40015 & -0.003445 & -0.027445 \\
0.400163 & 0.916434 & 0.004333 & 0.102874 \\
0.001423 & -0.00535 & 0.999985 & 0.042922 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{16}) = \begin{bmatrix}
c_{16} & -s_{16} & 0 & 0 \\
s_{16} & c_{16} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rm_femur_tibia_revolute

$L_{44}$ **rm_tibia_horn** -> $L_{50}$ **rm_tibia_servo** (revolute)
  Variable: $q_{17}$

- **origin xyz**: (-0.027445, 0.102874, 0.042922) m
- **origin rpy**: (-0.00535, -0.001423, 0.411695) rad
- **axis**: (0, 0, 1)
- **limits**: [-0.785398, 2.356194] rad ([-45deg, 135deg])

### Local Transform

$T^{44}_{50}(q_{17}) = T_{fixed} \cdot R_{axis}(q_{17})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.916443 & -0.40015 & -0.003445 & -0.027445 \\
0.400163 & 0.916434 & 0.004333 & 0.102874 \\
0.001423 & -0.00535 & 0.999985 & 0.042922 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{17}) = \begin{bmatrix}
c_{17} & -s_{17} & 0 & 0 \\
s_{17} & c_{17} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rb_femur_tibia_revolute

$L_{45}$ **rb_tibia_horn** -> $L_{51}$ **rb_tibia_servo** (revolute)
  Variable: $q_{18}$

- **origin xyz**: (-0.027445, 0.102874, 0.042922) m
- **origin rpy**: (-0.00535, -0.001423, 0.411695) rad
- **axis**: (0, 0, 1)
- **limits**: [-0.785398, 2.356194] rad ([-45deg, 135deg])

### Local Transform

$T^{45}_{51}(q_{18}) = T_{fixed} \cdot R_{axis}(q_{18})$ where:

$$
T_{fixed} = \begin{bmatrix}
0.916443 & -0.40015 & -0.003445 & -0.027445 \\
0.400163 & 0.916434 & 0.004333 & 0.102874 \\
0.001423 & -0.00535 & 0.999985 & 0.042922 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_{axis}(q_{18}) = \begin{bmatrix}
c_{18} & -s_{18} & 0 & 0 \\
s_{18} & c_{18} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lb_femur_tibia_servo

$L_{46}$ **lb_tibia_servo** -> $L_{52}$ **lb_tibia_link** (fixed)

- **origin xyz**: (-0.021606, 0.072097, 0.012743) m
- **origin rpy**: (-0.047797, 1.479982, -0.108313) rad

### Local Transform

$$
T^{46}_{52} = \begin{bmatrix}
0.090158 & 0.060675 & 0.994077 & -0.021606 \\
-0.009804 & 0.998148 & -0.060034 & 0.072097 \\
-0.995879 & -0.004333 & 0.090586 & 0.012743 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lm_femur_tibia_servo

$L_{47}$ **lm_tibia_servo** -> $L_{53}$ **lm_tibia_link** (fixed)

- **origin xyz**: (-0.021606, 0.072097, 0.012743) m
- **origin rpy**: (-0.047797, 1.479982, -0.108313) rad

### Local Transform

$$
T^{47}_{53} = \begin{bmatrix}
0.090158 & 0.060675 & 0.994077 & -0.021606 \\
-0.009804 & 0.998148 & -0.060034 & 0.072097 \\
-0.995879 & -0.004333 & 0.090586 & 0.012743 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lf_femur_tibia_servo

$L_{48}$ **lf_tibia_servo** -> $L_{54}$ **lf_tibia_link** (fixed)

- **origin xyz**: (-0.021606, 0.072097, 0.012743) m
- **origin rpy**: (-0.047797, 1.479982, -0.108313) rad

### Local Transform

$$
T^{48}_{54} = \begin{bmatrix}
0.090158 & 0.060675 & 0.994077 & -0.021606 \\
-0.009804 & 0.998148 & -0.060034 & 0.072097 \\
-0.995879 & -0.004333 & 0.090586 & 0.012743 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rf_femur_tibia_servo

$L_{49}$ **rf_tibia_servo** -> $L_{55}$ **rf_tibia_link** (fixed)

- **origin xyz**: (0.027428, -0.095543, 0.012897) m
- **origin rpy**: (-0.027808, 1.48016, 3.113881) rad

### Local Transform

$$
T^{49}_{55} = \begin{bmatrix}
-0.090477 & -0.000017 & -0.995899 & 0.027428 \\
0.002508 & -0.999997 & -0.000211 & -0.095543 \\
-0.995895 & -0.002517 & 0.090477 & 0.012897 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rm_femur_tibia_servo

$L_{50}$ **rm_tibia_servo** -> $L_{56}$ **rm_tibia_link** (fixed)

- **origin xyz**: (0.027428, -0.095543, 0.012897) m
- **origin rpy**: (-0.027808, 1.48016, 3.113881) rad

### Local Transform

$$
T^{50}_{56} = \begin{bmatrix}
-0.090477 & -0.000017 & -0.995899 & 0.027428 \\
0.002508 & -0.999997 & -0.000211 & -0.095543 \\
-0.995895 & -0.002517 & 0.090477 & 0.012897 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rb_femur_tibia_servo

$L_{51}$ **rb_tibia_servo** -> $L_{57}$ **rb_tibia_link** (fixed)

- **origin xyz**: (0.027428, -0.095543, 0.012897) m
- **origin rpy**: (-0.027808, 1.48016, 3.113881) rad

### Local Transform

$$
T^{51}_{57} = \begin{bmatrix}
-0.090477 & -0.000017 & -0.995899 & 0.027428 \\
0.002508 & -0.999997 & -0.000211 & -0.095543 \\
-0.995895 & -0.002517 & 0.090477 & 0.012897 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## Shield_3

$L_{52}$ **lb_tibia_link** -> $L_{58}$ **Shield_3** (fixed)

- **origin xyz**: (0.045732, -0.127231, 0.022722) m
- **origin rpy**: (0.092293, -0.258258, 1.551117) rad

### Local Transform

$$
T^{52}_{58} = \begin{bmatrix}
0.019025 & -0.996014 & 0.08714 & 0.045732 \\
0.966649 & -0.003939 & -0.256074 & -0.127231 \\
0.255397 & 0.089106 & 0.962722 & 0.022722 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lb_tibia_tip

$L_{52}$ **lb_tibia_link** -> $L_{59}$ **lb_tibia_tip** (fixed)

- **origin xyz**: (0.0113, 0.0045, -0.145) m
- **origin rpy**: (0, 0, 0) rad

### Local Transform

$$
T^{52}_{59} = \begin{bmatrix}
1 & 0 & 0 & 0.0113 \\
0 & 1 & 0 & 0.0045 \\
0 & 0 & 1 & -0.145 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## Shield_2

$L_{53}$ **lm_tibia_link** -> $L_{60}$ **Shield_2** (fixed)

- **origin xyz**: (0.045732, -0.127231, 0.022722) m
- **origin rpy**: (0.092293, -0.258258, 1.551117) rad

### Local Transform

$$
T^{53}_{60} = \begin{bmatrix}
0.019025 & -0.996014 & 0.08714 & 0.045732 \\
0.966649 & -0.003939 & -0.256074 & -0.127231 \\
0.255397 & 0.089106 & 0.962722 & 0.022722 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lm_tibia_tip

$L_{53}$ **lm_tibia_link** -> $L_{61}$ **lm_tibia_tip** (fixed)

- **origin xyz**: (0.0113, 0.0045, -0.145) m
- **origin rpy**: (0, 0, 0) rad

### Local Transform

$$
T^{53}_{61} = \begin{bmatrix}
1 & 0 & 0 & 0.0113 \\
0 & 1 & 0 & 0.0045 \\
0 & 0 & 1 & -0.145 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## Shield_1

$L_{54}$ **lf_tibia_link** -> $L_{62}$ **Shield_1** (fixed)

- **origin xyz**: (0.045732, -0.127231, 0.022722) m
- **origin rpy**: (0.092293, -0.258258, 1.551117) rad

### Local Transform

$$
T^{54}_{62} = \begin{bmatrix}
0.019025 & -0.996014 & 0.08714 & 0.045732 \\
0.966649 & -0.003939 & -0.256074 & -0.127231 \\
0.255397 & 0.089106 & 0.962722 & 0.022722 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## lf_tibia_tip

$L_{54}$ **lf_tibia_link** -> $L_{63}$ **lf_tibia_tip** (fixed)

- **origin xyz**: (0.0113, 0.0045, -0.145) m
- **origin rpy**: (0, 0, 0) rad

### Local Transform

$$
T^{54}_{63} = \begin{bmatrix}
1 & 0 & 0 & 0.0113 \\
0 & 1 & 0 & 0.0045 \\
0 & 0 & 1 & -0.145 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## Shield_4

$L_{55}$ **rf_tibia_link** -> $L_{64}$ **Shield_4** (fixed)

- **origin xyz**: (0.036378, -0.038953, 0.018202) m
- **origin rpy**: (-0.101545, -0.378307, -1.532153) rad

### Local Transform

$$
T^{55}_{64} = \begin{bmatrix}
0.035902 & 0.995552 & 0.0871 & 0.036378 \\
-0.928598 & 0.001021 & 0.371087 & -0.038953 \\
0.369348 & -0.094203 & 0.924504 & 0.018202 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rf_tibia_tip

$L_{55}$ **rf_tibia_link** -> $L_{65}$ **rf_tibia_tip** (fixed)

- **origin xyz**: (0.040998, -0.190344, -0.135855) m
- **origin rpy**: (0.123005, -0.182426, 3.127709) rad

### Local Transform

$$
T^{55}_{65} = \begin{bmatrix}
-0.983312 & 0.008479 & 0.181731 & 0.040998 \\
0.013652 & -0.992658 & 0.120184 & -0.190344 \\
0.181416 & 0.120659 & 0.975976 & -0.135855 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## Shield_5

$L_{56}$ **rm_tibia_link** -> $L_{66}$ **Shield_5** (fixed)

- **origin xyz**: (0.036378, -0.038953, 0.018202) m
- **origin rpy**: (-0.101545, -0.378307, -1.532153) rad

### Local Transform

$$
T^{56}_{66} = \begin{bmatrix}
0.035902 & 0.995552 & 0.0871 & 0.036378 \\
-0.928598 & 0.001021 & 0.371087 & -0.038953 \\
0.369348 & -0.094203 & 0.924504 & 0.018202 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rm_tibia_tip

$L_{56}$ **rm_tibia_link** -> $L_{67}$ **rm_tibia_tip** (fixed)

- **origin xyz**: (0.040998, -0.190344, -0.135855) m
- **origin rpy**: (0.123005, -0.182426, 3.127709) rad

### Local Transform

$$
T^{56}_{67} = \begin{bmatrix}
-0.983312 & 0.008479 & 0.181731 & 0.040998 \\
0.013652 & -0.992658 & 0.120184 & -0.190344 \\
0.181416 & 0.120659 & 0.975976 & -0.135855 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## Shield_6

$L_{57}$ **rb_tibia_link** -> $L_{68}$ **Shield_6** (fixed)

- **origin xyz**: (0.036378, -0.038953, 0.018202) m
- **origin rpy**: (-0.101545, -0.378307, -1.532153) rad

### Local Transform

$$
T^{57}_{68} = \begin{bmatrix}
0.035902 & 0.995552 & 0.0871 & 0.036378 \\
-0.928598 & 0.001021 & 0.371087 & -0.038953 \\
0.369348 & -0.094203 & 0.924504 & 0.018202 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## rb_tibia_tip

$L_{57}$ **rb_tibia_link** -> $L_{69}$ **rb_tibia_tip** (fixed)

- **origin xyz**: (0.040998, -0.190344, -0.135855) m
- **origin rpy**: (0.123005, -0.182426, 3.127709) rad

### Local Transform

$$
T^{57}_{69} = \begin{bmatrix}
-0.983312 & 0.008479 & 0.181731 & 0.040998 \\
0.013652 & -0.992658 & 0.120184 & -0.190344 \\
0.181416 & 0.120659 & 0.975976 & -0.135855 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

---

## Global Transform Chains

Transform from root $L_0$ to any link, as product of local transforms along the kinematic chain.

$$T^{0}_{9} = T^{0}_{1} \cdot T^{1}_{9}(q_{1})\quad (L_0 \to L_{9}: \text{lb_coxa_horn})$$

$$T^{0}_{10} = T^{0}_{2} \cdot T^{2}_{10}(q_{2})\quad (L_0 \to L_{10}: \text{lm_coxa_horn})$$

$$T^{0}_{11} = T^{0}_{3} \cdot T^{3}_{11}(q_{3})\quad (L_0 \to L_{11}: \text{lf_coxa_horn})$$

$$T^{0}_{12} = T^{0}_{4} \cdot T^{4}_{12}(q_{4})\quad (L_0 \to L_{12}: \text{rf_coxa_horn})$$

$$T^{0}_{13} = T^{0}_{5} \cdot T^{5}_{13}(q_{5})\quad (L_0 \to L_{13}: \text{rm_coxa_horn})$$

$$T^{0}_{14} = T^{0}_{6} \cdot T^{6}_{14}(q_{6})\quad (L_0 \to L_{14}: \text{rb_coxa_horn})$$

$$T^{0}_{15} = T^{0}_{7} \cdot T^{7}_{15}\quad (L_0 \to L_{15}: \text{lsc24_cap})$$

$$T^{0}_{16} = T^{0}_{1} \cdot T^{1}_{9}(q_{1}) \cdot T^{9}_{16}\quad (L_0 \to L_{16}: \text{lb_coxa_link})$$

$$T^{0}_{17} = T^{0}_{2} \cdot T^{2}_{10}(q_{2}) \cdot T^{10}_{17}\quad (L_0 \to L_{17}: \text{lm_coxa_link})$$

$$T^{0}_{18} = T^{0}_{3} \cdot T^{3}_{11}(q_{3}) \cdot T^{11}_{18}\quad (L_0 \to L_{18}: \text{lf_coxa_link})$$

$$T^{0}_{19} = T^{0}_{4} \cdot T^{4}_{12}(q_{4}) \cdot T^{12}_{19}\quad (L_0 \to L_{19}: \text{rf_coxa_link})$$

$$T^{0}_{20} = T^{0}_{5} \cdot T^{5}_{13}(q_{5}) \cdot T^{13}_{20}\quad (L_0 \to L_{20}: \text{rm_coxa_link})$$

$$T^{0}_{21} = T^{0}_{6} \cdot T^{6}_{14}(q_{6}) \cdot T^{14}_{21}\quad (L_0 \to L_{21}: \text{rb_coxa_link})$$

$$T^{0}_{22} = T^{0}_{1} \cdot T^{1}_{9}(q_{1}) \cdot T^{9}_{16} \cdot T^{16}_{22}\quad (L_0 \to L_{22}: \text{lb_femur_servo})$$

$$T^{0}_{23} = T^{0}_{2} \cdot T^{2}_{10}(q_{2}) \cdot T^{10}_{17} \cdot T^{17}_{23}\quad (L_0 \to L_{23}: \text{lm_femur_servo})$$

$$T^{0}_{24} = T^{0}_{3} \cdot T^{3}_{11}(q_{3}) \cdot T^{11}_{18} \cdot T^{18}_{24}\quad (L_0 \to L_{24}: \text{lf_femur_servo})$$

$$T^{0}_{25} = T^{0}_{4} \cdot T^{4}_{12}(q_{4}) \cdot T^{12}_{19} \cdot T^{19}_{25}\quad (L_0 \to L_{25}: \text{rf_femur_servo})$$

$$T^{0}_{26} = T^{0}_{5} \cdot T^{5}_{13}(q_{5}) \cdot T^{13}_{20} \cdot T^{20}_{26}\quad (L_0 \to L_{26}: \text{rm_femur_servo})$$

$$T^{0}_{27} = T^{0}_{6} \cdot T^{6}_{14}(q_{6}) \cdot T^{14}_{21} \cdot T^{21}_{27}\quad (L_0 \to L_{27}: \text{rb_femur_servo})$$

$$T^{0}_{28} = T^{0}_{1} \cdot T^{1}_{9}(q_{1}) \cdot T^{9}_{16} \cdot T^{16}_{22} \cdot T^{22}_{28}(q_{7})\quad (L_0 \to L_{28}: \text{lb_femur_horn})$$

$$T^{0}_{29} = T^{0}_{2} \cdot T^{2}_{10}(q_{2}) \cdot T^{10}_{17} \cdot T^{17}_{23} \cdot T^{23}_{29}(q_{8})\quad (L_0 \to L_{29}: \text{lm_femur_horn})$$

$$T^{0}_{30} = T^{0}_{3} \cdot T^{3}_{11}(q_{3}) \cdot T^{11}_{18} \cdot T^{18}_{24} \cdot T^{24}_{30}(q_{9})\quad (L_0 \to L_{30}: \text{lf_femur_horn})$$

$$T^{0}_{31} = T^{0}_{4} \cdot T^{4}_{12}(q_{4}) \cdot T^{12}_{19} \cdot T^{19}_{25} \cdot T^{25}_{31}(q_{10})\quad (L_0 \to L_{31}: \text{rf_femur_horn})$$

$$T^{0}_{32} = T^{0}_{5} \cdot T^{5}_{13}(q_{5}) \cdot T^{13}_{20} \cdot T^{20}_{26} \cdot T^{26}_{32}(q_{11})\quad (L_0 \to L_{32}: \text{rm_femur_horn})$$

$$T^{0}_{33} = T^{0}_{6} \cdot T^{6}_{14}(q_{6}) \cdot T^{14}_{21} \cdot T^{21}_{27} \cdot T^{27}_{33}(q_{12})\quad (L_0 \to L_{33}: \text{rb_femur_horn})$$

$$T^{0}_{34} = T^{0}_{1} \cdot T^{1}_{9}(q_{1}) \cdot T^{9}_{16} \cdot T^{16}_{22} \cdot T^{22}_{28}(q_{7}) \cdot T^{28}_{34}\quad (L_0 \to L_{34}: \text{lb_femur_link})$$

$$T^{0}_{35} = T^{0}_{2} \cdot T^{2}_{10}(q_{2}) \cdot T^{10}_{17} \cdot T^{17}_{23} \cdot T^{23}_{29}(q_{8}) \cdot T^{29}_{35}\quad (L_0 \to L_{35}: \text{lm_femur_link})$$

$$T^{0}_{36} = T^{0}_{3} \cdot T^{3}_{11}(q_{3}) \cdot T^{11}_{18} \cdot T^{18}_{24} \cdot T^{24}_{30}(q_{9}) \cdot T^{30}_{36}\quad (L_0 \to L_{36}: \text{lf_femur_link})$$

$$T^{0}_{37} = T^{0}_{4} \cdot T^{4}_{12}(q_{4}) \cdot T^{12}_{19} \cdot T^{19}_{25} \cdot T^{25}_{31}(q_{10}) \cdot T^{31}_{37}\quad (L_0 \to L_{37}: \text{rf_femur_link})$$

$$T^{0}_{38} = T^{0}_{5} \cdot T^{5}_{13}(q_{5}) \cdot T^{13}_{20} \cdot T^{20}_{26} \cdot T^{26}_{32}(q_{11}) \cdot T^{32}_{38}\quad (L_0 \to L_{38}: \text{rm_femur_link})$$

$$T^{0}_{39} = T^{0}_{6} \cdot T^{6}_{14}(q_{6}) \cdot T^{14}_{21} \cdot T^{21}_{27} \cdot T^{27}_{33}(q_{12}) \cdot T^{33}_{39}\quad (L_0 \to L_{39}: \text{rb_femur_link})$$

$$T^{0}_{40} = T^{0}_{1} \cdot T^{1}_{9}(q_{1}) \cdot T^{9}_{16} \cdot T^{16}_{22} \cdot T^{22}_{28}(q_{7}) \cdot T^{28}_{34} \cdot T^{34}_{40}\quad (L_0 \to L_{40}: \text{lb_tibia_horn})$$

$$T^{0}_{41} = T^{0}_{2} \cdot T^{2}_{10}(q_{2}) \cdot T^{10}_{17} \cdot T^{17}_{23} \cdot T^{23}_{29}(q_{8}) \cdot T^{29}_{35} \cdot T^{35}_{41}\quad (L_0 \to L_{41}: \text{lm_tibia_horn})$$

$$T^{0}_{42} = T^{0}_{3} \cdot T^{3}_{11}(q_{3}) \cdot T^{11}_{18} \cdot T^{18}_{24} \cdot T^{24}_{30}(q_{9}) \cdot T^{30}_{36} \cdot T^{36}_{42}\quad (L_0 \to L_{42}: \text{lf_tibia_horn})$$

$$T^{0}_{43} = T^{0}_{4} \cdot T^{4}_{12}(q_{4}) \cdot T^{12}_{19} \cdot T^{19}_{25} \cdot T^{25}_{31}(q_{10}) \cdot T^{31}_{37} \cdot T^{37}_{43}\quad (L_0 \to L_{43}: \text{rf_tibia_horn})$$

$$T^{0}_{44} = T^{0}_{5} \cdot T^{5}_{13}(q_{5}) \cdot T^{13}_{20} \cdot T^{20}_{26} \cdot T^{26}_{32}(q_{11}) \cdot T^{32}_{38} \cdot T^{38}_{44}\quad (L_0 \to L_{44}: \text{rm_tibia_horn})$$

$$T^{0}_{45} = T^{0}_{6} \cdot T^{6}_{14}(q_{6}) \cdot T^{14}_{21} \cdot T^{21}_{27} \cdot T^{27}_{33}(q_{12}) \cdot T^{33}_{39} \cdot T^{39}_{45}\quad (L_0 \to L_{45}: \text{rb_tibia_horn})$$

$$T^{0}_{46} = T^{0}_{1} \cdot T^{1}_{9}(q_{1}) \cdot T^{9}_{16} \cdot T^{16}_{22} \cdot T^{22}_{28}(q_{7}) \cdot T^{28}_{34} \cdot T^{34}_{40} \cdot T^{40}_{46}(q_{13})\quad (L_0 \to L_{46}: \text{lb_tibia_servo})$$

$$T^{0}_{47} = T^{0}_{2} \cdot T^{2}_{10}(q_{2}) \cdot T^{10}_{17} \cdot T^{17}_{23} \cdot T^{23}_{29}(q_{8}) \cdot T^{29}_{35} \cdot T^{35}_{41} \cdot T^{41}_{47}(q_{14})\quad (L_0 \to L_{47}: \text{lm_tibia_servo})$$

$$T^{0}_{48} = T^{0}_{3} \cdot T^{3}_{11}(q_{3}) \cdot T^{11}_{18} \cdot T^{18}_{24} \cdot T^{24}_{30}(q_{9}) \cdot T^{30}_{36} \cdot T^{36}_{42} \cdot T^{42}_{48}(q_{15})\quad (L_0 \to L_{48}: \text{lf_tibia_servo})$$

$$T^{0}_{49} = T^{0}_{4} \cdot T^{4}_{12}(q_{4}) \cdot T^{12}_{19} \cdot T^{19}_{25} \cdot T^{25}_{31}(q_{10}) \cdot T^{31}_{37} \cdot T^{37}_{43} \cdot T^{43}_{49}(q_{16})\quad (L_0 \to L_{49}: \text{rf_tibia_servo})$$

$$T^{0}_{50} = T^{0}_{5} \cdot T^{5}_{13}(q_{5}) \cdot T^{13}_{20} \cdot T^{20}_{26} \cdot T^{26}_{32}(q_{11}) \cdot T^{32}_{38} \cdot T^{38}_{44} \cdot T^{44}_{50}(q_{17})\quad (L_0 \to L_{50}: \text{rm_tibia_servo})$$

$$T^{0}_{51} = T^{0}_{6} \cdot T^{6}_{14}(q_{6}) \cdot T^{14}_{21} \cdot T^{21}_{27} \cdot T^{27}_{33}(q_{12}) \cdot T^{33}_{39} \cdot T^{39}_{45} \cdot T^{45}_{51}(q_{18})\quad (L_0 \to L_{51}: \text{rb_tibia_servo})$$

$$T^{0}_{52} = T^{0}_{1} \cdot T^{1}_{9}(q_{1}) \cdot T^{9}_{16} \cdot T^{16}_{22} \cdot T^{22}_{28}(q_{7}) \cdot T^{28}_{34} \cdot T^{34}_{40} \cdot T^{40}_{46}(q_{13}) \cdot T^{46}_{52}\quad (L_0 \to L_{52}: \text{lb_tibia_link})$$

$$T^{0}_{53} = T^{0}_{2} \cdot T^{2}_{10}(q_{2}) \cdot T^{10}_{17} \cdot T^{17}_{23} \cdot T^{23}_{29}(q_{8}) \cdot T^{29}_{35} \cdot T^{35}_{41} \cdot T^{41}_{47}(q_{14}) \cdot T^{47}_{53}\quad (L_0 \to L_{53}: \text{lm_tibia_link})$$

$$T^{0}_{54} = T^{0}_{3} \cdot T^{3}_{11}(q_{3}) \cdot T^{11}_{18} \cdot T^{18}_{24} \cdot T^{24}_{30}(q_{9}) \cdot T^{30}_{36} \cdot T^{36}_{42} \cdot T^{42}_{48}(q_{15}) \cdot T^{48}_{54}\quad (L_0 \to L_{54}: \text{lf_tibia_link})$$

$$T^{0}_{55} = T^{0}_{4} \cdot T^{4}_{12}(q_{4}) \cdot T^{12}_{19} \cdot T^{19}_{25} \cdot T^{25}_{31}(q_{10}) \cdot T^{31}_{37} \cdot T^{37}_{43} \cdot T^{43}_{49}(q_{16}) \cdot T^{49}_{55}\quad (L_0 \to L_{55}: \text{rf_tibia_link})$$

$$T^{0}_{56} = T^{0}_{5} \cdot T^{5}_{13}(q_{5}) \cdot T^{13}_{20} \cdot T^{20}_{26} \cdot T^{26}_{32}(q_{11}) \cdot T^{32}_{38} \cdot T^{38}_{44} \cdot T^{44}_{50}(q_{17}) \cdot T^{50}_{56}\quad (L_0 \to L_{56}: \text{rm_tibia_link})$$

$$T^{0}_{57} = T^{0}_{6} \cdot T^{6}_{14}(q_{6}) \cdot T^{14}_{21} \cdot T^{21}_{27} \cdot T^{27}_{33}(q_{12}) \cdot T^{33}_{39} \cdot T^{39}_{45} \cdot T^{45}_{51}(q_{18}) \cdot T^{51}_{57}\quad (L_0 \to L_{57}: \text{rb_tibia_link})$$

$$T^{0}_{58} = T^{0}_{1} \cdot T^{1}_{9}(q_{1}) \cdot T^{9}_{16} \cdot T^{16}_{22} \cdot T^{22}_{28}(q_{7}) \cdot T^{28}_{34} \cdot T^{34}_{40} \cdot T^{40}_{46}(q_{13}) \cdot T^{46}_{52} \cdot T^{52}_{58}\quad (L_0 \to L_{58}: \text{Shield_3})$$

$$T^{0}_{59} = T^{0}_{1} \cdot T^{1}_{9}(q_{1}) \cdot T^{9}_{16} \cdot T^{16}_{22} \cdot T^{22}_{28}(q_{7}) \cdot T^{28}_{34} \cdot T^{34}_{40} \cdot T^{40}_{46}(q_{13}) \cdot T^{46}_{52} \cdot T^{52}_{59}\quad (L_0 \to L_{59}: \text{lb_tibia_tip})$$

$$T^{0}_{60} = T^{0}_{2} \cdot T^{2}_{10}(q_{2}) \cdot T^{10}_{17} \cdot T^{17}_{23} \cdot T^{23}_{29}(q_{8}) \cdot T^{29}_{35} \cdot T^{35}_{41} \cdot T^{41}_{47}(q_{14}) \cdot T^{47}_{53} \cdot T^{53}_{60}\quad (L_0 \to L_{60}: \text{Shield_2})$$

$$T^{0}_{61} = T^{0}_{2} \cdot T^{2}_{10}(q_{2}) \cdot T^{10}_{17} \cdot T^{17}_{23} \cdot T^{23}_{29}(q_{8}) \cdot T^{29}_{35} \cdot T^{35}_{41} \cdot T^{41}_{47}(q_{14}) \cdot T^{47}_{53} \cdot T^{53}_{61}\quad (L_0 \to L_{61}: \text{lm_tibia_tip})$$

$$T^{0}_{62} = T^{0}_{3} \cdot T^{3}_{11}(q_{3}) \cdot T^{11}_{18} \cdot T^{18}_{24} \cdot T^{24}_{30}(q_{9}) \cdot T^{30}_{36} \cdot T^{36}_{42} \cdot T^{42}_{48}(q_{15}) \cdot T^{48}_{54} \cdot T^{54}_{62}\quad (L_0 \to L_{62}: \text{Shield_1})$$

$$T^{0}_{63} = T^{0}_{3} \cdot T^{3}_{11}(q_{3}) \cdot T^{11}_{18} \cdot T^{18}_{24} \cdot T^{24}_{30}(q_{9}) \cdot T^{30}_{36} \cdot T^{36}_{42} \cdot T^{42}_{48}(q_{15}) \cdot T^{48}_{54} \cdot T^{54}_{63}\quad (L_0 \to L_{63}: \text{lf_tibia_tip})$$

$$T^{0}_{64} = T^{0}_{4} \cdot T^{4}_{12}(q_{4}) \cdot T^{12}_{19} \cdot T^{19}_{25} \cdot T^{25}_{31}(q_{10}) \cdot T^{31}_{37} \cdot T^{37}_{43} \cdot T^{43}_{49}(q_{16}) \cdot T^{49}_{55} \cdot T^{55}_{64}\quad (L_0 \to L_{64}: \text{Shield_4})$$

$$T^{0}_{65} = T^{0}_{4} \cdot T^{4}_{12}(q_{4}) \cdot T^{12}_{19} \cdot T^{19}_{25} \cdot T^{25}_{31}(q_{10}) \cdot T^{31}_{37} \cdot T^{37}_{43} \cdot T^{43}_{49}(q_{16}) \cdot T^{49}_{55} \cdot T^{55}_{65}\quad (L_0 \to L_{65}: \text{rf_tibia_tip})$$

$$T^{0}_{66} = T^{0}_{5} \cdot T^{5}_{13}(q_{5}) \cdot T^{13}_{20} \cdot T^{20}_{26} \cdot T^{26}_{32}(q_{11}) \cdot T^{32}_{38} \cdot T^{38}_{44} \cdot T^{44}_{50}(q_{17}) \cdot T^{50}_{56} \cdot T^{56}_{66}\quad (L_0 \to L_{66}: \text{Shield_5})$$

$$T^{0}_{67} = T^{0}_{5} \cdot T^{5}_{13}(q_{5}) \cdot T^{13}_{20} \cdot T^{20}_{26} \cdot T^{26}_{32}(q_{11}) \cdot T^{32}_{38} \cdot T^{38}_{44} \cdot T^{44}_{50}(q_{17}) \cdot T^{50}_{56} \cdot T^{56}_{67}\quad (L_0 \to L_{67}: \text{rm_tibia_tip})$$

$$T^{0}_{68} = T^{0}_{6} \cdot T^{6}_{14}(q_{6}) \cdot T^{14}_{21} \cdot T^{21}_{27} \cdot T^{27}_{33}(q_{12}) \cdot T^{33}_{39} \cdot T^{39}_{45} \cdot T^{45}_{51}(q_{18}) \cdot T^{51}_{57} \cdot T^{57}_{68}\quad (L_0 \to L_{68}: \text{Shield_6})$$

$$T^{0}_{69} = T^{0}_{6} \cdot T^{6}_{14}(q_{6}) \cdot T^{14}_{21} \cdot T^{21}_{27} \cdot T^{27}_{33}(q_{12}) \cdot T^{33}_{39} \cdot T^{39}_{45} \cdot T^{45}_{51}(q_{18}) \cdot T^{51}_{57} \cdot T^{57}_{69}\quad (L_0 \to L_{69}: \text{rb_tibia_tip})$$

