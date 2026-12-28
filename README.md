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

**Testing note:** The examples use synthetic data. The SPL queries have not been validated in a live Splunk deployment.
