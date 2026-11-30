# Projects Coding Style

> A place for everything, and everything in its place.

_Last checked against Foundry and its documentation on 2026-11-30._

This document gathers the rules, guidelines and conventions that Foundry builders and Forward Deployed Engineers follow when organizing **projects, folders and resources** in Foundry (the Compass file system). It merges two sources:

- **Official**: best practices published in the [Palantir Foundry documentation](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure). Each official rule links to its source.
- **House**: rules that are not in the documentation but that we enforce. Each house rule gives its reason.

It applies to:

- project boundaries and pipeline stages,
- folder structure inside a project,
- naming (projects, folders, datasets, repositories, other resources),
- references between projects,
- access and roles,
- documentation and metadata.

> [!IMPORTANT]
> The coding style is a convention, not a substitute for a working pipeline. A project that follows every rule and delivers wrong data is still a bad project.

It is easier and quicker to follow this style when a project is created than to reorganize it once other projects depend on it. Moving resources later breaks paths and may require cross-project permissions.

When you face a choice that this document does not cover, pick the option that makes the project **easier to find, understand and secure for the next builder**.

---

## Rule Codes

Severity levels, rule sources, exceptions and implicit rules are shared by every guide: see [How to Read the Guides](README.md#how-to-read-the-guides).

Project rules use the `P-` prefix followed by a category letter and a number:

```
P-<Category><Number>        e.g. P-S2, P-N1, P-A1
```

| Prefix | Category |
|---|---|
| `P-S` | Structure and stages |
| `P-F` | Folders |
| `P-N` | Naming |
| `P-R` | References |
| `P-A` | Access |
| `P-D` | Documentation and metadata |

---

## S — Structure and Stages

> [!NOTE]
> **Vocabulary.** Foundry resources live at `space/project/folder/resource`. A **space** holds projects. A **Portfolio** groups projects of one space. A **project** is the security boundary and the unit of work. A **resource** is anything inside a project: dataset, repository, Workshop module, Notepad, lineage graph, and so on.

### P-S1 — One Purpose per Project

🔴 **Major** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

A project has **one well-defined purpose** and a **clear set of outputs** used by downstream projects. The documentation compares a good project to a good microservice: "well defined purpose, clear output datasets/API used by downstream dependencies".

If you cannot describe what the project produces in one sentence without "and", split it.

```
✅ SAP Datasource              (lands and cleans SAP tables)
✅ Order Review Workflow       (the order review application and its data)

❌ Supply Chain                (raw data, models, three apps and someone's tests)
```

### P-S2 — Separate Pipeline Stages

🔴 **Major** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

A pipeline is split into projects that follow the official stages. Each stage lives in its **own** project.

| Stage | Purpose |
|---|---|
| Data Connection | Sources, syncs and agents. |
| Datasource project | Lands data "in as 'raw' a format as possible" and cleans it. One per source system. |
| Transform project | Joins and transforms clean data into reusable outputs. |
| Ontology project | Produces the datasets that back object types. "The Ontology layer serves as an API for operational objects." |
| Workflow project | Also called a use case project. Holds the applications, analyses and models for one use case. |

Why: each stage has different users and permissions, and a clear boundary between stages tells downstream builders which data they can rely on (see [P-R2](#p-r2--reference-only-outputs)).

### P-S3 — One Datasource Project per Source System

🟡 **Minor** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

"Each source system should land data into a matching project inside the platform." The clean outputs of a Datasource project map **1:1** with the source tables: "each row in the dataset should have a direct matching row in the source system."

Why: it "provides a single location to specify Access Controls to a data source."

### P-S4 — One Repository per Project

🟡 **Minor** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

"Projects should be 1:1 with Code Repositories." A transform repository writes its outputs into the project that contains it.

When a project needs several repositories, it probably does more than one thing ([P-S1](#p-s1--one-purpose-per-project)).

### P-S5 — One Space

🔵 **Info** · [Official](https://www.palantir.com/docs/foundry/security/orgs-and-spaces)

"Most organizations will only need a single space, inside which all projects will be created." Separate projects with roles and markings, not with spaces.

Create a dedicated space only for collaboration with **another organization**.

### P-S6 — Portfolios by Domain

🟡 **Minor** · House, supported by [Official](https://www.palantir.com/docs/foundry/security/portfolios)

Every shared project belongs to a **Portfolio**, and Portfolios group projects by **business domain**, not by stage or by team.

A project can only belong to one Portfolio, and a Datasource project often serves several domains. As the only exception, Datasource projects shared by several domains go in a `Data Sources` Portfolio.

```
✅ Supply Chain/
     Supply Chain Transform
     Supply Chain Ontology
     Order Review Workflow
   Data Sources/
     SAP Datasource              (used by several domains)

❌ Ontology Projects/            (grouped by stage)
❌ Data Engineering Team/        (grouped by team)
```

Why: the project name already gives the stage ([P-N1](#p-n1--project-names)), and domains change less often than teams.

---

## F — Folders

### P-F1 — Standard Folder Layout

🟡 **Minor** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

Every project uses the folder layout of its stage. Do not invent other top-level folders. Optional folders are created only when they are needed.

**Datasource project**

```
/raw                 datasets from a Data Connection sync
/processed           (optional) tabular data extracted from non-tabular files
/clean               1:1 with /raw, with cleaning steps applied
/analysis            resources that test or document the cleanup and show the shape of the data
/scratchpad          temporary resources (see P-F2)
/documentation       lineage graphs and documentation beyond the README
```

**Transform project**

```
/data/transformed    (optional) intermediate steps
/data/output         the outputs, the only datasets downstream Ontology projects rely on
/analysis
/scratchpad
/documentation
```

**Ontology project**

```
/data/transformed    (optional) intermediate steps
/data/ontology       the outputs, the only datasets downstream workflow projects rely on
/analysis
/scratchpad
/documentation
```

**Workflow project**

```
<Primary Application>     the main application, at the project root (see P-F3)
/data/transformed         (optional) intermediate steps
/data/analysis            (optional) outputs of analysis workflows
/data/model_output        (optional) outputs of models
/data/user_data           (optional) user-specific "slices" of data, one folder per user
/analysis                 resources and reports that drive decisions
/models                   models
/models/templates         shared Code Workbook templates
/applications             secondary applications
/applications/develop     applications and features in development
/scratchpad
/documentation
```

> [!TIP]
> Project templates cannot create folders yet ([Project templates](https://www.palantir.com/docs/foundry/platform-security-management/manage-project-templates)). Create the folders by hand right after creating the project, before anything else.

### P-F2 — Scratchpad Is Temporary

🟡 **Minor** · House, supported by [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

`/scratchpad` is for "any temporary resources created in the process of building or testing". Nothing outside the project depends on it, and nothing inside the project's outputs is built from it.

- A resource that becomes useful moves to the right folder and is renamed ([P-N2](#p-n2--dataset-and-repository-names)).
- Empty `/scratchpad` before a release. Anything still there is deleted.

Why: a scratchpad that is never cleaned becomes a second, undocumented project.

### P-F3 — Primary Application at the Root

🔵 **Info** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

In a Workflow project, "a primary application should be stored at the project root for prominent access." The root contains only the primary application, the project's lineage graphs ([P-D3](#p-d3--lineage-graph-at-the-root)) and the standard folders.

### P-F4 — No Work in Your Files

🔴 **Major** · [Official](https://www.palantir.com/docs/foundry/security/projects-and-roles)

Resources that other people use live in a **project**, never in *Your files*. "To enforce projects as a security boundary, we recommend moving resources into projects that have been permissioned for your use case rather than sharing directly from Your files."

Also, "you cannot add references to files that live in Your files", so nothing can be built on top of them.

### P-F5 — Maximum 3 Folder Levels

🔵 **Info** · House

Below the standard folders, do not nest more than **3 levels** of sub-folders. Deep trees hide resources and make paths in code long and fragile. If you need more levels, the project probably does more than one thing ([P-S1](#p-s1--one-purpose-per-project)).

```
✅ /clean/orders/order_lines
❌ /clean/sap/orders/2026/europe/france/order_lines
```

---

## N — Naming

> [!NOTE]
> **Why two casing styles?**
> Datasets and columns are referenced **from code** (transform paths, SQL, Python), so they use `snake_case`. Projects, Code Repositories and user-facing resources (applications, Notepads, lineage graphs) are read by people, so they follow the Workshop names rule ([W-N1](workshop.md#w-n1--language-and-casing)): English, Title Case, spaces.
>
> The documentation says to "follow convention" and to "choose descriptive names", and gives `snake_case` as the convention for datasets and columns ([Development best practices](https://www.palantir.com/docs/foundry/building-pipelines/development-best-practices)). It leaves most other choices to each organization: the rules below make them.

### P-N1 — Project Names

🔴 **Major** · House

A project is named `<Subject> <Stage>`, in Title Case ([W-N1](workshop.md#w-n1--language-and-casing)).

- `<Subject>` is the **source system** for a Datasource project, the **domain** for a Transform or Ontology project, and the **use case** for a Workflow project.
- `<Stage>` is one of `Datasource`, `Transform`, `Ontology` or `Workflow` ([P-S2](#p-s2--separate-pipeline-stages)).

```
✅ SAP Datasource
✅ Salesforce Datasource
✅ Supply Chain Transform
✅ Supply Chain Ontology
✅ Order Review Workflow

❌ SAP                         (missing stage)
❌ supply_chain_ontology       (not Title Case)
❌ My Project                  (not a subject)
❌ Supply Chain V2             (version in the name, see P-N4)
```

Why: like widget names in Workshop ([W-N7](workshop.md#w-n7--widget-and-section-names)), the stage at the end tells the reader what kind of project it is before opening it, and sorting by name groups the stages of one domain.

### P-N2 — Dataset and Repository Names

🟡 **Minor** · House, supported by [Official](https://www.palantir.com/docs/foundry/building-pipelines/development-best-practices)

**Datasets** are named in **English**, in lowercase **`snake_case`**, after what they contain, in the **plural**. **Code Repositories** are named in **English**, in **Title Case** with spaces ([W-N1](workshop.md#w-n1--language-and-casing)).

- A dataset in `/raw` keeps the **source table name**, converted to `snake_case`.
- A dataset in `/clean` has the **same name** as its `/raw` dataset. The folder shows the stage, not the name.
- A Code Repository has the **same name** as its project.
- The folder already gives the stage, so do not repeat it (`clean_orders`, `orders_raw`).

```
✅ /raw/order_lines
✅ /clean/order_lines
✅ /data/output/late_shipments
✅ Supply Chain Transform            (repository)

❌ /clean/clean_order_lines          (stage repeated)
❌ /data/output/Dataset (1)          (default name)
❌ /data/output/LateShipments        (dataset not in snake_case)
❌ supply_chain_transform            (repository not in Title Case)
❌ SupplyChainTransform              (repository without spaces)
❌ /data/output/test_final_v3        (not descriptive)
```

### P-N3 — Column Names

🟡 **Minor** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure), convention is House

The cleaning step of a Datasource project includes "imposing a consistent column naming scheme." Our scheme: English, lowercase `snake_case`, with no abbreviation that the readers would not know ([W-N2](workshop.md#w-n2--descriptive-names)).

- Booleans start with `is_`, `has_` or `can_` ([W-N5](workshop.md#w-n5--boolean-names)).
- Dates end with `_date`, timestamps with `_timestamp`.
- Identifiers end with `_id`.

```
✅ order_id, due_date, created_timestamp, is_late

❌ OrderID, DT_CREA, late, Flag1
```

### P-N4 — No Versions or Status in Names

🟡 **Minor** · House

Names do not contain versions, dates, owners or status (`v2`, `final`, `old`, `new`, `copy`, `test`, `2026`, `john`). Foundry already keeps the history of resources, branches and builds. Default names created by Foundry (`Copy of ...`, `Untitled`, `Dataset (1)`) are forbidden outside `/scratchpad`.

When a resource replaces another one, delete or trash the old one ([P-D6](#p-d6--remove-dead-resources)) instead of keeping both.

### P-N5 — Portfolio Names

🟡 **Minor** · House

A Portfolio is named after its **domain**, in Title Case ([W-N1](workshop.md#w-n1--language-and-casing)), without the word "Portfolio".

Foundry can change the display name of a project when it is added to a Portfolio. **Do not use this option**: a project keeps its name ([P-N1](#p-n1--project-names)).

```
✅ Supply Chain
✅ Data Sources

❌ Supply Chain Portfolio      (redundant word)
❌ supply_chain                (not Title Case)
❌ Misc                        (not a domain)
```

Why: a project with two names is harder to find and to cite.

---

## R — References

### P-R1 — Use References, Not Copies

🔴 **Major** · [Official](https://www.palantir.com/docs/foundry/security/projects-and-roles)

"To reuse or build off of work in other projects you must use References." Never copy or export a dataset from another project to rebuild it in yours.

Why: a reference keeps one source of truth, and "once imported, your colleagues will not need access to the upstream project to see datasets derived in your project, as long as they satisfy any organizations and markings on the dataset."

### P-R2 — Reference Only Outputs

🔴 **Major** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

A project only references the **outputs** of the stage just before it:

| Downstream project | References |
|---|---|
| Transform project | `/clean` of Datasource projects |
| Ontology project | `/data/output` of Transform projects |
| Workflow project | `/data/ontology` of Ontology projects |

Never reference `/raw`, `/processed`, `/data/transformed`, `/analysis` or `/scratchpad` of another project. "Avoid referencing data from earlier (or later) in the pipeline as this can fragment the source of truth."

### P-R3 — Workflows Use the Ontology

🟡 **Minor** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

"In general, workflow projects should reference data from the Ontology projects." When the Ontology does not have the data a workflow needs, "the Ontology should be enriched and expanded" instead of referencing a Transform or Datasource project directly.

---

## A — Access

### P-A1 — Roles at Project Level, to Groups

🔴 **Major** · [Official](https://www.palantir.com/docs/foundry/security/projects-and-roles)

Grant roles **on the project**, **to groups**, never to individual users.

- "We recommend that roles be granted only at the project level to provide uniform capabilities on all resources within the project's scope."
- Managing roles through groups avoids "the clutter of individual role grants."
- Each project has its own groups, named `<Project Name> <Role>` (`SAP Datasource Editor`). Our convention follows the "project name + role" example of the [Project templates](https://www.palantir.com/docs/foundry/platform-security-management/manage-project-templates) documentation.

### P-A2 — No Role Grants on Folders and Files

🟡 **Minor** · [Official](https://www.palantir.com/docs/foundry/security/projects-and-roles)

"We recommend keeping role grants on folders and files disabled." A project Owner can turn them off in the project settings.

When part of a project needs different access, it is a separate project ([P-S1](#p-s1--one-purpose-per-project)). As the documentation puts it, "projects should be designed such that users collaborating within each project have approximately uniform access to the content."

### P-A3 — Markings for Sensitive Data

🔴 **Major** · [Official](https://www.palantir.com/docs/foundry/security/projects-and-roles)

Roles do not follow data into downstream projects. Markings do: "Mandatory controls (markings, Classification-based Access Controls, and organizations) remain in force across projects and through derivation."

Apply a marking to sensitive data **in its Datasource project**, as early as possible. The [pipeline documentation](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure) notes that keeping unnecessary data out of shared outputs is safer than correcting access later.

### P-A4 — Only Developers Build Their Stage

🟡 **Minor** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

"Only members of the datasource developers group for the specific datasource should have permissions to build datasets within the project." The same applies to every stage: the Editor group of a project is its developers. Everyone else is a Viewer.

### P-A5 — Create Projects from Templates

🔵 **Info** · [Official](https://www.palantir.com/docs/foundry/platform-security-management/manage-project-templates)

"Project templates standardize the creation and configuration of Projects within a space." Use one template per stage, with viewer, editor and owner groups, where "the owner group having manage permissions on the viewer and editor groups."

### P-A6 — Portfolios Are Not Access Control

🔴 **Major** · [Official](https://www.palantir.com/docs/foundry/security/portfolios)

Never rely on a Portfolio to grant or restrict access. "Any user with access to a Space can view its Portfolios, but users still separately need permissions to view the Projects inside a Portfolio."

- Grant roles on the projects ([P-A1](#p-a1--roles-at-project-level-to-groups)).
- Do not put sensitive information in a Portfolio's name, description or documentation, since it is visible beyond the members of its projects.

---

## D — Documentation and Metadata

### P-D1 — Project Description

🟡 **Minor** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

"Add a short description to the project - available directly below the project title." It is shown in the list of all projects. The description says, in one sentence, what the project produces ([P-S1](#p-s1--one-purpose-per-project)).

### P-D2 — Project Documentation

🟡 **Minor** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

"Each project should be documented thoroughly throughout the development process."

- Write the top-level documentation with the **Add Documentation** button of the project's root folder.
- Put further documentation in Markdown files or Notepads in `/documentation`, and link to them from the top-level documentation.

The top-level documentation answers at least: what the project produces, who owns it, which projects it references, and which outputs downstream projects may use ([P-R2](#p-r2--reference-only-outputs)).

### P-D3 — Lineage Graph at the Root

🔵 **Info** · House, supported by [Official](https://www.palantir.com/docs/foundry/workflow-lineage/overview)

Save a lineage graph at the root of each project. Use the tool that can show what the project produces:

| Project | Graph | Shows |
|---|---|---|
| Ontology, Workflow | **Workflow Lineage** | Object types, actions, functions, models, applications |
| Datasource, Transform | **Data Lineage** | Datasets and transforms |

Why: the [project structure documentation](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure) asks for Data Lineage graphs in every project. We replace them with Workflow Lineage where the project is built on the Ontology. Workflow Lineage is for the "management of workflows built on top of the Ontology", and its documentation does not list datasets or transforms among the resources it shows.

Name graphs after what they show, in Title Case (`Order Review Process`, `Order Lines Pipeline`).

### P-D4 — Document the Code

🟡 **Minor** · [Official](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)

"Add a README.md file to the Code Repository for your project and ensure that each transform file has a description and additional inline code comments." Code style itself follows the standard guides listed in the [README](README.md#code).

### P-D5 — Tags for Discovery

🔵 **Info** · [Official](https://www.palantir.com/docs/foundry/compass/tags)

Tag the outputs of Datasource and Ontology projects so they can be found in the Data Catalog (for example by source system, refresh schedule or department).

> [!WARNING]
> "Tags are a helpful construct, but they do not add or imply security." Never use a tag to mark data as sensitive. Use a marking ([P-A3](#p-a3--markings-for-sensitive-data)).

### P-D6 — Remove Dead Resources

🟡 **Minor** · House

A resource that nothing uses and that nobody needs is deleted. Do not keep `old`, `backup` or `deprecated` folders. Deleted resources stay in the project's **Trash**, where they can still be recovered.

Before deleting a dataset, check its downstream dependencies in Data Lineage.

Why: dead resources make a project harder to read and keep being built, which costs compute.

### P-D7 — Document and Curate Portfolios

🔵 **Info** · House, supported by [Official](https://www.palantir.com/docs/foundry/security/portfolios)

Each Portfolio has:

- a **description** that states its domain in one sentence,
- **Markdown documentation** that lists its projects, what each one is for and who to contact,
- at least one named **Curator**, who keeps its projects and documentation up to date.

In each project, pin the main outputs and applications: "Resources that have been pinned in a project appear in the catalog for a portfolio."

Why: a Portfolio is the entry point to a domain. Without an owner, it goes out of date.

---

## Rule Index

| Code | Rule | Severity | Source |
|---|---|---|---|
| P-S1 | One Purpose per Project | 🔴 Major | Official |
| P-S2 | Separate Pipeline Stages | 🔴 Major | Official |
| P-S3 | One Datasource Project per Source System | 🟡 Minor | Official |
| P-S4 | One Repository per Project | 🟡 Minor | Official |
| P-S5 | One Space | 🔵 Info | Official |
| P-S6 | Portfolios by Domain | 🟡 Minor | House |
| P-F1 | Standard Folder Layout | 🟡 Minor | Official |
| P-F2 | Scratchpad Is Temporary | 🟡 Minor | House |
| P-F3 | Primary Application at the Root | 🔵 Info | Official |
| P-F4 | No Work in Your Files | 🔴 Major | Official |
| P-F5 | Maximum 3 Folder Levels | 🔵 Info | House |
| P-N1 | Project Names | 🔴 Major | House |
| P-N2 | Dataset and Repository Names | 🟡 Minor | House |
| P-N3 | Column Names | 🟡 Minor | Official |
| P-N4 | No Versions or Status in Names | 🟡 Minor | House |
| P-N5 | Portfolio Names | 🟡 Minor | House |
| P-R1 | Use References, Not Copies | 🔴 Major | Official |
| P-R2 | Reference Only Outputs | 🔴 Major | Official |
| P-R3 | Workflows Use the Ontology | 🟡 Minor | Official |
| P-A1 | Roles at Project Level, to Groups | 🔴 Major | Official |
| P-A2 | No Role Grants on Folders and Files | 🟡 Minor | Official |
| P-A3 | Markings for Sensitive Data | 🔴 Major | Official |
| P-A4 | Only Developers Build Their Stage | 🟡 Minor | Official |
| P-A5 | Create Projects from Templates | 🔵 Info | Official |
| P-A6 | Portfolios Are Not Access Control | 🔴 Major | Official |
| P-D1 | Project Description | 🟡 Minor | Official |
| P-D2 | Project Documentation | 🟡 Minor | Official |
| P-D3 | Lineage Graph at the Root | 🔵 Info | House |
| P-D4 | Document the Code | 🟡 Minor | Official |
| P-D5 | Tags for Discovery | 🔵 Info | Official |
| P-D6 | Remove Dead Resources | 🟡 Minor | House |
| P-D7 | Document and Curate Portfolios | 🔵 Info | House |

## Sources

- [Building pipelines: Recommended project and team structure](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)
- [Building pipelines: Development best practices](https://www.palantir.com/docs/foundry/building-pipelines/development-best-practices)
- [Workflow Lineage: Overview](https://www.palantir.com/docs/foundry/workflow-lineage/overview)
- [Security: Projects and roles](https://www.palantir.com/docs/foundry/security/projects-and-roles)
- [Security: Portfolios](https://www.palantir.com/docs/foundry/security/portfolios)
- [Security: Organizations and spaces](https://www.palantir.com/docs/foundry/security/orgs-and-spaces)
- [Platform security: Manage project templates](https://www.palantir.com/docs/foundry/platform-security-management/manage-project-templates)
- [Getting started: Projects and resources](https://www.palantir.com/docs/foundry/getting-started/projects-and-resources)
- [Compass: Overview](https://www.palantir.com/docs/foundry/compass/overview)
- [Compass: Move and share resources](https://www.palantir.com/docs/foundry/compass/move-and-share-resources)
- [Compass: Tags](https://www.palantir.com/docs/foundry/compass/tags)
- Structure inspired by the Epitech C Coding Style.
