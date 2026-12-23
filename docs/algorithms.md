# How OCT Viewer detects candidate ducts

[Home](../README.md) · [Using the viewer](guide.md) · [Compare detections](guide.md#compare-detections)

**v0.18.0 · Build 180.** The three desktop methods start with the same scan calibration and the same list of candidate columns. Each method decides which columns to keep. The last step combines nearby accepted columns into the groups shown in the report.

In [batch analysis](batch.md), each scan is calibrated independently. All three methods use the same per-scan proposals and grouping rules as the desktop. No thresholds are learned across participants. The detection rules are unchanged from v0.17.0.

## Why a visible spot can go unmarked

A bright spot in the en face image is a projection through a depth range. It might span many slices or come from a single bright patch. The detector looks for a column in three dimensions. If the spot never produces a column, switching acceptance methods cannot recover it. If a column forms but fails one method, **Changes only** can show the disagreement.

Consider a hypothetical scan with a measured spiral width of 40 µm. The standard upper footprint limit is 100 µm. A tilted column covers a 110 µm footprint as it moves sideways, although its median slice diameter is 43 µm and its 90th percentile is 56 µm. Historical v0.9 rejects it on width. Flexible Original can keep it if the other checks below pass. A genuinely broad structure with a 110 µm 90th percentile would fail the exception. This example illustrates the rule with invented numbers.

## Steps 1–5 · Shared detection

1. **Read the scan.** The reader checks the intensity volume and physical spacing. The v0.9 engine prepares the native intensity image.
2. **Find the surface.** The engine traces the skin entrance and measures depth relative to it. It uses positions with a detected surface and enough tissue in the scan.
3. **Estimate the scale.** A first pass searches for persistent structures. With enough supporting structures it estimates spiral width from the strongest responses at 30, 45, 60, 80 and 110 µm, taking the median across structures. Otherwise it uses a 50 µm width. The engine also estimates the spacing of turns when possible.
4. **Propose columns.** The engine measures local contrast in XY, XZ and YZ. It connects above-threshold XY voxels in 3D, discards pieces smaller than three voxels and joins nearby pieces with little or no overlap in depth. A gap stays a gap. A depth bin may contain multiple original slices.
5. **Calibrate the scan.** The engine looks for a group with similar starting depths and occupied lengths. It tries detection levels from 2 to 4.5 against a shifted copy of the volume. It seeks a group with at most 10% as many qualifying control structures, retaining the best available ratio if needed. Without a usable group it uses provisional defaults. With a group, it can truncate the search depth and form columns again to separate deeper structures.

In the **shifted control**, each depth plane slides independently in X and Y. Brightness and texture within a plane remain, while alignment between planes is disrupted. Surviving columns indicate how often this procedure can find structure in disrupted data. The 10% criterion is a calibration check. It does not establish a 10% false-positive rate on the scan.

## Steps 6–9 · Which columns pass?

### Original · flexible (`flex-1`)

This is the default desktop method. It preserves each automatic v0.9 pass **before grouping**. Its exception applies to the upper width and tilt tests at Step 6. The other checks remain in force.

| Measurement | Standard v0.9 route | Flexible exception |
| --- | --- | --- |
| Projected footprint diameter | 0.4–2.5 times the scan width estimate | Same minimum, up to 1.2 times the standard maximum |
| Tilt from the depth axis | At most 35° | At most 55° |
| Diameter at individual depths | No additional check | Median at least the standard minimum and 90th percentile at most the standard maximum |
| Continuity | No additional check | At least 85% of bins from first to last occupied |
| Agreement across views | At least 30% of candidate voxels | At least 70% |
| Supported depths | No additional check | At least 75% of occupied bins supported |

Both routes require at least 30 µm of occupied length, a length between 0.5 and 2 times the typical length, and a start within the larger of 50 µm or half a typical length from the typical start. All exception conditions must pass together.

A voxel agrees when its responses exceed 2 in **both** vertical views. A depth bin is supported when at least half its candidate voxels agree. For each occupied bin the viewer measures area using X and Y spacing, then reports the diameter of a circle of that area. A projected footprint instead counts the lateral positions visited over the entire column.

### Adaptive (`adaptive-1`)

Adaptive scoring fits a reference group separately for each volume. It uses columns in the calibrated start and length windows with at least 30% agreement, before excluding them on width or tilt. The group may include artifacts. It supplies a comparison distribution. The columns have no expert labels.

- Features are occupied length, start depth, projected footprint, slice width, tilt, agreement, continuity, contrast and optional periodicity. Each active feature needs 20 finite reference values.
- Each difference from the median is divided by a robust spread, the larger of a resolution floor and 1.4826 times the median absolute deviation (MAD). Only unusually high tilt or unusually low agreement, continuity, contrast or periodicity adds a penalty for those features.
- Each standardized difference `z` contributes `log(1 + (z/2)²)`. The two widths each carry half weight, periodicity carries quarter weight and other features carry unit weight. Unavailable periodicity contributes zero. The separate helix score in the CSV is descriptive.
- Smaller distances are closer to the reference group. A column needs at least three occupied depth bins and a score no greater than the reference median score plus three times its scaled MAD. Playback shows the minimum depth check, then progressively adds depth and length, geometry and all remaining evidence.

**Fallback.** The desktop uses flexible Original if the layer is unclear, the group has fewer than 20 columns, the fitted limit is invalid, the trial keeps no groups or the shifted-control count exceeds 10% of its trial count. Look for the fallback message. Matching results in this case reflect one decision rule.

### Merged (`union-1`)

The desktop keeps a proposal when either final decision accepts it. A shared proposal enters only once. Merged can retain useful disagreements and also admit more artifacts. Its intermediate steps show survivors of either route up to that step. A proposal must pass one complete route to reach the final grouping.

## Step 10 · How the count is calculated

All methods group accepted centres within one estimated spiral width. The grouping is transitive. A new column between two groups can connect them, so the merged count can be lower than either the number of selected columns or an individual method's count. The combined count cannot be calculated by adding the two totals.

The viewer maps the measured samples back to the native volume. Occupied length counts distinct occupied depth bins times their spacing. The difference between top and bottom also spans any gaps. Density is the number of final groups divided by usable surface area in mm². The 95% Poisson count interval excludes uncertainty from missed ducts, false detections, calibration and grouping.

## Interpreting results

- Unequal X and Y spacing matters. Per-depth areas and the Adaptive footprint use both spacings. Legacy footprint, tilt and parts of the shared search assume square pixels using Y spacing.
- Compare like with like. Record spacing, software and rules versions, manual settings, fallback status and the control count. A comparison column ID precedes grouping. A numbered duct in the viewer is a final group.
- No independent reference labels ship with this repository. Synthetic tests check implementation behavior. To measure accuracy, use independent readers, include unmarked regions and keep subjects or sources used for tuning out of the evaluation set. Report missed targets and extra detections together.

## Python entry point

Save [OCT_Viewer.py](https://github.com/ahaidar10/oct-viewer-downloads/releases/download/v0.18.0/OCT_Viewer.py) next to your own script and run the following from that folder.

```python
from pathlib import Path
from OCT_Viewer import prepare_scan

path = Path("example.oct")  # Supply a local processed volume.
loaded = prepare_scan(path, 2, method="original")
previous = dict(loaded, result=loaded["res"])  # Viewer state for method switches
for method in ("original", "adaptive", "merged"):
    state = prepare_scan(path, 2, mode="switch", previous=previous, method=method)
    result = state["res"]
    print(method, result["count"], result["derived"]["rules_version"])
```

Pass `method="original"` for the desktop default. Omitting `method` when loading uses historical v0.9 acceptance (`length-1`). The second argument controls display sampling. It does not change the detection thresholds.
