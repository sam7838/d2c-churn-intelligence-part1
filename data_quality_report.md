# Comprehensive Data Quality Audit Report

## 1. Executive Summary
An initial structural audit of the D2C dataset was completed to spot data capture anomalies, structural gaps, and potential timelines leaks before feeding data into downstream models. 

## 2. Identified Vulnerabilities & Technical Fixes

### A. Trailing Token Duplication (`orders.csv`)
* **Issue:** Multiple order codes were appended with an artificial `_DUP` tag, double-counting transactions.
* **Impact:** Distorts frequency metrics and skews total customer value trends.
* **Fix:** Stripped out the `_DUP` trailing string via regex replacement mapping and dropped matching duplicate IDs.

### B. Missing Demographic Fields (`customers.csv`)
* **Issue:** Significant structural gaps found in `loyalty_tier` and `skin_type`.
* **Impact:** Traditional dropping methods would discard viable records, reducing dataset sample size.
* **Fix:** Replaced missing values with explicit tags (`"Unenrolled"` and `"Not Provided"`), turning missing fields into valid tracking categories.

### C. Missing Performance Evaluations (`orders.csv`)
* **Issue:** Approximately 80 orders lack user-submitted feedback scores (`rating`).
* **Fix:** Imputed missing values using the global average of the pre-snapshot transaction history.

### D. Chronological Feature Leakage Risk (`orders.csv`)
* **Issue:** Contains transactions dated after the tracking cutoff date (`> 2025-09-30`).
* **Impact:** Serious data leakage. Incorporating post-snapshot inputs directly as predictive indicators invalidates model metrics.
* **Fix:** Formed an absolute data wall. Transactions dated past `2025-09-30` were strictly partitioned into a validation-only split for label tracking.