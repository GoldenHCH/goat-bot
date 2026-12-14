# Makerspace print orders (final)

These are the STL files sent to the BYU HBLL Makerspace on 2026-11-23 for the final SpotMicro v1.02 print (Raspberry Pi 4 build). The makerspace accepts at most 15 files per order, so the parts were split into four orders. Each folder holds one order and contains only the files to print.

| Folder | Material / color | Copies | Contents |
|---|---|---|---|
| `Order1_PLA_test_print/` | White PLA | 1 | `V1.02_Left_Wrist.stl`, a test piece printed first to check the servo fit |
| `Order2_PLA_body/` | Black PLA | 1 of each | Base plate, left/right chassis sides, Top/Bottom/Nose/Rear covers, 4 shoulders (11 files) |
| `Order3_PLA_legs/` | White PLA | 2 of each, except 1 `Left_Wrist` (Order 1 is the other one) | Hind limbs, mid-limbs, mid-limb covers, wrists (8 files) |
| `Order4_TPU_feet/` | White TPU | 2 of each | `V1.02_Foot.stl`, `V1.02_Foot(Mirror).stl` |

Total: 31 pieces (27 PLA, 4 TPU). Suggested settings: 3 walls, 30% gyroid infill, 0.2 mm layers. Cover_Nose and some overhangs on the shoulders and limbs need supports.

The makerspace estimated $1.44 for Order 1 and $42.29 for all four orders.

Source set: SpotMicro v1.02 print-ready STLs (remix of KDY0523's SpotMicro, CC BY 3.0). The base plate has the embedded Raspberry Pi model removed, and `Right_Hind_Limb` has its normals fixed.
