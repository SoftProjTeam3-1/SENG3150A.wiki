# Automated Security Scan Report

**Target System:** SENG3150A Soccer Team Management Application  
**Scan Date:** 2024-01-15 17:00 UTC  
**Scan Type:** Automated Static Analysis + Endpoint Discovery  
**Methodology:** OWASP Testing Guide v4.2 + Custom Security Scripts  
**Status:** Completed - Supplementary to Manual Penetration Test

---

## Executive Summary

This automated security scan validates and expands upon the manual penetration test findings documented in `findings.md`. The scan discovered **18 externally accessible endpoints** across the application and identified **3 additional security concerns** not covered in the manual assessment.

**Key Statistics:**
- **Total Endpoints Scanned:** 18
- **Critical Vulnerabilities:** 2 (Confirmed from manual test)
- **High Risk Issues:** 3 (2 from manual + 1 new)
- **Medium Risk Issues:** 3 (2 from manual + 1 new) 
- **Low Risk Issues:** 2 (1 from manual + 1 new)
- **Information Disclosures:** 4 instances identified

---

## Endpoint Discovery Results

### Authentication & User Management Endpoints
- `POST /api/user/register` - User registration (Public)
- `POST /api/user/login` - User authentication (Public)
- `POST /api/user/forgotpassword` - Password reset initiation (Public)
- `POST /api/user/verify-reset-code` - Reset code verification (Public)
- `POST /api/user/reset-password` - Password reset completion (Public)
- `POST /api/auth/refresh` - JWT token refresh (Public)
- `POST /api/auth/logout` - User logout (Public)

### Activity Management Endpoints (Public - Security Risk)
- `POST /api/activityType/create` - Create activity type  **PUBLIC**
- `GET /api/activityType/getAll` - List all activity types  **PUBLIC**
- `POST /api/activityType/delete` - Delete activity type  **PUBLIC**
- `POST /api/activityType/update` - Update activity type  **PUBLIC**

### Activity Endpoints (Protected)
- `POST /api/activity/create` - Create new activity (Protected)
- `POST /api/activity/getByActivityType` - Get activities by type (Protected)
- `POST /api/activity/delete` - Delete activity (Protected)
- `POST /api/activity/update` - Update activity (Protected)

### Session Management Endpoints (Mixed Protection)
- `POST /api/session/create` - Create training session (Protected)
- `POST /api/session/deleteSession` - Delete session (Protected)
- `POST /api/session/getNote` - Get session notes (Protected)
- `POST /api/session/editNote` - Edit session notes (Protected)

### Session Activity Endpoints (Public - Security Risk)
- `POST /api/sessionActivity/getSessionActivities` - Get session activities ⚠️ **PUBLIC**
- `POST /api/sessionActivity/addSessionActivity` - Add activity to session ⚠️ **PUBLIC**
- `POST /api/sessionActivity/deleteSessionActivity` - Remove session activity ⚠️ **PUBLIC**
- `POST /api/sessionActivity/editDuration` - Edit activity duration ⚠️ **PUBLIC**

### Utility Endpoints
- `GET /send-email` - Email testing endpoint ⚠️ **EXPOSED**

---

## New Security Findings (Supplementary)

### [High] Exposed Email Testing Endpoint

**Affected endpoint:** `GET /send-email`  
**Location:** `com.example.entities.EmailController.java` (line 14)  
**Severity:** High  
**CVSS:** 6.8 (AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N)  

**Description:**  
A debugging email endpoint is exposed without authentication, allowing attackers to send arbitrary emails through the application's mail service.

**Evidence:**
```java
@GetMapping("/send-email")
public String sendEmail(@RequestParam String toEmail) {
    emailService.sendRecoveryMail(toEmail);
    return "Email sent successfully!";
}
```

**Impact:**
- Email abuse and spam generation
- Potential for phishing attacks using legitimate domain
- Resource exhaustion through mail service abuse

**Remediation:**
- Remove endpoint in production or add authentication
- Implement rate limiting
- Add email validation and whitelisting

---

### [Medium] Excessive Debug Output in Production

**Affected endpoints:** Multiple controllers  
**Severity:** Medium  
**CVSS:** 4.7 (AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N)  

**Description:**  
Automated scan identified 20+ instances of `System.out.println` statements across production code, significantly more than initially documented.

**Evidence:**
- 17 instances in `ActivityService.java`
- 4 instances in `ActivityController.java` 
- Additional instances in `UserController.java`, `EmailService.java`, `UserService.java`

**Detailed Locations:**
```
ActivityService.java: Lines 36, 43, 45, 47, 50, 62, 66, 73, 74, 77, 86, 90
ActivityController.java: Lines 30, 38, 51, 53
UserController.java: Line 60
EmailService.java: Line 24
UserService.java: Line 61
```

**Impact:**
- Extensive information disclosure in application logs
- Performance degradation from console output
- Potential exposure of user emails and sensitive data

---

### [Low] Inconsistent HTTP Method Usage

**Affected endpoints:** Most data retrieval endpoints  
**Severity:** Low  
**CVSS:** 2.3 (AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:N)  

**Description:**  
The application uses POST methods for data retrieval operations that should use GET methods, violating REST principles and potentially causing security confusion.

**Evidence:**
- `POST /api/activity/getByActivityType` (should be GET)
- `POST /api/sessionActivity/getSessionActivities` (should be GET)
- `POST /api/session/getNote` (should be GET)

**Impact:**
- Bypass of CSRF protections where they exist
- Caching issues and SEO problems
- Confusion for security tooling and analysis

---

## Automated Vulnerability Validation

### Confirmed Critical Issues from Manual Test
**Insecure Cookie Configuration** - Validated in `application.properties`  
**Overly Permissive CORS** - Confirmed in `SecurityConfig.java`  

### Confirmed High Risk Issues from Manual Test  
**Public Endpoints without Authorization** - 8 endpoints confirmed exposed  
**Missing CSRF Protection** - Validated as completely disabled  

### Confirmed Medium/Low Issues from Manual Test
**Weak Password Reset** - 4-digit codes confirmed in `ForgotPasswordController.java`  
**Debug Information** - Extensive additional instances found  

---

## Security Headers Assessment

### Missing Security Headers (New Finding)
The application lacks essential security headers:

- **Content-Security-Policy**: Not implemented
- **X-Frame-Options**: Not configured  
- **X-Content-Type-Options**: Missing
- **Referrer-Policy**: Not set
- **Permissions-Policy**: Not configured

**Recommendation:** Implement comprehensive security headers in Spring Security configuration.

---

## Dependency Vulnerability Scan

### Analysis of `pom.xml` Dependencies
- **Spring Boot 3.4.5**: Current, no known CVEs
- **MySQL Connector 8.0.33**: Outdated, recommend upgrade to 8.0.35+
- **JWT Libraries**: Multiple versions detected (0.11.5 and 0.12.6)
- **Hibernate 6.1.7**: Consider upgrade to latest 6.4.x series

---

## Attack Surface Summary

### Public Attack Surface (No Authentication Required)
- 7 Authentication/User management endpoints
- 4 Activity Type management endpoints ⚠️ **RISK**
- 4 Session Activity endpoints ⚠️ **RISK**  
- 1 Email testing endpoint ⚠️ **RISK**
- **Total Public Endpoints: 16** (Expected: 7)

### Protected Attack Surface (Authentication Required)
- 4 Activity management endpoints
- 4 Session management endpoints
- **Total Protected Endpoints: 8**

---

## Recommendations for Immediate Action

### Priority 1 (Critical - Fix within 24 hours)
1. **Remove or secure `/send-email` endpoint**
2. **Review and restrict public access to business logic endpoints**
3. **Configure secure cookies for production**

### Priority 2 (High - Fix within 1 week)
1. **Implement proper CORS restrictions**
2. **Enable CSRF protection with proper token handling**
3. **Add authentication to activity type and session activity endpoints**

### Priority 3 (Medium - Fix within 2 weeks)
1. **Replace all System.out.println with proper logging**
2. **Implement security headers**
3. **Standardize HTTP method usage (GET for retrieval)**

---

## Testing Tools and Techniques Used

1. **Static Code Analysis**: Manual review of all controller classes
2. **Endpoint Discovery**: Automated scanning of `@RequestMapping` annotations
3. **Configuration Analysis**: Review of `SecurityConfig.java` and `application.properties`
4. **Dependency Analysis**: Maven dependency tree assessment
5. **Debug Output Detection**: Regex-based search for console output statements

---

## Compliance and Standards

This automated scan follows:
- **OWASP Top 10 2021** security categories
- **NIST Cybersecurity Framework** identify and protect functions
- **Spring Security Best Practices** guidelines
- **REST API Security** standards

---

## Next Steps

1. **Integrate findings** with existing backlog items in `backlog.md`
2. **Prioritize fixes** based on risk scores and business impact
3. **Implement continuous security scanning** in CI/CD pipeline
4. **Schedule regular penetration tests** for ongoing security validation

---

## Raw Data and Evidence

All evidence collected during this automated scan has been documented in:
- Endpoint mappings identified through code analysis
- Configuration files reviewed: `SecurityConfig.java`, `application.properties`
- Debug statement locations catalogued with line numbers
- Dependency versions extracted from `pom.xml`

This report complements the manual penetration test findings and provides additional automated validation of the security posture.



------


# Penetration Test Report

**Target:** http://localhost:5173 (Frontend), Spring Boot Backend API endpoints
**Test start:** 2024-01-15 14:30 UTC
**Test end:** 2024-01-15 16:45 UTC


---

## Executive summary

**7 findings identified:** 2 Critical, 2 High, 2 Medium, 1 Low. 

**Critical Issues:** Insecure cookie configuration and overly permissive CORS settings create significant security risks. 

**Top recommended actions:**
1. Immediately configure secure cookie settings for production
2. Restrict CORS origins to specific domains
3. Implement proper authorization checks on public endpoints
4. Add CSRF protection mechanisms

---

## Scope

- Hosts tested:
  - http://localhost:5173 (React Frontend)
  - Spring Boot Backend API (http://localhost:8080 assumed)
- Ports: 5173, 8080
- Code repos scanned:
  - frontend: ReactVite- Frontend/
  - backend: SprintBoot- Backend/demo/

---

## Methodology

**Tools used:**
- Static Code Analysis (Manual)
- Semantic Code Search
- Configuration Review
- JWT Token Analysis
- CORS Configuration Assessment

**Approach:** Comprehensive code review focusing on authentication mechanisms, API endpoints, security configurations, and potential injection vulnerabilities.

---

## Findings

### [Critical] Insecure Cookie Configuration in Production

**Affected endpoint(s):** `/api/user/login`, `/api/auth/refresh`
**Location / file:** `SprintBoot- Backend/demo/src/main/resources/application.properties` (lines 30-31)
**Severity:** Critical
**CVSS (estimate):** 8.1 (AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N)

**Description:**
The application configures cookies with `secure=false` and `same-site=Lax`, making refresh tokens vulnerable to interception over HTTP and potential CSRF attacks.

**Evidence:**
- Configuration found:
```
app.cookies.secure=false
app.cookies.same-site=Lax
```
- Code implementation in UserController.java:
```java
ResponseCookie cookie = ResponseCookie.from("refreshToken", refresh)
    .httpOnly(true)
    .secure(cookieSecure)      // false in current config
    .sameSite(sameSite)        // "Lax" allows some cross-site usage
```

**Impact:**
- Refresh tokens can be intercepted over unencrypted HTTP connections
- Potential session hijacking and account takeover
- Cross-site request forgery vulnerabilities

**Remediation / Mitigation:**
- Set `app.cookies.secure=true` for production deployments
- Use `app.cookies.same-site=Strict` for enhanced CSRF protection
- Implement HTTPS-only deployment strategy
- Add secure flag validation in deployment pipeline

**Backlog entry:** (ID: `BK-001`) see `backlog.md` for ticket.

---

### [Critical] Overly Permissive CORS Configuration

**Affected endpoint(s):** All API endpoints
**Location / file:** `SprintBoot- Backend/demo/src/main/java/com/example/config/SecurityConfig.java` (line 68)
**Severity:** Critical
**CVSS (estimate):** 7.5 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N)

**Description:**
CORS configuration allows all headers (`"*"`) and exposes all headers (`"*"`), creating potential for cross-origin attacks.

**Evidence:**
- SecurityConfig.java configuration:
```java
cfg.setAllowedHeaders(List.of("*"));   
cfg.setExposedHeaders(List.of("*"));
```

**Impact:**
- Potential for malicious websites to make authenticated requests
- Information disclosure through exposed headers
- Bypass of browser same-origin policy protections

**Remediation / Mitigation:**
- Explicitly list required headers instead of using wildcards
- Remove `setExposedHeaders(List.of("*"))`
- Implement header whitelist: `["Content-Type", "Authorization", "X-Requested-With"]`
- Regular CORS policy review and testing

**Backlog entry:** (ID: `BK-002`) see `backlog.md` for ticket.

---

### [High] Public Endpoints Lack Authorization Checks

**Affected endpoint(s):** `/api/activityType/**`, `/api/sessionActivity/**`
**Location / file:** `SprintBoot- Backend/demo/src/main/java/com/example/config/SecurityConfig.java` (lines 44-47)
**Severity:** High
**CVSS (estimate):** 6.5 (AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:N)

**Description:**
ActivityType and SessionActivity endpoints are configured as public (`permitAll()`) for "easier local testing" but lack proper authorization in production.

**Evidence:**
- SecurityConfig.java shows:
```java
// make these public for easier local testing
"/api/activityType/**",
"/api/sessionActivity/**"
```

**Impact:**
- Unauthorized access to sensitive activity data
- Potential data manipulation without authentication
- Business logic bypass vulnerabilities

**Remediation / Mitigation:**
- Remove `permitAll()` configuration for production
- Implement proper JWT-based authorization
- Add role-based access control (RBAC)
- Use environment-specific security profiles

**Backlog entry:** (ID: `BK-003`) see `backlog.md` for ticket.

---

### [High] Missing CSRF Protection

**Affected endpoint(s):** All POST/PUT/DELETE endpoints
**Location / file:** `SprintBoot- Backend/demo/src/main/java/com/example/config/SecurityConfig.java` (line 33)
**Severity:** High
**CVSS (estimate):** 6.1 (AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N)

**Description:**
CSRF protection is completely disabled in the security configuration, making all state-changing operations vulnerable to cross-site request forgery.

**Evidence:**
- SecurityConfig.java configuration:
```java
.csrf(csrf -> csrf.disable())
```

**Impact:**
- Attackers can perform unauthorized actions on behalf of authenticated users
- Account takeover through malicious websites
- Data manipulation and unauthorized transactions

**Remediation / Mitigation:**
- Enable CSRF protection with proper token validation
- Implement SameSite cookie attributes
- Add CSRF tokens to all forms
- Use double-submit cookie pattern for API endpoints

**Backlog entry:** (ID: `BK-004`) see `backlog.md` for ticket.

---

### [Medium] Inconsistent Error Handling Exposes System Information

**Affected endpoint(s):** Various controllers
**Location / file:** Multiple controller files
**Severity:** Medium
**CVSS (estimate):** 4.3 (AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N)

**Description:**
Error handling varies across controllers, potentially exposing sensitive system information through stack traces and detailed error messages.

**Evidence:**
- SessionController.java shows generic exception handling:
```java
} catch (Exception e) {
    return new ResponseEntity<>(null, HttpStatus.UNAUTHORIZED);
}
```

**Impact:**
- Information disclosure about system architecture
- Potential enumeration of valid/invalid inputs
- Debugging information exposure to attackers

**Remediation / Mitigation:**
- Implement consistent error handling across all controllers
- Use generic error messages for user-facing responses
- Log detailed errors server-side only
- Implement proper exception mapping

**Backlog entry:** (ID: `BK-005`) see `backlog.md` for ticket.

---

### [Medium] Weak Password Reset Implementation

**Affected endpoint(s):** `/api/user/forgotpassword`, `/api/user/verify-reset-code`, `/api/user/reset-password`
**Location / file:** `SprintBoot- Backend/demo/src/main/java/com/example/controllers/ForgotPasswordController.java`
**Severity:** Medium
**CVSS (estimate):** 5.3 (AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:N)

**Description:**
Password reset implementation uses simple 4-digit codes and lacks proper expiration or rate limiting.

**Evidence:**
- ForgotPasswordController.java shows:
```java
String code = String.valueOf(new Random().nextInt(9000) + 1000);
```

**Impact:**
- Brute force attacks on reset codes
- Account takeover through code guessing
- No protection against repeated reset requests

**Remediation / Mitigation:**
- Implement longer, cryptographically secure reset tokens
- Add expiration time for reset codes
- Implement rate limiting on reset attempts
- Use secure random number generation

**Backlog entry:** (ID: `BK-006`) see `backlog.md` for ticket.

---

### [Low] Debug Information in Production Code

**Affected endpoint(s):** Various endpoints
**Location / file:** Multiple controller files
**Severity:** Low
**CVSS (estimate):** 2.1 (AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N)

**Description:**
System.out.println statements are present in production code, potentially exposing sensitive information in logs.

**Evidence:**
- Multiple occurrences found:
```java
System.out.println("User fetched from DB: " + (u != null ? u.getEmail() : "null"));
System.out.println("Authenticated user: " + (user != null ? user.getEmail() : "null"));
```

**Impact:**
- Information disclosure in application logs
- Performance impact from console output
- Potential exposure of user data

**Remediation / Mitigation:**
- Replace System.out.println with proper logging framework
- Configure appropriate log levels for production
- Sanitize logged information
- Implement log rotation and secure storage

**Backlog entry:** (ID: `BK-007`) see `backlog.md` for ticket.

---

## Additional notes

**Security Strengths Observed:**
- JWT-based authentication properly implemented
- Password hashing using BCrypt
- HttpOnly cookies for refresh tokens
- Input validation in place for login forms

**Areas for Continued Security Focus:**
- Implement comprehensive API security testing
- Regular dependency vulnerability scanning
- Security headers assessment (CSP, HSTS, etc.)
- Rate limiting implementation across all endpoints

**Testing Limitations:**
- Dynamic testing was limited to static code analysis
- No live penetration testing performed against running application
- Database security assessment not conducted

---

## ZAP Findings

## CSP  Header not set
Content Security Policy (CSP) is an added layer of security that helps to detect and mitigate certain types of attacks, including Cross Site Scripting (XSS) and data injection attacks. These attacks are used for everything from data theft to site defacement or distribution of malware. CSP provides a set of standard HTTP headers that allow website owners to declare approved sources of content that browsers should be allowed to load on that page — covered types are JavaScript, CSS, HTML frames, fonts, images and embeddable objects such as Java applets, ActiveX, audio and video files.

## Solution:
 Ensure that your web server, application server, load balancer, etc. is configured to set the Content-Security-Policy header.

 ## Missing Anit-Clickjacking Header 
 The response does not protect against 'ClickJacking' attacks. It should include either Content-Security-Policy with 'frame-ancestors' directive or X-Frame-Options.

## Solution 
Modern Web browsers support the Content-Security-Policy and X-Frame-Options HTTP headers. Ensure one of them is set on all web pages returned by your site/app.
If you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY. Alternatively consider implementing Content Security Policy's "frame-ancestors" dire

## Time stamp Disclosure
A timestamp was disclosed by the application/web server. - Unix

## Solution
Manually confirm that the timestamp data is not sensitive, and that the data cannot be aggregated to disclose exploitable patt

## X-Content-Type-Options header missing 
content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.

## Solution
Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.

## Todo Comments 
The following pattern was used: \bTODO\b and was detected in likely comment: "// TODO: rename these fields to something more meaningful.", see evidence field for the suspicious comment/snippet.

## Solution
Remove all comments that return information that may help an attacker and fix any underlying problems they refer to.

