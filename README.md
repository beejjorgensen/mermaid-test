# mermaid-test

This is me just messing with Mermaid. It seems you can't do `-beta`
things on GitHub currently. Maybe they'll support it.

Regular Flowchart:

```mermaid
flowchart LR
    Web["Web UI"] -->|"HTTPS"| GW["API Gateway"]
    GW -->|"verify token"| Auth["Auth Service"]
    GW -->|"submit code"| Sub["Submission Service"]
    Sub -->|"enqueue job"| Q["Job Queue"]
    Q -->|"dispatch"| Grader["Grader Workers"]
    Grader -->|"test results"| DB["Database"]
    Grader -->|"request hints"| Fb["Feedback Service"]
    Fb -->|"prompt"| LLM["External LLM API"]
    Auth -->|"back"| Web
```

Use case:

```
usecase-beta
    actor Student
    actor Instructor
    Submit("Submit code")
    Feedback("View feedback")
    Tests("Run tests")
    Create("Create assignment")
    Student --> Submit
    Student --> Feedback
    Instructor --> Create
```

Component Diagram:

```mermaid
flowchart LR
    subgraph Kiosk["Kiosk (public touchscreen)"]
        UI["Kiosk UI (new)"]
        PT["Payment Terminal"]
    end
    subgraph Server["Shop server (shop LAN)"]
        RS["Reservation Service (new)"]
        DB[("Fleet Database")]
    end
    ST["Staff Terminal"]
    PP["Payment Processor"]

    UI -->|HTTPS| RS
    UI -->|pay request| PT
    RS -->|one transaction| DB
    RS -->|authorize, capture, void| PP
    ST -->|reads reservations, sets status| DB

    classDef new fill:#e6f0ff,stroke:#2a6fdb,stroke-width:2px
    class UI,RS new
```

Sequence Diagram:

```mermaid
sequenceDiagram
    actor S as Student
    participant GW as API Gateway
    participant Sub as Submission Service
    participant Q as Job Queue
    participant G as Grader Worker
    participant FB as Feedback Service

    S->>GW: POST /submit
    GW->>Sub: forward submission
    Sub->>Q: enqueue job
    Sub-->>GW: 202 Accepted
    GW-->>S: job id

    Q->>G: dispatch job
    activate G
    G->>G: run tests in sandbox
    alt tests pass
        G->>FB: results (all green)
    else tests fail
        G->>FB: results + failures
    end
    deactivate G

    FB-->>S: feedback
    Note over G,FB: Feedback may call an external LLM
```

Mermaid live demo 1:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Placed
    Placed --> Paid : payment received
    Placed --> Cancelled : customer cancels
    Paid --> Fulfilment

    state Fulfilment {
        [*] --> Packing
        Packing --> Shipped : handed to courier
        Shipped --> [*]
    }

    Fulfilment --> Delivered : courier confirms
    Delivered --> [*]
    Cancelled --> [*]

    note right of Paid
        Payment can be card,
        wallet, or bank transfer
    end note
```

Mermaid architecture:

```
architecture-beta
    group frontend(cloud)[Frontend]
    group backend(cloud)[Backend]

    service web(internet)[Website] in frontend
    service mobile(internet)[Mobile App] in frontend
    service api(server)[API Server] in backend
    service auth(server)[Auth Service] in backend
    service db(database)[Database] in backend
    service files(disk)[File Storage] in backend

    web:R --> L:api
    mobile:R --> L:api
    api:R --> L:auth
    api:B --> T:db
    db:R -- L:files
```

Class diagram:

```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish
    Animal <|-- Zebra
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Animal: +mate()
    class Duck{
      +String beakColor
      +swim()
      +quack()
    }
    class Fish{
      -int sizeInFeet
      -canEat()
    }
    class Zebra{
      +bool is_wild
      +run()
    }
```

C4:

```mermaid
C4Context
    title System Context diagram for Internet Banking System
    Enterprise_Boundary(b0, "BankBoundary0") {
        Person(customerA, "Banking Customer A", "A customer of the bank, with personal bank accounts.")
        Person(customerB, "Banking Customer B")
        Person_Ext(customerC, "Banking Customer C", "desc")

        Person(customerD, "Banking Customer D", "A customer of the bank, <br/> with personal bank accounts.")

        System(SystemAA, "Internet Banking System", "Allows customers to view information about their bank accounts, and make payments.")

        Enterprise_Boundary(b1, "BankBoundary") {
            SystemDb_Ext(SystemE, "Mainframe Banking System", "Stores all of the core banking information about customers, accounts, transactions, etc.")

            System_Boundary(b2, "BankBoundary2") {
                System(SystemA, "Banking System A")
                System(SystemB, "Banking System B", "A system of the bank, with personal bank accounts. next line.")
            }

            System_Ext(SystemC, "E-mail system", "The internal Microsoft Exchange e-mail system.")
            SystemDb(SystemD, "Banking System D Database", "A system of the bank, with personal bank accounts.")

            Boundary(b3, "BankBoundary3", "boundary") {
                SystemQueue(SystemF, "Banking System F Queue", "A system of the bank.")
                SystemQueue_Ext(SystemG, "Banking System G Queue", "A system of the bank, with personal bank accounts.")
            }
        }
    }

    BiRel(customerA, SystemAA, "Uses")
    BiRel(SystemAA, SystemE, "Uses")
    Rel(SystemAA, SystemC, "Sends e-mails", "SMTP")
    Rel(SystemC, customerA, "Sends e-mails to")
```

Flowchart shapes:

```mermaid
flowchart TD
    Form@{ shape: manual-input, label: "User fills in form" }
    Docs@{ shape: docs, label: "Uploaded documents" }
    Check@{ shape: procs, label: "Automated checks" }
    Decision@{ shape: diam, label: "Application approved?" }
    DB@{ shape: cyl, label: "Customer database" }
    Letter@{ shape: stadium, label: "Send welcome email" }

    Form --> Docs
    Docs --> Check
    Check --> Decision
    Decision -->|Yes| DB
    Decision -->|No| Form
    DB --> Letter
```
