# Ontology Manager Coding Style

> [!WARNING]
> **Draft.** This guide has no rules yet.

_Sources collected on 2026-11-30._

This document will gather the rules, guidelines and conventions that Foundry builders and Forward Deployed Engineers follow for the Ontology in Ontology Manager. It will merge two sources:

- **Official**: best practices published in the [Palantir Foundry documentation](https://www.palantir.com/docs/foundry/). Each official rule links to its source.
- **House**: rules that are not in the documentation but that we enforce. Each house rule gives its reason.

It will apply to:

- naming (display names, API names),
- ontology design,
- object types, properties and value types,
- link types,
- interfaces and shared properties,
- action types,
- metadata, statuses and cleanup.

---

## Rule Codes

Severity levels, rule sources, exceptions and implicit rules are shared by every guide: see [How to Read the Guides](README.md#how-to-read-the-guides).

Ontology Manager rules use the `O-` prefix followed by a category letter and a number:

```
O-<Category><Number>
```

| Prefix | Category |
|---|---|
| `O-N` | Naming |
| `O-D` | Design |
| `O-T` | Object types and properties |
| `O-L` | Link types |
| `O-I` | Interfaces and shared properties |
| `O-A` | Action types |
| `O-M` | Metadata and lifecycle |

---

## N — Naming

_No rules yet._

---

## D — Design

_No rules yet._

---

## T — Object types and properties

_No rules yet._

---

## L — Link types

_No rules yet._

---

## I — Interfaces and shared properties

_No rules yet._

---

## A — Action types

_No rules yet._

---

## M — Metadata and lifecycle

_No rules yet._

---

## Rule Index

| Code | Rule | Severity | Source |
|---|---|---|---|

## Sources

### Ontology design

- [Core concepts](https://www.palantir.com/docs/foundry/ontology/core-concepts)
- [Ontology design: Anti-patterns](https://www.palantir.com/docs/foundry/ontology/ontology-anti-patterns)
- [Ontology design: Best practices](https://www.palantir.com/docs/foundry/ontology/ontology-best-practices)
- [Ontology design: Validation](https://www.palantir.com/docs/foundry/ontology/ontology-design-validation)
- [Ontology design: Structural guidance](https://www.palantir.com/docs/foundry/ontology/ontology-structural-guidance)
- [Overview: Ontology](https://www.palantir.com/docs/foundry/ontology/overview)
- [Why create an Ontology?](https://www.palantir.com/docs/foundry/ontology/why-ontology)

### Ontology Manager

- [Ontology Manager: Ontology cleanup](https://www.palantir.com/docs/foundry/ontology-manager/cleanup)
- [Ontology Manager: Export, edit, and import an Ontology](https://www.palantir.com/docs/foundry/ontology-manager/export-import)
- [Ontology Manager: Migrate to project-based permissions](https://www.palantir.com/docs/foundry/ontology-manager/migrate-to-project-based-permissions)
- [Ontology Manager: Navigation](https://www.palantir.com/docs/foundry/ontology-manager/navigation)
- [Ontology Manager: Ontology roles migration [Legacy]](https://www.palantir.com/docs/foundry/ontology-manager/ontology-roles-migration)
- [Ontology Manager: Overview](https://www.palantir.com/docs/foundry/ontology-manager/overview)
- [Ontology Manager: Change management: Review and restore changes](https://www.palantir.com/docs/foundry/ontology-manager/restore-changes)
- [Ontology Manager: Change management: Save changes to the Ontology](https://www.palantir.com/docs/foundry/ontology-manager/save-changes)
- [Ontology Manager: Viewing usage](https://www.palantir.com/docs/foundry/ontology-manager/view-usage)

### Ontologies

- [Ontologies: Branching the ontology: Overview](https://www.palantir.com/docs/foundry/ontologies/branching-ontology)
- [Ontologies: Usage: Ontology indexing compute](https://www.palantir.com/docs/foundry/ontologies/compute-usage)
- [Ontologies: Branching the ontology: Indexing on a branch](https://www.palantir.com/docs/foundry/ontologies/indexing-on-branch)
- [Ontologies: Overview](https://www.palantir.com/docs/foundry/ontologies/ontologies-overview)
- [Ontologies: Branching the ontology: Ontology branches [Legacy]](https://www.palantir.com/docs/foundry/ontologies/ontology-branches-legacy)
- [Ontologies: Migrating between ontologies](https://www.palantir.com/docs/foundry/ontologies/ontology-migration)
- [Ontologies: Usage: Object Set Service limitations](https://www.palantir.com/docs/foundry/ontologies/oss-limitations)
- [Ontologies: Usage: Ontology query compute](https://www.palantir.com/docs/foundry/ontologies/query-compute-usage)
- [Ontologies: Branching the ontology: Review ontology proposals](https://www.palantir.com/docs/foundry/ontologies/review-ontology-proposals)
- [Ontologies: Shared ontologies](https://www.palantir.com/docs/foundry/ontologies/shared-ontologies)
- [Ontologies: Usage: Ontology volume](https://www.palantir.com/docs/foundry/ontologies/volume-usage)

### Object types, properties and link types

- [Object and link types: Allow users to edit objects and links](https://www.palantir.com/docs/foundry/object-link-types/allow-editing)
- [Object and link types: Properties: Base types](https://www.palantir.com/docs/foundry/object-link-types/base-types)
- [Object and link types: Properties: Add conditional formatting](https://www.palantir.com/docs/foundry/object-link-types/conditional-formatting)
- [Object and link types: Link types: Create a link type](https://www.palantir.com/docs/foundry/object-link-types/create-link-type)
- [Object and link types: Object types: Create an object type](https://www.palantir.com/docs/foundry/object-link-types/create-object-type)
- [Object and link types: Object types: Create Ontology objects from Gaia](https://www.palantir.com/docs/foundry/object-link-types/create-ontology-objects-from-gaia)
- [Object and link types: Shared properties: Create shared properties](https://www.palantir.com/docs/foundry/object-link-types/create-shared-property)
- [Object and link types: Structs: Create a struct type](https://www.palantir.com/docs/foundry/object-link-types/create-struct-type)
- [Object and link types: Value types: Create a value type](https://www.palantir.com/docs/foundry/object-link-types/create-value-type)
- [Object and link types: Properties: Derived properties](https://www.palantir.com/docs/foundry/object-link-types/derived-properties)
- [Object and link types: Link types: Edit link types](https://www.palantir.com/docs/foundry/object-link-types/edit-link-types)
- [Object and link types: Object types: Edit object types](https://www.palantir.com/docs/foundry/object-link-types/edit-object-type)
- [Object and link types: Properties: Edit-only properties](https://www.palantir.com/docs/foundry/object-link-types/edit-only-properties)
- [Object and link types: Properties: Edit object type properties](https://www.palantir.com/docs/foundry/object-link-types/edit-properties)
- [Object and link types: Shared properties: Edit shared properties](https://www.palantir.com/docs/foundry/object-link-types/edit-shared-property)
- [Object and link types: Structs: Edit struct types](https://www.palantir.com/docs/foundry/object-link-types/edit-struct-type)
- [Object and link types: Object types: Enable Gotham integration](https://www.palantir.com/docs/foundry/object-link-types/enable-gotham-integration)
- [Object and link types: Link types: Metadata reference](https://www.palantir.com/docs/foundry/object-link-types/link-type-metadata)
- [Object and link types: Link types: Overview](https://www.palantir.com/docs/foundry/object-link-types/link-types-overview)
- [Object and link types: Properties: Mandatory control properties](https://www.palantir.com/docs/foundry/object-link-types/mandatory-control-properties)
- [Object and link types: Add Ontology types to a Marketplace product](https://www.palantir.com/docs/foundry/object-link-types/marketplace-ontology-types)
- [Object and link types: Metadata: Render hints](https://www.palantir.com/docs/foundry/object-link-types/metadata-render-hints)
- [Object and link types: Metadata: Statuses](https://www.palantir.com/docs/foundry/object-link-types/metadata-statuses)
- [Object and link types: Metadata: Type classes](https://www.palantir.com/docs/foundry/object-link-types/metadata-typeclasses)
- [Object and link types: Object types: Metadata reference](https://www.palantir.com/docs/foundry/object-link-types/object-type-metadata)
- [Object and link types: Object types: Overview](https://www.palantir.com/docs/foundry/object-link-types/object-types-overview)
- [Object and link types: Properties: Overview](https://www.palantir.com/docs/foundry/object-link-types/properties-overview)
- [Object and link types: Properties: Metadata reference](https://www.palantir.com/docs/foundry/object-link-types/property-metadata)
- [Object and link types: Properties: Property reducers](https://www.palantir.com/docs/foundry/object-link-types/property-reducers)
- [Object and link types: Properties: Required properties](https://www.palantir.com/docs/foundry/object-link-types/required-properties)
- [Object and link types: Shared properties: Metadata reference](https://www.palantir.com/docs/foundry/object-link-types/shared-property-metadata)
- [Object and link types: Shared properties: Overview](https://www.palantir.com/docs/foundry/object-link-types/shared-property-overview)
- [Object and link types: Structs: Automapping struct types](https://www.palantir.com/docs/foundry/object-link-types/struct-automapping)
- [Object and link types: Structs: Designate struct main fields](https://www.palantir.com/docs/foundry/object-link-types/struct-main-fields)
- [Object and link types: Structs: Structs and shared properties](https://www.palantir.com/docs/foundry/object-link-types/struct-shared-properties)
- [Object and link types: Structs: Overview](https://www.palantir.com/docs/foundry/object-link-types/structs-overview)
- [Object and link types: Object type groups](https://www.palantir.com/docs/foundry/object-link-types/type-groups)
- [Object and link types: Types reference](https://www.palantir.com/docs/foundry/object-link-types/type-reference)
- [Object and link types: Shared properties: Use shared properties on object types](https://www.palantir.com/docs/foundry/object-link-types/use-shared-property)
- [Object and link types: Value types: Use value types](https://www.palantir.com/docs/foundry/object-link-types/use-value-type)
- [Object and link types: Properties: Add value formatting](https://www.palantir.com/docs/foundry/object-link-types/value-formatting)
- [Object and link types: Value types: Value type constraints](https://www.palantir.com/docs/foundry/object-link-types/value-type-constraints)
- [Object and link types: Value types: Overview](https://www.palantir.com/docs/foundry/object-link-types/value-types-overview)
- [Object and link types: Value types: Value type permissions](https://www.palantir.com/docs/foundry/object-link-types/value-types-permissions)
- [Object and link types: Value types: Value type versions](https://www.palantir.com/docs/foundry/object-link-types/value-types-versions)

### Interfaces

- [Interfaces: Create an interface](https://www.palantir.com/docs/foundry/interfaces/create-interface)
- [Interfaces: Edit an interface definition](https://www.palantir.com/docs/foundry/interfaces/edit-interface-definition)
- [Interfaces: Edit an interface implementation](https://www.palantir.com/docs/foundry/interfaces/edit-interface-implementation)
- [Interfaces: Extend an interface](https://www.palantir.com/docs/foundry/interfaces/extend-interface)
- [Interfaces: Implement an interface](https://www.palantir.com/docs/foundry/interfaces/implement-interface)
- [Interfaces: Interface action type constraints](https://www.palantir.com/docs/foundry/interfaces/interface-action-type-constraints)
- [Interfaces: Interface link types](https://www.palantir.com/docs/foundry/interfaces/interface-link-types-overview)
- [Interfaces: Metadata reference](https://www.palantir.com/docs/foundry/interfaces/interface-metadata)
- [Interfaces: Overview](https://www.palantir.com/docs/foundry/interfaces/interface-overview)

### Action types

- [Action types: Undo or revert Actions](https://www.palantir.com/docs/foundry/action-types/action-reverts)
- [Action types: Branching action types](https://www.palantir.com/docs/foundry/action-types/branching-action-types)
- [Action types: Consistency and isolation](https://www.palantir.com/docs/foundry/action-types/consistency-guarantees)
- [Action types: Parameters: Object dropdown security considerations](https://www.palantir.com/docs/foundry/action-types/dropdown-security)
- [Action types: Getting started](https://www.palantir.com/docs/foundry/action-types/getting-started)
- [Action types: Overview](https://www.palantir.com/docs/foundry/action-types/overview)
- [Action types: Parameters: Overview](https://www.palantir.com/docs/foundry/action-types/parameter-overview)
- [Action types: Permissions](https://www.palantir.com/docs/foundry/action-types/permissions)
- [Action types: Read and write authorizations](https://www.palantir.com/docs/foundry/action-types/read-write-authorizations)
- [Action types: Rules](https://www.palantir.com/docs/foundry/action-types/rules)
- [Action types: Scale and property limits](https://www.palantir.com/docs/foundry/action-types/scale-property-limits)
- [Action types: Side effects: Overview](https://www.palantir.com/docs/foundry/action-types/side-effects-overview)
- [Action types: Submission criteria](https://www.palantir.com/docs/foundry/action-types/submission-criteria)

### Ontology permissions

- [Object permissioning: Configuring restricted-view-backed object types](https://www.palantir.com/docs/foundry/object-permissioning/configuring-rv-access-controls)
- [Object permissioning: Managing object security](https://www.palantir.com/docs/foundry/object-permissioning/managing-object-security)
- [Object permissioning: Multi-datasource object types (MDOs)](https://www.palantir.com/docs/foundry/object-permissioning/multi-datasource-objects)
- [Object permissioning: Object security policies](https://www.palantir.com/docs/foundry/object-permissioning/object-security-policies)
- [Object permissioning: Ontology permissions](https://www.palantir.com/docs/foundry/object-permissioning/ontology-permissions)
- [Object permissioning: Legacy ontology permissions](https://www.palantir.com/docs/foundry/object-permissioning/ontology-permissions-legacy)
- [Object permissioning: Overview](https://www.palantir.com/docs/foundry/object-permissioning/overview)

### Palantir Blog and Community

- [Palantir Blog: Ontology-Oriented Software Development](https://blog.palantir.com/ontology-oriented-software-development-68d7353fdb12)
- [Palantir Blog: Ontology: Finding meaning in data](https://blog.palantir.com/ontology-finding-meaning-in-data-palantir-rfx-blog-series-1-399bd1a5971b)
- [Palantir Blog: The Ontology: Operating at Optimum Complexity](https://blog.palantir.com/the-ontology-operating-at-optimum-complexity-as-simply-as-possible-39f4a9724fdf)
- [Palantir Learn: Deep Dive: Creating Your First Ontology](https://learn.palantir.com/deep-dive-creating-your-first-ontology)
- [Ontology and Pipeline Design Principles](https://community.palantir.com/t/ontology-and-pipeline-design-principles/5481)
- [AMA with the Ontology Manager team](https://community.palantir.com/t/ama-learn-from-the-ontology-manager-team-about-the-applications-history-and-help-us-shape-its-future/5100)
- [Requiring Proposals For All Ontology Changes](https://community.palantir.com/t/requiring-proposals-for-all-ontology-changes/950)
- [Infrastructure-as-Code for ontology management](https://community.palantir.com/t/implementing-infrastructure-as-code-iac-for-ontology-management-in-palantir-foundry/1016)
- [My ontology indexing costs are high. What can I do to decrease them?](https://community.palantir.com/t/my-ontology-indexing-costs-are-high-what-can-i-do-to-decrease-them/7178)
