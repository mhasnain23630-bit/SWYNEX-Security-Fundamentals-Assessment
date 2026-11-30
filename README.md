# SWYNEX-Security-Fundamentals-Assessment
Web Application Security Assessment using Burp Suite, cURL, and OWASP Juice Shop. Includes security observations, authentication testing, and IDOR/BOLA vulnerability analysis.
# SWYNEX – Security Fundamentals Assessment

## Web Application Security Assessment

![Security](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Testing](https://img.shields.io/badge/Testing-Web%20Application-orange)
![Tools](https://img.shields.io/badge/Tools-Burp%20Suite%20%7C%20cURL-red)
![Environment](https://img.shields.io/badge/Environment-OWASP%20Juice%20Shop-green)

## Project Overview

This repository contains my practical Web Application Security Assessment conducted as part of the SWYNEX Security Fundamentals Assessment.

The assessment was performed in an authorized local testing environment using OWASP Juice Shop. The main objective was to understand web application security, inspect HTTP requests and responses, evaluate authentication behavior, and identify potential security weaknesses.

The testing process involved analyzing application traffic, examining API endpoints, verifying authentication mechanisms, and conducting access-control testing using Burp Suite and cURL.

## Objectives

- Understand HTTP requests and responses.
- Inspect HTTP security headers.
- Examine Cross-Origin Resource Sharing (CORS).
- Analyze public API endpoints.
- Understand authentication and session handling.
- Inspect Bearer token transmission.
- Evaluate API access-control mechanisms.
- Identify and document IDOR/BOLA vulnerabilities.
- Recommend appropriate security improvements.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Burp Suite Community Edition | HTTP interception, analysis, and Repeater testing |
| cURL | HTTP request and response analysis |
| OWASP Juice Shop | Intentionally vulnerable web application |
| GitHub | Project documentation and version control |

## Testing Scope

The assessment covered the following areas:

1. HTTP Response and Security Header Inspection
2. Cross-Origin Resource Sharing (CORS) Testing
3. Public API Endpoint Analysis
4. Unauthenticated API Response Testing
5. Authenticated Session Verification
6. Login and Authentication Token Inspection
7. Authorization Header Verification
8. Authenticated and Unauthenticated Request Comparison
9. Basket API Inspection
10. Cross-Account Access-Control Testing

## Key Security Finding

### IDOR / Broken Object-Level Authorization (BOLA)

**Affected Endpoint:**

`GET /rest/basket/{basketId}`

**Severity:** Medium (provisional)

**Description:**

During cross-account testing, two separate test accounts were used to evaluate basket access controls.

The testing demonstrated that Account A could retrieve Account B's basket information by changing the basket identifier in the API request. The same behavior was observed in the reverse direction.

The server returned HTTP `200 OK` and exposed basket information associated with the other test account.

**Security Impact:**

This behavior may allow authenticated users to access shopping basket information belonging to other users without proper ownership verification.

**Recommended Remediation:**

- Implement server-side object ownership verification.
- Validate the authenticated user's identity for every basket request.
- Restrict access to resources belonging to the authorized user.
- Return an appropriate `403 Forbidden` or `404 Not Found` response when access is unauthorized.
- Apply authorization checks consistently across basket-related API endpoints.

## Security Observations

Other observations recorded during testing included:

- Wildcard CORS configuration on inspected endpoints.
- Absence of a Content-Security-Policy header in the inspected homepage response.
- Successful retrieval of public product information.
- Correct recognition of the authenticated user when a valid token was supplied.

These observations should not automatically be interpreted as confirmed vulnerabilities.

## Repository Structure

```text
swynex-security-fundamentals-assessment/
│
├── README.md
│
├── Documentation/
│   └── Security-Assessment-Report.docx
│
├── Evidence/
│   ├── IDOR-Account-A-to-B.png
│   └── IDOR-Account-B-to-A.png
│
├── Findings/
│   └── IDOR-BOLA-Finding.md
│
└── Recommendations/
    └── Security-Remediation.md
```

## Learning Outcomes

Through this assessment, I gained practical experience in:

- Analyzing web application traffic.
- Using Burp Suite Proxy and Repeater.
- Understanding HTTP methods and status codes.
- Inspecting authentication tokens.
- Analyzing API behavior.
- Performing controlled access-control testing.
- Identifying IDOR/BOLA vulnerabilities.
- Preparing security findings and remediation recommendations.

## Disclaimer

This project was conducted strictly for educational purposes in an authorized local testing environment using OWASP Juice Shop.

All testing was performed against the intentionally vulnerable lab application and controlled test accounts. No unauthorized systems or third-party accounts were targeted.

## Author

**Name:** Hasnain

**Assessment:** SWYNEX Security Fundamentals Assessment

**Domain:** Cybersecurity | Web Application Security

---

*This repository documents my practical cybersecurity learning, testing methodology, findings, and technical progress.*
