# CS-305-Software-Security
Portfolio repository for CS 305 Software Security coursework.
Artemis Financial – Practices for Secure Software
Client and Software Requirements

Artemis Financial is a financial services company that wanted to improve the security of its software application. The company needed to protect sensitive financial information and ensure that data was transmitted securely. My task was to identify security concerns and improve the application by applying secure coding practices.

Software Security Vulnerabilities

I successfully implemented SHA-256 to generate a checksum and verify data integrity. I also generated a self-signed certificate and configured the application to use HTTPS. Secure coding is important because it helps prevent unauthorized access, modification, and exposure of sensitive information. Strong software security helps protect a company's customers, systems, data, and reputation.

Challenging and Helpful Parts

One challenging part of the vulnerability assessment was identifying and understanding vulnerabilities associated with third-party dependencies. OWASP Dependency-Check was helpful because it allowed me to identify known vulnerabilities and understand why dependencies need to be reviewed and updated regularly.

Increasing Layers of Security

I increased the layers of security by implementing SHA-256 checksum verification, generating a self-signed certificate, configuring HTTPS on port 8443, and performing dependency vulnerability scanning. In the future, I would use tools such as OWASP Dependency-Check along with secure coding standards to assess vulnerabilities. I would consider the severity and impact of each vulnerability when deciding which mitigation technique to use.

Functional and Security Testing

After refactoring the application, I manually reviewed the code for syntactical, logical, and security issues. I verified that the application successfully started using HTTPS on port 8443 and that the /hash endpoint generated the SHA-256 checksum correctly. I also ran Maven and OWASP Dependency-Check after refactoring to verify functionality and identify known vulnerabilities in the application's dependencies.

Resources, Tools, and Coding Practices

I used Java, Eclipse, Maven, Java Keytool, SHA-256, HTTPS, PKCS12, and OWASP Dependency-Check during this project. I learned the importance of secure coding, dependency scanning, encryption of communications, checksum verification, and testing after making changes. These tools and practices will be useful in future software development, testing, and cybersecurity projects.

What I Can Show Future Employers

I can show future employers my Artemis Financial Practices for Secure Software Report as an example of my secure software development skills. This project demonstrates my ability to implement cryptographic hashing, configure HTTPS and certificates, perform dependency vulnerability scanning, test an application after refactoring, and document security improvements.

Portfolio Artifact

Artemis Financial Practices for Secure Software Report – Project Two
