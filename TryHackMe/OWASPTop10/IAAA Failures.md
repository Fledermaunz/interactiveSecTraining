What is IAAA? - Identity (e.g. Account), Authentication (e.g. pw), Authorization (e.g. privilege), Accountability (e.g. protocol of access)

A01 - Broken Access Control:
- e.g.  IDOR - Insecure Direct Object Reference
- horizontal privilege escalation (same role, other user’s stuff) or vertical privilege escalation (jumping to admin-only actions)
- Exercise: changing URL of required ID

A07 - Authentication Failures
- e.g. an application can’t reliably verify or bind a user’s identity
- common issues:
    - username enumeration
    - weak/guessable passwords (no lockout/rate limits)
    - logic flaws in the login/registration flow
    - insecure session or cookie handling
- Exercise: register as aDmiN to bind the admin session to ourselves

A09 - Logging & Alerting Failures
- Good logging underpins accountability (being able to prove who did what, when, and from where)
- Exercise: investigate interaction with website, check who brute forced into the admin acc and what they wanted to get
