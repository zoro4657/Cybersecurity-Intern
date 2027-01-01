# Task 3 – Vulnerability Scanning and Assessment

## Objective
To perform vulnerability scanning and assessment on OWASP Juice Shop using different security tools.

## Lab Environment
- Operating System: Kali Linux
- Target Application: OWASP Juice Shop
- Target URL: http://127.0.0.1:3000

## Tools Used
- Nmap – Host discovery and port scanning
- Nikto – Web server vulnerability scanning
- Dirsearch – Directory and file discovery
- cURL – Manual verification of scan results

## Activities Performed
1. Discovered active hosts in the lab network.
2. Scanned TCP ports and identified running services.
3. Performed web server scanning using Nikto.
4. Discovered directories and files using Dirsearch.
5. Manually verified selected scan results.
6. Reviewed accessible Swagger API documentation.
7. Prepared a Vulnerability Assessment Report with findings and remediation recommendations.

## Key Observation
The Swagger UI page exposed an OpenAPI specification for a B2B API. This was documented as a low-risk information-disclosure observation. No exploitation was performed.

## Project Evidence
- Vulnerability Assessment Report
- Nmap scan results
- Nikto scan report
- Dirsearch output
- Screenshots of the assessment process

## Conclusion
This task provided practical experience in vulnerability scanning, service enumeration, web content discovery, and security assessment using Kali Linux tools.
