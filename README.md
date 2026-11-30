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

## Testing Commands and Their Usage 

---

# 1. Environment Setup Commands

### 1.1 Update Kali Linux Packages

**Command:**
```bash
sudo apt update
```

**Usage:** Updates the package information available from configured repositories.

### 1.2 Install Docker

**Command:**
```bash
sudo apt install docker.io -y
```

**Usage:** Installs Docker, which is used to run OWASP Juice Shop in a local container.

### 1.3 Start Docker Service

**Command:**
```bash
sudo systemctl enable --now docker
```

**Usage:** Starts Docker immediately and enables it to start automatically when the system boots.

### 1.4 Download OWASP Juice Shop Image

**Command:**
```bash
sudo docker pull bkimminich/juice-shop
```

**Usage:** Downloads the official OWASP Juice Shop Docker image.

### 1.5 Run OWASP Juice Shop

**Command:**
```bash
sudo docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

**Usage:** Runs the Juice Shop application locally on port 3000. The application is accessible at:

`http://127.0.0.1:3000`

### 1.6 Check Running Docker Containers

**Command:**
```bash
sudo docker ps
```

**Usage:** Displays currently running Docker containers.

---

# 2. HTTP Response and Security Header Testing

### 2.1 Check HTTP Response Headers

**Command:**
```bash
curl -I http://127.0.0.1:3000
```

**Usage:** Retrieves HTTP response headers without downloading the complete response body.

**Testing purpose:**
- Identify the HTTP response status.
- Inspect security-related headers.
- Check for the presence of Content Security Policy (CSP).
- Review headers such as X-Frame-Options and X-Content-Type-Options.

### 2.2 Inspect the Complete HTTP Response

**Command:**
```bash
curl -i http://127.0.0.1:3000
```

**Usage:** Displays both HTTP response headers and the response body.

---

# 3. Cross-Origin Resource Sharing (CORS) Testing

### 3.1 Test CORS with an External Origin

**Command:**
```bash
curl -i -H "Origin: https://example.com" http://127.0.0.1:3000
```

**Usage:** Sends a request containing an Origin header to inspect the application's CORS response.

**Testing purpose:**
- Check the Access-Control-Allow-Origin header.
- Identify whether wildcard origin access is configured.
- Review the application's cross-origin response behavior.

### 3.2 Test CORS Preflight Request

**Command:**
```bash
curl -i -X OPTIONS \
-H "Origin: https://example.com" \
-H "Access-Control-Request-Method: GET" \
http://127.0.0.1:3000
```

**Usage:** Sends an HTTP OPTIONS preflight request to inspect the server's CORS configuration.

**Testing purpose:**
- Review allowed HTTP methods.
- Inspect CORS-related response headers.
- Understand how the application handles preflight requests.

**Note:** Advertised HTTP methods do not automatically prove that every method is accessible or authorized.

---

# 4. API Endpoint Testing

### 4.1 Test Public Product Search API

**Command:**
```bash
curl -i -H "Origin: https://example.com" "http://127.0.0.1:3000/rest/products/search?q=apple"
```

**Usage:** Sends a request to the product search API using the search keyword `apple`.

**Testing purpose:**
- Check API response status.
- Inspect returned JSON data.
- Review CORS headers on the API response.
- Determine whether the endpoint exposes public product information.

### 4.2 Test User Identity Endpoint Without Authentication

**Command:**
```bash
curl -i http://127.0.0.1:3000/rest/user/whoami
```

**Usage:** Requests the current user identity endpoint without providing an authentication token.

**Testing purpose:**
- Observe the unauthenticated response.
- Check whether user information is returned.
- Compare the response with an authenticated request.

**Observed result:** HTTP 200 with an empty user object (`{"user":{}}`) in the tested response.

**Important:** HTTP 200 alone does not prove that the user is authenticated.

---

# 5. Authentication and Session Testing

### 5.1 Test Login Functionality

**Burp Suite activity:** Intercept the login request while logging in through the application.

**Endpoint:**
```http
POST /rest/user/login
```

**Usage:** Examines the login request and response to verify the authentication process.

**Testing purpose:**
- Inspect the login response.
- Verify whether an authentication token is issued.
- Understand how the application handles authentication.

### 5.2 Inspect the Authentication Token

**Burp Suite activity:** Open the login response in HTTP history or Repeater and inspect the `authentication` field.

**Usage:** Verifies whether the application returns an authentication token after successful login.

**Security note:** Never publish actual authentication tokens in reports, screenshots, or GitHub repositories.

### 5.3 Inspect Authenticated User Request

**Burp Suite activity:** Inspect the `/rest/user/whoami` request after login.

**Example request header:**
```http
Authorization: Bearer YOUR_TEST_TOKEN
```

**Usage:** Demonstrates how the application sends a bearer token to identify an authenticated user.

**Testing purpose:**
- Verify token transmission.
- Compare authenticated and unauthenticated responses.
- Check whether the application recognizes the logged-in user.

`YOUR_TEST_TOKEN` is a placeholder. Never use a real token in public documentation.

---

# 6. Access Control and IDOR/BOLA Testing

### 6.1 Identify the Basket Endpoint

**Endpoint:**
```http
GET /rest/basket/{basketId}
```

**Usage:** Retrieves basket information associated with the supplied basket ID.

### 6.2 Inspect the Basket Response

**Burp Suite activity:** Locate the basket request in HTTP history and send it to Repeater.

**Testing purpose:**
- Inspect the basket ID.
- Identify the UserId field.
- Review the returned basket information.
- Establish which account owns the basket.

### 6.3 Handle Cached Responses

**Burp Suite activity:** If the server returns `304 Not Modified`, remove the `If-None-Match` and `If-Modified-Since` request headers and resend the request.

**Usage:** Requests a fresh response rather than relying on a cached representation.

### 6.4 Perform Cross-Account Authorization Testing

**Burp Suite activity:**
1. Log in using controlled test Account A.
2. Identify Account A's basket ID.
3. Log in using controlled test Account B and identify its basket ID.
4. Use Account A's authenticated session to request Account B's basket.
5. Repeat the test in the opposite direction.
6. Inspect the HTTP status and returned `data.id` and `data.UserId` fields.

**Endpoint example:**
```http
GET /rest/basket/6
```

**Usage:** Tests whether the application verifies basket ownership before returning basket information.

**Finding:** Cross-account basket reading was confirmed in the tested local environment.

**Vulnerability classification:** Insecure Direct Object Reference (IDOR) / Broken Object-Level Authorization (BOLA).

**Scope limitation:** Read access was tested. Write, modification, and deletion access were not established by these tests.

---

# 7. Evidence Collection and Documentation

### 7.1 Capture Testing Evidence

**Burp Suite activity:** Capture screenshots of relevant requests and responses in Repeater.

**Evidence should include:**
- HTTP request method and endpoint.
- HTTP response status.
- Relevant response fields.
- Account context used for the test.

### 7.2 Protect Sensitive Information

Before publishing screenshots or reports, redact:
- Authorization tokens.
- Cookies and session identifiers.
- Passwords.
- Sensitive personal information.

### 7.3 Document Findings

For each finding, record:
- Finding title.
- Affected endpoint.
- Vulnerability description.
- Steps to reproduce.
- Evidence.
- Impact.
- Severity and its justification.
- Recommended remediation.

---

# 8. Important Testing Notes

1. All tests were performed against the authorized local OWASP Juice Shop environment.
2. cURL was used for HTTP requests and response inspection.
3. Burp Suite Community Edition was used for request interception, Repeater testing, authentication inspection, and access-control testing.
4. HTTP 200 does not automatically indicate successful authentication or authorization.
5. A wildcard CORS header does not automatically establish a security vulnerability.
6. The confirmed IDOR/BOLA finding was based on cross-account basket read access.
7. No unauthorized third-party systems were tested.

---

# 9. Recommended Remediation for IDOR/BOLA

The application should:
- Verify basket ownership on the server for every basket request.
- Derive the authenticated user identity from the validated session or token.
- Reject requests for baskets owned by other users.
- Return an appropriate HTTP 403 Forbidden or 404 Not Found response.
- Apply object-level authorization checks consistently to all relevant API endpoints.

---

**End of Document**

**Project:** SWYNEX Security Fundamentals Assessment  
**Target:** OWASP Juice Shop  
**Prepared by:** Hasnain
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


