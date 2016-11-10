# WMO Shading

Batch A batches are rendered in 2 passes. Batch B and C batches are rendered in 3 passes.

## Lighting Modes

| Pass | Batch      | Mode 0                  | Mode 1                   | Mode 2          | Mode 3
| ---- | ---------- | ----------------------- | ------------------------ | --------------- | ---------------
| 1    | A          | -                       | -                        | -               | -
| 1    | B & C      | -                       | -                        | -               | -
| 2    | A          | `smoMat.flags & 0x01`   | `!(smoMat.flags & 0x01)` | N/A             | N/A
| 2    | B & C      | `smoMat.flags & 0x01`   | `!(smoMat.flags & 0x20)` | N/A             | `smoMat.flags & 0x20`
| 3    | A          | N/A                     | N/A                      | N/A             | N/A
| 3    | B & C      | N/A                     | N/A                      | Always          | N/A