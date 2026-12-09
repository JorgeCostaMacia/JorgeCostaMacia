I build software end to end, from the domain model to the servers it runs on.

More about me and my work at **[jorgecostamacia.github.io](https://jorgecostamacia.github.io)**.

**Design** · DDD, hexagonal / clean architecture, CQRS, event-driven systems, SOLID, TDD with xUnit and Testcontainers  
**Backend** · .NET / C#, ASP.NET Core, EF Core, Quartz.NET, PHP / Symfony, messaging (Kafka, RabbitMQ)  
**Identity** · Keycloak, OAuth 2.0 / OpenID Connect, JWT  
**Frontend** · JavaScript, TypeScript, HTML / CSS, Angular, Angular Material, Sass / SCSS, Astro  
**Data** · PostgreSQL, MySQL, data pipelines and warehousing  
**Ops** · Linux, Docker, Kubernetes, Nginx / Apache, Git / GitFlow, release-please, CI/CD with reusable GitHub Actions workflows  
**Observability** · Serilog, Grafana, Prometheus, Loki  
**AI** · agent-assisted development with Claude Code: agent skills, hooks, permission rules and plugin marketplaces

### Open source

.NET libraries on [NuGet](https://www.nuget.org/profiles/JorgeCostaMacia):

- [ddd-dotnet](https://github.com/JorgeCostaMacia/ddd-dotnet) — DDD building blocks: value objects with their validators, aggregates, entities, domain events and domain exceptions
- [bus-dotnet](https://github.com/JorgeCostaMacia/bus-dotnet) — transport-agnostic command/event bus, with [Kafka](https://github.com/JorgeCostaMacia/bus-kafka-dotnet) and [RabbitMQ](https://github.com/JorgeCostaMacia/bus-rabbitmq-dotnet) transports: delayed retry, health checks and Kafka topic provisioning
- [http-dotnet](https://github.com/JorgeCostaMacia/http-dotnet) — ASP.NET Core defaults: ProblemDetails, the exception handler, request logging, versioning, OpenAPI and forwarded headers
- [quartz-dotnet](https://github.com/JorgeCostaMacia/quartz-dotnet) · [serilog-dotnet](https://github.com/JorgeCostaMacia/serilog-dotnet) — Quartz.NET and Serilog baselines

Tooling:

- [gitflow-vscode](https://github.com/JorgeCostaMacia/gitflow-vscode) — GitFlow for VS Code on pure git
- [agent-harness](https://github.com/JorgeCostaMacia/agent-harness) — a Claude Code plugin marketplace for how agents work: git, pull requests, releases, plans, guards and writing rules
- [code-harness](https://github.com/JorgeCostaMacia/code-harness) — a Claude Code plugin marketplace for how agents write code: principles and stack conventions for .NET, Node and messaging
- [agent-settings](https://github.com/JorgeCostaMacia/agent-settings) — the reference permission rules for AI coding agents
- [github-workflows](https://github.com/JorgeCostaMacia/github-workflows) — reusable GitHub Actions workflows for the libraries and the agent repositories
