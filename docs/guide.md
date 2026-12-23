# Using OCT Viewer

[Home](../README.md) · [Detection rules](algorithms.md) · [All current downloads](https://github.com/ahaidar10/oct-viewer-downloads/releases/latest)

[Batch analysis, exports and restoring panels](batch.md)

## First launch

Choose the download for your platform. No GitHub sign-in is needed. Both desktop ZIPs include a Python runtime. Use the app links above. GitHub’s automatic source archives for this page contain documentation only. The viewer needs a graphical desktop with OpenGL. Automatic reports can contain sensitive images and source paths. Check whether your Desktop is synced before opening study data.

### Mac

1. Download the [Apple silicon ZIP](https://github.com/ahaidar10/oct-viewer-downloads/releases/download/v0.18.0/OCT-Viewer-v0.18.0-build180-macOS-Apple-Silicon.zip) on macOS 14.4 or later. Double-click to extract and drag **OCT Viewer.app** into Applications. Keep the app bundle intact.
2. Build 180 is ad hoc signed and has no Apple notarization. If macOS cannot verify the app, verify your download and decide whether you trust its source. See [Apple's first-launch guidance](https://support.apple.com/en-us/102445). On managed computers, check with your administrator.

Verify the original download in Terminal and compare the hash with the one on the [release page](https://github.com/ahaidar10/oct-viewer-downloads/releases/latest).

```sh
shasum -a 256 ~/Downloads/OCT-Viewer-v0.18.0-build180-macOS-Apple-Silicon.zip
```

### Windows

1. Download the [Windows x64 ZIP](https://github.com/ahaidar10/oct-viewer-downloads/releases/download/v0.18.0/OCT-Viewer-v0.18.0-Windows-x64.zip). Use **Extract All** and choose a short, local location. Long folder paths can cause extraction errors.
2. Open the extracted **OCT Viewer** folder and double-click **OCT Viewer.exe**. Keep the adjacent **runtime** folder in place. A separate Python installation is unnecessary.
3. The executable is unsigned. Windows or an administrator may block it. Verify the ZIP against the [release checksum](https://github.com/ahaidar10/oct-viewer-downloads/releases/latest) in PowerShell. Stop if the hash differs, a malware alert appears or your administrator disallows it.

```powershell
Get-FileHash "$HOME\Downloads\OCT-Viewer-v0.18.0-Windows-x64.zip" -Algorithm SHA256
```

### Python script

[Download OCT_Viewer.py](https://github.com/ahaidar10/oct-viewer-downloads/releases/download/v0.18.0/OCT_Viewer.py) into a fresh folder. The script includes the detector, comparison window, exports, icon and a demo generator. It needs Python 3.12 and the packages listed below.

If you already use **uv**, the following command reads the package list at the top of the script and provisions an isolated environment. First use can download Python and packages.

```sh
uv run --script OCT_Viewer.py --demo
```

Alternatively, use a Python 3.12 environment. The first command below installs dependencies into that environment. Skip it when the dependencies are already present.

```sh
python -m pip install "napari[pyqt6]==0.7.1" "numpy>=1.26,<2.5" "scipy>=1.11,<2" "matplotlib>=3.8,<4"
python OCT_Viewer.py --demo
```

The demo creates a synthetic scan locally, loads it, and removes the temporary input when you close the viewer. Its reports remain in the normal report folder under the name **Synthetic-demo**. Choose **Compare detections → Changes only** to inspect individual differences. To open your own files, launch `python OCT_Viewer.py` or pass a path such as `python OCT_Viewer.py "volume.oct"`.

## Open a scan

Click **Choose OCT Files…** or drop files or a folder onto the viewer. A folder includes matching files in subfolders. To explore a single volume at your own pace, start with one file. For a batch, each finished result saves before the queue advances. **Clear waiting files** leaves the current scan open.

Use a processed Thorlabs 3D `.oct` archive with a ZXYT float32 intensity volume and positive pixel spacing in millimetres. Reconstruct raw spectra in ThorImage OCT first. The reader checks the header, dimensions and data size, then reads a temporary copy. Leave enough disk space for the uncompressed data and reports.

## Inspect a duct

1. Read the automatic estimate and quality warnings. Check how much of the skin surface was found. Poor surface alignment can distort the depth measurements.
2. Choose **Side by side** to move the native scan and reconstruction with the same camera. Use **Native scan only** or **Reconstruction only** for a larger view.
3. In **Inspect a duct**, select the CSV number or use the previous and next buttons. The linked XY, XZ and YZ slices intersect a measured sample. XY shows a horizontal slice. XZ and YZ show depth from two directions.
4. Toggle **Duct overlay**, **Surface + layer** and **Crosshair** to see the underlying signal. Focus one plane to rotate or mirror it. **Reset view** restores the native orientation.

Under **Settings → 3D view**, change the viewing angle, tissue visibility, duct colour, opacity, rendering and display resolution. Depth stretch changes how tall structures look. Use the reported dimensions for measurements. The comparison window follows the desktop's light or dark appearance.

## Compare detections

Wait for the automatic save. Under **Inspect → Detection**, select **Original · flexible**, **Adaptive** or **Merged**. Each switch reuses the loaded scan and saves a separate result. Check for a fallback notice before interpreting two identical counts.

Choose **Compare detections** to see the same region under six views.

| View | Question it answers |
| --- | --- |
| Compare methods | Which columns do flexible Original and Adaptive share? |
| Changes only | Which columns pass just one method? |
| Raw / original | What tissue is hidden by the default overlay? |
| Raw / adaptive | Which spots does the scan-relative rule keep? |
| Raw / merged | Which areas remain unmarked even after combining methods? |
| v0.9 / flexible Original | What did the width and tilt exception add? |

**Orange** marks shared columns. **Teal** marks the second method only and **pink** the first method only. The legend names the methods for the selected comparison. The raw panel shows the unmarked en face projection through the analysis layer.

Click near a change or use **← / →**. The viewer visits second-method additions first, then first-method-only columns. Use **Locate selection** to hide or show the ring. Read the size, tilt, agreement and continuity, then move the XY slider through depth. The vertical detail cuts pass through the column centre. A tilted column can move away from that centre.

**If a bright spot has no mark**, compare the unmarked projection with Merged and check nearby native slices. The change navigator only visits disagreements. Both methods can miss a spot before acceptance if it never formed a candidate. Review unmarked regions independently as well.

## Play the analysis

Use **Play**, **Back**, **Next** or the step slider. Steps 1–5 show the volume, surface, layers, candidate structures and calibration group. Steps 6–9 show the current method's checks. Red marks the columns removed at a step and orange marks the survivors. Step 10 groups nearby columns. Select **Show Result** to restore the finished reconstruction and continue any pending save or queue.

## Adjust checks manually

Under **Settings**, enable **Adjust column checks manually**. Change the detection level, typical start and length, geometry limits or agreement, then choose **Re-count with these settings**. Manual adjustments use historical v0.9 checks and are recorded in the report. Choose **Back to automatic** to restore method switching and comparison. Keep manually adjusted results separate when comparing scans.

## Export results

The app creates a session folder under `~/Desktop/OCT_duct_reports/`. Keep this folder private. Check whether your Desktop syncs to cloud storage before processing sensitive scans.

| File | Contents |
| --- | --- |
| PDF | The visual report. In **Export**, choose the 3D view, linked slices, en face comparison, measurements or analysis details and select 150, 300 or 600 dpi. |
| Per-result CSV | Metadata and warnings in rows starting with `#`, then one row per final group. Coordinates are in mm and depths and widths in µm. |
| `summary.csv` | One row per saved analysis, including the source path, count, usable area, density, control count, adjustments, software and rule versions. Match results using `report_stem`. |

In automatic results, `accepted_by` lists the methods that accepted group members. `proposal_ids` links the group to the zero-based column IDs in Compare detections. The main viewer and CSV use one-based final duct numbers. These numbers can change when a method changes. For comparisons use the same scan and calibration, check the proposal IDs and verify the position against the tissue.

[How a column becomes a count →](algorithms.md)
