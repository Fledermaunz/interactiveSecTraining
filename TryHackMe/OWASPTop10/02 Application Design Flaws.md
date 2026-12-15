Let's have an look on:
AS02: Security Misconfigurations
AS03: Software Supply Chain Failures
AS04: Cryptographic Failures
AS06: Insecure Design

AS02 - Security Misconfigurations
- Common Patterns
    Default credentials or weak passwords left unchanged
    Unnecessary services or endpoints exposed to the internet
    Misconfigured cloud storage or permissions (S3, Azure Blob, GCP buckets)
    Unrestricted access or missing authentication/authorisation
    Verbose error messages exposing stack traces or system details
    Outdated software, frameworks, or containers with known vulnerabilities
    Exposed / endpoints without proper access controls

- How To Prevent It
    Harden default configurations and remove unused features or services
    Enforce strong authentication and least privilege across all systems
    Limit network exposure and segment sensitive resources
    Keep software, frameworks, and containers up to date with patches
    Hide stack traces and system information from error messages
    Audit cloud configurations and permissions regularly
    Secure AI endpoints and automation services with proper access controls and monitoring
    Integrate configuration reviews and automated security checks into your deployment pipeline
  
- Exercise: perform an invalid request on the API

AS03: Software Supply Chain Failures
- Common Patterns

    Using unverified or unmaintained libraries and dependencies
    Automatically installing updates without verification
    Over-reliance on third-party AI models without monitoring or auditing
    Insecure build or / processes that allow tampering
    Poor license or provenance tracking for components
    Lack of monitoring for vulnerabilities in dependencies after deployment

- How To Protect The Supply Chain

    Verify all third-party components, libraries, and AI models before use
    Monitor and patch dependencies regularly
    Sign, verify, and audit software updates and packages
    Lock down pipelines and build processes to prevent tampering
    Track provenance and licensing for all dependencies
    Implement runtime monitoring for unusual behavior from dependencies or AI components
    Integrate supply chain threat modelling into the , including testing, deployment, and update workflows
  
- Exercise: look through the data what curl POST payload returns the Flag

Task 4: AS04: Cryptographic Failures

Cryptographic Failures occur when encryption is used incorrectly or not at all, which includes like weak algorithms, hard-coded keys, poor key handling, or unencrypted sensitive data.

- Exercise: check ip-address as code view in browser, click on JavaScript file. Find ECB encryption Method with key and decrypt file

Task 5: AS06: Insecure Design

As of 2025, there are several common insecure designs:

    Weak business logic controls, like recovery or approval flows
    Flawed assumptions about user or model behaviour
    AI componenets with unchecked authority, or access
    Test or debug bypasses left in production
    No consistent abuse-case review or AI threat modelling

- Exercise: Check ip api-address per gobuster. Find users. Navigate to  http://>>ip-address<</api/messages/admin
