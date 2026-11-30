# Pipeline Builder Coding Style

> [!WARNING]
> **Draft.** This guide has no rules yet.

_Sources collected on 2026-11-30._

This document will gather the rules, guidelines and conventions that Foundry builders and Forward Deployed Engineers follow for Pipeline Builder pipelines. It will merge two sources:

- **Official**: best practices published in the [Palantir Foundry documentation](https://www.palantir.com/docs/foundry/). Each official rule links to its source.
- **House**: rules that are not in the documentation but that we enforce. Each house rule gives its reason.

It will apply to:

- naming (pipelines, nodes, outputs, parameters, schedules),
- graph organization (folders, colors, text nodes),
- transforms and custom functions,
- inputs and outputs,
- data expectations and unit tests,
- schedules and build settings,
- performance and cost.

---

## Rule Codes

Severity levels, rule sources, exceptions and implicit rules are shared by every guide: see [How to Read the Guides](README.md#how-to-read-the-guides).

Pipeline Builder rules use the `PB-` prefix followed by a category letter and a number:

```
PB-<Category><Number>
```

| Prefix | Category |
|---|---|
| `PB-N` | Naming |
| `PB-O` | Organization |
| `PB-T` | Transforms |
| `PB-D` | Datasets and outputs |
| `PB-Q` | Data quality and tests |
| `PB-S` | Schedules and builds |
| `PB-P` | Performance |

---

## N — Naming

_No rules yet._

---

## O — Organization

_No rules yet._

---

## T — Transforms

_No rules yet._

---

## D — Datasets and outputs

_No rules yet._

---

## Q — Data quality and tests

_No rules yet._

---

## S — Schedules and builds

_No rules yet._

---

## P — Performance

_No rules yet._

---

## Rule Index

| Code | Rule | Severity | Source |
|---|---|---|---|

## Sources

### Pipeline Builder

- [Pipeline Builder: Branches: Approve a change](https://www.palantir.com/docs/foundry/pipeline-builder/branches-approve-a-change)
- [Pipeline Builder: Branches: Create a branch](https://www.palantir.com/docs/foundry/pipeline-builder/branches-create-a-branch)
- [Pipeline Builder: Branches: Fallback branches](https://www.palantir.com/docs/foundry/pipeline-builder/branches-fallback-branches)
- [Pipeline Builder: Branches: Overview](https://www.palantir.com/docs/foundry/pipeline-builder/branches-overview)
- [Pipeline Builder: Branches: Propose a change](https://www.palantir.com/docs/foundry/pipeline-builder/branches-propose-a-change)
- [Pipeline Builder: Branches: Branch protection](https://www.palantir.com/docs/foundry/pipeline-builder/branches-protected-branches)
- [Pipeline Builder: Pipeline outputs: Breaking changes](https://www.palantir.com/docs/foundry/pipeline-builder/breaking-changes)
- [Pipeline Builder: Pipeline management: Bulk migrate pipelines](https://www.palantir.com/docs/foundry/pipeline-builder/bulk-migrate-pipelines)
- [Pipeline Builder: Pipeline management: Compute profile permissions](https://www.palantir.com/docs/foundry/pipeline-builder/compute-profile-permissions)
- [Pipeline Builder: Core concepts](https://www.palantir.com/docs/foundry/pipeline-builder/core-concepts)
- [Pipeline Builder: Data expectations: Configure data health checks](https://www.palantir.com/docs/foundry/pipeline-builder/dataexpectations-configure-health-check)
- [Pipeline Builder: Data expectations: Overview](https://www.palantir.com/docs/foundry/pipeline-builder/dataexpectations-overview)
- [Pipeline Builder: Data expectations: Configure unit tests](https://www.palantir.com/docs/foundry/pipeline-builder/dataexpectations-unit-tests)
- [Pipeline Builder: Input datasets: Add datasets](https://www.palantir.com/docs/foundry/pipeline-builder/datasets-add)
- [Pipeline Builder: Input datasets: Computation modes for batch](https://www.palantir.com/docs/foundry/pipeline-builder/datasets-computation-modes-for-batch)
- [Pipeline Builder: Input datasets: Add generated data](https://www.palantir.com/docs/foundry/pipeline-builder/datasets-generated)
- [Pipeline Builder: Input datasets: Overview](https://www.palantir.com/docs/foundry/pipeline-builder/datasets-overview)
- [Pipeline Builder: Input datasets: Configure sources and dataset syncs](https://www.palantir.com/docs/foundry/pipeline-builder/datasets-sources)
- [Pipeline Builder: Transforms: Evaluation suite](https://www.palantir.com/docs/foundry/pipeline-builder/evaluation-suite)
- [Pipeline Builder: Pipeline management: Export pipeline code](https://www.palantir.com/docs/foundry/pipeline-builder/export-pipeline)
- [Pipeline Builder: Functions Index](https://www.palantir.com/docs/foundry/pipeline-builder/functions-index)
- [Pipeline Builder: Pipeline management: Build settings](https://www.palantir.com/docs/foundry/pipeline-builder/management-build-settings)
- [Pipeline Builder: Pipeline management: Charts](https://www.palantir.com/docs/foundry/pipeline-builder/management-charts)
- [Pipeline Builder: Pipeline management: Checkpoints](https://www.palantir.com/docs/foundry/pipeline-builder/management-checkpoints)
- [Pipeline Builder: Pipeline management: Color groups](https://www.palantir.com/docs/foundry/pipeline-builder/management-color-groups)
- [Pipeline Builder: Pipeline management: Create custom functions](https://www.palantir.com/docs/foundry/pipeline-builder/management-create-custom-functions)
- [Pipeline Builder: Pipeline management: Folders in Pipeline Builder](https://www.palantir.com/docs/foundry/pipeline-builder/management-file-tree)
- [Pipeline Builder: Pipeline management: Find and replace](https://www.palantir.com/docs/foundry/pipeline-builder/management-find-and-replace)
- [Pipeline Builder: Pipeline management: Add an input sampling strategy](https://www.palantir.com/docs/foundry/pipeline-builder/management-input-sampling)
- [Pipeline Builder: Pipeline management: Job groups](https://www.palantir.com/docs/foundry/pipeline-builder/management-job-groups)
- [Pipeline Builder: Pipeline management: Overview](https://www.palantir.com/docs/foundry/pipeline-builder/management-overview)
- [Pipeline Builder: Pipeline management: Pipeline parameters](https://www.palantir.com/docs/foundry/pipeline-builder/management-parameter-overview)
- [Pipeline Builder: Pipeline management: Show and hide nodes](https://www.palantir.com/docs/foundry/pipeline-builder/management-show-hide-nodes)
- [Pipeline Builder: Pipeline management: Text nodes](https://www.palantir.com/docs/foundry/pipeline-builder/management-text-nodes)
- [Pipeline Builder: Add pipeline to a Marketplace product](https://www.palantir.com/docs/foundry/pipeline-builder/marketplace-pipeline-builder)
- [Pipeline Builder: Navigation](https://www.palantir.com/docs/foundry/pipeline-builder/navigation)
- [Pipeline Builder: Transforms: Null handling](https://www.palantir.com/docs/foundry/pipeline-builder/null-handling)
- [Pipeline Builder: Pipeline outputs: Add a dataset output](https://www.palantir.com/docs/foundry/pipeline-builder/outputs-add-dataset-output)
- [Pipeline Builder: Pipeline outputs: Add a geotemporal series sync output](https://www.palantir.com/docs/foundry/pipeline-builder/outputs-add-geotemporal-series-output)
- [Pipeline Builder: Pipeline outputs: Add a media set output](https://www.palantir.com/docs/foundry/pipeline-builder/outputs-add-media-set-output)
- [Pipeline Builder: Pipeline outputs: Add an Ontology output](https://www.palantir.com/docs/foundry/pipeline-builder/outputs-add-ontology-output)
- [Pipeline Builder: Pipeline outputs: Add a virtual table output](https://www.palantir.com/docs/foundry/pipeline-builder/outputs-add-virtual-table-output)
- [Pipeline Builder: Pipeline outputs: Deliver pipeline](https://www.palantir.com/docs/foundry/pipeline-builder/outputs-deliver-pipeline)
- [Pipeline Builder: Pipeline outputs: Overview](https://www.palantir.com/docs/foundry/pipeline-builder/outputs-overview)
- [Pipeline Builder: Pipeline outputs: Preview pipeline](https://www.palantir.com/docs/foundry/pipeline-builder/outputs-preview-pipeline)
- [Pipeline Builder: Pipeline outputs: Remove markings on outputs and organizations](https://www.palantir.com/docs/foundry/pipeline-builder/outputs-remove-markings-and-organizations)
- [Pipeline Builder: Overview](https://www.palantir.com/docs/foundry/pipeline-builder/overview)
- [Pipeline Builder: AIP features](https://www.palantir.com/docs/foundry/pipeline-builder/pipeline-builder-aip)
- [Pipeline Builder: Transforms: Use LLM node](https://www.palantir.com/docs/foundry/pipeline-builder/pipeline-builder-llm)
- [Pipeline Builder: Schedules: Create a schedule](https://www.palantir.com/docs/foundry/pipeline-builder/schedules-create-schedule)
- [Pipeline Builder: Schedules: Overview](https://www.palantir.com/docs/foundry/pipeline-builder/schedules-overview)
- [Pipeline Builder: Schedules: Create a schedule with AIP](https://www.palantir.com/docs/foundry/pipeline-builder/schedules-scheduler-aip)
- [Pipeline Builder: Pipeline management: Subgraphs](https://www.palantir.com/docs/foundry/pipeline-builder/subgraphs)
- [Pipeline Builder: Tips and tricks](https://www.palantir.com/docs/foundry/pipeline-builder/tips-and-tricks)
- [Pipeline Builder: Transforms: Create geospatial transforms](https://www.palantir.com/docs/foundry/pipeline-builder/transforms-geospatial)
- [Pipeline Builder: Transforms: Join data](https://www.palantir.com/docs/foundry/pipeline-builder/transforms-join-data)
- [Pipeline Builder: Transforms: Overview](https://www.palantir.com/docs/foundry/pipeline-builder/transforms-overview)
- [Pipeline Builder: Transforms: Pattern mining](https://www.palantir.com/docs/foundry/pipeline-builder/transforms-pattern-mining)
- [Pipeline Builder: Transforms: Split transform](https://www.palantir.com/docs/foundry/pipeline-builder/transforms-split)
- [Pipeline Builder: Transforms: Joins in streaming pipelines](https://www.palantir.com/docs/foundry/pipeline-builder/transforms-streaming-joins)
- [Pipeline Builder: Transforms: Trained model node](https://www.palantir.com/docs/foundry/pipeline-builder/transforms-trained-model)
- [Pipeline Builder: Transforms: Transform data](https://www.palantir.com/docs/foundry/pipeline-builder/transforms-transform-data)
- [Pipeline Builder: Transforms: Transform media](https://www.palantir.com/docs/foundry/pipeline-builder/transforms-transform-media)
- [Pipeline Builder: Transforms: Union data](https://www.palantir.com/docs/foundry/pipeline-builder/transforms-union-data)
- [Pipeline Builder: Transforms: Create unique IDs](https://www.palantir.com/docs/foundry/pipeline-builder/unique-id-creation)

### Building pipelines

- [Building pipelines: Best practices: Branching and release process](https://www.palantir.com/docs/foundry/building-pipelines/branching-release-process)
- [Building pipelines: Best practices: Building a production pipeline](https://www.palantir.com/docs/foundry/building-pipelines/building-production-pipeline)
- [Building pipelines: Scheduling: Common scheduling configurations](https://www.palantir.com/docs/foundry/building-pipelines/common-schedules)
- [Building pipelines: Getting started: Create a dataset batch pipeline with Pipeline Builder](https://www.palantir.com/docs/foundry/building-pipelines/create-batch-pipeline-pb)
- [Building pipelines: Getting started: Create a media set batch pipeline with Pipeline Builder](https://www.palantir.com/docs/foundry/building-pipelines/create-batch-pipeline-pb-media-set)
- [Building pipelines: Getting started: External pipelines with Pipeline Builder](https://www.palantir.com/docs/foundry/building-pipelines/create-external-pipeline-pb)
- [Building pipelines: Getting started: Faster pipelines with Pipeline Builder](https://www.palantir.com/docs/foundry/building-pipelines/create-faster-pipeline-pb)
- [Building pipelines: Getting started: Create an incremental pipeline with Pipeline Builder](https://www.palantir.com/docs/foundry/building-pipelines/create-incremental-pipeline-pb)
- [Building pipelines: Incremental pipelines: Creating incremental syncs](https://www.palantir.com/docs/foundry/building-pipelines/create-incremental-syncs)
- [Building pipelines: Scheduling: Create a schedule](https://www.palantir.com/docs/foundry/building-pipelines/create-schedule)
- [Building pipelines: Getting started: Create a streaming pipeline with Pipeline Builder](https://www.palantir.com/docs/foundry/building-pipelines/create-stream-pipeline-pb)
- [Building pipelines: Best practices: Development best practices](https://www.palantir.com/docs/foundry/building-pipelines/development-best-practices)
- [Building pipelines: Scheduling: Find and manage schedules](https://www.palantir.com/docs/foundry/building-pipelines/find-manage-schedules)
- [Building pipelines: Incremental pipelines: Overview](https://www.palantir.com/docs/foundry/building-pipelines/incremental-overview)
- [Building pipelines: Pipelines on unstructured data: Infer a schema for CSV or JSON files](https://www.palantir.com/docs/foundry/building-pipelines/infer-schema)
- [Building pipelines: Incremental pipelines: Maintaining high performance](https://www.palantir.com/docs/foundry/building-pipelines/maintaining-incremental-performance)
- [Building pipelines: Scheduling: Add schedule to a Marketplace product](https://www.palantir.com/docs/foundry/building-pipelines/marketplace-schedules)
- [Building pipelines: Overview](https://www.palantir.com/docs/foundry/building-pipelines/overview)
- [Building pipelines: Scheduling: Parameterization](https://www.palantir.com/docs/foundry/building-pipelines/parameterization)
- [Building pipelines: Types of pipelines](https://www.palantir.com/docs/foundry/building-pipelines/pipeline-types)
- [Building pipelines: Best practices: Recommended Project and team structure](https://www.palantir.com/docs/foundry/building-pipelines/recommended-project-structure)
- [Building pipelines: Pipeline security: Remove inherited markings and organizations](https://www.palantir.com/docs/foundry/building-pipelines/remove-inherited-markings)
- [Building pipelines: Pipeline security: Guidance on removing markings](https://www.palantir.com/docs/foundry/building-pipelines/remove-markings)
- [Building pipelines: Scheduling: Troubleshooting reference](https://www.palantir.com/docs/foundry/building-pipelines/schedule-troubleshooting)
- [Building pipelines: Best practices: Scheduling best practices](https://www.palantir.com/docs/foundry/building-pipelines/scheduling-best-practices)
- [Building pipelines: Scheduling: Overview](https://www.palantir.com/docs/foundry/building-pipelines/scheduling-overview)
- [Building pipelines: Pipeline security: Overview](https://www.palantir.com/docs/foundry/building-pipelines/security-overview)
- [Building pipelines: Streaming pipelines: Comparison: Streaming vs. batch](https://www.palantir.com/docs/foundry/building-pipelines/stream-vs-batch)
- [Building pipelines: Streaming pipelines: Streaming compute usage](https://www.palantir.com/docs/foundry/building-pipelines/streaming-compute-usage)
- [Building pipelines: Streaming pipelines: Keys](https://www.palantir.com/docs/foundry/building-pipelines/streaming-keys)
- [Building pipelines: Streaming pipelines: Overview](https://www.palantir.com/docs/foundry/building-pipelines/streaming-overview)
- [Building pipelines: Streaming pipelines: Performance considerations](https://www.palantir.com/docs/foundry/building-pipelines/streaming-performance-considerations)
- [Building pipelines: Streaming pipelines: Streaming stateful transforms](https://www.palantir.com/docs/foundry/building-pipelines/streaming-stateful-transforms)
- [Building pipelines: Supported languages](https://www.palantir.com/docs/foundry/building-pipelines/supported-languages)
- [Building pipelines: Scheduling: Trigger types reference](https://www.palantir.com/docs/foundry/building-pipelines/triggers-reference)
- [Building pipelines: Pipelines on unstructured data: Overview](https://www.palantir.com/docs/foundry/building-pipelines/unstructured-overview)
- [Building pipelines: Scheduling: View and modify schedules](https://www.palantir.com/docs/foundry/building-pipelines/view-modify-schedules)
- [Building pipelines: Considerations: Pipeline Builder and Code Repositories](https://www.palantir.com/docs/foundry/building-pipelines/considerations-pb-cr)

### Maintaining pipelines and health checks

- [Maintaining pipelines: Define data expectations](https://www.palantir.com/docs/foundry/maintaining-pipelines/define-data-expectations)
- [Maintaining pipelines: Overview](https://www.palantir.com/docs/foundry/maintaining-pipelines/overview)
- [Maintaining pipelines: Recommended health checks](https://www.palantir.com/docs/foundry/maintaining-pipelines/recommended-health-checks)
- [Maintaining pipelines: Stability recommendations](https://www.palantir.com/docs/foundry/maintaining-pipelines/stability-recommendations)
- [Maintaining pipelines: Recommended support processes](https://www.palantir.com/docs/foundry/maintaining-pipelines/support-processes)
- [Health checks: Checks reference](https://www.palantir.com/docs/foundry/health-checks/checks-reference)
- [Health checks: Overview](https://www.palantir.com/docs/foundry/health-checks/overview)

### Optimizing and debugging pipelines

- [Optimizing and debugging pipelines: Spark: Apply Spark profiles](https://www.palantir.com/docs/foundry/optimizing-pipelines/apply-spark-profiles)
- [Optimizing and debugging pipelines: Debugging pipelines: Debug a failing job](https://www.palantir.com/docs/foundry/optimizing-pipelines/debug-job)
- [Optimizing and debugging pipelines: Debugging pipelines: Debug a failing pipeline](https://www.palantir.com/docs/foundry/optimizing-pipelines/debug-pipeline)
- [Optimizing and debugging pipelines: Debugging pipelines: Debug a failing stream](https://www.palantir.com/docs/foundry/optimizing-pipelines/debug-stream)
- [Optimizing and debugging pipelines: Hive-style partitioning: Overview](https://www.palantir.com/docs/foundry/optimizing-pipelines/hive-style-partitioning)
- [Optimizing and debugging pipelines: Spark: Managed profiles](https://www.palantir.com/docs/foundry/optimizing-pipelines/managed-profiles)
- [Optimizing and debugging pipelines: Spark: Native acceleration](https://www.palantir.com/docs/foundry/optimizing-pipelines/native-acceleration)
- [Optimizing and debugging pipelines: Overview](https://www.palantir.com/docs/foundry/optimizing-pipelines/overview)
- [Optimizing and debugging pipelines: Dataset projections: Advanced details](https://www.palantir.com/docs/foundry/optimizing-pipelines/projections-advanced)
- [Optimizing and debugging pipelines: Dataset projections: Overview](https://www.palantir.com/docs/foundry/optimizing-pipelines/projections-overview)
- [Optimizing and debugging pipelines: Dataset projections: Set up a projection](https://www.palantir.com/docs/foundry/optimizing-pipelines/projections-setup)
- [Optimizing and debugging pipelines: Dataset projections: Comparison with hive-style partitioning](https://www.palantir.com/docs/foundry/optimizing-pipelines/projections-vs-hive-style-partitioning)
- [Optimizing and debugging pipelines: Spark: Core concepts](https://www.palantir.com/docs/foundry/optimizing-pipelines/spark-concepts)
- [Optimizing and debugging pipelines: Spark: Spark optimization](https://www.palantir.com/docs/foundry/optimizing-pipelines/spark-optimization)
- [Optimizing and debugging pipelines: Spark: Spark profiles reference](https://www.palantir.com/docs/foundry/optimizing-pipelines/spark-profiles-reference)
- [Optimizing and debugging pipelines: Spark: Spark UI](https://www.palantir.com/docs/foundry/optimizing-pipelines/spark-ui)
- [Optimizing and debugging pipelines: Debugging pipelines: Troubleshoot out-of-memory errors](https://www.palantir.com/docs/foundry/optimizing-pipelines/troubleshoot-ooms)
- [Optimizing and debugging pipelines: Debugging pipelines: Troubleshooting schedules](https://www.palantir.com/docs/foundry/optimizing-pipelines/troubleshoot-schedules)
- [Optimizing and debugging pipelines: Spark: Understand compute usage](https://www.palantir.com/docs/foundry/optimizing-pipelines/understand-compute)
- [Optimizing and debugging pipelines: Spark: Understand Spark details](https://www.palantir.com/docs/foundry/optimizing-pipelines/understand-spark-details)
- [Optimizing and debugging pipelines: Optimizing pipelines: Usage optimization](https://www.palantir.com/docs/foundry/optimizing-pipelines/usage-optimization)

### Linter

- [Linter: Impact tracking](https://www.palantir.com/docs/foundry/linter/impact-tracking)
- [Linter: Modes](https://www.palantir.com/docs/foundry/linter/modes)
- [Linter: Overview](https://www.palantir.com/docs/foundry/linter/overview)
- [Linter: Recommendations](https://www.palantir.com/docs/foundry/linter/recommendations)
- [Linter: Rules](https://www.palantir.com/docs/foundry/linter/rules)
- [Linter: Sweep schedules](https://www.palantir.com/docs/foundry/linter/sweep-schedules)

### Palantir Community

- [Ontology and Pipeline Design Principles](https://community.palantir.com/t/ontology-and-pipeline-design-principles/5481)
- [Performance best practices and anti-patterns for Pipeline Builder](https://community.palantir.com/t/performance-best-practices-and-anti-patterns-for-pipline-builder/5045)
- [Best Practices for Pipeline Builder Use LLM](https://community.palantir.com/t/best-practices-for-pipeline-builder-use-llm/1968)
- [Single Pipeline Builder vs 20 Pipeline Builders](https://community.palantir.com/t/single-pipeline-builder-vs-20-pipeline-builders/6207)
- [My incremental pipeline ran as a snapshot and now the build is too big](https://community.palantir.com/t/my-incremental-pipeline-ran-as-a-snapshot-and-now-the-build-is-too-big/1327)
- [Incremental Builds With Many Small Frequent Transactions](https://community.palantir.com/t/incremental-builds-with-many-small-frequent-transactions/5357)
