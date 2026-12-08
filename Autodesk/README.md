# Multiple Vulnerabilities in Autodesk Fusion (ADSK-SA-2026-0027)

## Overview

Two security vulnerabilities affecting Autodesk Fusion Desktop were
identified and responsibly disclosed to Autodesk.

The vulnerabilities involve improper access control in the application's
embedded WebView debugging interface and information exposure through
its local WebSocket service.

Successful exploitation may allow an attacker to execute arbitrary
JavaScript within the embedded WebView, access local files, obtain
authentication tokens, access sensitive information, or perform
unauthorized file operations in the context of the current user.

Both vulnerabilities were acknowledged by Autodesk and addressed through
a product update.

## Vulnerabilities

### CVE-2026-144223

**Severity:** High  
**CVSS v3.1:** 8.6  

An unauthenticated local process, when accessing the embedded WebView debugging interface in the Autodesk Fusion desktop application, can trigger an Improper Access Control vulnerability. A malicious actor may leverage this vulnerability to execute arbitrary JavaScript within the WebView, read local files, or obtain authentication tokens associated with the current user.

### CVE-2026-144308

**Severity:** High  
**CVSS v3.1:** 8.0  

A maliciously crafted webpage, when visited by a user with the Autodesk Fusion desktop application running, can trigger an Information Exposure vulnerability in the application's local WebSocket service. A malicious actor may leverage this vulnerability to obtain authentication tokens, access sensitive information, or perform unauthorized file operations in the context of the current user.


## Affected Versions

-   Autodesk Fusion Desktop 2706.1.14 and earlier.

## Remediation

Autodesk addressed both vulnerabilities in version 2707.1.23 and later.

Users are advised to update to the latest available version.

## Credits

Discovered and responsibly disclosed by:

[Gianluca Palma](https://www.linkedin.com/in/piuppi/) ([@piuppi](https://twitter.com/piuppi)) of [Engineering Ingegneria Informatica S.p.A.](https://www.eng.it)


## References

-   [Autodesk Security Advisory
    ADSK-SA-2026-0027](https://www.autodesk.com/trust/security-advisories/adsk-sa-2026-0027)
-   [CVE-2026-144223](https://www.cve.org/CVERecord?id=CVE-2026-144223)
-   [CVE-2026-144308](https://www.cve.org/CVERecord?id=CVE-2026-144308)
