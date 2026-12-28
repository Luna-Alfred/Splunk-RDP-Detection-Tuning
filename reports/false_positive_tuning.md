
# False-Positive Management and Detection Tuning

## Project Overview

**Project:** Repeated Failed RDP Logon Detection Tuning  
**Platform:** Splunk SIEM  
**Category:** Detection Engineering / Security Operations  
**Test Data:** Synthetic authentication events

## 1. Objective

The objective of this exercise is to improve a repeated failed Remote Desktop Protocol (RDP) logon detection by identifying potential false positives and introducing additional context to support security analyst investigations.

A detection that generates too many unnecessary alerts can increase analyst workload and make genuine security incidents harder to identify.

## 2. Baseline Detection

The original detection identifies five or more failed RDP logons from the same source IP address within a five-minute window.

### Identified weakness

The baseline detection treats all qualifying activity similarly.

For example:
- A legitimate employee may repeatedly enter an incorrect password.
- An administrator may generate repeated failures during approved troubleshooting.
- An attacker may attempt to guess passwords against several accounts.

The original detection does not distinguish these scenarios.

## 3. Tuning Approach

The improved detection introduces additional context by examining the number of distinct accounts targeted by a source IP address.

The tuned detection assigns investigation priority:

| Condition | Priority |
|---|---|
| Three or more accounts targeted | High |
| Two accounts targeted | Medium |
| One account targeted | Review |

This helps analysts identify activity that may indicate password spraying while retaining visibility of repeated attempts against individual accounts.

## 4. Test Scenarios

Five synthetic scenarios were designed to evaluate the detection logic.

| Test | Scenario | Expected outcome |
|---|---|---|
| TC01 | One user repeatedly enters an incorrect password | Review |
| TC02 | One source targets five accounts | High |
| TC03 | One account receives six failed attempts | Review |
| TC04 | Only four failed attempts occur | No alert |
| TC05 | Three accounts receive repeated failures | High |

These scenarios are designed to assess the detection logic. They are not results from a live Splunk deployment.

## 5. False-Positive Analysis

Repeated failed logons do not automatically indicate malicious activity.

Legitimate causes may include:
- Incorrect or expired passwords.
- Outdated credentials stored on a device.
- Approved administrator troubleshooting.
- Shared network addresses used by multiple employees.

However, automatically excluding an IP address could hide suspicious activity, especially where multiple users share a VPN or network gateway.

For this reason, the tuned detection adds investigation context rather than automatically suppressing alerts.

## 6. Detection Quality Improvements

The tuned detection improves the original approach in three areas:

1. **Context:** It identifies how many distinct accounts are being targeted.
2. **Prioritization:** It gives analysts additional information for deciding which alerts to investigate first.
3. **Visibility:** It retains repeated failed-login alerts instead of automatically dismissing activity that might be malicious.

## 7. Recommended Analyst Actions

When investigating an alert, an analyst should:

1. Verify whether the source IP belongs to an authorized network.
2. Identify the affected user accounts.
3. Check whether multiple accounts were targeted.
4. Review authentication history and MFA results.
5. Examine endpoint and network activity for additional evidence.
6. Document the investigation outcome and any approved operational activity.

## 8. Limitations

This project uses synthetic data and illustrative Splunk SPL queries.

The queries have not been executed against a live Splunk environment. Field names and event extraction may differ depending on the organization's configuration.

The priority levels are demonstration logic, not universally validated severity thresholds. Production deployment would require testing against normal organizational authentication activity.

The test scenarios describe expected behavior; they do not constitute measured live detection performance.

## 9. Conclusion

This exercise demonstrates how detection logic can be improved by adding context and prioritization.

Rather than simply increasing thresholds or excluding known IP addresses, the tuned detection provides analysts with more useful information while preserving visibility of potentially suspicious authentication activity.

The result is a more informative detection that supports better alert triage and false-positive management.
