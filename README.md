# Building, Testing and Shipping a Java REST API

**Javalin · Automated Testing · CI/CD and Deployment**

Technical Presentation – Team Project – IT, Vistula University (December 2026).
Track: **basic** (theoretical presentation with code examples and diagrams; recording ≥ 50 minutes).

This presentation combines two assigned topics into one coherent story:

| Topic | Title | Student |
|-------|-------|---------|
| **A14** | Javalin: Building a Lightweight Java REST Application | 73840 |
| **A09** | Testing, CI/CD and Deployment of Java Web Applications | 73824 |

## Authors and contributions

| Student ID | GitHub | Contribution |
|------------|--------|--------------|
| **73840** | [vistula-team-project-73840](https://github.com/vistula-team-project-73840) | Topic A14. Introduction, Part 1 (REST foundations) and Part 2 (Javalin: project setup, routes, Context, DTOs, validation and error handling, layered architecture, manual wiring, JDBC and PostgreSQL, common mistakes). Slides and speaker notes for these parts; narration of slides 1–21. |
| **73824** | [vistula-team-project-73824](https://github.com/vistula-team-project-73824) | Topic A09. Part 3 (testing pyramid, unit tests, integration tests with JavalinTest, Testcontainers, E2E/contract tests, coverage) and Part 4 (Git workflow, CI/CD concepts, GitHub Actions, failing test example, Docker, configuration and secrets, deployment, versioning, rollback, logging, common mistakes). Slides and speaker notes for these parts; narration of slides 22–37. |
| Both | – | Agenda, learning objectives, key takeaways, references, final review of slides and recording. |

AI tools were used to help prepare the slides, the example code and the speaker notes, as permitted by the course rules. All content was reviewed by the team.

## Links

- **GitHub repository (73840):** https://github.com/vistula-team-project-73840/presentation-javalin-testing-cicd
- **GitHub repository (73824):** https://github.com/vistula-team-project-73824/presentation-javalin-testing-cicd
- **YouTube recording:** PASTE_YOUTUBE_LINK_HERE
- **PowerPoint:** [presentation.pptx](presentation.pptx) – editable slides with full speaker notes
- **PowerPoint (direct link):** https://github.com/vistula-team-project-73840/presentation-javalin-testing-cicd/blob/main/presentation.pptx

## Learning objectives

After watching the presentation, a viewer should be able to:

1. Read and design REST endpoints: HTTP methods, URLs, status codes and JSON bodies.
2. Explain how to build a REST service with Javalin – from an empty Maven project to routes, validation, error handling and a PostgreSQL database.
3. Choose the right kind of automated test: unit, integration, real-database, end-to-end.
4. Describe a CI/CD pipeline that builds, tests, packages (Docker) and deploys an application, including versioning and rollback.

## Contents and timestamps

Timestamps are approximate and will be updated after the final recording.

| Time | Section | Slides | Speaker |
|------|---------|--------|---------|
| 00:00 | Introduction, agenda, learning objectives | 1–3 | 73840 |
| ~04:30 | Part 1 – REST foundations: request journey, HTTP methods and status codes, JSON and DTOs | 4–7 | 73840 |
| ~10:30 | Part 2 – Javalin: what it is, comparison with annotation-driven frameworks, project setup, hello world, Context, CRUD routes and filters, JSON/DTOs, validation and errors | 8–16 | 73840 |
| ~24:00 | Part 2 – Architecture and data: layers, manual wiring, JDBC + HikariCP, example API, common mistakes | 17–21 | 73840 |
| ~32:00 | Part 3 – Testing: testing pyramid, JUnit 5 + Mockito, JavalinTest, Testcontainers, E2E/contract/coverage | 22–27 | 73824 |
| ~41:00 | Part 4 – CI/CD and deployment: Git workflow, CI vs CD, GitHub Actions, red → green, Docker, configuration and secrets, deployment and rollback, logging, common mistakes | 28–37 | 73824 |
| ~56:00 | Key takeaways, references, thank you | 38–40 | both |

## Example used throughout the presentation

A small **book catalogue REST API** (basic track – no running application is required; the code on the slides is illustrative):

```mermaid
flowchart LR
    UI[Browser<br/>HTML / JS] -->|JSON / HTTP| C[Javalin handlers<br/>controller]
    subgraph Java backend
        C --> S[BookService]
        S --> R[JdbcBookRepository]
    end
    R --> DB[(PostgreSQL)]
```

| Method | Path | Success | Errors |
|--------|------|---------|--------|
| GET | `/api/books?author=…` | 200 + list | – |
| GET | `/api/books/{id}` | 200 + book | 400 (bad id), 404 |
| POST | `/api/books` | 201 + `Location` | 400 (invalid body) |
| PUT | `/api/books/{id}` | 200 + book | 400, 404 |
| DELETE | `/api/books/{id}` | 204 | 404 |

Technologies shown: Java 21, Javalin 6, Jackson, HikariCP, PostgreSQL JDBC, JUnit 5, Mockito, javalin-testtools, Testcontainers, GitHub Actions, Docker.

### CI/CD pipeline shown in the presentation

```mermaid
flowchart LR
    B[Feature branch] --> PR[Pull request]
    PR --> CI[GitHub Actions:<br/>mvn verify]
    CI -->|green + review| M[Merge to main]
    M --> IMG[Docker image<br/>tagged version]
    IMG --> D[Deploy]
    D -.->|problem| RB[Rollback to<br/>previous tag]
```

## References

- Javalin documentation – https://javalin.io/documentation
- Javalin testing tutorial – https://javalin.io/tutorials/testing
- Jackson databind – https://github.com/FasterXML/jackson-databind
- HikariCP – https://github.com/brettwooldridge/HikariCP
- PostgreSQL JDBC driver – https://jdbc.postgresql.org
- JUnit 5 User Guide – https://junit.org/junit5/docs/current/user-guide/
- Mockito – https://site.mockito.org
- Testcontainers for Java – https://java.testcontainers.org
- GitHub Actions: Building and testing Java with Maven – https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-java-with-maven
- Docker: Multi-stage builds – https://docs.docker.com/build/building/multi-stage/
- MDN Web Docs: HTTP response status codes – https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
- The Twelve-Factor App: Config – https://12factor.net/config
