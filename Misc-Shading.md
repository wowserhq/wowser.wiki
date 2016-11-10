# WMO Shading

Batch A batches are rendered in 2 passes. Batch B and C batches are rendered in 3 passes.

## Lighting Modes

| Pass | Batch Type | Lighting Mode 0         | Lighting Mode 1          | Lighting Mode 2 | Lighting Mode 3
| ---- | ---------- | ----------------------- | ------------------------ | --------------- | ---------------
| 1    | A          | -                       | -                        | -               | -
| 1    | B & C      | -                       | -                        | -               | -
| 2    | A          | -                       | -                        | -               | -
| 2    | B & C      | `smoMat.flags & 0x01`   | `!(smoMat.flags & 0x20)` | N/A             | `smoMat.flags & 0x20`
| 3    | A          | N/A                     | N/A                      | N/A             | N/A
| 3    | B & C      | N/A                     | N/A                      | Always          | N/A