# Lean 4 Verified Monotone Circuit Upper Bounds

Formal Lean 4 verification of a **15-gate monotone Boolean circuit** (`AND` / `OR`, fan-in $\le 2$, zero `NOT` gates) computing the edge indicator function of an 8-vertex, 15-edge graph.

## Graph Specification

* **Vertices:** $V = \{0, 1, 2, 3, 4, 5, 6, 7\}$ ($n = 8$)
* **Edges ($|E| = 15$):**
  $$\{(0,3), (0,4), (1,4), (0,5), (1,5), (2,5), (0,6), (1,6), (3,6), (5,6), (0,7), (1,7), (2,7), (4,7), (5,7)\}$$

## 15-Gate Monotone Circuit Construction (`witness15`)

Using shared neighborhood factorizations across twin/high-degree vertices, the edge function is computed in **15 binary gates** (output wire `22`):

| Gate Wire | Operation | Inputs | Covered Edges / Role |
| :--- | :---: | :---: | :--- |
| `w8` | `OR` | `x0, x1` | Common neighborhood $\{4, 5, 6, 7\}$ |
| `w9` | `OR` | `x5, x7` | Shared pair for $\{0, 1, 2\}$ |
| `w10` | `OR` | `x4, x6` | Shared pair for $\{0, 1\}$ |
| `w11` | `OR` | `w9, w10` | $x_4 \lor x_5 \lor x_6 \lor x_7$ |
| `w12` | `AND` | `w8, w11` | $(0,4), (0,5), (0,6), (0,7), (1,4), (1,5), (1,6), (1,7)$ (8 edges) |
| `w13` | `OR` | `x0, x6` | Neighborhood of vertex `3` |
| `w14` | `AND` | `x3, w13` | $(0,3), (3,6)$ (2 edges) |
| `w15` | `AND` | `x2, w9` | $(2,5), (2,7)$ (2 edges) |
| `w16` | `OR` | `x6, x7` | Neighborhood of vertex `5` in $\{6, 7\}$ |
| `w17` | `AND` | `x5, w16` | $(5,6), (5,7)$ (2 edges) |
| `w18` | `AND` | `x4, x7` | $(4,7)$ (1 edge) |
| `w19` | `OR` | `w12, w14` | Accumulator (10 edges) |
| `w20` | `OR` | `w15, w17` | Accumulator (4 edges) |
| `w21` | `OR` | `w18, w19` | Accumulator (11 edges) |
| `w22` | `OR` | `w20, w21` | **Final output (all 15 edges)** |

## Verification

The construction is formally verified across all $2^8 = 256$ Boolean inputs in [`Graph8_15Gates.lean`](./Graph8_15Gates.lean) via Lean 4 kernel reduction (`decide +kernel`) against the definitions from `PEqualNP.Defs`.
