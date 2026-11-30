# Security and Permissions Coding Style

> [!WARNING]
> **Draft.** This guide has no rules yet.

_Sources collected on 2026-11-30._

This document will gather the rules, guidelines and conventions that Foundry builders and Forward Deployed Engineers follow for security and permissions. It will merge two sources:

- **Official**: best practices published in the [Palantir Foundry documentation](https://www.palantir.com/docs/foundry/). Each official rule links to its source.
- **House**: rules that are not in the documentation but that we enforce. Each house rule gives its reason.

It will apply to:

- users and groups,
- roles and project access,
- markings, organizations and classifications,
- restricted views and object security policies,
- application and action permissions,
- third-party applications and tokens,
- audit logs, checkpoints and approvals.

---

## Rule Codes

Severity levels, rule sources, exceptions and implicit rules are shared by every guide: see [How to Read the Guides](README.md#how-to-read-the-guides).

Security and Permissions rules use the `S-` prefix followed by a category letter and a number:

```
S-<Category><Number>
```

| Prefix | Category |
|---|---|
| `S-G` | Users and groups |
| `S-R` | Roles |
| `S-M` | Markings and mandatory controls |
| `S-D` | Row, column and object security |
| `S-A` | Applications and actions |
| `S-T` | Third-party access and tokens |
| `S-L` | Audit and justification |

---

## G — Users and groups

_No rules yet._

---

## R — Roles

_No rules yet._

---

## M — Markings and mandatory controls

_No rules yet._

---

## D — Row, column and object security

_No rules yet._

---

## A — Applications and actions

_No rules yet._

---

## T — Third-party access and tokens

_No rules yet._

---

## L — Audit and justification

_No rules yet._

---

## Rule Index

| Code | Rule | Severity | Source |
|---|---|---|---|

## Sources

### Security

- [Concepts: Access control propagation](https://www.palantir.com/docs/foundry/security/access-control-propagation)
- [Security auditing: View audit log details](https://www.palantir.com/docs/foundry/security/audit-explorer-log-details)
- [Security auditing: Audit Explorer [Beta]](https://www.palantir.com/docs/foundry/security/audit-explorer-overview)
- [Security auditing: Review audit log results](https://www.palantir.com/docs/foundry/security/audit-explorer-review-results)
- [Security auditing: Search and filter audit logs](https://www.palantir.com/docs/foundry/security/audit-explorer-search)
- [Security auditing: Explore user sessions](https://www.palantir.com/docs/foundry/security/audit-explorer-sessions)
- [Security auditing: Set up Audit Explorer](https://www.palantir.com/docs/foundry/security/audit-explorer-set-up)
- [Security auditing: Audit log categories](https://www.palantir.com/docs/foundry/security/audit-log-categories)
- [Security auditing: Audit logs](https://www.palantir.com/docs/foundry/security/audit-logs-overview)
- [Concepts: Branching restricted views](https://www.palantir.com/docs/foundry/security/branching-restricted-views)
- [Getting started: Checking permissions](https://www.palantir.com/docs/foundry/security/checking-permissions)
- [Concepts: Classification-based Access Controls](https://www.palantir.com/docs/foundry/security/classification-based-access-controls)
- [Code scanning: Code scanning overview](https://www.palantir.com/docs/foundry/security/code-scanning-overview)
- [Concepts: Cover pages](https://www.palantir.com/docs/foundry/security/cover-pages)
- [Getting started: Cross-Organization collaboration](https://www.palantir.com/docs/foundry/security/cross-organization-collaboration)
- [Data protection and governance](https://www.palantir.com/docs/foundry/security/data-protection-and-governance)
- [Disaster recovery](https://www.palantir.com/docs/foundry/security/disaster-recovery)
- [Download controls](https://www.palantir.com/docs/foundry/security/download-controls)
- [Concepts: Emulation mode](https://www.palantir.com/docs/foundry/security/emulation-mode)
- [Code scanning: Enable code scanning](https://www.palantir.com/docs/foundry/security/enable-code-scanning)
- [Code scanning: Manage code scanning rules](https://www.palantir.com/docs/foundry/security/manage-code-scanning-rules)
- [Concepts: Markings](https://www.palantir.com/docs/foundry/security/markings)
- [Security auditing: Monitor audit logs](https://www.palantir.com/docs/foundry/security/monitor-audit-logs)
- [Monitoring for vulnerabilities](https://www.palantir.com/docs/foundry/security/monitor-for-vulnerabilities)
- [Concepts: Organizations and spaces](https://www.palantir.com/docs/foundry/security/orgs-and-spaces)
- [Overview: Security](https://www.palantir.com/docs/foundry/security/overview)
- [Concepts: Portfolios](https://www.palantir.com/docs/foundry/security/portfolios)
- [Concepts: Project constraints](https://www.palantir.com/docs/foundry/security/project-constraints)
- [Concepts: Projects and roles](https://www.palantir.com/docs/foundry/security/projects-and-roles)
- [Concepts: Property security markings](https://www.palantir.com/docs/foundry/security/property-security-markings)
- [Protecting your on-premise Foundry Data Connector](https://www.palantir.com/docs/foundry/security/protect-data-connector-installation)
- [Protecting your self-hosted Foundry installation](https://www.palantir.com/docs/foundry/security/protect-foundry-installation)
- [Protecting against malicious files](https://www.palantir.com/docs/foundry/security/protect-malicious-files)
- [Protecting against phishing](https://www.palantir.com/docs/foundry/security/protect-phishing)
- [Protecting tokens and API keys](https://www.palantir.com/docs/foundry/security/protect-tokens-api-keys)
- [Getting started: Protecting sensitive data](https://www.palantir.com/docs/foundry/security/protecting-sensitive-data)
- [Reporting security concerns](https://www.palantir.com/docs/foundry/security/report-security-concerns)
- [Getting started: Requesting justification for sensitive actions](https://www.palantir.com/docs/foundry/security/requesting-justification-for-sensitive-actions)
- [Concepts: Restricted views](https://www.palantir.com/docs/foundry/security/restricted-views)
- [Getting started: Securing a business application](https://www.palantir.com/docs/foundry/security/securing-a-business-application)
- [Getting started: Securing a data foundation](https://www.palantir.com/docs/foundry/security/securing-a-data-foundation)
- [Security glossary](https://www.palantir.com/docs/foundry/security/security-glossary)
- [Shared security responsibility model](https://www.palantir.com/docs/foundry/security/shared-security-responsibility-model)
- [Protecting identity](https://www.palantir.com/docs/foundry/security/single-sign-on-security)
- [Concepts: Users and groups](https://www.palantir.com/docs/foundry/security/users-and-groups)

### Platform security management

- [Management: Migrate from and disable "Ignore inherited permissions" setting [Planned deprecation]](https://www.palantir.com/docs/foundry/platform-security-management/disabling-ignore-inherited-permissions)
- [Management: Migrate from and disable "Propagate view requirements" setting [Planned deprecation]](https://www.palantir.com/docs/foundry/platform-security-management/disabling-propagate-view-requirements)
- [Management: Manage granular policies](https://www.palantir.com/docs/foundry/platform-security-management/manage-granular-policies)
- [Management: Manage groups](https://www.palantir.com/docs/foundry/platform-security-management/manage-groups)
- [Management: Manage markings](https://www.palantir.com/docs/foundry/platform-security-management/manage-markings)
- [Management: Manage organizations and spaces](https://www.palantir.com/docs/foundry/platform-security-management/manage-orgs-and-spaces)
- [Management: Manage Project constraints](https://www.palantir.com/docs/foundry/platform-security-management/manage-project-constraints)
- [Management: Manage Project templates](https://www.palantir.com/docs/foundry/platform-security-management/manage-project-templates)
- [Management: Manage restricted views](https://www.palantir.com/docs/foundry/platform-security-management/manage-restricted-views)
- [Management: Manage roles](https://www.palantir.com/docs/foundry/platform-security-management/manage-roles)
- [Management: Manage users](https://www.palantir.com/docs/foundry/platform-security-management/manage-users)

### Object permissioning

- [Object permissioning: Configuring restricted-view-backed object types](https://www.palantir.com/docs/foundry/object-permissioning/configuring-rv-access-controls)
- [Object permissioning: Managing object security](https://www.palantir.com/docs/foundry/object-permissioning/managing-object-security)
- [Object permissioning: Multi-datasource object types (MDOs)](https://www.palantir.com/docs/foundry/object-permissioning/multi-datasource-objects)
- [Object permissioning: Object security policies](https://www.palantir.com/docs/foundry/object-permissioning/object-security-policies)
- [Object permissioning: Ontology permissions](https://www.palantir.com/docs/foundry/object-permissioning/ontology-permissions)
- [Object permissioning: Legacy ontology permissions](https://www.palantir.com/docs/foundry/object-permissioning/ontology-permissions-legacy)
- [Object permissioning: Overview](https://www.palantir.com/docs/foundry/object-permissioning/overview)

### Action permissions

- [Action types: Permissions](https://www.palantir.com/docs/foundry/action-types/permissions)
- [Action types: Submission criteria](https://www.palantir.com/docs/foundry/action-types/submission-criteria)
- [Action types: Read and write authorizations](https://www.palantir.com/docs/foundry/action-types/read-write-authorizations)
- [Action types: Parameters: Object dropdown security considerations](https://www.palantir.com/docs/foundry/action-types/dropdown-security)

### Permissions in applications

- [Pro-code agents: Core concepts: Scoped permissions for pro-code agents](https://www.palantir.com/docs/foundry/agents/scoped-permissions)
- [Automate: Security and permissions: Permissions](https://www.palantir.com/docs/foundry/automate/permissions)
- [Carbon: Permissions and access: Configure permissions](https://www.palantir.com/docs/foundry/carbon/permissions-configure)
- [Carbon: Permissions and access: Set a default workspace](https://www.palantir.com/docs/foundry/carbon/permissions-default-workspace)
- [Carbon: Permissions and access: Set Carbon as the Foundry landing page](https://www.palantir.com/docs/foundry/carbon/permissions-landing-page)
- [Code Repositories: Artifact repositories: Manage permissions](https://www.palantir.com/docs/foundry/code-repositories/manage-permissions)
- [Data Connection: Permissions reference](https://www.palantir.com/docs/foundry/data-connection/permissions)
- [Data Lineage: Understand permissions: Check resource permissions](https://www.palantir.com/docs/foundry/data-lineage/check-permissions)
- [Developer Console: Core concepts: Permissions](https://www.palantir.com/docs/foundry/developer-console/permissions)
- [Foundry Rules: Settings & customization: Permissions for editing rules](https://www.palantir.com/docs/foundry/foundry-rules/rule-permissions)
- [Functions: Function management: Permissions](https://www.palantir.com/docs/foundry/functions/permissions)
- [Iceberg tables: Governance: Permissions](https://www.palantir.com/docs/foundry/iceberg/permissions)
- [Object and link types: Value types: Value type permissions](https://www.palantir.com/docs/foundry/object-link-types/value-types-permissions)
- [Ontology Manager: Migrate to project-based permissions](https://www.palantir.com/docs/foundry/ontology-manager/migrate-to-project-based-permissions)
- [Pipeline Builder: Pipeline management: Compute profile permissions](https://www.palantir.com/docs/foundry/pipeline-builder/compute-profile-permissions)
- [SQL in Foundry: SQL permissions](https://www.palantir.com/docs/foundry/sql-warehousing/sql-permissions)
- [Time series: Derived series: Derived series permissions](https://www.palantir.com/docs/foundry/time-series/derived-series-permissions)
- [Time series: Time series setup: Time series permissions](https://www.palantir.com/docs/foundry/time-series/time-series-permissions)
- [Workshop: Core concepts: Permissions](https://www.palantir.com/docs/foundry/workshop/concepts-permissions)

### Pipeline security

- [Building pipelines: Pipeline security: Overview](https://www.palantir.com/docs/foundry/building-pipelines/security-overview)
- [Building pipelines: Pipeline security: Remove inherited markings and organizations](https://www.palantir.com/docs/foundry/building-pipelines/remove-inherited-markings)
- [Building pipelines: Pipeline security: Guidance on removing markings](https://www.palantir.com/docs/foundry/building-pipelines/remove-markings)
- [Pipeline Builder: Pipeline outputs: Remove markings on outputs and organizations](https://www.palantir.com/docs/foundry/pipeline-builder/outputs-remove-markings-and-organizations)
- [Data Lineage: Understand permissions: See the impact of marking changes](https://www.palantir.com/docs/foundry/data-lineage/see-impact-marking-changes)
- [Global Branching: Branch security](https://www.palantir.com/docs/foundry/global-branching/branch-security)

### Third-party applications

- [Third-party applications: Foundry third-party application & API guidance](https://www.palantir.com/docs/foundry/platform-security-third-party/3pa-api-guidance)
- [Third-party applications: Authorizing third-party application access](https://www.palantir.com/docs/foundry/platform-security-third-party/authorizing-3pa-access)
- [Third-party applications: Danger zone actions](https://www.palantir.com/docs/foundry/platform-security-third-party/danger-zone-actions)
- [Third-party applications: Enabling third-party application access](https://www.palantir.com/docs/foundry/platform-security-third-party/enabling-3pa-access)
- [Third-party applications: Managing third-party applications](https://www.palantir.com/docs/foundry/platform-security-third-party/manage-3pa)
- [Third-party applications: Registering third-party applications](https://www.palantir.com/docs/foundry/platform-security-third-party/register-3pa)
- [Third-party applications: Overview](https://www.palantir.com/docs/foundry/platform-security-third-party/third-party-apps-overview)
- [Third-party applications: User-generated tokens](https://www.palantir.com/docs/foundry/platform-security-third-party/user-generated-tokens)
- [Third-party applications: Writing OAuth2 clients for Foundry](https://www.palantir.com/docs/foundry/platform-security-third-party/writing-oauth2-clients)

### Approvals and checkpoints

- [Approvals: Overview](https://www.palantir.com/docs/foundry/approvals/overview)
- [Approvals: Review a request](https://www.palantir.com/docs/foundry/approvals/review-a-request)
- [Checkpoints: Checkpoint types](https://www.palantir.com/docs/foundry/checkpoints/checkpoint-types)
- [Checkpoints: Add checkpoint configurations to a Marketplace product](https://www.palantir.com/docs/foundry/checkpoints/checkpoints-marketplace)
- [Checkpoints: Configure checkpoints](https://www.palantir.com/docs/foundry/checkpoints/configure-checkpoints)
- [Checkpoints: Core concepts](https://www.palantir.com/docs/foundry/checkpoints/core-concepts)
- [Checkpoints: Overview](https://www.palantir.com/docs/foundry/checkpoints/overview)
- [Checkpoints: Review checkpoint records](https://www.palantir.com/docs/foundry/checkpoints/review-checkpoint-records)

### Privacy and data protection

- [Principles and practices: Overview](https://www.palantir.com/docs/foundry/privacy-civil-liberties/overview)
- [Principles and practices: Privacy and civil liberties in practice](https://www.palantir.com/docs/foundry/privacy-civil-liberties/pcl-in-practice)
- [Sensitive Data Scanner: Best practices](https://www.palantir.com/docs/foundry/sensitive-data-scanner/best-practices)
- [Sensitive Data Scanner: Core concepts](https://www.palantir.com/docs/foundry/sensitive-data-scanner/core-concepts)
- [Sensitive Data Scanner: Create a sensitive data scan](https://www.palantir.com/docs/foundry/sensitive-data-scanner/create-a-sensitive-data-scan)
- [Sensitive Data Scanner: Create match actions](https://www.palantir.com/docs/foundry/sensitive-data-scanner/create-match-actions)
- [Sensitive Data Scanner: Create match conditions](https://www.palantir.com/docs/foundry/sensitive-data-scanner/create-match-conditions)
- [Sensitive Data Scanner: Media set scanning](https://www.palantir.com/docs/foundry/sensitive-data-scanner/media-set-scanning)
- [Sensitive Data Scanner: Overview](https://www.palantir.com/docs/foundry/sensitive-data-scanner/overview)
- [Data Lifetime: Core concepts](https://www.palantir.com/docs/foundry/data-lifetime/core-concepts-data-lifetime)
- [Data Lifetime: Workflows: Create a deletion policy](https://www.palantir.com/docs/foundry/data-lifetime/creating-a-deletion-policy)
- [Data Lifetime: Workflows: Implications of deletion policies](https://www.palantir.com/docs/foundry/data-lifetime/deletion-policies-implications)
- [Data Lifetime: Getting started](https://www.palantir.com/docs/foundry/data-lifetime/getting-started)
- [Data Lifetime: Overview](https://www.palantir.com/docs/foundry/data-lifetime/overview)
- [Data Lifetime: Workflows: Create a policy override](https://www.palantir.com/docs/foundry/data-lifetime/policy-overrides)
- [Data Lifetime: Workflows: Remove a deletion policy](https://www.palantir.com/docs/foundry/data-lifetime/removing-a-policy)
- [Data Lifetime: Workflows: View policy activity history](https://www.palantir.com/docs/foundry/data-lifetime/view-changes-applied-policy)

### Palantir Blog and Community

- [Palantir Blog: Operational Security](https://blog.palantir.com/operational-security-enabling-transparency-collaboration-and-privacy-palantir-rfx-blog-series-28062c37bea6)
- [Palantir Blog: Data Lifecycles: Protecting Data with Privacy First Principles](https://blog.palantir.com/protecting-data-with-privacy-first-principles-f76f20d8e63)
- [Palantir Blog: How Palantir's Strategic Privacy Investments Enable Future Customer Success](https://blog.palantir.com/how-palantirs-strategic-privacy-investments-enable-future-customer-success-21f5cb4c15ee)
- [Ontology and Pipeline Design Principles](https://community.palantir.com/t/ontology-and-pipeline-design-principles/5481)
- [How to Implement Column-Level Security in Palantir Foundry?](https://community.palantir.com/t/how-to-implement-column-level-security-in-palantir-foundry/3603)
- ["Resource" Based Permissions](https://community.palantir.com/t/design-question-resource-based-permissions/1937)
- [Setting up end users](https://community.palantir.com/t/setting-up-end-users/6409)
- [Adding a user from a different organization with role-based access control](https://community.palantir.com/t/i-want-to-add-palantir-user-with-different-organization-in-my-developer-tier-account-with-role-based-access-control/6363)
- [Global Branching and Restricted Views](https://community.palantir.com/t/global-branching-and-restricted-views-workaround-waiting-time/6747)
