# [Security Policy: "Enhancing Security Through Policy Implementation"]

## Scenario
ABC Tech has a security framework of policies, procedures, and controls. Recent incidents exposed weaknesses in password management, auditing, and malware protection. 
To address them and stay compliant with data security and privacy regulations, the company issued new directives for its Windows Server Active Directory (AD) infrastructure. I configured the policies to match.

## Environment
Windows Server Active Directory domain (abctech.com), managed through Group Policy Management and the Default Domain Policy.

## Investigation
# Stage 1: Password and lockout policies (Tasks 1 to 3)
I opened Tools → Group Policy Management in Server Manager, went to Domains → abctech.com, and edited the Default Domain Policy. 
Under Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies, I set:
Minimum password length: 12 characters.
Account lockout threshold: 6 invalid logon attempts.
Account lockout duration: 25 minutes.
# Stage 2: File system auditing (Task 4)
I went to Advanced Audit Policy Configuration → Audit Policies → Object Access. I opened Audit File System, selected "Configure the following audit events," and checked Success and Failure.
# Stage 3: Anti-malware settings (Tasks 5 to 7)
Under Administrative Templates → Windows Components → Microsoft Defender Antivirus:
Real-time Protection: Enabled "Scan all downloaded files and attachments."
Scan: Enabled "Check for the latest virus and spyware security intelligence before running a scheduled scan."
Scan: Enabled "Scan removable drives."
# Stage 4: Scheduled scans (Tasks 8 to 10)
Under the Scan settings I configured:
"Specify the interval to run quick scans per day": Enabled, set to 5.
"Specify the scan type to use for a scheduled scan": Enabled, set to Full system scan.
"Specify the day of the week to run a scheduled scan": Enabled, set to Sunday.
# Stage 5: Validation and troubleshooting
I ran gpupdate and used the lab's "Check" function to confirm the tasks. The check flagged Task 4 (audit file system) as incomplete, even though I had applied the setting and run gpupdate.
To fix it, I removed the policy and re-enabled "Configure the following audit events" with Success and Failure. I ran gpupdate again and recreated the C:\Data folder as I did in the previous lab. 
I opened Event Viewer to confirm the audit policy generated events. I then reran the check, and the lab completed successfully.

## What broke / what surprised me
The Task 4 audit policy looked configured but didn't register. The setting didn't take effect until I removed it and 
re-enabled it, followed by gpupdate. I also expected "Scan all downloaded files and attachments" to be under the Scan folder, but it's under Real-time Protection.

## Findings and recommendations
# Confirm the result: 
A setting appearing in the editor doesn't prove it is applied. I would verify with gpupdate, gpresult, and Event Viewer.
Review the length and lockout values: Twelve characters is a reasonable baseline. The 6-attempt threshold and 25-minute lockout balance security against user disruption, 
but I would tune them to the organization's risk tolerance.
Add folder-level auditing: The audit policy only logs access to objects that have an auditing entry. For real coverage, I would set auditing on sensitive file shares.
Check the scan interval: The task asked for quick scans "every 5 hours," but the setting is the number of quick scans per day.
I entered 5 as the lab required. Five scans per day is not the same as one every 5 hours, so I would confirm the intent before using that in production.

## What I learned
# Technical: Group Policy enforces password, lockout, audit, and anti-malware settings across a domain from one place.
# Technical: Defender settings are organized into categories. Real-time Protection and Scan settings are in different folders.
# Technical: Verification matters. I validated the audit policy with gpupdate and Event Viewer instead of assuming it worked.
# What I'd do differently: After each policy change, I'd verify the result right away so a failed setting doesn't surface at the end.
# Overall: This lab reinforced how policy turns security directives into enforceable controls.
