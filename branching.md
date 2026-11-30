# Global Branching and Code Review Coding Style

> [!WARNING]
> **Draft.** This guide has no rules yet.

_Sources collected on 2026-11-30._

This document will gather the rules, guidelines and conventions that Foundry builders and Forward Deployed Engineers follow for Global Branching, proposals, pull requests and code reviews. It will merge two sources:

- **Official**: best practices published in the [Palantir Foundry documentation](https://www.palantir.com/docs/foundry/). Each official rule links to its source.
- **House**: rules that are not in the documentation but that we enforce. Each house rule gives its reason.

It will apply to:

- branch naming and lifetime,
- proposals and pull requests,
- code review (author and reviewer),
- resource protection and approval policies,
- merge and release.

---

## Rule Codes

Severity levels, rule sources, exceptions and implicit rules are shared by every guide: see [How to Read the Guides](README.md#how-to-read-the-guides).

Global Branching and Code Review rules use the `G-` prefix followed by a category letter and a number:

```
G-<Category><Number>
```

| Prefix | Category |
|---|---|
| `G-B` | Branches |
| `G-P` | Proposals and pull requests |
| `G-R` | Code review |
| `G-M` | Merge and release |

---

## B — Branches

_No rules yet._

---

## P — Proposals and pull requests

_No rules yet._

---

## R — Code review

_No rules yet._

---

## M — Merge and release

_No rules yet._

---

## Rule Index

| Code | Rule | Severity | Source |
|---|---|---|---|

## Sources

### Code review

- [Palantir Blog: Code Review Best Practices](https://blog.palantir.com/code-review-best-practices-19e02780015f)
- [Palantir gradle-baseline: Code reviews](https://github.com/palantir/gradle-baseline/blob/develop/docs/best-practices/code-reviews/readme.md)
- [Google Engineering Practices: Code review](https://google.github.io/eng-practices/review/)
- [Conventional Comments](https://conventionalcomments.org/)
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

### Global Branching

- [Global Branching: Navigation: Global Branching application](https://www.palantir.com/docs/foundry/global-branching/application)
- [Global Branching: Branch security](https://www.palantir.com/docs/foundry/global-branching/branch-security)
- [Global Branching: Navigation: Branch taskbar](https://www.palantir.com/docs/foundry/global-branching/branch-taskbar)
- [Global Branching: Core concepts](https://www.palantir.com/docs/foundry/global-branching/core-concepts)
- [Global Branching: Integrations](https://www.palantir.com/docs/foundry/global-branching/integrations)
- [Global Branching: Overview](https://www.palantir.com/docs/foundry/global-branching/overview)
- [Global Branching: Resource protection and approval policies](https://www.palantir.com/docs/foundry/global-branching/resource-protection-and-approval-policies)

### Best practices and release

- [Building pipelines: Best practices: Development best practices](https://www.palantir.com/docs/foundry/building-pipelines/development-best-practices)
- [Building pipelines: Best practices: Recommended Project and team structure](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)
- [Building pipelines: Best practices: Branching and release process](https://www.palantir.com/docs/foundry/building-pipelines/branching-release-process)
- [Core concepts: Branching](https://www.palantir.com/docs/foundry/data-integration/branching)
- [Overview: Devops](https://www.palantir.com/docs/foundry/devops/overview)
- [Release management: Overview](https://www.palantir.com/docs/foundry/devops-release-management/overview)

### Code Repositories

- [Code Repositories: Overview](https://www.palantir.com/docs/foundry/code-repositories/overview)
- [Code Repositories: Navigation](https://www.palantir.com/docs/foundry/code-repositories/navigation)
- [Code Repositories: Administer repositories: Branch settings](https://www.palantir.com/docs/foundry/code-repositories/branch-settings)
- [Code Repositories: Administer repositories: Repository settings](https://www.palantir.com/docs/foundry/code-repositories/repository-settings)
- [Code Repositories: Administer repositories: Advanced repository settings](https://www.palantir.com/docs/foundry/code-repositories/advanced-settings)
- [Code Repositories: Transforms: Analyze the impact of changes](https://www.palantir.com/docs/foundry/code-repositories/analyze-impact)
- [Code Repositories: Unit tests](https://www.palantir.com/docs/foundry/code-repositories/unit-tests)
- [Code Repositories: Advanced workflows: Custom CI](https://www.palantir.com/docs/foundry/code-repositories/custom-ci)
- [Code Repositories: Documentation](https://www.palantir.com/docs/foundry/code-repositories/readme)
- [Code Repositories: FAQ](https://www.palantir.com/docs/foundry/code-repositories/faq)
- [Code Repositories: Transforms: Preview transforms](https://www.palantir.com/docs/foundry/code-repositories/preview-transforms)
- [Code scanning: Code scanning overview](https://www.palantir.com/docs/foundry/security/code-scanning-overview)

### Pipeline Builder branches

- [Pipeline Builder: Branches: Approve a change](https://www.palantir.com/docs/foundry/pipeline-builder/branches-approve-a-change)
- [Pipeline Builder: Branches: Create a branch](https://www.palantir.com/docs/foundry/pipeline-builder/branches-create-a-branch)
- [Pipeline Builder: Branches: Fallback branches](https://www.palantir.com/docs/foundry/pipeline-builder/branches-fallback-branches)
- [Pipeline Builder: Branches: Overview](https://www.palantir.com/docs/foundry/pipeline-builder/branches-overview)
- [Pipeline Builder: Branches: Propose a change](https://www.palantir.com/docs/foundry/pipeline-builder/branches-propose-a-change)
- [Pipeline Builder: Branches: Branch protection](https://www.palantir.com/docs/foundry/pipeline-builder/branches-protected-branches)
- [Pipeline Builder: Pipeline outputs: Breaking changes](https://www.palantir.com/docs/foundry/pipeline-builder/breaking-changes)

### Ontology branches and proposals

- [Ontologies: Branching the ontology: Overview](https://www.palantir.com/docs/foundry/ontologies/branching-ontology)
- [Ontologies: Branching the ontology: Review ontology proposals](https://www.palantir.com/docs/foundry/ontologies/review-ontology-proposals)
- [Ontologies: Branching the ontology: Indexing on a branch](https://www.palantir.com/docs/foundry/ontologies/indexing-on-branch)
- [Ontologies: Branching the ontology: Ontology branches [Legacy]](https://www.palantir.com/docs/foundry/ontologies/ontology-branches-legacy)

### Branching in other applications

- [Action types: Branching action types](https://www.palantir.com/docs/foundry/action-types/branching-action-types)
- [Pro-code agents: Core concepts: Develop pro-code agents on a global branch](https://www.palantir.com/docs/foundry/agents/branching)
- [Automate: Branching automations](https://www.palantir.com/docs/foundry/automate/branching-automations)
- [Core concepts: Branching](https://www.palantir.com/docs/foundry/data-integration/branching)
- [Data Lineage: Branching data lineage](https://www.palantir.com/docs/foundry/data-lineage/branching-data-lineage)
- [Developer Console: Core concepts: Branching Developer Console applications](https://www.palantir.com/docs/foundry/developer-console/branching-integration)
- [Functions: Branching functions](https://www.palantir.com/docs/foundry/functions/branching-functions)
- [Iceberg tables: Catalog behavior: Branching](https://www.palantir.com/docs/foundry/iceberg/branching)
- [Manage a modeling project: Branching direct model deployments](https://www.palantir.com/docs/foundry/manage-models/branching-direct-model-deployments)
- [Model Studio: Branching](https://www.palantir.com/docs/foundry/model-studio/branching)
- [Object Views: Branching object views](https://www.palantir.com/docs/foundry/object-views/branching-object-views)
- [Pilot: The Pilot workspace: Branches, changes, and proposals](https://www.palantir.com/docs/foundry/pilot/branches-and-proposals)
- [Concepts: Branching restricted views](https://www.palantir.com/docs/foundry/security/branching-restricted-views)
- [VS Code workspaces: Global Branching](https://www.palantir.com/docs/foundry/vs-code/global-branching)
- [Workflow Lineage: Branching support](https://www.palantir.com/docs/foundry/workflow-lineage/branching-workflow-lineage)
- [Workshop: Branching Workshop modules](https://www.palantir.com/docs/foundry/workshop/branching-integration)

### Approvals

- [Approvals: Overview](https://www.palantir.com/docs/foundry/approvals/overview)
- [Approvals: Review a request](https://www.palantir.com/docs/foundry/approvals/review-a-request)

### Palantir Blog and Community

- [Palantir Blog: Better Living Through Github Bots](https://blog.palantir.com/better-living-through-github-bots-dab5ccc20cac)
- [Several releases a day: DevOps + Marketplace, Global Branching, or a hybrid?](https://community.palantir.com/t/several-releases-a-day-devops-marketplace-global-branching-or-a-hybrid/7553)
- [Foundry Branching provenance/visibility](https://community.palantir.com/t/enhancements-foundry-branching-provenance-visibility/6152)
- [Foundry branching feedback](https://community.palantir.com/t/foundry-branching-feedback/4586)
- [Requiring Proposals For All Ontology Changes](https://community.palantir.com/t/requiring-proposals-for-all-ontology-changes/950)
- [Regarding conflicts that occur every time](https://community.palantir.com/t/regarding-conflicts-that-occur-every-time/1217)
- [Global branch visibility across platform](https://community.palantir.com/t/global-branch-visibility-across-platform/7296)
- [Best Practices for UAT and "Staging" Env](https://community.palantir.com/t/best-practices-for-uat-and-staging-env/5112)
- [GitHub-First Development on Foundry Code Repos](https://community.palantir.com/t/github-first-development-on-foundry-code-repos-mirroring-ci-cd-and-ai-agent-workflows/6623)
- [Global Branching and Restricted Views](https://community.palantir.com/t/global-branching-and-restricted-views-workaround-waiting-time/6747)
