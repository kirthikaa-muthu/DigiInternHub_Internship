# Week 7 -- Burp Suite Web Application Testing

## Overview

Week 7 focuses on Burp Suite Community Edition for authorized web
application testing, reconnaissance, manual request analysis,
vulnerability validation and VAPT-style reporting.

## Progress Summary

  -----------------------------------------------------------------------
  Component                           Status
  ----------------------------------- -----------------------------------
  Task 1 -- Setup and Interception    Completed (user-reported)

  Task 2 -- Recon and Mapping         Completed (user-reported)

  Task 3 -- Vulnerability Testing     Pending

  Task 4 -- Directory and Endpoint    Pending
  Discovery                           

  Task 5 -- VAPT Report and           Pending
  Presentation                        

  Task 6 -- HTTP Header / Status Code Completed (user-reported)
  Cheat Sheet                         
  -----------------------------------------------------------------------

## Environment

-   OWASP Juice Shop: Docker, port `3000`
-   DVWA: Docker, host-only address `192.168.56.1`, port `4280`
-   Metasploitable 2: `192.168.56.102`
-   Local Mutillidae II: `http://192.168.56.102/mutillidae/` (version
    2.1.19)

## Reconnaissance Notes

Examples of Juice Shop endpoints observed: -
`GET /api/Challenges/?name=Score%20Board` - `GET /api/Quantities/` -
`GET /rest/admin/application-configuration` -
`GET /rest/admin/application-version` - `GET /rest/languages` -
`GET /rest/products/search?q=apple`

Observed query parameters included `name` and `q`. Cookies and response
headers were also inspected during reconnaissance.

## TestPHP Target Note

The public assignment URL `http://testphp.vulnweb.com/` timed out from
Kali during the recorded connectivity check. Metasploitable 2 exposes
Mutillidae II and other local applications, but Mutillidae must not be
labelled as TestPHP unless the supervisor approves it as a substitute.
Confirm the intended target before claiming TestPHP-specific evidence is
complete.

## Remaining Work

### Task 3 -- Vulnerability Testing

-   Confirm at least three vulnerabilities in authorized lab targets.
-   Use Repeater to validate each issue.
-   Use Intruder for at least one controlled payload run.
-   Record URL/parameter, payload, request/response evidence, impact,
    CVSS v3.1 and remediation.

### Task 4 -- Directory and Endpoint Discovery

-   Use ffuf or gobuster with a documented SecLists wordlist.
-   Rate-limit requests.
-   Compare discovered paths with Burp's site map.
-   Save command output and screenshots.

### Task 5 -- VAPT Report and Presentation

-   Complete the 12--15 page VAPT report.
-   Complete the 8--10 slide presentation.
-   Include executive summary, scope, methodology, tools, findings, risk
    summary, conclusion and appendix.

## Suggested Folder Structure

``` text
DG Interns Hub/
└── Week 7/
    ├── Notes/
    ├── Writeups/
    ├── Findings/
    │   └── Burp Screenshots/
    ├── VAPT Report/
    ├── Cheat Sheet/
    ├── Pdf Report of Weekly Work/
    ├── Presentation Report of Weekly Work/
    └── README.md
```

## Safety and Evidence Rules

-   Test only owned systems or explicitly authorized training targets.
-   Keep Metasploitable 2 isolated from untrusted networks.
-   Do not treat version disclosure as proof of a vulnerability.
-   Do not claim a finding is confirmed without reproducible evidence.
-   Verify that screenshots and writeups are present before submission.

## Weekly Conclusion

The user reports Tasks 1, 2 and 6 as completed. The main remaining
practical work is vulnerability validation, directory discovery and
completion of the final VAPT report and presentation.
