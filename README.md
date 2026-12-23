![OCT Viewer — Sweat duct analysis in 3D OCT scans](docs/cover.jpg)

## Download OCT Viewer v0.18.0

| Download | What you need | How to start |
| --- | --- | --- |
| **[Mac app](https://github.com/ahaidar10/oct-viewer-downloads/releases/download/v0.18.0/OCT-Viewer-v0.18.0-build180-macOS-Apple-Silicon.zip)** | Apple silicon, macOS 14.4 or later | Extract the ZIP and move **OCT Viewer.app** to Applications. |
| **[Windows app](https://github.com/ahaidar10/oct-viewer-downloads/releases/download/v0.18.0/OCT-Viewer-v0.18.0-Windows-x64.zip)** | Windows x64 with OpenGL | Extract the whole ZIP to a short local path and double-click **OCT Viewer.exe**. |
| **[Python script](https://github.com/ahaidar10/oct-viewer-downloads/releases/download/v0.18.0/OCT_Viewer.py)** | Python 3.12 with the [desktop dependencies](docs/guide.md#python-script) | Run `python OCT_Viewer.py` or use `--demo` to explore a synthetic scan. |

No GitHub account is required. Both desktop ZIPs include Python. Keep the extracted app and its runtime together. The Mac build is unnotarized and the Windows launcher is unsigned. [First launch and verification](docs/guide.md#first-launch) · [User guide](docs/guide.md) · [How detection works](docs/algorithms.md) · [Latest release](https://github.com/ahaidar10/oct-viewer-downloads/releases/latest)

**Try it without a scan.** Download the Python script and run `python OCT_Viewer.py --demo` in a prepared environment. The demo generates a temporary volume on your computer. Open **Inspect → Compare detections → Changes only** to inspect a difference between methods. [Python setup](docs/guide.md#python-script)

## Batch analysis

Choose **Panels → Batch Analysis** to process participant folders with Original, Adaptive and Merged. Check filename suggestions and palm assignments, track progress and pause after a scan. Open completed scans in separate 3D windows or explore the results in Excel, CSV and SQLite.

[Start a batch and review metadata](docs/batch.md) · [Understand the exported tables](docs/batch.md#results) · [Restore a closed panel](docs/batch.md#reopen-and-resize-windows)

Keep the private batch database on an unsynced local drive. It includes file paths and identifiers. Automatic counts require independent review.

## From a scan to a count

Open a processed Thorlabs 3D `.oct` file. The viewer finds candidate sweat ducts, reconstructs their measured locations and links the 3D view to three cross-sections. Select a candidate by its CSV number to inspect the signal behind the count.

| What you want to do | Where to start |
| --- | --- |
| Check the tissue behind a detection | [Inspect a duct](docs/guide.md#inspect-a-duct) in the native scan and reconstruction side by side |
| See why a bright spot was missed | [Compare detections](docs/guide.md#compare-detections) and step through its depth |
| Follow the detection process | [Play the analysis](docs/guide.md#play-the-analysis) from the original volume to the grouped count |
| Save a figure or measurement table | [Export results](docs/guide.md#export-results) as a PDF or CSV |

## Three detection methods

The methods start with the same candidate columns. Change **Inspect → Detection** to compare which columns each method keeps.

| Method | How it decides |
| --- | --- |
| **Original · flexible** (default) | Applies the standard checks and admits some wider or more tilted columns when thin, continuous slices support them. |
| **Adaptive** | Compares each column with a reference group measured in the same volume. It falls back to flexible Original when the comparison is unreliable. |
| **Merged** | Takes every column accepted by either method, then groups nearby columns once. |

[See the decision rules, worked example and limitations](docs/algorithms.md). Counts are experimental. Independent review is needed to assess missed ducts and false positives. Treat the shifted control as a noise check.

**Privacy.** The standalone viewer processes scans locally. Reports can contain images and source paths. Keep them and the original scans outside Git and shared storage.
