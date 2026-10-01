# mermaid-test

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
