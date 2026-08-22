# GitHub profile setup

Use these when updating https://github.com/settings/profile and pinned repositories.

## Profile settings

**Display name:** `Avinash Ghimire`

**Bio:**
```
Building auditable .NET systems (Aspire · Marten · Orleans). Finance workflows & event sourcing.
```

**Location:** `USA` (keep)

**Website (optional):** link to spec repo  
`https://github.com/ag-ghimire/loan-decision-workflow-spec`

---

## Create profile README repo

```bash
cd ~/ag-ghimire
git init -b main
git add README.md
git commit -m "Add GitHub profile README"
gh repo create ag-ghimire --public --source=. --remote=origin --push
```

Repo **must** be named `ag-ghimire` (same as your username) for GitHub to render it on your profile.

---

## Make spec repo public (recommended)

```bash
gh repo edit ag-ghimire/loan-decision-workflow-spec --visibility public
```

---

## Enable private contributions on graph

GitHub → Settings → Profile → **Include private contributions on my profile**

---

## Suggested pinned repos (6)

1. `loan-decision-workflow-spec`
2. `ModularMonolitic`
3. `dotnet-kafka-Ims`
4. `azure-ims-app`
5. `danizta` (if you add a README)
6. `avinash2048` or `tech-research` (when opened)

Unpin: `api-guidelines` (fork unless you actively maintain it)
