# FUTURE_CS_01 - Vulnerability Assessment Report

**Future Interns - Cyber Security Internship (Task 1)**

Intern: Gagana Sai Kagitha
CIN: FIT/NOV26/CS10815
Track: Cyber Security (CS)
Date: December 2026

## About this project
This project is a vulnerability assessment report for a practice website. A vulnerability assessment is a health check of a website: it finds weak points, rates how serious they are (Low, Medium, High) and explains how to fix them in simple business language.

## Target
Altoro Mutual demo banking website (demo.testfire.net). It is a deliberately insecure practice site published by HCL Software for security training. No real website was tested.

## Files
- `Vulnerability_Assessment_Report_Designed.pdf` - the full 5-page report

## What the report covers
1. Executive summary with overall risk (High)
2. Summary table of 10 findings mapped to the OWASP Top 10
3. Details of the 3 high-risk findings: SQL injection, cross-site scripting (XSS), personal data disclosure
4. Medium and low risk findings
5. Remediation (action) plan in priority order
6. Limitations and conclusion

## Findings at a glance
| Risk | Count | Examples |
|------|-------|----------|
| High | 3 | SQL injection, XSS, personal data disclosure |
| Medium | 4 | Open redirect, missing CSRF tokens, missing anti-clickjacking, missing CSP |
| Low | 3 | Mixed content, missing SRI, relative path confusion |

## Method
- Review of public documentation of the practice site (HCL AltoroJ project and the OWASP ZAP guide for AltoroJ)
- Classification of each weakness by impact and likelihood
- Mapping to the OWASP Top 10 (2021)
- Plain-language business impact and fixes

## Important note
This is a desk-based assessment built from public documentation. No active attack or scan was run by the author. The risk ratings are informed estimates, not test results.

## Skills practised
Vulnerability analysis, risk classification, security reporting, communicating risk in business language.

## References
- HCL Software, AltoroJ project (github.com/AppSecDev/AltoroJ)
- OWASP ZAP, "AltoroJ / testfire.net" (zaproxy.org/docs/testapps/altoroj/)
- OWASP Top 10 (2021)
