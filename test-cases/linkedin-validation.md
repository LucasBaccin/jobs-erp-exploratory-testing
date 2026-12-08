# Test Cases — LinkedIn Field Validation

## 1. Objective

Evaluate the LinkedIn field validation in the Jobs ERP resume builder, focusing on URL format validation and business rule consistency.

## 2. Test Environment

- Application: Jobs ERP
- Feature: Resume Builder
- Component: LinkedIn Profile URL
- Testing approach: Exploratory and functional testing
- Execution type: Manual

## 3. Test Scenarios

| ID | Test Scenario | Test Input | Expected Result | Execution Status |
|---|---|---|---|---|
| TC001 | Valid LinkedIn URL without www | `https://linkedin.com/in/user` | Accepted | Passed |
| TC002 | Valid LinkedIn URL with www | `https://www.linkedin.com/in/user` | Accepted | Passed |
| TC003 | LinkedIn URL without HTTPS | `linkedin.com/in/user` | Rejected | Passed |
| TC004 | LinkedIn URL with www but without HTTPS | `www.linkedin.com/in/user` | Rejected | Passed |
| TC005 | External domain using HTTPS | `https://otherdomain.com` | Rejected | Failed |
| TC006 | External domain containing linkedin.com in its path | To be executed | Rejected | Not Executed |
| TC007 | External domain using linkedin.com as a subdomain | To be executed | Rejected | Not Executed |

*Note: User is used as a placeholder in the test inputs.*

## 4. Test Execution Summary

The initial exploratory testing identified an inconsistency in the LinkedIn field validation.

The application accepts external HTTPS domains even though the field is intended to store a LinkedIn profile URL.

This behavior suggests that URL format validation may be implemented without enforcing the expected domain restriction.

## 5. Findings

- HTTPS is required by the observed validation behavior.
- Both LinkedIn URL formats tested, with and without www, are accepted.
- External HTTPS domains are also accepted.
- The observed behavior may violate the intended business rule of the field.

## 6. Conclusion

Additional negative test scenarios are proposed to evaluate domain validation robustness.

The identified behavior should be reviewed against the application's official business requirements before being classified as a confirmed defect.

**Testing performed independently by:** Lucas Baccin  
**Project:** Jobs ERP — Exploratory Testing & Business Rule Validation
