# [The Stolen Identity: "App registration attack kill chain (Entra ID)"]

## Scenario
Someone accessed the Mad Hat Labs tenant within the past 24 hours and moved through the identity plane. The goal was not to stop the intruder. It was to reconstruct what they did, from initial access through persistence.

## Environment
Live multi-user Azure training tenant with Reader access, using Microsoft Entra ID App registrations and Enterprise applications.

## Investigation
# Objective 1: Initial access through a phished owner
Carl from accounting was phished through a fake login page. He had been left as an Owner of the Mad-Hat-Legacy-Sync-Service enterprise app by mistake.
I went to App registrations → All applications, selected Mad-Hat-Legacy-Sync-Service, and opened Branding & properties. The attacker had left metadata there.

# Conclusion: 
The breach started with a person, not a technical exploit. Ownership that was never removed turned one phished user into control of an application.

# Objective 2: Credential persistence
Carl's Owner rights let the attacker add new credentials directly to the app. In Certificates & secrets, under Client secrets, I found a secret set to expire in 2099. Its description held the second flag.

# Conclusion: 
That secret was not a normal credential. It was a persistence mechanism. The attacker can sign in as the application without Carl's account, so resetting Carl's password would not remove their access.

# Objective 3: Privilege and lateral movement
The legacy app's API permissions included reading directory data and reading all users' full profiles. Its Owners list showed Mad-Hat-Labs-App. 
I opened Mad-Hat-Labs-App from App registrations and found another note from the attacker in its Branding & properties internal notes.

# Conclusion:
The legacy app had broad read access to the directory, and the ownership trail led to a second application the attacker had created.

# Objective 4: A new exposed scope
A new scope had been added under the legacy app's Expose an API section. I opened the scope, and its User consent display name held the fourth flag.

# Conclusion: 
The attacker defined their own permission on the app, which prepared it to request access from users.The User consent display name is the text a user sees on the consent prompt. 
An attacker can word it to look harmless, so a user may approve it without a second thought.

# Objective 5: Reconstructing the token-harvesting setup
Using the rogue app's client ID, its redirect URI, and the exposed scope, the attacker can create sign-in links that harvest tokens. This is a consent phishing attack:
- A user clicks the link and signs in to the real Microsoft login page, completing MFA normally.
- The user consents to the rogue app's permissions.
- Entra ID sends an authorization code to the attacker's redirect URI.
- The attacker's backend exchanges that code for access and refresh tokens.
- Entra ID records the consent as an OAuth2PermissionGrant. The grant stays in place until someone revokes it.

# Conclusion: 
MFA is not broken. The user passes it, then hands the attacker tokens. The attacker never needs the user's password or MFA, and the consent grant keeps their access in place.

## What broke / what surprised me
The attacker left a flag in every place they changed: the app's properties, the client secret's description, the internal notes, 
and the scope's User consent display name. Once I noticed the pattern, I found the remaining flags much faster.

## Findings and recommendations
The attacker phished Carl and used his leftover Owner rights on Mad-Hat-Legacy-Sync-Service. They added a client secret that does not expire until 2099, 
leveraged the app's directory read permissions,and exposed a new API scope. 
Together with the rogue app, that setup lets them harvest tokens through consent phishing that MFA does not stop.

# Recommendations for the tenant owner:
Contain: Remove the 2099 client secret and the rogue scope. Revoke the OAuth2PermissionGrants tied to the rogue app and revoke Carl's sessions.
Fix ownership: Remove users who no longer need Owner rights on applications, and review app ownership regularly. Assign privileged apps to a small admin group, not individual users.

Restrict consent and secrets: Block users from consenting to unverified apps, require admin consent for sensitive permissions, and enforce short secret lifetimes. Alert when a new credential is added to any app.

## What I learned
# Technical:
App Owners can add credentials to an app, so app ownership carries the app's full permissions.
# Technical:
A long-lived client secret is persistence. It survives password resets on the account that was compromised.
# Technical:
Consent phishing gets around MFA because the user authenticates legitimately, then grants the attacker tokens through an OAuth2PermissionGrant.
# What I'd do differently:
For any suspicious app, I'd check Owners, Certificates & secrets, and API permissions first. Those three areas show who controls the app, how the attacker keeps access, and what the app can reach.
# Overall:
In cloud environments, identity is the perimeter. Leftover permissions can matter as much as a stolen password.
