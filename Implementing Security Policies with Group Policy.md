# [Title, outcome-flavored: "Implementing Security Policies with Group Policy"]

## Scenario
Security policies protect sensitive data from unauthorized access, disclosure, modification, and destruction. They support the confidentiality, 
integrity,and availability of an organization's information assets, and they help it meet compliance and privacy requirements. 
In this lab I implemented three enforcement mechanisms in a Windows Server 2022 domain: a password and lockout policy, an audit policy, and an antivirus policy.

## Environment
One virtual machine, ZYWIN01 (Windows Server 2022), in the mycompany.com domain. I used Group Policy Management with the Default Domain Policy. The lab had three tasks.

## Investigation
# Stage 1: Implement a password policy
In Server Manager, I opened Tools → Group Policy Management and edited the Default Domain Policy for mycompany.com. Under Computer Configuration → Windows Settings → Security Settings → Account Policies, I configured:
Password Policy:
Minimum password length: 8 characters
Maximum password age: 60 days
Enforce password history: 3 passwords
Account Lockout Policy:
Account lockout threshold: 5 invalid logon attempts
Account lockout duration: 30 minutes
I ran gpupdate in PowerShell after each change to apply and verify it.
# Stage 2: Implement an audit policy
I went to Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies → Object Access. In Audit File System Properties,
I enabled auditing for Success and Failure events, then ran gpupdate.
I then created a folder, C:\Data, and opened Properties → Security → Advanced → Auditing. I added an entry with the principal Authenticated Users, type All, and Full Control permissions.
To verify, I opened Event Viewer → Windows Logs → Security. Every successful and failed attempt to access C:\Data generated a log entry.
# Stage 3: Implement an antivirus policy
I went to Computer Configuration → Policies → Administrative Templates (ADMX files retrieved from the local computer) → Windows Components → Microsoft Defender Antivirus.
Under Real-time Protection:
I enabled Scan all downloaded files and attachments.
I set Turn off real-time protection to Enabled. See the note under What broke.
Under Scan, I enabled:
- Check for the latest virus and spyware security intelligence before running a scheduled scan.
- Scan removable drives.
- Specify the interval to run quick scans per day, set to 3.
- Specify the scan type for a scheduled scan, set to Full system scan.
- Specify the day of the week to run a scheduled scan, set to Saturday.
## What broke / what surprised me
This was a guided lab meant to expose me to a hands-on approach to policy enforcement. That said, I spent some time looking at the different settings because AD is very granular. 

## Findings and recommendations
Eight characters is a weak minimum. Current guidance favors longer passwords, so I would raise the minimum to at least 14 characters in a real environment.
Auditing Authenticated Users with Full Control on a folder can create a lot of log noise. In production I would limit auditing to sensitive folders and review the logs regularly or forward them to a SIEM.
The antivirus policy should be tested on a small group first. A wrong setting, such as the real-time protection one above, could weaken endpoint protection across the whole domain.

## What I learned
Technical: Group Policy applies security settings centrally, and gpupdate forces and verifies those changes.
Technical: Password and lockout policies reduce the risk of password guessing and brute-force attacks.
Technical: Effective auditing needs both the policy setting and the object-level auditing entry. Event Viewer then provides the evidence trail.
What I'd do differently: Read the exact wording of each Group Policy setting. Names like "Turn off…" can invert the effect, so I'd verify the resulting state, not just that the setting is enabled.
Overall: This lab showed how policies turn security requirements into enforced controls.
