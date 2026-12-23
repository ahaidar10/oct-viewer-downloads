# Batch analysis and window controls

[Home](../README.md) · [Setup and single scans](guide.md) · [Detection methods](algorithms.md)

## Reopen and resize windows

With the main viewer active, open **Panels** in the menu bar or click **Panels** at the bottom right of the viewer. Either menu works with the Sweat ducts panel closed.

- **Batch Analysis** (Mac ⇧⌘B, Windows Ctrl+Shift+B) brings back the same queue. Closing the batch window hides it while analysis continues. Use **Pause after Scan** to pause processing. Keep the main viewer open.
- **Sweat ducts**, **Linked slices**, **Layer Controls**, **Layer List** and **Console** show or hide individual panels. **Compare Detections** reopens the comparison for an automatic scan.
- **Restore Panel Layout** (Mac ⇧⌘R, Windows Ctrl+Shift+R) docks the main panels in their original positions and hides the console. The scan, results and other viewer windows stay open.
- Drag a window edge or corner to resize it. Drag the separator between panels to redistribute space. Double-click a panel title to float it or dock it again. In a small window, scroll to reach controls that no longer fit.

You can reopen batches created with v0.18.0-preview1. Close the earlier viewer before reopening its private database. Never open the same batch for writing in two copies of the app.

## Start a batch

1. Open OCT Viewer. Choose **Batch Analysis** on the opening card or **Batch** beside Open.
2. Drop files or a parent folder into the batch window. **Add Folder** includes participant subfolders. Choose a local, private results location outside any synchronized folder. The app creates a separate directory with a private project database. Use **Add Files** or **Add Folder** again to extend it.
3. Search for **Review**. Double-click a Metadata cell or select **Review Metadata**. Compare each suggestion with the filename and immediate parent folder. Correct the fields and save. No source file is renamed. **Coverage** shows completed / selected scans for each participant and date across four site and condition combinations. Missing cells are visible. Three or four repeats are typical, with no imposed minimum.
4. Choose **Analyze All**. A search only filters the table. All pending scans run, even if metadata is unresolved. The ring estimates the active scan's stage. The bar tracks the batch. After the first successful scan, the ETA updates twice per second using elapsed time, completed scan durations and compressed file sizes. It excludes final export time.
5. Use **Pause after Scan** to stop at a safe boundary. **Open Batch** reloads the original `Private batch.sqlite` after a restart. **Resume** skips saved results. **Retry Failed** requeues failures. If a scan changes size or modification time, start a new batch with the updated file.
6. When processing finishes, select a completed row and choose **Open** to reuse the main viewer, or **Open in New Window** to compare full reconstructions side by side. Double-click a result for Open or right-click for both options. Each window reads the original file again and runs the same detection code. Inspect, compare, change detection methods and export manually. Batch inspections suppress automatic Desktop reports and leave batch measurements unchanged. Ordinary single-file opens retain their existing automatic reports.

## Metadata

An invented example is `999-001-XY_LeftPalm_NoSunscreen_22dec2026_02.oct`. The parser preserves leading zeroes, splits joined terms, handles common separators and maps control, untreated, no sunscreen and without sunscreen to **Control**. Palm and lower back are sites. Side is a separate optional field. The visit date accepts day, English month and four-digit year or YYYY-MM-DD. A visit is one calendar date per study and participant. Every file has its own scan ID, including repeat scans.

Participant folders such as `999-001-XY`, `999 001 XY` and `999_001_XY` match the same ID. Separators and capitalization may differ between the filename and folder. The app reads the side and treatment independently from each filename. Left or right can receive either treatment. Assignments can change between participants or visits. The app never fills in a missing treatment from the other scans.

In **Coverage**, a palm cell such as **Right 3 / 4** means three of four selected right-palm files finished for that condition. Both sides can appear in the same cell. **Unspecified** means the side was absent. **Missing** means there are no resolved files for that site and condition. A lower-back scan needs no side.

IDs are never fuzzily matched. Unknown words, missing required fields, approximate spellings, conflicting conditions, disagreement with a participant folder, or conflicting initials for an ID need review. A folder-only ID needs confirmation. A suggested field can be wrong even when a name looks valid. Verify assignments before research use. Corrections are local to the row. **Export Again** creates a fresh snapshot after corrections.

The parser suggests common one-letter substitutions, omissions, extra letters and adjacent swaps in labels, including joined words such as `LfetPalm`. Ambiguous negations can leave the condition blank. Existing batches keep their stored metadata and corrections. To apply the updated parser to all files, import them into a new batch. To keep existing measurements, review individual rows and export again.

## Results

**Private batch.sqlite** contains full paths, initials, IDs, dates and failure details. Keep this file local. It is required to reopen the queue. The project file is not encrypted by the viewer.

**Show Results Folder** opens a new results directory containing an Excel workbook, CSV files and an SQLite database with the same seven tables. Each new export leaves earlier snapshots untouched. By default the tables use batch-local subject codes and chronological visit numbers. The checkbox adds study ID, participant number and date for resolved rows. Initials, filenames, paths and raw images stay out of these tables. Codes and visit numbers can change when metadata or membership changes. Never link different batches by those codes. Treat all outputs as sensitive.

| Table | Contents |
| --- | --- |
| Summary | One row per scan, method counts and densities per mm², dimensions, spacing and status |
| Coverage | One row per subject, visit, site and condition. Selected and completed counts include a breakdown by left, right, midline and unspecified side. The mean density combines completed scans across sides. Use Summary for side-specific measurements. |
| Methods | One row per scan and method with rule version, shifted control count, fallback and quality warnings |
| Comparison | Merged detections supported by Original only, Adaptive only or both. Group membership can change between methods. |
| Ducts | One row per automatic group, keyed by scan, method and duct number. Includes proposal membership and measurements. |
| Steps | Filter counts, removals and control counts |
| Run | Software version, rules and batch start time |

Unresolved rows retain their measurements and carry a Review flag. Their participant, site, condition and visit fields stay blank in exports, and they are excluded from Coverage. Failed or pending scans have missing counts. A successful count of zero is a valid numeric result. A shifted control count is a noise check. All detections require independent validation.

Example in R from the results directory:

```r
scans <- read.csv("CSV/summary.csv", fileEncoding = "UTF-8-BOM")
usable <- subset(scans, status == "Done" & metadata == "Ready")
```

Example SQL against Results.sqlite:

```sql
SELECT subject, visit, site, condition, completed
FROM coverage
WHERE completed < 3
ORDER BY subject, visit, site, condition;
```

The queue processes one volume at a time. There is no configured scan count limit. Available disk space and memory still matter, especially with several 3D windows open. The app skips repeated resolved paths, hidden filenames and symlink files. Identical copies with different filenames can still count as separate scans. Keep the source volumes in place and use one writer per private project. The workbook splits long tables across sheets.
