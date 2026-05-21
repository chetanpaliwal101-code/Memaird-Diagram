stateDiagram-v2
    direction TB

    [*] --> ProblemIntake : Session starts

    state ProblemIntake {
        note right
            System asks: What problem are you solving?
            Captures: problem statement, domain, affected users,
            definition of success
        end note
    }

    ProblemIntake --> StakeholderDiscovery : Problem confirmed ✓

    state StakeholderDiscovery {
        note right
            System asks: Who is involved?
            Captures: actors, roles, decision authority,
            external systems
            Upload: org chart, RACI
        end note
    }

    StakeholderDiscovery --> RequirementElicitation : Actors confirmed ✓

    state RequirementElicitation {
        note right
            System asks: What does each actor need?
            Captures: functional requirements, NFRs,
            acceptance criteria, open questions
            Upload: wireframes, process docs
        end note
    }

    RequirementElicitation --> ConstraintCapture : Requirements confirmed ✓
    RequirementElicitation --> RequirementElicitation : BA requests revision

    state ConstraintCapture {
        note right
            System asks: What are the boundaries?
            Captures: budget, timeline, compliance flags,
            data residency, integration mandates
            Upload: compliance docs, infra specs
        end note
    }

    ConstraintCapture --> ArchitectureAlignment : Constraints confirmed ✓

    state ArchitectureAlignment {
        note right
            System asks: Business-language tech questions
            Captures: guided directions for key
            architectural decisions
            Upload: existing architecture plans
        end note
    }

    ArchitectureAlignment --> ReviewAndSignOff : Decisions guided ✓

    state ReviewAndSignOff {
        note right
            System generates: Draft BRD + HLD diagram
            BA reviews, requests changes, approves
            Upload: client review comments
        end note
    }

    ReviewAndSignOff --> RequirementElicitation : Revision requested
    ReviewAndSignOff --> SignedOff : BA approves ✓

    state SignedOff {
        note right
            BRD and HLD locked
            Client signs off
            Export triggered
        end note
    }

    SignedOff --> [*]
