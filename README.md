# APPLICATION-SECURITY-CLIENT-SIDE-CODE-EXECUTION-DOM-BASED-XSS-.
Unlike stored or reflected XSS, DOM XSS does not involve the server handling or returning the malicious payload in the HTTP response. The server response stays clean, and the vulnerability is triggered entirely within the browser via client-side script execution.
* Vulnerability Category: Injection (OWASP A03:2021)
* Target Environment: PortSwigger Web Security
* Core Tools Used: Burp Chromium Browser
## Methodology & Execution
* Identified an unsanitized document object model (DOM) sink mapping user input directly onto the landing template layout.
* Injected an operational HTML payload layout designed to trigger a JavaScript execution loop bypassing basic text parsing filters: `'><svg onload=alert(1)>'`
### ANALYSIS
* The browser interpreted the malformed image handler string, executed the localized catch subroutine, and generated a functional execution alert container box displaying the value 1.
#### REMEDIATION
* Remediation: Apply rigid context-aware input escaping routines alongside rigorous Content Security Policies (CSP).
