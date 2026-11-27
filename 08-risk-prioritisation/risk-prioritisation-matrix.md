# Risk Prioritisation Matrix

**Organisation:** CloudLedger Technologies (Pvt) Ltd  
**Document ID:** NIST-RPM-001  
**Version:** 1.0  
**Status:** Draft – Simulated Portfolio Assessment

## 1. Purpose

This document defines the criteria used to evaluate and prioritise cybersecurity risks identified during the NIST CSF 2.0 assessment.

Risks are prioritised according to their likelihood of occurrence and potential business impact.

## 2. Likelihood Criteria

| Score | Rating | Description |
|---|---|---|
| 1 | Rare | Very unlikely to occur |
| 2 | Unlikely | Could occur but is not expected frequently |
| 3 | Possible | May occur under certain circumstances |
| 4 | Likely | Expected to occur in many circumstances |
| 5 | Almost Certain | Expected to occur frequently or imminently |

## 3. Impact Criteria

| Score | Rating | Description |
|---|---|---|
| 1 | Insignificant | Minimal operational or business impact |
| 2 | Minor | Limited disruption or damage |
| 3 | Moderate | Noticeable operational or financial impact |
| 4 | Major | Significant business disruption or data exposure |
| 5 | Severe | Critical business disruption, major financial loss or serious data compromise |

## 4. Risk Calculation

Risk Score = Likelihood × Impact

The maximum possible risk score is 25.

## 5. Risk Classification

| Risk Score | Risk Level | Priority |
|---|---|---|
| 1–4 | Low | Low |
| 5–9 | Medium | Medium |
| 10–16 | High | High |
| 17–25 | Critical | Critical |

## 6. Risk Scoring Matrix

| Likelihood / Impact | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| 5 – Almost Certain | 5 | 10 | 15 | 20 | 25 |
| 4 – Likely | 4 | 8 | 12 | 16 | 20 |
| 3 – Possible | 3 | 6 | 9 | 12 | 15 |
| 2 – Unlikely | 2 | 4 | 6 | 8 | 10 |
| 1 – Rare | 1 | 2 | 3 | 4 | 5 |

## 7. Risk Prioritisation Results

Based on the simulated risk register:

| Risk ID | Risk Description | Score | Risk Level |
|---|---|---:|---|
| RISK-001 | Customer database data breach | 20 | Critical |
| RISK-002 | AWS cloud security compromise | 20 | Critical |
| RISK-003 | Employee credential compromise | 16 | High |
| RISK-004 | Network intrusion and delayed detection | 12 | High |
| RISK-005 | Ransomware or malware disruption | 15 | High |
| RISK-006 | Backup failure and data loss | 15 | High |

## 8. Risk Treatment Priority

The following priorities are recommended:

1. Address customer data exposure and cloud configuration risks.
2. Strengthen identity management and access controls.
3. Improve network and cloud security monitoring.
4. Strengthen incident response preparedness.
5. Validate backup integrity and restoration capabilities.

## 9. Review Requirements

Risk ratings should be reviewed when:

- Significant changes occur to systems or infrastructure.
- New threats or vulnerabilities are identified.
- Security incidents occur.
- New business services are introduced.
- Existing security controls change.

## 10. Conclusion

The risk prioritisation matrix provides a consistent approach to comparing cybersecurity risks and determining which risks require the earliest attention.

All scores and classifications in this document are simulated estimates for portfolio demonstration and require validation by actual risk owners in a real organisation.
