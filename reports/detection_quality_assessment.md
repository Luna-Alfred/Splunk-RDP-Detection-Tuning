
# Detection Quality Assessment

## 1. Project Overview

**Detection:** Repeated Failed RDP Logons  
**Platform:** Splunk SIEM  
**Detection Type:** Authentication Monitoring  
**Assessment Type:** Synthetic Test Scenario Evaluation

## 2. Assessment Objective

The objective is to evaluate whether the RDP detection identifies suspicious authentication behaviour while limiting unnecessary alerts.

A detection should not simply generate alerts. It should provide useful, accurate and actionable information to security analysts.

## 3. Detection Coverage

The detection focuses on:

- Windows Security Event ID 4625.
- Logon Type 10 (Remote Interactive/RDP).
- Five or more failed attempts.
- A five-minute time window.
- Source IP address and targeted account information.

### Coverage limitations

The detection does not currently cover:

- Successful logons by themselves.
- Failed logons using other logon types.
- Authentication activity from systems that do not forward the required Windows events.
- Attacks that remain below the configured threshold.
- Suspicious activity that falls across separate five-minute buckets.

These limitations should be considered when evaluating the detection.

## 4. Detection Quality Criteria

| Criterion | Assessment question |
|---|---|
| Accuracy | Does the detection identify qualifying failed RDP activity? |
| False positives | Can legitimate activity trigger unnecessary alerts? |
| False negatives | Could suspicious activity escape detection? |
| Coverage | Are the relevant authentication events collected? |
| Reliability | Are timestamps and event fields correctly extracted? |

## 5. Test Scenario Evaluation

| Scenario | Expected result | Quality consideration |
|---|---|---|
| Five failed RDP attempts against one account | Alert | Detects repeated authentication failures |
| Five failed attempts against five accounts | Alert, high priority | Helps identify possible password spraying |
| Four failed RDP attempts | No alert | Activity remains below threshold |
| Failed local logons | No alert | Outside the detection scope |
| Failed RDP attempts with missing source IP | May not be detected correctly | Data quality limitation |
| Attempts split across two five-minute buckets | May not trigger | Time-window limitation |

These are expected outcomes based on the detection design, not measured results from a live Splunk deployment.

## 6. False-Positive and False-Negative Risks

### False-positive risks

- Users entering incorrect passwords repeatedly.
- Expired credentials.
- Approved administrator troubleshooting.
- Shared network addresses.

### False-negative risks

- An attacker making fewer than five attempts.
- Attempts distributed across multiple source addresses.
- Activity split across separate time buckets.
- Missing or incorrectly extracted authentication fields.

## 7. Detection Improvement Recommendations

The following improvements are recommended:

1. Validate Windows event collection and field extraction.
2. Review threshold settings against normal authentication activity.
3. Consider monitoring additional logon types where relevant.
4. Evaluate time-window boundaries and alternative correlation methods.
5. Add enrichment from endpoint, identity and network security sources.
6. Review alert outcomes regularly to identify missed detections and unnecessary alerts.

## 8. Detection Quality Metrics

A production security team can measure detection performance using:

**Precision**

The proportion of generated alerts that are confirmed true positives.

Precision = True Positives / (True Positives + False Positives)

**Recall**

The proportion of known relevant malicious events successfully detected.

Recall = True Positives / (True Positives + False Negatives)

**False Positive Rate**

The proportion of benign events incorrectly identified as suspicious.

These metrics require labelled test data or reviewed operational alerts. They cannot be reliably calculated from the small synthetic scenarios in this portfolio exercise.

## 9. Overall Assessment

The detection provides useful visibility into repeated failed RDP authentication attempts and adds account-targeting context to help prioritise investigations.

However, its effectiveness depends on reliable Windows event collection, correct field extraction, suitable thresholds and validation against realistic authentication activity.

The current implementation is a demonstration of detection design and assessment. It has not been deployed or tested in a live Splunk environment.

## 10. Conclusion

Detection quality is not determined by whether a rule generates an alert.

A useful detection must identify relevant activity, provide sufficient investigative context, minimise unnecessary noise and account for possible blind spots.

This assessment demonstrates a structured approach to evaluating and improving security detections.
