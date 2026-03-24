# Backstage Performance Testing Framework: Migration from OpenShift CI to Tekton

**Document Version:** 1.0
**Date:** March 2026
**Author:** Performance Engineering Team
**Status:** Implementation Planning

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Current Architecture](#current-architecture)
3. [Problem Statement](#problem-statement)
4. [Target Architecture](#target-architecture)
5. [Migration Strategy](#migration-strategy)
   - [Hybrid Architecture: Prow + Tekton](#hybrid-architecture-prow--tekton)
6. [Dynamic Scaling Solution](#dynamic-scaling-solution)
7. [Resource Requirements](#resource-requirements)
8. [Cost Analysis](#cost-analysis)
9. [Implementation Roadmap](#implementation-roadmap)
10. [Risk Assessment](#risk-assessment)

---

## Executive Summary

### Background

The Backstage Performance Testing Framework currently runs on OpenShift CI (Prow) infrastructure, which orchestrates comprehensive performance tests for Red Hat Developer Hub (RHDH). The framework uses Locust for load generation, deploys full RHDH environments with Keycloak authentication, PostgreSQL databases, and collects extensive performance metrics.

### Current Challenges

**Dependency on External Infrastructure:** The team relies on OpenShift CI team's infrastructure and job definitions managed in the openshift/release repository. Any changes to test configurations require pull requests to external repositories, slowing iteration cycles.

**Limited Visibility and Control:** While Prow provides good orchestration, the team has limited control over job execution, scheduling, and resource allocation. Historical data is stored in Horreum and Elasticsearch, which have limitations for trend analysis and custom dashboards.

**Static Resource Allocation:** The current setup doesn't optimize for cost when tests aren't running. Resources remain allocated even during idle periods.

**Concurrent Execution Challenges:** Running multiple test scenarios simultaneously requires careful coordination to avoid resource conflicts and ensure proper cleanup of obsolete test runs.

### Proposed Solution

Migrate to a **self-managed Tekton-based CI system** running on dedicated OpenShift cluster infrastructure with the following key improvements:

- **Full Ownership:** Complete control over pipeline definitions, scheduling, and execution
- **Better Observability:** Replace Horreum/Elasticsearch with TimescaleDB and Grafana for superior trend analysis and custom dashboards
- **Dynamic Auto-Scaling:** Implement cluster auto-scaling to match resource allocation with actual testing needs, reducing costs by up to seventy-four percent
- **Concurrent Run Management:** Intelligent pipeline cancellation for superseding runs (newer commits automatically cancel older pipeline runs)
- **Improved Developer Experience:** Faster iteration on test configurations without external dependencies

### Key Metrics

- **Migration Timeline:** Four to five weeks for complete implementation
- **Code Changes Required:** Minimal - approximately ninety percent of existing framework remains unchanged
- **Cost Savings:** Fifty to seventy-four percent reduction through auto-scaling and spot instances
- **Resource Flexibility:** Scale from zero test workers when idle to sixty-plus nodes for concurrent testing
- **Execution Time:** Maintain current test execution times with improved visibility

---

## Current Architecture

### High-Level Flow

The existing system follows a well-defined pipeline orchestrated by OpenShift CI's Prow infrastructure. When a GitHub event occurs (pull request, push, or periodic schedule), Prow triggers a job defined in the openshift/release repository. This job runs on ephemeral OpenShift cluster nodes provisioned specifically for CI workloads.

### Component Breakdown

**Source Control Integration:** The framework repository lives at redhat-performance/backstage-performance on GitHub. Prow monitors this repository for pull requests, pushes to main branch, and runs periodic jobs every twelve hours.

**Job Orchestration:** Prow acts as the scheduler and orchestrator. Job definitions specify the container images to use, environment variables, resource requirements, and the sequence of commands to execute. Under the hood, Prow creates Tekton PipelineRuns, but this is abstracted from the test authors.

**Test Execution Environment:** Each test run receives a fresh OpenShift cluster namespace with access to the target cluster where RHDH will be deployed. The framework uses Makefile targets to structure the work into distinct phases.

**Setup Phase:** The framework runs `make ci-deploy` which invokes deployment scripts that install RHDH via Helm chart, deploy PostgreSQL clusters using cloud-native PostgreSQL operators, configure Keycloak for authentication, and populate the databases with test data. This phase also creates test users in Keycloak and catalog entities in RHDH to simulate a realistic production environment.

**Test Execution Phase:** After deployment completes, `make ci-run` deploys the Locust operator and creates a LocustTest custom resource. This spawns a Locust master pod and multiple worker pods. The Locust test scripts (written in Python) simulate concurrent users performing various operations against RHDH's API and UI, such as searching the catalog, viewing components, and accessing TechDocs.

**Collection Phase:** When tests complete, the `ci-scripts/collect-results.sh` script gathers comprehensive data including Locust test results with percentile latencies, request rates, and failure rates. It also collects Prometheus metrics from the cluster monitoring stack for CPU and memory usage of all RHDH components, pod logs from RHDH, PostgreSQL, Keycloak, and Locust pods, database query logs and connection pool statistics, and timing information for each phase of the test.

All this data is aggregated into a single `benchmark.json` file that contains structured metrics, metadata about the test configuration, version information about the RHDH image tested, and links to the original CI job.

**Storage and Visualization:** The final step uploads results to two systems. Horreum receives the benchmark.json file and stores it according to a predefined schema. This allows for long-term storage of test results and basic trend analysis. Elasticsearch (via Results Dashboard) receives selected metrics for visualization in standardized performance dashboards shared across Red Hat performance engineering teams.

### Current Workflow Timeline

A typical test run follows this sequence. First, the Prow scheduler triggers based on time (periodic job) or GitHub webhook (PR/push). Job startup takes thirty to sixty seconds as Prow provisions resources and starts the initial pod. The setup phase runs for ten to fifteen minutes as RHDH components deploy and databases populate with test data. The actual test execution runs for the configured duration, typically ten minutes to one hour depending on the scenario. Collection and aggregation takes two to three minutes to gather all logs and metrics. Finally, upload to Horreum and Elasticsearch takes thirty to sixty seconds.

Total wall-clock time for a standard ten-minute test is approximately twenty-five to thirty minutes from trigger to completion.

### Pain Points in Current System

**Iteration Speed:** Making changes to job definitions requires pull requests to the openshift/release repository, which must be reviewed by the OpenShift CI team. This adds one to three days of latency for simple configuration changes like adjusting worker count or duration.

**Debugging Difficulty:** When tests fail, the ephemeral nature of CI environments means debugging must happen quickly before resources are cleaned up. Logs are available but require navigating Prow's web interface and understanding the OpenShift CI namespace structure.

**Resource Inefficiency:** The OpenShift CI cluster runs many jobs from many teams. Test jobs compete for resources with other teams' workloads, sometimes causing scheduling delays. There's no ability to provision dedicated resources for performance testing.

**Limited Historical Analysis:** While Horreum stores historical data, querying and analyzing trends requires understanding Horreum's query language. Creating custom dashboards or correlating metrics across multiple test runs is difficult. The Results Dashboard provides standardized views but doesn't allow for custom queries or team-specific visualizations.

**No Automatic Cleanup of Obsolete Runs:** If a pull request receives a new commit while a test is still running, the old test continues to completion even though its results are no longer relevant. This wastes resources and creates confusion when reviewing results.

---

## Problem Statement

### Technical Challenges

**Lack of Infrastructure Ownership:** The team doesn't control the infrastructure where tests run. This creates several cascading problems. When the OpenShift CI cluster experiences issues, tests fail through no fault of the testing framework. Resource quotas imposed by the shared cluster limit the scale of tests we can run. There's no ability to use specialized hardware or node configurations that might benefit performance testing.

**Historical Data Limitations:** Horreum was designed as a general-purpose performance data store, but it has limitations for our specific needs. The schema is relatively rigid, making it difficult to add new metrics without schema migrations. Querying capabilities are limited compared to modern time-series databases. Building custom dashboards requires significant effort and specialized knowledge. There's no built-in support for regression detection or alerting on performance degradation.

**Cost Optimization Challenges:** The shared nature of OpenShift CI means we can't optimize resource allocation for our specific usage patterns. Tests run on nodes that remain provisioned twenty-four hours a day, seven days a week, even though tests only run for ten to twenty hours per week. There's no mechanism to scale resources up during test execution and down during idle periods.

**Concurrent Execution Management:** The current system treats each test run independently. This creates problems when multiple runs target the same pull request or branch. If a developer pushes multiple commits in quick succession, multiple test runs start, each consuming resources. Older runs aren't automatically cancelled, so all runs complete even though only the latest results matter. This wastes compute resources and makes it unclear which results to review.

### Business Impact

**Delayed Feedback Cycles:** The one to three day delay for configuration changes means performance testing can't keep pace with rapid RHDH development. By the time we validate a performance improvement or regression, the development team has already moved on to other work.

**Reduced Testing Flexibility:** The inability to easily run custom test scenarios means we sometimes skip important performance validations. Ad-hoc testing to investigate specific issues requires full CI job setup rather than quick experimentation.

**Higher Operating Costs:** Resource inefficiency translates directly to higher infrastructure costs. Based on estimates, we're paying for approximately four hundred twenty hours per month of idle resources that could be deallocated when not actively testing.

**Limited Insight into Trends:** Without easy access to historical trend analysis, we're reactive rather than proactive about performance issues. Performance regressions might go undetected for weeks until they become severe enough to notice in manual testing.

### Strategic Considerations

**Team Independence:** Relying on another team's infrastructure creates dependencies that slow down work. Every configuration change, troubleshooting session, or infrastructure upgrade requires coordination with the OpenShift CI team.

**Innovation Constraints:** The current architecture was designed for general CI/CD workloads, not specifically for performance testing. This limits our ability to innovate on test methodologies, try new tools, or optimize for performance testing specific needs.

**Knowledge Silos:** Understanding the full system requires knowledge of Prow, OpenShift CI architecture, Horreum, and the custom integration scripts. This creates a high barrier to entry for new team members and makes the system difficult to maintain.

---

## Target Architecture

### Vision

The target architecture aims to create a **self-contained, highly observable, cost-optimized performance testing platform** that the team fully owns and controls. The system should feel as easy to use as the current Prow-based solution while providing significantly better visibility, flexibility, and cost efficiency.

### Core Principles

**Minimal Disruption:** The migration should preserve the valuable parts of the existing framework. The Makefile-based workflow, Locust test scenarios, and deployment scripts represent significant investment and tribal knowledge. These should continue to work with minimal or no changes.

**Progressive Enhancement:** Rather than a big-bang rewrite, the new system should allow for gradual migration. Early adopters can start using Tekton while maintaining Prow as a fallback. This reduces risk and allows for validation before full cutover.

**Operational Simplicity:** While the new system adds components like TimescaleDB and Grafana, it should be straightforward to operate. Standard deployment via Helm charts, clear documentation, and automated monitoring should make the system maintainable by the team without requiring dedicated operations staff.

**Cost Consciousness:** Every architectural decision should consider the cost implications. Auto-scaling, spot instances, and efficient resource allocation should be first-class concerns, not afterthoughts.

### Component Architecture

**Tekton Pipelines as Orchestration Layer:** Tekton replaces Prow as the job orchestrator. Tekton is a natural fit because OpenShift CI already uses Tekton under the hood, so we're familiar with the concepts. Tekton pipelines are defined as Kubernetes Custom Resources, making them declarative and version-controlled alongside test code. Each pipeline run is an isolated execution with its own pods and workspaces.

The pipeline structure mirrors the current Makefile-based flow. A git-clone task checks out the repository. A setup-environment task creates a Python virtual environment and installs dependencies. A deploy-rhdh task wraps the existing `make ci-deploy` command. A run-performance-test task wraps `make ci-run`. A collect-results task runs the existing collection scripts. An upload-metrics task sends data to TimescaleDB. An upload-artifacts task archives logs and reports to MinIO. A cleanup task tears down the test environment.

This structure preserves the existing workflow while adding better observability and control at each step.

**Tekton Triggers for Event-Driven Execution:** Tekton Triggers handles webhook integration with GitHub and GitLab. An EventListener receives HTTP POST requests from Git hosting platforms. TriggerBindings extract relevant data from webhook payloads like commit SHA, pull request number, and branch name. TriggerTemplates use this data to create PipelineRuns with appropriate parameters.

CEL (Common Expression Language) interceptors provide powerful filtering and transformation capabilities. We can filter events based on conditions like only trigger on pull requests to the main branch, or skip CI for commits that only touch documentation. We can also extract custom metadata for concurrency management, which enables the automatic cancellation of obsolete runs.

**Kubernetes CronJobs for Periodic Execution:** For scheduled tests that currently run via Prow's periodic job configuration, we use standard Kubernetes CronJobs. Each CronJob wraps a simple container that triggers a Tekton PipelineRun. This keeps the scheduling logic separate from the pipeline logic, making both easier to understand and maintain.

The CronJob concurrency policy setting allows control over what happens when a scheduled run overlaps with a still-executing previous run. We can forbid concurrent runs, allow them, or replace old runs with new ones depending on the scenario.

**TimescaleDB for Metrics Storage:** TimescaleDB is a PostgreSQL extension optimized for time-series data. This is ideal for performance testing because all our metrics are timestamped measurements. TimescaleDB provides automatic partitioning and indexing for time-series queries, compression to reduce storage costs for older data, continuous aggregates for pre-computed rollups, and native PostgreSQL compatibility so we can use standard tools and libraries.

The database schema is designed around a single hypertable called perf_results. Each row represents a single metric at a point in time. Columns include the timestamp, scenario name, configuration parameters like user count and worker count, the metric name (like p95 response time or requests per second), the metric value, and JSON metadata for additional context.

This simple schema makes it easy to add new metrics without schema migrations. We just insert new rows with new metric names. Queries can filter, aggregate, and join data across millions of rows efficiently.

**MinIO for Artifact Storage:** MinIO provides S3-compatible object storage for artifacts like logs, screenshots, and detailed reports. MinIO runs inside the OpenShift cluster, eliminating dependencies on external cloud storage. It supports S3 lifecycle policies for automatic archival of old data and versioning for audit trail purposes.

Artifacts are organized hierarchically by date and test run ID. This makes it easy to find artifacts for a specific test and implement retention policies that delete very old data while keeping recent data readily accessible.

**Grafana for Visualization and Alerting:** Grafana connects to TimescaleDB as a data source and provides rich visualization capabilities. We can create dashboards showing response time trends over weeks or months, compare performance across different RHDH versions or configurations, visualize resource utilization patterns, and correlate test metrics with infrastructure metrics.

Grafana's alerting system can detect performance regressions automatically. If p95 response time exceeds a threshold, or if throughput drops below acceptable levels, alerts can fire to Slack channels or create Jira tickets. This shifts us from reactive to proactive performance monitoring.

**Dedicated Infrastructure Namespaces:** The new architecture uses dedicated OpenShift namespaces for different concerns. The performance-testing namespace hosts TimescaleDB, MinIO, Grafana, and Tekton pipeline definitions. The rhdh-performance namespace is where RHDH instances under test are deployed. The locust-operator namespace runs the Locust operator and test execution pods.

This separation provides clear boundaries and makes it easy to apply different resource quotas, network policies, and access controls to each namespace based on its needs.

### Data Flow

When a GitHub pull request is opened or updated, the webhook delivers a JSON payload to the Tekton EventListener service. The EventListener runs through a chain of interceptors that validate the webhook signature to ensure authenticity, filter based on event type and branch rules, and extract metadata like PR number and commit SHA.

If all interceptors pass, the TriggerTemplate creates two resources. First, a cleanup TaskRun that finds any running PipelineRuns for the same pull request and cancels them since they're now obsolete. Second, a new PipelineRun with the latest commit SHA.

The PipelineRun proceeds through its tasks sequentially. Each task runs in its own pod with access to shared workspaces backed by PersistentVolumes. The existing Makefile targets execute inside these pods with minimal modifications.

When the test completes, the collect-results task produces the familiar benchmark.json file. But instead of uploading to Horreum, the upload-metrics task parses this JSON and inserts individual metrics into TimescaleDB. Each metric becomes a row in the perf_results table with the timestamp, scenario name, metric name, value, and metadata.

Simultaneously, the upload-artifacts task copies the entire artifacts directory to MinIO, preserving logs, screenshots, and detailed reports for later analysis if needed.

Finally, the cleanup task tears down the RHDH deployment, deletes temporary resources, but preserves the metrics and artifacts that have already been persisted.

Grafana dashboards query TimescaleDB continuously, showing updated visualizations as new data arrives. Team members can view real-time progress of running tests or analyze historical trends over weeks or months.

### Comparison with Current Architecture

The new architecture shifts control from the OpenShift CI team to the performance engineering team. Pipeline definitions live in the same repository as test code, enabling atomic commits that update both tests and pipeline configuration. There's no need to coordinate with external teams for configuration changes.

Data storage shifts from Horreum and Elasticsearch to TimescaleDB and MinIO. This provides better query performance for time-series analysis, easier schema evolution as testing needs change, and more flexibility in retention policies and cost optimization.

Resource allocation becomes dynamic rather than static. Instead of using whatever resources happen to be available in the shared CI cluster, we provision dedicated resources that scale up and down based on actual testing load. This dramatically improves cost efficiency.

Observability improves through Grafana dashboards that can be customized for any analysis need. Instead of being limited to predefined views in Results Dashboard, the team can create dashboards for specific features, compare different RHDH versions, or drill into detailed metrics for debugging.

---

## Migration Strategy

### Hybrid Architecture: Prow + Tekton

**The Best of Both Worlds:** Rather than completely replacing OpenShift CI, a hybrid approach leverages the strengths of both platforms. This strategy is commonly used in large engineering organizations and provides the optimal balance of features, control, and maintenance burden.

**What Stays in Prow (OpenShift CI):**

Prow excels at PR workflow automation and should remain responsible for lightweight checks and GitHub integration features. Keep these capabilities in Prow:

**PR Approval Flow:** The LGTM (Looks Good To Me) mechanism where approved reviewers can comment `/lgtm` to approve changes. This integrates with GitHub's protected branch rules and ensures code quality gates.

**Test Commenting Commands:** The ability for developers to comment `/test <job-name>` on pull requests to trigger specific tests or `/retest` to rerun failed tests. This provides intuitive control without needing direct access to CI infrastructure.

**Automated Merging:** Tide bot that automatically merges PRs when they meet all criteria (approvals, passing tests, up-to-date with base branch). This reduces manual overhead and ensures consistent merge practices.

**Lightweight Verification Jobs:** Quick validation tests that run in under five minutes such as linting checks on shell scripts and YAML files, basic unit tests for Python helper scripts, configuration validation, and markdown documentation formatting checks.

**Status Reporting:** Prow's excellent integration with GitHub check runs and status contexts. This provides clear visual feedback on PR pages about which tests passed or failed.

**Historical Context on Old PRs:** The ability to comment `/test <job-name>` on very old pull requests to rerun tests with current code. This is valuable when backporting fixes or investigating historical behavior.

**What Moves to Tekton:**

Tekton handles resource-intensive, long-running performance tests where you need full control and detailed observability.

**Full Performance Test Scenarios:** Complete end-to-end tests that deploy RHDH, populate databases, run load tests, and collect metrics. These tests typically run for fifteen minutes to two hours and consume significant resources (tens of vCPUs, hundreds of GB RAM).

**Continuous Performance Testing (CPT):** Scheduled nightly or weekly test runs that track performance trends over time. These don't need PR integration; they just need reliable scheduling and data collection.

**Scalability Testing:** Tests that vary configurations like number of users, database size, RHDH replicas to understand scaling characteristics. These tests often run in matrices or sequences, consuming hours of compute time.

**Resource-Intensive Scenarios:** Any test requiring dedicated infrastructure like specialized node types (high-memory, GPU), long-running soak tests (twelve to twenty-four hours), or concurrent test execution requiring node auto-scaling.

**Custom Test Workflows:** Experimental scenarios or ad-hoc investigations that don't fit Prow's structured job definitions. Tekton's flexibility allows for quick prototyping and iteration.

**Integration Points Between Systems:**

The two systems can work together seamlessly through several integration mechanisms.

**Prow Triggers Tekton:** A lightweight Prow job can trigger a Tekton PipelineRun for heavy testing. The Prow job definition includes a simple container that uses the `tkn` CLI or Kubernetes API to create a PipelineRun with appropriate parameters like git SHA, PR number, and test scenario name. Prow waits for the PipelineRun to complete and reports status back to GitHub.

This approach keeps Prow's excellent PR integration while offloading actual test execution to Tekton where you have better observability and control.

**GitHub Status Checks from Both:** Both Prow and Tekton can report status to GitHub independently. Prow reports status for quick checks like linting. Tekton (via a status updater sidecar in the pipeline) reports status for performance tests. GitHub's protected branch rules can require both to pass before allowing merge.

**Shared Secrets and Configuration:** Both systems can access the same Kubernetes Secrets for credentials (Keycloak passwords, GitHub tokens, storage credentials). This avoids duplicating sensitive data and ensures consistency.

**Unified Results in Grafana:** Performance data from both Prow-triggered runs and Tekton-triggered runs flows into the same TimescaleDB instance. Grafana dashboards show all results regardless of which system executed the test. This maintains consistent historical tracking during the migration period.

**Example Workflow:**

Here's how a typical pull request flows through the hybrid system:

A developer opens a pull request to add a new RHDH feature. Prow's GitHub integration immediately detects the PR via webhook. Prow triggers lightweight verification jobs that run shellcheck on shell scripts, validate YAML syntax, and check that documentation builds correctly. These complete in two to three minutes.

If those pass, the developer or reviewer comments `/test performance-mvp` to trigger the basic performance test. This Prow job definition is a simple wrapper that creates a Tekton PipelineRun with the PR's commit SHA. The Prow job shows as "pending" on GitHub while Tekton executes the actual test.

Tekton's EventListener could also be configured to watch the same PR. When Prow's lightweight checks pass, Tekton automatically triggers the full performance test without needing a comment command. The choice depends on whether you want manual or automatic performance testing on PRs.

As the Tekton pipeline runs, it deploys RHDH, executes load tests, collects metrics, and uploads to TimescaleDB. A status-update task in the pipeline reports progress back to GitHub using the commit status API. The PR shows real-time status like "Performance Test: Deploy RHDH (3/8 tasks complete)".

When tests complete, the GitHub check shows either success or failure with a link to the full Tekton dashboard and Grafana metrics. Reviewers can click through to see detailed performance data before approving the PR.

Meanwhile, nightly CPT runs execute purely through Tekton CronJobs with no Prow involvement. These track performance trends over time and alert on regressions through Grafana alerts to Slack.

**Benefits of Hybrid Approach:**

**Reduced Migration Risk:** You don't need to replace all Prow functionality at once. Migrate performance tests incrementally while keeping reliable PR automation in Prow. If issues arise with Tekton, Prow workflows continue unaffected.

**Leverage Existing Strengths:** Prow's PR automation is mature and well-integrated with GitHub. Rather than reimplementing these features in Tekton (which would be significant work), you reuse what already works well.

**Clearer Separation of Concerns:** Prow handles "is this code acceptable?" questions (linting, basic validation, approval flow). Tekton handles "how does this code perform?" questions (throughput, latency, resource usage). Each system focuses on its strengths.

**Lower Operational Burden:** You only manage Tekton infrastructure for performance testing, not for all CI/CD workloads. The OpenShift CI team continues to manage Prow infrastructure for lightweight jobs. This reduces the operational burden on your team.

**Gradual Skill Development:** Team members can learn Tekton while still relying on familiar Prow workflows. As expertise grows, you can migrate more sophisticated scenarios to Tekton.

**Cost Optimization Where It Matters:** Performance tests are where costs run high (large clusters, long durations). By moving these to Tekton with auto-scaling, you optimize costs on the most expensive workloads while keeping lightweight Prow jobs in the shared infrastructure where they're already cost-efficient.

### Guiding Principles

**Incremental Migration:** We don't need to migrate everything at once. Start with a single scenario or non-critical test, validate the results match the current system, and gradually expand coverage. This reduces risk and allows for learning and iteration.

**Parallel Operation:** During the migration period, both systems should run in parallel. This provides a fallback if issues arise with the new system and allows for validation that results are consistent between the two systems.

**Preserve Domain Knowledge:** The existing test scenarios, deployment scripts, and data collection logic represent years of learning about what metrics matter and how to measure them reliably. The migration should preserve this knowledge while improving the infrastructure around it.

**Team Skill Development:** The team needs to build expertise with Tekton, TimescaleDB, and Grafana. The migration should include time for learning and experimentation, not just mechanical translation of configurations.

### Migration Phases

**Phase One - Foundation (Week One to Two):** The first phase establishes the basic infrastructure without migrating any actual tests. This includes deploying the OpenShift Pipelines operator to enable Tekton, creating the dedicated namespaces for different components, deploying TimescaleDB via Helm chart, deploying MinIO for object storage, and deploying Grafana for visualization.

During this phase, the team validates that all components are accessible, properly networked, and have sufficient resources. We create initial Grafana dashboards and TimescaleDB schemas even before we have real data to visualize. This allows for iteration on the schema design without impacting production testing.

**Phase Two - Pipeline Creation (Week Two to Three):** With infrastructure in place, we create the first Tekton pipeline. This pipeline should wrap the existing Makefile targets with minimal changes. The key is proving that the existing test framework can run inside Tekton with the same results it produces in Prow.

We start with a simple scenario, perhaps the mvp scenario that tests basic RHDH functionality. This scenario has well-understood performance characteristics, making it easy to validate that Tekton runs produce equivalent results to Prow runs.

The pipeline includes all tasks from git-clone through cleanup. The first few runs will likely fail due to permission issues, missing secrets, or configuration mismatches. This is expected and provides valuable learning about how Tekton differs from the Prow environment.

Once the pipeline runs successfully end-to-end, we validate the results. Compare the benchmark.json produced by Tekton to recent Prow runs. Check that response times, throughput, and resource utilization are in the expected ranges. Verify that the TimescaleDB upload worked and that metrics appear correctly in Grafana.

**Phase Three - Event Integration (Week Three to Four):** With a working pipeline, we add triggers for GitHub events. This makes the system respond automatically to pull requests and commits rather than requiring manual execution.

We create the EventListener, TriggerBinding, and TriggerTemplate resources. The EventListener gets exposed via an OpenShift Route, and we configure a GitHub webhook to point to this route. Initially, we might want to test with a fork or non-production repository to avoid disrupting actual development workflows.

The first webhook deliveries will likely have issues. We need to ensure proper RBAC permissions for the ServiceAccount that triggers use. We need to validate that secrets are accessible to the triggered pipelines. We need to test the concurrency cancellation logic to ensure it correctly identifies and cancels obsolete runs.

Once webhooks work reliably, we can start using the system for real pull request validation. We might run both Prow and Tekton in parallel on the same PRs, comparing results to build confidence.

**Phase Four - Periodic Jobs (Week Four):** After manual and webhook-triggered runs work, we add periodic jobs using Kubernetes CronJobs. These replace Prow's periodic job configuration.

We create CronJobs for each periodic scenario, typically daily or twice-daily runs of comprehensive test suites. The CronJobs use the concurrency policy to ensure that runs don't overlap if one takes longer than expected.

We validate that the scheduling works correctly across time zones and that the results are being captured and visualized appropriately.

**Phase Five - Optimization (Week Five and Beyond):** With the basic system working, we focus on optimization. This includes implementing auto-scaling to reduce costs during idle periods, tuning resource requests and limits based on observed usage, optimizing the TimescaleDB schema and queries for performance, creating additional Grafana dashboards for specific analysis needs, and implementing alerts for performance regressions.

This phase is ongoing. As we learn more about how the system behaves in production, we can continue to refine and improve it.

### Code Changes Required

One of the key advantages of this migration is that most code remains unchanged. The existing test scenarios written in Python for Locust require zero changes. They continue to work exactly as before.

The Makefile targets like ci-deploy and ci-run remain mostly unchanged. We might need minor adjustments to accommodate Tekton's workspace paths instead of Prow's conventions, but the core logic stays the same.

The deploy.sh and other bash scripts in ci-scripts require minimal changes. The main difference is sourcing secrets from Tekton workspace volumes rather than Prow's secret mounting conventions.

The collect-results.sh script that aggregates metrics continues to work unchanged. It still produces the same benchmark.json file format.

The major new code is the upload-to-timescaledb.py script that replaces prow-to-storage.sh. This script parses benchmark.json and inserts metrics into TimescaleDB. It's approximately one hundred to one hundred fifty lines of Python, much simpler than the original Horreum integration.

The Tekton pipeline definitions are new, but they're declarative YAML rather than imperative code. They describe what should happen rather than how to do it, making them easier to understand and maintain than complex CI scripts.

### Validation Strategy

Throughout the migration, we validate that the new system produces equivalent results to the current system. This means running the same test scenario in both Prow and Tekton, comparing the benchmark.json files to ensure key metrics match within acceptable variance (typically five percent for performance metrics), verifying that resource utilization patterns are similar, and checking that test execution times are comparable.

We also validate the new capabilities that Tekton provides. Test that concurrent runs work correctly without interfering with each other. Verify that automatic cancellation of obsolete runs works when new commits arrive. Confirm that metrics appear correctly in TimescaleDB and Grafana. Check that artifacts are properly archived in MinIO with correct access controls.

Success criteria include achieving parity with current Prow-based testing for all scenarios, establishing confidence in the TimescaleDB and Grafana workflow through several weeks of data collection, successfully running concurrent tests without resource conflicts, demonstrating cost savings through auto-scaling during off-peak periods, and positive feedback from the team on the improved workflow and visibility.

---

## Dynamic Scaling Solution

### The Cost Problem

Performance testing has an inherent conflict between cost and responsiveness. On one hand, we want tests to start immediately when triggered, which means having resources pre-provisioned and ready. On the other hand, tests only run for a fraction of the time that resources are allocated, leading to significant waste during idle periods.

Under the current model, if we provision enough resources to run our most demanding test scenarios, those resources sit idle most of the time. A typical pattern might be five test runs per day, each lasting two hours. That's ten hours of utilization out of twenty-four hours, meaning fifty-eight percent of resources are wasted.

The problem becomes more acute when we consider concurrent testing. If we want to support three concurrent test runs to improve CI feedback speed, we need three times the resources, but the utilization drops even further because we rarely actually run three tests simultaneously.

### Auto-Scaling Fundamentals

Auto-scaling solves this by dynamically matching resources to workload. When test pods are pending because no nodes have capacity, the cluster autoscaler detects this and provisions new nodes. When nodes are underutilized and their pods could fit on other nodes, the autoscaler removes the extra nodes.

This works because Kubernetes has detailed information about resource requests and limits for each pod. When a pod requests four vCPUs and eight gigabytes of memory, the scheduler knows exactly what it needs. If no node has four vCPUs and eight gigabytes available, the pod stays in pending state. The cluster autoscaler sees the pending pod, calculates how many and what size nodes would be needed to schedule it, and provisions those nodes from the cloud provider.

The process reverses when resources are no longer needed. The autoscaler continuously evaluates whether pods on a node could be rescheduled to other nodes. If a node becomes empty or if its pods could fit elsewhere, the autoscaler drains the node and terminates it. This typically happens after a configurable delay to avoid thrashing where nodes are repeatedly added and removed.

### OpenShift Cluster Autoscaler

OpenShift provides built-in cluster autoscaling through the Cluster Autoscaler and Machine Autoscaler components. The Cluster Autoscaler is the high-level component that monitors the cluster for unschedulable pods and decides when to scale up or down. It respects resource limits to prevent unbounded scaling and implements various policies around when and how to scale.

The Machine Autoscaler controls specific MachineSets, which are pools of nodes with identical configuration. Each MachineSet might target a specific availability zone, instance type, or workload characteristic. The Machine Autoscaler configures the minimum and maximum number of machines in each set.

For performance testing, we create dedicated MachineSets for test workloads. These MachineSets use node taints to prevent non-test pods from scheduling on test nodes, ensuring that test workloads get the resources they expect without interference from other applications.

The key configuration parameter for cost optimization is the minimum replica count. By setting this to zero, we allow the MachineSet to scale completely down when no test pods are running. This is crucial for cost savings during nights, weekends, or any other time when tests aren't active.

### Workload Targeting

For auto-scaling to work effectively, test workloads must be configured to target the auto-scaled nodes. This happens through a combination of node taints and pod tolerations.

Test worker nodes have a taint like workload-type equals performance-test with NoSchedule effect. This prevents any pod that doesn't explicitly tolerate this taint from scheduling on test nodes. It ensures that test nodes remain available for test workloads rather than being consumed by other applications.

Test pods include a matching toleration in their pod spec. They also include node affinity rules that prefer or require nodes with specific labels. This ensures that test pods only schedule on test worker nodes, triggering scale-up when needed.

The infrastructure components like TimescaleDB, MinIO, and Grafana run on separate infrastructure nodes that are not auto-scaled. These components need to be always available, so it doesn't make sense to scale them down during idle periods.

### Spot Instances for Cost Optimization

Cloud providers offer spot instances at steep discounts compared to on-demand instances. Spot instances are spare capacity that the provider can reclaim with short notice when they need it for on-demand customers. For AWS EC2, spot instances typically cost thirty to seventy percent less than on-demand.

Performance testing is well-suited for spot instances because test workloads are interruptible and can be retried if a spot instance is reclaimed. If a node disappears during a test run, Tekton marks the PipelineRun as failed, and we can simply retry it. The cost savings far outweigh the occasional interruption.

To use spot instances, we configure the MachineSet to request spot capacity with a maximum price. The autoscaler provisions spot instances when available at or below our maximum price. If spot capacity becomes unavailable, we can configure fallback to on-demand instances to ensure tests can always run.

The maximum price should be set below the on-demand price but high enough that instances are usually available. A common strategy is to set the maximum price at fifty to seventy percent of the on-demand price.

### Scale-Up and Scale-Down Behavior

When a test pipeline starts, it creates pods for RHDH, PostgreSQL, Locust workers, and other components. These pods have resource requests that total approximately one hundred ten vCPUs and two hundred eighty gigabytes of memory for a full-scale test.

If the cluster doesn't have this capacity available, the pods enter pending state. The scheduler marks them as unschedulable due to insufficient resources. The cluster autoscaler runs its evaluation loop (typically every ten to fifteen seconds) and detects the pending pods.

The autoscaler calculates how many nodes would be needed to schedule the pending pods. It considers the node instance type, available capacity after system pods and overhead, and the pod resource requests. It then provisions enough nodes to accommodate the pods.

On most cloud providers, node provisioning takes two to five minutes. The exact time depends on factors like the cloud provider's API responsiveness, the instance type being provisioned, and whether the instances are spot or on-demand. During this time, the test pods remain in pending state.

Once nodes join the cluster, the scheduler assigns pods to them and the test begins. This slight delay is acceptable because it's outweighed by the cost savings during idle periods.

Scale-down is more conservative to avoid thrashing. After a test completes and its pods are deleted, the nodes become idle or underutilized. The autoscaler must verify that the nodes are truly no longer needed before removing them.

The default behavior is to wait ten minutes after a node becomes idle before considering it for scale-down. This prevents situations where a node is removed only to be immediately provisioned again because another test started. The ten-minute buffer absorbs most short-term variations in workload.

During scale-down, the autoscaler drains the node gracefully, giving pods time to terminate cleanly. It respects pod disruption budgets to ensure that critical services maintain minimum availability. For test workloads, we typically don't set disruption budgets because we prefer faster scale-down.

### Resource Right-Sizing

For auto-scaling to work efficiently, pod resource requests must accurately reflect actual needs. If requests are too high, we over-provision and waste money. If requests are too low, pods might be killed for exceeding limits, or we might not trigger scale-up when needed.

The right-sizing process involves running tests with resource limits but no requests, monitoring actual resource usage through Prometheus metrics, setting requests at the ninety-fifth percentile of observed usage, and setting limits at one hundred fifty to two hundred percent of requests to allow for bursts.

For example, if RHDH pods typically use three point two vCPUs and six point five gigabytes of memory, we might set requests to four vCPUs and eight gigabytes, with limits of eight vCPUs and sixteen gigabytes. This ensures the pod gets scheduled on nodes with sufficient capacity while allowing headroom for temporary spikes.

Resource requests also serve as the scheduling signal for auto-scaling. The autoscaler doesn't consider actual usage, only requests. This means it's better to slightly over-request than under-request, as under-requesting can lead to pod evictions when actual usage exceeds the limit.

### Monitoring Auto-Scaling

Effective auto-scaling requires visibility into what the autoscaler is doing and why. OpenShift provides metrics and logs that show cluster autoscaler decisions, machine autoscaler actions, node provisioning and termination events, and pod scheduling failures.

We configure Grafana dashboards to visualize the number of nodes over time, segmented by node type and availability zone, cluster-wide resource requests versus allocatable capacity, pending pods and their resource requests, and cost estimates based on node count and instance types.

Prometheus alerts notify us of potential issues like autoscaler errors that prevent scale-up, pods pending for more than ten minutes suggesting scaling problems, or nodes that have been underutilized for extended periods suggesting the autoscaler isn't scaling down properly.

These monitoring capabilities help us tune the autoscaler parameters over time. We can adjust the scale-down delay, modify the utilization threshold for scale-down, or change the maximum node counts if we find the current settings too restrictive.

### Cluster Architecture for Auto-Scaling

The cluster is logically divided into several node pools. Control plane nodes run the Kubernetes control plane components and are always on. These are managed by OpenShift and not subject to autoscaling.

Infrastructure nodes run cluster services like the image registry, logging, monitoring, and our long-lived components like TimescaleDB, MinIO, and Grafana. We provision a fixed number of infrastructure nodes (typically two to three) that are always available.

Test worker nodes are the auto-scaled pool. They start at zero replicas when no tests are running and can scale up to a maximum determined by our budget and testing needs. These nodes are dedicated to running test workloads.

This separation ensures that auto-scaling test workers doesn't impact the availability of critical infrastructure. TimescaleDB and Grafana remain accessible even when all test workers are scaled down.

---

## Resource Requirements

### Single Test Run Analysis

To understand infrastructure needs, we must first quantify the resources required for a single test run with the configuration specified: ten RHDH replicas, ten PostgreSQL database replicas, ten Locust workers, plus supporting services.

**RHDH Pods:** Each RHDH replica runs the Backstage backend application in Node.js. Based on production observations, each replica needs approximately four vCPUs and eight gigabytes of memory to handle typical load without throttling. With ten replicas, this totals forty vCPUs and eighty gigabytes of memory.

Each RHDH pod also needs persistent storage for TechDocs and cached data. Twenty gigabytes per pod is typical, totaling two hundred gigabytes across all replicas.

**PostgreSQL Database:** The database cluster consists of one primary instance and nine read replicas. The primary handles all writes and some reads, requiring more resources: four vCPUs, sixteen gigabytes of memory, and one hundred gigabytes of storage for the primary database.

Each read replica needs less compute since it only serves read queries: two vCPUs and eight gigabytes of memory per replica. Nine replicas total eighteen vCPUs and seventy-two gigabytes of memory. Each replica also needs storage for the database, typically one hundred gigabytes per replica, totaling nine hundred gigabytes.

Database storage is the most expensive component due to the need for high-performance SSDs and the significant capacity required. Proper sizing is critical because running out of database storage can cause data corruption.

**Connection Pooling:** PgBouncer sits between RHDH and PostgreSQL to manage connection pooling. This prevents RHDH from overwhelming the database with thousands of connections. Two PgBouncer replicas for high availability need one vCPU and one gigabyte of memory each, totaling two vCPUs and two gigabytes.

**Keycloak Authentication:** Keycloak provides authentication and authorization services. A single Keycloak instance needs two vCPUs, four gigabytes of memory, and ten gigabytes of storage for its configuration and user database.

**OAuth2 Proxy:** This small sidecar container handles OAuth flows for API authentication. It needs minimal resources: half a vCPU and five hundred twelve megabytes of memory.

**Locust Load Generation:** The Locust master coordinates the test but doesn't generate load itself. It needs one vCPU and two gigabytes of memory.

Each Locust worker generates load by simulating users. Workers are CPU-intensive as they make many HTTP requests and parse responses. Each worker needs two vCPUs and four gigabytes of memory. Ten workers total twenty vCPUs and forty gigabytes of memory.

**Tekton Pipeline Pods:** The pipeline itself runs several transient pods. The git-clone task needs minimal resources: half a vCPU and five hundred twelve megabytes. The setup-environment task installs Python dependencies: one vCPU and two gigabytes. The deploy-rhdh task orchestrates deployment: one vCPU and two gigabytes. The test-orchestration task monitors test execution: half a vCPU and five hundred twelve megabytes. The collect-results task aggregates data: one vCPU and two gigabytes. The upload task sends data to storage: half a vCPU and five hundred twelve megabytes.

Pipeline pods total approximately four point five vCPUs and seven point five gigabytes of memory. These pods are short-lived and don't all run simultaneously, so their impact on total resource requirements is modest.

**Total Resources for One Test Run:** Summing all components, a single concurrent test run requires approximately ninety vCPUs and two hundred twenty-six gigabytes of memory for compute resources, plus one thousand two hundred ten gigabytes of storage.

Adding twenty percent overhead for system pods, networking, and safety margins brings the total to approximately one hundred ten vCPUs, two hundred eighty gigabytes of memory, and one thousand five hundred gigabytes of storage when including temporary workspace volumes.

### Node Sizing Strategy

These resources can be provisioned using different node sizing strategies, each with trade-offs.

**Fewer Large Nodes:** Using m5.8xlarge instances (thirty-two vCPUs, one hundred twenty-eight gigabytes of memory each), we would need four nodes to meet the one hundred ten vCPU requirement. This provides one hundred twenty-eight vCPUs and five hundred twelve gigabytes of memory total, with some excess capacity.

The advantage is fewer nodes to manage and faster scheduling since each node can accommodate more pods. The disadvantage is less granular scaling and higher cost per node hour if we're not fully utilizing the capacity.

**More Medium Nodes:** Using m5.4xlarge instances (sixteen vCPUs, sixty-four gigabytes of memory each), we would need eight nodes. This provides one hundred twenty-eight vCPUs and five hundred twelve gigabytes of memory with similar total capacity.

Medium nodes offer better granularity for auto-scaling. We can add or remove sixteen vCPUs at a time rather than thirty-two, leading to more efficient resource utilization. The downside is more overhead from system pods replicated across more nodes.

**Many Small Nodes:** Using m5.2xlarge instances (eight vCPUs, thirty-two gigabytes of memory each), we would need fifteen nodes for one hundred twenty vCPUs and four hundred eighty gigabytes of memory.

Small nodes provide the finest-grained scaling. We can adjust capacity in eight vCPU increments, minimizing waste. This is ideal for auto-scaling because we can match capacity very closely to actual needs. The disadvantage is more nodes to manage and higher overhead percentage from system pods.

For auto-scaling scenarios, the many small nodes approach is generally preferred. The improved bin-packing efficiency and scaling granularity outweigh the overhead costs. The autoscaler can mix and match nodes more effectively when they're smaller and more uniform.

### Concurrent Testing Scenarios

The resource requirements multiply with concurrent testing. If we want to support three concurrent test runs, we need approximately three times the resources, totaling three hundred thirty vCPUs and eight hundred forty gigabytes of memory.

However, infrastructure components like TimescaleDB and MinIO don't scale linearly. These services are shared across all test runs, so their resource requirements increase more slowly than test workload resources.

For three concurrent tests, we might need TimescaleDB scaled to eight vCPUs and thirty-two gigabytes of memory (up from four and sixteen), and MinIO scaled to four vCPUs and twelve gigabytes (up from two and eight). This is significantly less than tripling their resources.

The total for three concurrent tests is therefore approximately three hundred forty vCPUs and eight hundred sixty gigabytes of memory, or roughly two point eight times the single-test requirement rather than exactly three times.

### Infrastructure Node Requirements

Infrastructure nodes host services that must be always available regardless of test activity. TimescaleDB stores historical metrics and must be accessible for Grafana dashboards even when no tests are running. MinIO stores archived artifacts that might be accessed months after tests complete. Grafana provides dashboards that team members check throughout the day.

These services need dedicated nodes that aren't subject to autoscaling. Typically two to three infrastructure nodes of size m5.2xlarge or m5.4xlarge provide sufficient capacity with high availability. With three m5.2xlarge nodes, we have twenty-four vCPUs and ninety-six gigabytes of memory for infrastructure services.

This infrastructure capacity runs continuously, representing the baseline cost of the system. All test-related resources scale on top of this baseline.

### Storage Architecture

Storage is provisioned through Kubernetes PersistentVolumeClaims backed by cloud provider storage services. For AWS, this typically means EBS volumes with gp3 type for cost-effective SSD performance.

Infrastructure storage includes one hundred to five hundred gigabytes for TimescaleDB depending on retention period, five hundred gigabytes to one terabyte for MinIO depending on artifact retention, and ten gigabytes for Grafana for dashboard configurations and user data.

Test workload storage includes one hundred gigabytes per PostgreSQL instance times the number of instances (typically one thousand gigabytes for ten instances), twenty gigabytes per RHDH instance times the number of instances (typically two hundred gigabytes for ten instances), and ten gigabytes per Keycloak instance.

Temporary storage includes twenty gigabytes per concurrent PipelineRun for workspace volumes. These are automatically created at the start of a pipeline run and deleted after completion or after a retention period.

Total storage for the system ranges from eight hundred gigabytes minimum for a single test run to two terabytes or more for concurrent testing with long retention periods.

Storage costs are ongoing even during idle periods. While compute can scale to zero, storage persists. This makes storage cost optimization important through appropriate retention policies that delete old test artifacts after they're no longer needed and compression for older metric data in TimescaleDB.

---

## Cost Analysis

### Current State Estimation

Under the current Prow-based system, we don't directly pay for infrastructure, but we can estimate the equivalent cost. The OpenShift CI cluster is shared across many teams, making exact allocation difficult, but we can estimate based on typical test resource usage.

Assuming tests run on five m5.2xlarge equivalent nodes (forty vCPUs, one hundred sixty gigabytes of memory), running continuously, the monthly cost would be approximately five instances times zero point three eight four dollars per hour times seven hundred twenty hours equals approximately one thousand three hundred eighty-four dollars per month for compute.

Storage costs for test artifacts, logs, and results stored in Horreum and Elasticsearch add approximately two hundred to three hundred dollars per month.

Total estimated equivalent cost for the current system is approximately one thousand six hundred to one thousand seven hundred dollars per month, though this is borne by the OpenShift CI team rather than directly visible.

The key inefficiency is that resources are allocated twenty-four seven whether tests are running or not. With approximately ten hours of testing per day, utilization is around forty-two percent, meaning fifty-eight percent of resources are wasted.

### Static Tekton Deployment Cost

If we migrate to Tekton but don't implement auto-scaling, costs would be higher because we'd need to provision dedicated resources rather than sharing with other teams.

Infrastructure nodes (always on) would be three m5.2xlarge instances times zero point three eight four dollars per hour times seven hundred twenty hours equals approximately eight hundred twenty-eight dollars per month.

Test worker nodes sized for maximum concurrency would be fifteen m5.2xlarge instances times zero point three eight four dollars per hour times seven hundred twenty hours equals approximately four thousand one hundred forty-seven dollars per month.

Storage costs for TimescaleDB, MinIO, and test workloads would be approximately one terabyte times zero point one dollars per gigabyte per month equals one hundred dollars per month for storage.

Total monthly cost for static Tekton deployment would be approximately five thousand seventy-five dollars per month. This is significantly higher than the current state because we're provisioning dedicated capacity rather than sharing.

However, this gives us better isolation, guaranteed resources, and full control, which have value beyond the dollar cost. The question is whether we can reduce the cost while maintaining these benefits.

### Auto-Scaling with On-Demand Instances

With auto-scaling enabled, test worker nodes only run when tests are active. Infrastructure nodes remain always on.

Infrastructure costs remain at approximately eight hundred twenty-eight dollars per month for three always-on m5.2xlarge instances.

Test worker costs become usage-based. Assuming ten hours of testing per day with average of eight active nodes (some tests use fewer than fifteen nodes, some use more), we have eight instances times zero point three eight four dollars per hour times ten hours per day times thirty days equals approximately nine hundred twenty-two dollars per month.

Storage costs remain at approximately one hundred dollars per month.

Total monthly cost with auto-scaling would be approximately one thousand eight hundred fifty dollars per month. This represents a sixty-three percent savings compared to the static deployment and is roughly break-even with the current Prow-based system.

The key difference is that we now have full control and better infrastructure while maintaining similar costs. During periods of lighter testing, costs would drop below the current system.

### Auto-Scaling with Spot Instances

Spot instances can reduce costs by sixty to eighty percent for interruptible workloads. Performance testing is ideal for spot instances because test runs can be retried if interrupted.

Infrastructure costs remain at eight hundred twenty-eight dollars per month for on-demand instances because these must be highly available.

Test worker costs with spot instances at seventy percent discount would be nine hundred twenty-two dollars times zero point three equals approximately two hundred seventy-seven dollars per month.

Storage costs remain at one hundred dollars per month.

Total monthly cost with spot instances is approximately one thousand two hundred five dollars per month. This represents a seventy-six percent savings compared to static deployment and a twenty-nine percent savings compared to the current Prow system.

These savings compound over time. Annually, this represents savings of approximately fourteen thousand dollars compared to static deployment, or approximately three thousand dollars compared to the current system while gaining significantly better control and capabilities.

### Cost Sensitivity Analysis

Costs scale with testing volume. If testing increases to fifteen hours per day instead of ten, costs increase proportionally. With on-demand auto-scaling, this would be approximately two thousand seven hundred fifty dollars per month. With spot instances, approximately one thousand five hundred dollars per month.

If we need to support sustained concurrent testing with three simultaneous runs, we might average twenty-four active nodes instead of eight during test periods. This would increase costs to approximately four thousand dollars per month with on-demand, or approximately one thousand eight hundred dollars per month with spot instances.

Storage costs increase with retention period. If we retain artifacts for one year instead of one month, we might need three to five terabytes of storage, adding three hundred to four hundred dollars per month.

The auto-scaling approach gracefully handles this variability. Costs rise when usage rises and fall when usage falls. With static provisioning, we must provision for peak load and pay continuously even during low usage periods.

### Return on Investment

The migration effort requires approximately four to five person-weeks of engineering time. At typical engineering rates, this represents an investment of approximately twenty thousand to twenty-five thousand dollars in labor.

The monthly savings compared to static deployment are approximately three thousand dollars. The payback period is therefore eight to nine months.

However, this calculation doesn't include the value of improved capabilities like better trend analysis and visualization with Grafana, faster iteration on test configurations, automatic regression detection through alerting, and improved team productivity through better observability.

These qualitative benefits are harder to quantify but are significant. If improved visibility helps catch one performance regression per quarter that would have otherwise reached production, the value likely exceeds the migration cost.

### Cost Optimization Opportunities

Beyond the baseline auto-scaling with spot instances, several additional optimizations could further reduce costs.

**Reserved instances for infrastructure:** The infrastructure nodes run continuously, making them candidates for one-year or three-year reserved instance pricing. This could reduce infrastructure costs by thirty to fifty percent, saving approximately three hundred to four hundred dollars per month.

**Storage lifecycle policies:** Automatically migrate older artifacts from gp3 SSD to st1 HDD after thirty days, and to S3 Glacier after ninety days. This could reduce storage costs by fifty percent or more for aged data, saving approximately fifty to one hundred dollars per month depending on total storage.

**Right-sizing workloads:** Continuous monitoring might reveal that some components are over-provisioned. If we can reduce RHDH replicas from ten to eight without impacting test validity, we save twenty percent of RHDH resource costs.

**Scheduled scaling:** If testing follows predictable patterns (business hours, weekdays only), we could pre-scale infrastructure up before tests typically run and down during known quiet periods. This could improve test start time while maintaining cost efficiency.

Combined, these optimizations could potentially reduce monthly costs to approximately eight hundred to nine hundred dollars, representing an eighty-two percent saving compared to static deployment.

---

## Implementation Roadmap

### Week One: Infrastructure Foundation

The first week focuses on establishing the basic infrastructure without migrating any actual tests. This provides a foundation to build on while minimizing risk.

**Day One to Two:** Install the OpenShift Pipelines operator through the OpenShift web console operator hub. This installs Tekton Pipelines, Tekton Triggers, and the Tekton Dashboard. Verify the installation by checking that all Tekton components are running in the openshift-pipelines namespace.

Create the three dedicated namespaces for the new system. The performance-testing namespace hosts Tekton pipeline definitions and infrastructure services. The rhdh-performance namespace is where RHDH deployments under test will run. The locust-operator namespace hosts the Locust operator and test execution pods.

**Day Three:** Deploy TimescaleDB using the official Helm chart. Configure persistent storage with at least one hundred gigabytes initially. Create the initial database schema with the perf_results hypertable for storing metrics. Enable the TimescaleDB extension and configure compression policies for data older than seven days.

Create database users and access credentials stored in Kubernetes secrets. Verify connectivity from other namespaces to ensure test pods will be able to write metrics.

**Day Four:** Deploy MinIO using the official Helm chart. Configure five hundred gigabytes of persistent storage initially. Create buckets for test artifacts organized by date and test ID. Configure access policies to allow Tekton pipelines to write artifacts.

Expose MinIO's console UI via an OpenShift Route for management access. Configure retention policies to automatically delete artifacts older than ninety days.

**Day Five:** Deploy Grafana using the official Helm chart. Configure TimescaleDB as a data source with the appropriate connection credentials. Create initial empty dashboards for performance trends, resource utilization, and test run history.

Expose Grafana via an OpenShift Route and configure authentication using OpenShift OAuth for single sign-on. Import pre-built Kubernetes monitoring dashboards to visualize cluster resources.

**End of Week One Checkpoint:** Verify that all infrastructure components are accessible and healthy, that Grafana can query TimescaleDB successfully, that MinIO accepts file uploads, and that all components persist data correctly across pod restarts. Document the endpoints, credentials, and access methods for all services.

### Week Two: First Tekton Pipeline

Week two creates the first working Tekton pipeline for a single test scenario. This proves that the existing test framework can run successfully inside Tekton.

**Day One:** Create a basic pipeline YAML file with the minimum necessary tasks. Start with just git-clone and a simple task that runs `make ci-deploy`. Don't worry about metrics collection or cleanup yet, focus on proving the deployment works.

Create the necessary service accounts and RBAC roles for the pipeline to access the cluster and create resources in the rhdh-performance namespace. Configure workspace volume templates for sharing data between tasks.

**Day Two:** Test the basic pipeline by triggering it manually with the tkn CLI. Expect failures on the first few attempts. Common issues include permission errors when creating RHDH resources, secret mounting problems when accessing GitHub or Quay credentials, and workspace path mismatches where scripts expect files in different locations.

Debug each issue by examining pod logs, checking service account permissions, and adjusting the pipeline configuration. The goal is to get `make ci-deploy` to succeed, creating a functioning RHDH instance.

**Day Three:** Add the test execution task that runs `make ci-run`. This deploys the Locust operator and creates a LocustTest custom resource. Verify that Locust master and worker pods start correctly and execute the test scenario.

Monitor the test execution through Locust's web UI and verify that it completes successfully, generating the expected load against RHDH. Confirm that test metrics are being recorded by checking the Locust logs.

**Day Four:** Add the results collection task that runs the existing `ci-scripts/collect-results.sh` script. This generates the benchmark.json file in the workspace volume. Verify the file is created and contains the expected metrics by examining the task logs and workspace contents.

Add a task to upload benchmark.json to MinIO for archival. Test that artifacts are correctly stored and accessible through the MinIO console.

**Day Five:** Create the upload-to-timescaledb script and add it as a pipeline task. Test that metrics from benchmark.json are correctly parsed and inserted into the perf_results table. Query TimescaleDB directly to verify the data is present and correctly formatted.

Add a cleanup task that tears down the RHDH deployment and removes temporary resources. Verify that cleanup runs even if earlier tasks fail by using Tekton's finally clause.

**End of Week Two Checkpoint:** Run the complete pipeline end-to-end for the mvp test scenario. Verify that the test completes successfully, metrics appear in TimescaleDB, artifacts are stored in MinIO, and cleanup removes all temporary resources. Compare the benchmark.json output to recent Prow runs to confirm equivalent results.

### Week Three: Event-Driven Triggers

Week three adds automation through Tekton Triggers so that tests run automatically in response to GitHub events.

**Day One:** Create the EventListener, TriggerBinding, and TriggerTemplate resources. Start with a simple configuration that triggers on any push or pull request event without filtering. The template should create a PipelineRun with parameters extracted from the webhook payload.

Create a service account for the triggers with permissions to create PipelineRuns in the performance-testing namespace. Expose the EventListener via an OpenShift Route to make it accessible from the internet.

**Day Two:** Configure a GitHub webhook pointing to the EventListener route. Use a test repository or fork initially to avoid disrupting production workflows. Set the webhook to deliver push and pull request events.

Test the webhook by pushing a commit or opening a pull request. Verify that the EventListener receives the webhook and creates a PipelineRun. Debug any issues with webhook delivery, signature validation, or parameter extraction.

**Day Three:** Add CEL interceptors to filter and enrich webhook events. Filter to only trigger on pull requests to the main branch or on pushes to main. Extract metadata like PR number, commit SHA, and branch name for use in the pipeline.

Create the concurrency key based on PR number or branch name. This unique key will be used to identify related runs for automatic cancellation.

**Day Four:** Implement the automatic cancellation logic. Add a cleanup TaskRun that runs before the main PipelineRun. This task queries for existing PipelineRuns with the same concurrency key and cancels them using kubectl patch.

Test the cancellation by opening a pull request, waiting for the pipeline to start, then pushing another commit to the same PR. Verify that the first run is cancelled and the second run proceeds.

**Day Five:** Enable the webhook on the actual production repository. Monitor the first few webhook deliveries carefully to ensure they work correctly. Have both Prow and Tekton running in parallel, comparing results to build confidence.

Set up notifications for failed webhook deliveries or EventListener errors so issues can be detected quickly.

**End of Week Three Checkpoint:** Verify that pull requests automatically trigger Tekton pipelines, new commits to PRs correctly cancel old runs and start new ones, webhook deliveries are reliable with appropriate error handling, and results from Tekton runs match Prow runs for the same commits.

### Week Four: Periodic Jobs and Additional Scenarios

Week four adds scheduled testing and expands coverage to more test scenarios.

**Day One:** Create Kubernetes CronJob resources for periodic testing. Start with a daily run of the mvp scenario at 2 AM UTC to match the current Prow schedule. Configure the concurrency policy to Forbid to prevent overlapping runs.

Test the CronJob by temporarily adjusting the schedule to run within a few minutes. Verify that it successfully triggers the pipeline and that results are captured.

**Day Two:** Add CronJobs for other periodic scenarios like complex-rbac and search-catalog. Stagger the schedules so they don't all run simultaneously and overwhelm the cluster. For example, mvp at 2 AM, complex-rbac at 8 AM, search-catalog at 2 PM.

**Day Three:** Create pipeline variants for different test scenarios. Some scenarios might need different resource allocations or timeouts. Create separate pipeline definitions or use parameters to customize behavior based on scenario.

Test each scenario pipeline manually to verify it works correctly before enabling automatic triggers.

**Day Four:** Configure alerts in Grafana for common failure modes. Alert if no test results have been received in twenty-four hours, suggesting the scheduled tests aren't running. Alert if test p95 response time exceeds baseline by more than twenty percent, indicating a performance regression. Alert if test failure rate exceeds five percent, suggesting stability issues.

Set up notification channels to deliver alerts to Slack or email.

**Day Five:** Document the new system for the team. Create runbooks for common operations like triggering manual tests, debugging pipeline failures, and querying historical data. Update the repository README with instructions for the new workflow.

**End of Week Four Checkpoint:** All test scenarios are running on both Prow and Tekton in parallel, results are consistently similar between the two systems, scheduled tests run reliably without manual intervention, and the team is comfortable with the new tools and workflows.

### Week Five and Beyond: Optimization

Week five and beyond focus on optimization and addressing issues discovered during the first month of operation.

**Auto-Scaling Implementation:** Deploy the ClusterAutoscaler and MachineAutoscaler resources. Create dedicated MachineSets for test workloads with minimum zero replicas. Update all test workload pods with appropriate tolerations and affinity rules.

Monitor auto-scaling behavior closely for the first week. Check that nodes provision quickly enough when tests start, nodes terminate appropriately after tests complete, and spot instance interruptions are handled gracefully.

**Performance Tuning:** Based on observed resource usage, adjust pod resource requests and limits. Right-size components that are over or under provisioned. Optimize TimescaleDB queries and compression policies for query performance. Tune retention policies for artifacts based on actual access patterns.

**Dashboard Enhancement:** Create additional Grafana dashboards based on team requests. Add panels for specific metrics that prove valuable for debugging. Create comparison dashboards that show metrics for the same scenario across different RHDH versions.

**Migration Completion:** Once confidence is high in the Tekton-based system, decommission the Prow jobs. Remove job definitions from the openshift/release repository. Update documentation and team processes to reference only the Tekton system.

Plan a retrospective to discuss what went well, what could be improved, and lessons learned for future infrastructure migrations.

---

## Risk Assessment

### Technical Risks

**Risk: Auto-Scaling Latency Affects Test Reliability**

When nodes must be provisioned to run a test, there's a delay of two to five minutes. If tests are time-sensitive or have tight SLAs, this could be problematic.

*Mitigation:* For critical tests that must start immediately, maintain a minimum number of warm nodes rather than scaling to zero. The cost increase is modest compared to the benefit of guaranteed capacity. For less critical tests, accept the delay as a trade-off for cost savings. Monitor scale-up times and alert if they exceed acceptable thresholds.

**Risk: Spot Instance Interruptions Cause Test Failures**

Spot instances can be reclaimed by the cloud provider with two minutes notice. If this happens during a test run, the test will fail.

*Mitigation:* Configure automatic retry logic in Tekton so that failed PipelineRuns are automatically retried up to three times. Most interruptions won't repeat, so the retry succeeds. Monitor spot interruption rates and if they exceed acceptable levels (more than five percent of runs), consider switching to on-demand instances or using a different instance type with higher spot availability.

**Risk: TimescaleDB Performance Degrades with Large Datasets**

As metrics accumulate over months, query performance might degrade if not properly managed.

*Mitigation:* Implement aggressive compression policies that compress data older than seven days. Create continuous aggregates for common queries like daily p95 averages, reducing the need to scan raw data. Set up retention policies that delete very old raw data after one year, keeping only the aggregated summaries. Monitor query performance and optimize indexes as needed.

**Risk: Pipeline Cancellation Logic Incorrectly Cancels Valid Runs**

The automatic cancellation of obsolete runs relies on correctly identifying related runs by concurrency key. Bugs in this logic could cancel the wrong runs.

*Mitigation:* Implement comprehensive logging in the cancellation task showing exactly which runs are being cancelled and why. Set up alerts if more than one run per PR is cancelled, suggesting over-aggressive cancellation. Provide manual override capability to disable automatic cancellation if issues arise.

**Risk: Integration Points with External Systems Fail**

The system depends on GitHub webhooks, cluster autoscaler APIs, and cloud provider APIs. Failures in these external systems could break the CI pipeline.

*Mitigation:* Implement circuit breakers and fallback logic. If the EventListener is down, webhooks will fail but can be retried. If the autoscaler fails, maintain enough minimum nodes to run basic tests. If cloud provider APIs are slow, wait longer before timing out. Monitor integration points and alert on failures.

### Operational Risks

**Risk: Increased Operational Burden**

The new system has more components to manage compared to the Prow-based system where infrastructure was managed by another team.

*Mitigation:* Use managed services where possible. TimescaleDB, MinIO, and Grafana are all deployed via Helm charts with reasonable defaults requiring minimal tuning. Set up comprehensive monitoring and alerting so issues are detected automatically rather than requiring manual checking. Document common operational procedures in runbooks. Consider creating a rotation for infrastructure on-call responsibilities.

**Risk: Team Skills Gap with New Technologies**

The team must learn Tekton, TimescaleDB, and Grafana concepts that weren't necessary with the Prow-based system.

*Mitigation:* Invest in training during the migration period. Assign team members to become subject matter experts in specific components. Create internal documentation and examples. Schedule knowledge sharing sessions where team members present what they've learned. Leverage the fact that Tekton concepts are similar to the Prow/Tekton that's already familiar.

**Risk: Cost Overruns from Unexpected Usage**

Auto-scaling could lead to unexpectedly high costs if tests run more frequently than anticipated or if scaling limits are set too high.

*Mitigation:* Set hard limits on maximum node counts in the MachineAutoscaler configuration. Implement cost monitoring dashboards in Grafana that estimate spending based on node hours. Set up alerts if estimated monthly costs exceed budget thresholds. Review actual costs weekly for the first month and monthly thereafter.

### Migration Risks

**Risk: Results Don't Match Between Prow and Tekton**

If Tekton runs produce systematically different results than Prow runs, we can't confidently migrate.

*Mitigation:* Run extensive parallel testing for at least two weeks before cutting over. Compare not just the final metrics but also intermediate results to identify where differences arise. Investigate any discrepancies thoroughly before proceeding. If systematic differences exist, determine whether they're acceptable (different infrastructure characteristics) or concerning (bugs in the migration).

**Risk: Migration Takes Longer Than Expected**

Complex systems often have hidden dependencies that extend migration timelines.

*Mitigation:* Follow the incremental migration approach rather than attempting a big-bang cutover. Each week's deliverables are independently valuable, so delays in later weeks don't invalidate earlier work. Maintain Prow in parallel until full confidence is achieved, even if this extends the timeline. Budget extra time in week five and beyond for unexpected issues.

**Risk: Loss of Historical Data During Migration**

Horreum contains years of historical test data that might be difficult to migrate to TimescaleDB.

*Mitigation:* Plan to maintain Horreum in read-only mode indefinitely for historical reference. Don't attempt to migrate all historical data immediately. Instead, focus on getting new data into TimescaleDB correctly. Consider writing a one-time migration script for the most critical historical metrics, but don't block the migration on complete historical data migration.

### Mitigation Summary

The overall risk profile is moderate. The incremental migration approach significantly reduces risk by allowing validation at each step. The parallel operation period provides a safety net. The technologies chosen (Tekton, TimescaleDB, Grafana) are mature and well-documented, reducing the risk of encountering novel issues.

The highest risks relate to operational burden and team skills, which are manageable through training and documentation. Technical risks are largely mitigated through proper architecture choices and monitoring.

---

## Conclusion

This migration from OpenShift CI to a Tekton-based performance testing platform represents a strategic investment in infrastructure ownership and operational efficiency. The approach balances risk through incremental migration while delivering significant benefits in cost optimization, operational flexibility, and observability.

The key success factors are maintaining existing test scenarios and workflows to preserve domain knowledge, implementing auto-scaling aggressively to optimize costs from day one, investing in comprehensive monitoring and alerting to catch issues early, and allocating time for team training and knowledge building.

With approximately five weeks of focused implementation effort, the team can achieve a modern, cost-effective, fully self-service performance testing platform that provides superior capabilities compared to the current Prow-based system while reducing operating costs by fifty to seventy-four percent.

The migration sets the foundation for continued innovation in performance testing methodologies, better integration with development workflows, and proactive performance regression detection that helps maintain RHDH quality as the product evolves.
