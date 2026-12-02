# Week 6 -- VAPT Practical

## Overview

This week's practical focused on conducting a Vulnerability Assessment
and Penetration Testing (VAPT) exercise against a deliberately
vulnerable web application in a controlled lab environment.

The work covered lab setup, automated scanning with OWASP ZAP, manual
vulnerability testing in DVWA, recording test payloads, comparing
automated and manual results, and preparing the assessment report and
presentation.

> **Scope and safety:** All testing was performed against the
> intentionally vulnerable DVWA lab and related virtual machines. Do not
> use these techniques against systems without explicit authorization.

## Lab Environment

-   **Host:** Windows
-   **Virtualization:** VirtualBox
-   **Testing machine:** Kali Linux
-   **Target:** DVWA running in Docker on the host
-   **Additional target:** Metasploitable 2
-   **Scanner:** OWASP ZAP
-   **Supporting tools:** Nmap, browser developer/proxy tools, and the
    FIRST CVSS v3.1 calculator

### Network and Target Information

-   Host-only network: `192.168.56.0/24`
-   Host-only adapter: `192.168.56.1`
-   DVWA URL: `http://192.168.56.1:4280`
-   Metasploitable 2: `192.168.56.102`

The lab was configured for isolated, authorized testing. DVWA security
was set to **Low** for the practical exercises.

## Activities Completed

### 1. Lab Setup and Reconnaissance

-   Started and configured the vulnerable lab environment.
-   Confirmed network connectivity between the testing and target
    machines.
-   Used Nmap to identify reachable hosts and exposed services.
-   Recorded the target web service and relevant discovered ports.

### 2. OWASP ZAP Automated Assessment

-   Configured the browser to route traffic through OWASP ZAP.
-   Crawled the DVWA application using the Spider.
-   Ran an active scan against the in-scope target.
-   Reviewed the Alerts panel and exported the ZAP HTML report.

The scan reported several alert categories, including cross-site
scripting, SQL injection, command-injection-related alerts, and
security-header issues. Scanner alerts were treated as findings
requiring review rather than automatic proof of exploitability.

### 3. Manual Testing in DVWA

The following test areas were explored:

  ----------------------------------------------------------------------------------------
  Vulnerability / Test    Technique or Evidence                    Result
  ----------------------- ---------------------------------------- -----------------------
  SQL Injection           Injection-style input in the SQL         Tested; retain the
                          Injection module                         captured response as
                                                                   evidence

  Reflected XSS           `<script>alert('XSS')</script>`          Browser alert observed

  Stored XSS              `<script>alert('Stored XSS')</script>`   Entry persisted and
                          in the guestbook                         script alert executed

  Command Injection       `127.0.0.1; whoami`                      Command output observed
                                                                   in the response

  File Upload             Uploaded `upload-test.txt`               Text file upload
                                                                   accepted; code
                                                                   execution was not
                                                                   established

  Brute-force / login     Repeated login attempt using an          Incorrect-login message
  testing                 incorrect password                       observed; successful
                                                                   brute force or lack of
                                                                   rate limiting was not
                                                                   confirmed
  ----------------------------------------------------------------------------------------

Only results supported by captured evidence should be reported as
confirmed vulnerabilities. A failed or inconclusive test should be
documented as such.

### 4. Payload Log

A `payloads.txt` file was prepared to record the payload or technique,
vulnerability, DVWA security level, and observed result.

Recommended format:

``` text
Payload | Vulnerability | DVWA Level | Result
```

Keep the payload log and screenshots together in the practical
submission folder.

### 5. Automated vs. Manual Testing

The ZAP scan helped identify potentially vulnerable inputs and security
configuration issues. Manual testing was used to reproduce selected
behaviors and understand the application response.

Automated tools may miss functionality that requires a particular
workflow, session state, or carefully selected input. Conversely, an
alert may be a false positive or may need additional validation.
Findings should therefore be verified and described with appropriate
limitations.

### 6. CVSS and Reporting

-   Used the FIRST CVSS v3.1 calculator to assess finding severity.

-   A stored XSS assessment was recorded as **CVSS v3.1 5.4 (Medium)**
    with vector:

    `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:L/A:N`

-   Other scores should be included only after the relevant metrics have
    been selected and verified.

-   Prepared a VAPT report draft and an 8-slide presentation.

## Deliverables

-   OWASP ZAP HTML scan report
-   `payloads.txt` payload and result log
-   Screenshots of manual tests and scanner findings
-   VAPT report draft
-   8-slide findings presentation

Before submission, check that: 1. Screenshots are inserted into the
report and labelled. 2. Each reported finding has a reproducible request
or test, observed result, impact, and remediation. 3. CVSS scores and
vectors are verified for each finding being scored. 4. Scanner-only
findings are clearly marked as detected and requiring validation where
applicable. 5. The payload log matches the final screenshots and actual
test results.

## Remediation Themes

Recommended defensive measures include: - Use parameterized queries and
avoid unsafe SQL string concatenation. - Apply context-aware output
encoding and input validation to prevent XSS. - Avoid passing user input
directly to operating-system commands; use safe APIs and strict
allowlists. - Validate uploaded files by type, size, and content; store
them outside executable web directories. - Add appropriate
authentication protections, rate limiting, and monitoring for repeated
login failures. - Configure security headers such as Content Security
Policy and anti-clickjacking protections. - Minimize unnecessary server
and software version disclosure.

## Conclusion

The Week 6 practical provided hands-on experience with setting up a
controlled VAPT lab, performing automated and manual web application
testing, documenting payloads and evidence, comparing scanner results
with manual observations, and preparing a security assessment report.
Final submission quality depends on validating each claim and attaching
the corresponding evidence.

------------------------------------------------------------------------

**Author:** Cybersecurity Practical -- Week 6\
**Environment:** Authorized local lab only
