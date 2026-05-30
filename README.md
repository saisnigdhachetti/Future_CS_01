# Vulnerability Assessment Report

## Project Overview

This project presents the results of a passive vulnerability assessment conducted on a public-facing website.

The objective was to identify common security weaknesses through non-intrusive testing techniques and provide practical remediation recommendations.

## Website Tested

https://demo.testfire.net

## Scope

- Public-facing website assessment
- Read-only testing approach
- No exploitation performed
- No brute force attacks
- No denial-of-service testing
- No intrusive activities

## Tools Used

### Nmap
Used to perform basic port and exposure analysis.

### OWASP ZAP
Used for passive vulnerability scanning and identification of security misconfigurations.

### Browser DevTools
Used to inspect HTTP response headers and identify missing security headers.

## Findings Summary

### Finding 1: Missing X-Frame-Options Header
Risk Level: Medium

### Finding 2: Missing Security Headers
Risk Level: Medium

### Finding 3: Filtered Ports Detected During Scan
Risk Level: Low

## Evidence

The repository includes:

- Nmap scan output
- OWASP ZAP findings
- Security header analysis screenshots

## Conclusion

The assessment identified several low-to-medium risk security issues related primarily to security headers and website configuration settings.

No intrusive testing or exploitation was performed during the assessment.