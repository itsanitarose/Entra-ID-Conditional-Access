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

## Policy Decisions

| Decision | Reasoning |
|---|---|
| Finance-Readers | Limit the policy to the intended business group. |
| All cloud apps | Maintain consistent access requirements across cloud resources. |
| Require MFA | Reduce the risk associated with compromised credentials. |
| Require a compliant device | Reduce exposure to insecure devices. |
| AND logic | Require both security controls to be satisfied. |
| Four-hour sign-in frequency | Balance session security with operational needs. |
| Never persistent browser sessions | Reduce exposure from unattended browser sessions. |
| Report-only mode | Assess policy impact before enforcement. |

<br>

### Conditional Access Decision Flow

```mermaid
flowchart TD
    A["Access request to a cloud resource"] --> B{"Does CA001 apply?"}
    B -->|No| C["Policy not applied"]
    B -->|Yes| D{"Device compliant?"}
    D -->|No| E["Requirements not met"]
    D -->|Yes| F{"MFA satisfied?"}
    F -->|No| G["User action required"]
    F -->|Yes| H["Both grant requirements met"]

    E --> I["Report-only: Failure"]
    G --> J["Report-only: User action required"]
    H --> K["Report-only: Success"]

    subgraph R["Current configuration · Report-only"]
        I
        J
        K
    end

    I -.-> L["Would block access"]
    J -.-> M["Would require MFA"]
    K -.-> N["Grant requirements satisfied"]

    subgraph S["Expected behaviour if enforced"]
        L
        M
        N
    end

    classDef neutral fill:#f8fafc,stroke:#64748b,color:#334155
    classDef decision fill:#e2e8f0,stroke:#475569,color:#0f172a
    classDef fail fill:#fef2f2,stroke:#b91c1c,color:#991b1b
    classDef pending fill:#fffbeb,stroke:#b45309,color:#92400e
    classDef success fill:#ecfdf5,stroke:#047857,color:#065f46

    class A,C neutral
    class B,D,F decision
    class E,I,L fail
    class G,J,M pending
    class H,K,N success


```

<br>

The diagram illustrates the expected grant-control outcomes of CA001, assuming session requirements are satisfied. Final access remains subject to other applicable policies and permissions.

<br>

### Policy Configuration

CA001 was configured in Microsoft Entra ID and retained in Report-only mode to avoid unintended access disruption.

![CA001 configured in Report-only mode](screenshots/07-CA001-Report-Only.png)

<br>


## Risks and Dependencies

Introducing these controls creates dependencies that must be addressed before enforcement:

- Accurate security group membership.
- Successful MFA registration.
- Intune device enrolment and compliance.
- Emergency administrative access.
- Preservation of tenant-wide security protections.
- Continuity of time-sensitive Finance operations.

<br>

## Implementation Status

CA001 was configured in a Microsoft Entra ID lab tenant and retained in Report-only mode.

Functional testing, device compliance validation, emergency access validation and enforcement remain part of the proposed deployment plan.

<br>

## Proposed Testing and Deployment

1. Validate policy scope and prerequisites.
2. Establish emergency access accounts and confirm policy exclusions.
3. Simulate access scenarios using the What If tool.
4. Review Report-only sign-in results.
5. Conduct a controlled pilot.
6. Ensure equivalent tenant-wide protections are in place when transitioning from Security Defaults.
7. Enforce the policy following successful validation.
8. Roll back if unexpected business disruption occurs.

<br>

## Project Documentation

- [Conditional Access Policy Design (PDF)](./Conditional-Access-Policy-Design.pdf)
- [Entra ID Configuration Evidence](./screenshots/)

<br>

## Reflections

Building the policy was the easy part. Most of my time went into understanding how each access decision affects the wider identity system.

Every access rule introduces dependencies. Recognising those connections, anticipating failures and planning for recovery are just as important as designing the policy itself.

My next area of exploration is Intune device enrolment and compliance, particularly how device compliance signals influence Conditional Access decisions.

