# User Use Cases

**Status:** Initial conceptual UML-style use-case model  
**Scope:** High-level user interactions with Doubli; not a technical architecture or implementation specification.

This document translates the current product direction into a first view of how a person may use Doubli. The diagrams are intentionally focused on user goals and system behavior rather than internal services or database design.

## 1. Actors

- **Visitor** — a person who has not signed in. Can explore the public project information, but needs an account to participate.
- **Registered user** — the primary actor. Can create a profile, discover activities, interact with other people, and manage their own activities.
- **Activity host** — a registered user who creates and manages an activity. Hosting is a role a user takes in a particular activity, not a separate account type.
- **Moderator** — handles reports and safety-related moderation actions.

## 2. Main use cases

The diagram uses a Mermaid flowchart to approximate a UML use-case diagram. Mermaid does not currently provide a native UML use-case diagram type, so actors and use cases are represented explicitly inside a system boundary.

```mermaid
flowchart LR
    Visitor[/"Visitor"/]
    User[/"Registered user"/]
    Host[/"Activity host"/]
    Moderator[/"Moderator"/]

    subgraph Doubli["Doubli platform"]
        direction TB

        UC1(["Create account / Sign in"])
        UC2(["Create and edit profile"])
        UC3(["Configure privacy and discovery"])
        
        subgraph Activities["Activity discovery — primary"]
            direction TB
            UC4(["Browse and search activities"])
            UC5(["View activity details"])
            UC6(["Create activity"])
            UC7(["Request to join activity"])
            UC8(["Accept / decline join request"])
            UC9(["Manage own activity"])
            UC10(["Communicate in accepted activity"])
        end

        subgraph People["People discovery — secondary"]
            direction TB
            UC11(["Browse people"])
            UC12(["View full profile"])
            UC13(["Like a person"])
            UC14(["Pass on a suggestion"])
            UC15(["Review incoming likes"])
            UC16(["Like back"])
            UC17(["Start personal conversation"])
        end

        UC18(["Block a user"])
        UC19(["Report a user or activity"])
        UC20(["Manage account and data"])
        UC21(["Review reports"])
    end

    Visitor --> UC1

    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    User --> UC7
    User --> UC10
    User --> UC11
    User --> UC12
    User --> UC13
    User --> UC14
    User --> UC15
    User --> UC16
    User --> UC17
    User --> UC18
    User --> UC19
    User --> UC20

    Host --> UC6
    Host --> UC8
    Host --> UC9

    Moderator --> UC21

    UC7 -. "host decision" .-> UC8
    UC8 -. "accepted request" .-> UC10
    UC13 -. "visible to recipient" .-> UC15
    UC15 -. "recipient chooses" .-> UC16
    UC16 -. "mutual like" .-> UC17
    UC19 -. "moderation workflow" .-> UC21

    UC7 -. "not required for" .-> UC13
    UC13 -. "not required for" .-> UC7
```

## 3. Primary user journey: joining an activity

The central Doubli scenario starts with something a person wants to do, not with rating another person's profile.

```mermaid
sequenceDiagram
    actor User as Registered user
    participant D as Doubli
    actor Host as Activity host

    User->>D: Browse activities
    D-->>User: Show relevant activities
    User->>D: Open activity details
    D-->>User: Show description, time, approximate location and host
    User->>D: Request to join
    D-->>Host: Notify about join request
    Host->>D: Accept or decline request

    alt Request accepted
        D-->>User: Confirm participation
        D-->>Host: Update participant list
        D-->>User: Enable activity conversation
        D-->>Host: Enable activity conversation
    else Request declined
        D-->>User: Notify about the decision
    end
```

**Important:** Joining a public activity does not require liking the host or receiving a mutual like. Communication related to an accepted activity is separate from personal connections.

## 4. Secondary user journey: mutual like

People discovery is optional and secondary to activity discovery. A like is visible to its recipient immediately; it is not hidden behind a payment or blurred preview.

```mermaid
sequenceDiagram
    actor Alice
    participant D as Doubli
    actor Bob

    Alice->>D: Like Bob
    D-->>Bob: Show Alice's like and full profile
    Bob->>D: Review Alice's profile

    alt Bob likes Alice back
        Bob->>D: Like Alice
        D-->>Alice: Notify about mutual like
        D-->>Bob: Confirm connection
        D-->>Alice: Enable personal conversation
        D-->>Bob: Enable personal conversation
    else Bob does not like back
        Note over Alice,Bob: No personal conversation is opened
    end
```

A **Pass** simply dismisses a suggestion for the current discovery experience. It does not create a public negative rating, reduce another person's reputation, or prevent either person from participating in the same public activity.

## 5. Safety and account management

Any registered user should be able to:

- Block another user and stop unwanted contact.
- Report a user, activity, or inappropriate behavior.
- End a personal connection or conversation.
- Manage profile visibility and discovery preferences.
- Request account/data management actions, including deletion.

Moderation is a separate privileged workflow. A report should enter a review process; it should not automatically be treated as proof of misconduct.

## 6. Rules represented by this model

1. **Activity-first:** activity discovery is the primary entry point; people discovery is secondary.
2. **No forced social matching:** a like is not required to request or join an activity.
3. **Separate communication contexts:** accepted activity participation enables activity-related communication; personal messaging requires a mutual like.
4. **Visible likes:** recipients can see who liked them and view that person's full profile without payment.
5. **No public dislike score:** Pass is private and has no reputation or popularity effect.
6. **Safety is always available:** blocking and reporting are not premium features.
7. **Privacy by default:** location and profile visibility should be controlled and appropriately limited.

## 7. Deliberately unresolved details

This diagram describes the current conceptual model. It does not decide:

- Whether every activity is public, approval-based, or invite-only.
- Whether activities support recurring schedules.
- Whether an activity can be one-to-one, group-based, or both.
- Whether a like can include a short introductory note.
- Exact profile fields and their default visibility.
- The detailed moderation process and appeal mechanism.
- Whether activity conversations support group chat, direct messages, or both.

These decisions should be made before turning the diagram into detailed requirements or implementation tasks.

## 8. What this diagram is — and is not

This is a high-level use-case view of the product. It helps define who interacts with Doubli and what goals the platform supports.

It is **not** a class diagram, database schema, API specification, permission matrix, or final UI flow. Those should be developed separately once the main user scenarios are agreed upon.
