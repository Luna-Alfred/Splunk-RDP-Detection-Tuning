# Splunk-RDP-Detection-Tuning
Splunk SIEM detection engineering project demonstrating RDP authentication monitoring, false-positive analysis, and detection tuning.


## False-Positive Management and Detection Tuning

This project also includes a detection-tuning exercise focused on repeated failed RDP logons.

The exercise compares a baseline Splunk detection with an improved version that adds account-targeting context and investigation priorities.

### Included files

- `queries/baseline_detection.spl` — original repeated failed RDP detection.
- `queries/tuned_detection.spl` — improved detection with additional context.
- `data/synthetic_test_cases.csv` — five fictional test scenarios.
- `reports/false_positive_tuning.md` — analysis, tuning rationale, limitations and recommendations.

### Skills demonstrated

- Detection logic review.
- False-positive identification.
- Splunk SPL query development.
- Alert prioritisation.
- Detection quality assessment.
- Security investigation documentation.


## Detection Quality Assessment

A detection quality assessment was conducted to evaluate the repeated failed RDP logon detection.

The assessment considers:

- Detection accuracy.
- False-positive and false-negative risks.
- Authentication event coverage.
- Log quality and field reliability.
- Detection thresholds and time-window limitations.
- Precision and recall measurement requirements.

### Additional files

- `reports/detection_quality_assessment.md`
- `data/detection_quality_test_matrix.csv`

**Testing note:** The examples use synthetic data. The SPL queries have not been validated in a live Splunk deployment.
