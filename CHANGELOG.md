# Changelog

All notable changes to this project are documented here.

## [1.2] — 2026-07-24

### Added
- Real confusion matrix and feature importance results (Sections 8.1–8.2), computed against the actual dataset rather than shipped as unexecuted code
- The notebook now ships fully executed — every cell's real output (tables, charts) is embedded, not just the code
- A complete, exact time-based delay chart (month + day + hour) replaces the hour-only version, now backed by precise figures for all three dimensions
- A "Confusion Matrix" and "Feature Importance" subsection (8.1/8.2) in the performance report, with real figures and an explicit note on why Gini feature importance ranks `order_hour` above `shipping_mode` even though the raw delay-rate breakdown says otherwise

### Verified
- Every KPI, the profitability split, the delay distribution, and the classification report were re-derived from the real `DataCoSupplyChainDataset.csv` and matched the previously published figures exactly
- The v1.1 correction to the "Intra-Day Peaks" hour labels (20/12/14, not 21/11/12) is now confirmed against ground truth, not just the notebook's cached output
- The v1.0 report's Recommendation #4 named October as a peak delay month; Section 7's own numbers said September. Real data confirms September (55.4%) is correct and October (54.1%) is not a peak month — this repo has used September throughout since v1.0

## [1.1] — 2026-07-23

### Added
- Confusion matrix and feature importance analysis (Sections 8.1–8.2 of the notebook), with results to be generated locally once the dataset is in place
- `data/data_dictionary.md` — full column-by-column reference, split out from `data/README.md`
- `CONTRIBUTING.md`, `CHANGELOG.md`

### Changed
- Notebook renamed to `Supply_Chain_Delivery_Performance_Analytics.ipynb`
- All chart exports moved to 300 DPI
- Chart filenames simplified to be report-independent (e.g. `fig3_bottleneck_detection.png` → `bottleneck_detection_by_category.png`)
- Consolidated the performance report to a single PDF (previously shipped as both DOCX and PDF)

### Fixed
- Corrected two data-integrity issues found during review: the "Intra-Day Peaks" figures had the right percentages attached to the wrong hour labels (hours 20/12/14, not 21/11/12), and the classification report had two metrics off by 0.01 versus the model's actual output (Class 0 recall 0.73, not 0.72; Class 1 precision 0.79, not 0.78)
- Removed a duplicate `compute_delay_pct_by_category` definition and a `format_func` that was silently redefined with a different signature partway through the notebook

## [1.0] — 2026-07-21

### Added
- Initial GitHub packaging: README, LICENSE (MIT), requirements.txt, .gitignore
- Polished consulting-style performance report (executive summary, KPIs, profitability analysis, bottleneck detection, root-cause analysis, time-based patterns, ML results, prioritized recommendations, conclusion)
- Cleaned, documented analysis notebook with markdown narrative added between every section
- Recreated report figures (profitability distribution, delay distribution & profit, bottleneck detection, root-cause analysis, delay by hour)
