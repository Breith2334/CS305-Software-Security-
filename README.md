# CS 305 Software Security – Artemis Financial Vulnerability Assessment
### Project Summary

Artemis Financial, a consulting firm offering tailored financial plans, sought to modernize its web application and address security gaps. Their needs included implementing HTTPS/TLS, using data verification with checksums, and conducting a comprehensive vulnerability assessment of their codebase.

## Reflection
### Client Background and Software Requirements

Artemis Financial required that their REST API web application be secured against common security threats. Key specifications included the implementation of SSL/TLS to ensure encrypted data transmission, integration of SHA-256 checksum verification for maintaining data integrity, and a thorough assessment to identify any existing dependency vulnerabilities within the project.

### What I Did Well

I thoroughly identified vulnerabilities by using the OWASP Dependency-Check Maven plugin to detect known CVEs in third-party libraries and conducted a careful manual review for insecure configurations. One of my strengths was producing a comprehensive and well-organized vulnerability assessment report, which distinguished between false positives and actual risks to help prioritize remediation efforts efficiently.

### Why Secure Coding Matters

Secure coding is essential for financial software to prevent data breaches, maintain client trust, avoid penalties, and protect a company's finances and reputation. For Artemis Financial, a breach could be devastating. Security safeguards not only assets but also legal and reputational standing.

### Challenging and Helpful Parts of the Assessment

The dependency vulnerability assessment was both the most challenging and most educational part. Sorting through the OWASP report to distinguish genuine vulnerabilities from false positives required careful judgment. However, it was extremely helpful in showing how much risk a project can enter through third-party libraries alone, which is something easy to overlook during development.

### Increasing Layers of Security

I increased the security posture of the application by: generating a self-signed certificate and configuring HTTPS/TLS in Spring Boot, implementing SHA-256 hashing for checksum verification, suppressing confirmed false positives in the dependency-check report, and updating or noting vulnerable dependencies that required patching.

### Future Vulnerability Assessment Approach

In future projects I would continue using the OWASP Dependency-Check tool alongside static analysis tools like SonarQube and the National Vulnerability Database (NVD) for reference. For deciding mitigation techniques, I would use the CVSS score to prioritize by severity and apply the principle of least privilege and defense-in-depth as guiding frameworks.

### Ensuring Functionality and Security After Refactoring

After refactoring, I ran the application and verified the HTTPS endpoint responded correctly, confirmed the checksum endpoint returned the expected SHA-256 hash, and re-ran the OWASP Dependency-Check to confirm no new vulnerabilities were introduced by any dependency changes. I also reviewed the code manually after each change to check for regressions.

### Resources and Tools

The most valuable tools and practices from this project include the OWASP Dependency-Check Maven plugin, Java's MessageDigest class for hashing, Spring Boot's SSL/TLS configuration, and the practice of suppression files to document false positive decisions. These are all directly transferable to professional development work.

### What I Would Show Future Employers

I would showcase the Vulnerability Assessment Report and the refactored Spring Boot project with HTTPS and checksum functionality implemented. These artifacts demonstrate the ability to identify real security risks in existing codebases, communicate findings professionally, and implement concrete mitigations — skills that are directly applicable to any software engineering or security-adjacent role.
