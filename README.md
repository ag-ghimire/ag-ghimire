# Avinash Ghimire

**Software engineer** building auditable, production-style systems in **.NET** — with a focus on finance workflows, event sourcing, and distributed application design.

Currently designing and implementing a **loan decision workflow**: submit → verify → underwrite → full audit trail.

<!-- Add your LinkedIn URL to the badge href when ready -->
<!-- [![LinkedIn](https://img.shields.io/badge/LinkedIn-connect-blue?style=flat&logo=linkedin)](YOUR_LINKEDIN_URL) -->
[![Spec repo](https://img.shields.io/badge/Loan_Workflow-Spec_Repo-512BD4?style=flat&logo=github)](https://github.com/ag-ghimire/loan-decision-workflow-spec)

---

## What I'm building

**[Loan Decision Workflow](https://github.com/ag-ghimire/loan-decision-workflow-spec)** — a spec-driven project that combines learning and shipping:

- **Domain:** loan applications, income/credit checks, underwriter approve/decline
- **Audit:** every decision captured as an immutable event stream (Marten)
- **Concurrency:** one Orleans grain per application, serialized commands
- **Ops:** .NET Aspire for local orchestration, health, logs, and traces

The [spec repository](https://github.com/ag-ghimire/loan-decision-workflow-spec) is the source of truth — architecture, API contracts, ADRs, and milestone roadmap. Implementation lives in a companion repo.

---

## Stack

| Area | Tools |
|------|--------|
| Backend | C#, .NET, ASP.NET Core, Orleans |
| Data | PostgreSQL, Marten (event sourcing + projections) |
| Platform | .NET Aspire, Azure, AWS |
| Frontend | Angular, TypeScript |
| Messaging | Kafka |

---

## Featured repositories

| Project | Description |
|---------|-------------|
| [**loan-decision-workflow-spec**](https://github.com/ag-ghimire/loan-decision-workflow-spec) | Architecture, domain events, API spec, ADRs — event-sourced loan workflow |
| [**ModularMonolitic**](https://github.com/ag-ghimire/ModularMonolitic) | Modular monolith template — bounded contexts, clean separation in .NET |
| [**dotnet-kafka-Ims**](https://github.com/ag-ghimire/dotnet-kafka-Ims) | Kafka integration patterns with .NET 7 |
| [**azure-ims-app**](https://github.com/ag-ghimire/azure-ims-app) | Azure-hosted inventory management style application |

---

## How I work

- **Spec first** — define events, API contracts, and acceptance criteria before code
- **Vertical slices** — prove end-to-end paths early (submit → persist → project → query)
- **ADRs** — document significant design choices (inline vs async projections, stream identity, etc.)
- **Learn in production style** — real topology (API + silo + Postgres), not throwaway demos

---

## GitHub activity

Most implementation work happens in private repos. Public commits and the spec repo reflect current learning and design work.

If you're reviewing my profile: start with the **[loan workflow spec](https://github.com/ag-ghimire/loan-decision-workflow-spec)** → [architecture overview](https://github.com/ag-ghimire/loan-decision-workflow-spec/blob/main/docs/architecture/overview.md) → [slice 1 API](https://github.com/ag-ghimire/loan-decision-workflow-spec/blob/main/docs/specs/api.md).

---

*Location: USA · Open to conversations about .NET, event sourcing, and finance-domain systems.*
