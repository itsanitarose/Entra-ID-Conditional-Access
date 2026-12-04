# Microsoft Entra ID | Conditional Access Policy Design

<BR>



I designed and configured a Conditional Access policy in Microsoft Entra ID to protect financial resources from compromised credentials, insecure devices and session misuse, while considering the impact on legitimate business access.

<BR>

## Identity Environment

- Dedicated Microsoft Entra ID lab tenant.
- Five test users across two security groups: `Finance-Readers`: 3 users `HR-Admins`: 2 users.
- Security Defaults enabled as baseline protection.
- Microsoft Entra ID P2 for Conditional Access configuration.

<br>

## The Thinking Behind the Design

The policy design was guided by five questions:

- What am I trying to protect?
- Who needs access, and under what conditions?
- Which controls address the identified risks?
- What dependencies and unintended consequences could these controls introduce?
- How would I restore access without weakening security?

These questions informed the policy scope, grant requirements, session restrictions and deployment strategy.

<br>
