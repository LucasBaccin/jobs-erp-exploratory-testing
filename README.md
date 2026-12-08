# Jobs ERP — Exploratory Testing & Business Rule Validation

## Overview

This repository documents an independent exploratory testing study conducted on the Jobs ERP resume builder.

The investigation focused on the LinkedIn field validation, identifying a potential inconsistency between the field's intended business purpose and the validation behavior observed during testing.

The goal was to investigate the behavior, reproduce the scenario, analyze the potential impact, and document the findings using software quality assurance practices.

> **Disclaimer:** This is an independent QA study. It is not affiliated with, endorsed by, or commissioned by Jobs ERP.

## Objectives

- Investigate form validation behavior.
- Analyze HTTP responses and API request failures.
- Evaluate business rule consistency.
- Identify potential false-positive validations.
- Document reproducible scenarios.
- Assess potential user experience impact.
- Produce a structured bug report.

## Test Scenario

**Feature:** Resume Builder  
**Field:** LinkedIn Profile URL  
**HTTP Method observed:** PUT  
**HTTP Status observed:** 422 — Unprocessable Content

### Observed Behavior

The LinkedIn field accepts URLs from external domains, even though its intended purpose is to store a LinkedIn profile URL.

### Test Matrix

| Test Input | Observed Result | Expected Result |
|---|---|---|
| `https://linkedin.com/in/user` | Accepted | Accepted |
| `https://www.linkedin.com/in/user` | Accepted | Accepted |
| `www.linkedin.com/in/user` | Rejected | Rejected |
| `linkedin.com/in/user` | Rejected | Rejected |
| `https://otherdomain.com` | Accepted | Rejected |

*The expected results are based on the intended purpose of the LinkedIn-specific field.*

## Potential Defect

The field appears to validate URL structure without enforcing the expected LinkedIn domain.

This may allow semantically invalid information to be stored and subsequently displayed as a LinkedIn hyperlink in the generated resume.

### Potential Impact

- Incorrect professional profile information.
- Misleading hyperlinks in generated resumes.
- Inconsistent business rule enforcement.
- Negative user experience.
- Potential user dissatisfaction and reduced trust in the platform.

## Severity & Priority Assessment

| Classification | Assessment |
|---|---|
| Defect Category | Functional Validation / Business Rules |
| Severity | Low to Medium |
| Priority | Medium |
| Status | Independently identified; not confirmed by the vendor |

## Evidence

### Reproduction Video

[Watch the bug reproduction video](https://youtu.be/rA2OJAauDq0)

### Bug Report

[Access the complete bug report](docs/Bug_Report_Jobs_ERP.pdf)

### Test Cases

[View the detailed test cases](test-cases/linkedin-validation.md)

## Testing Approach

The investigation followed an exploratory testing approach:

1. Progressive isolation of form fields.
2. Identification of the field associated with the observed failure.
3. Inspection of browser developer tools.
4. Analysis of HTTP request and response behavior.
5. Execution of positive and negative test scenarios.
6. Comparison between observed behavior and expected business rules.
7. Risk and priority assessment.

## Skills Demonstrated

- Exploratory Testing
- Functional Testing
- Negative Testing
- Business Rule Validation
- API Request Analysis
- HTTP Status Code Analysis
- Bug Reporting
- Test Case Design
- Risk-Based Testing
- User Experience Analysis

## Final Considerations

This case demonstrates how exploratory testing can uncover potential functional inconsistencies beyond basic input validation.

A technically valid URL does not necessarily represent valid business information.

The investigation highlights the importance of validating both data structure and business context to ensure software quality and a consistent user experience.

---

**Author:** Lucas Baccin  
**Focus:** Quality Assurance | Software Testing | Test Automation

**Project type:** Independent Exploratory Testing Case Study
