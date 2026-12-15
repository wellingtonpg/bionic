<h1 align="center" style="border-bottom: none">
    <img alt="Bionic" src="docs/images/bionic-logo.png" width="400"><br>Bionic
</h1>

<p align="center"><b>Safe, automatic incident remediation for production systems.</b></p>

Bionic is an open-source incident remediation platform. It receives alerts from your monitoring tools, runs workflows that fix the problem on the affected systems, and verifies after every step that the fix worked. When a fix does not work, or a step is too risky to run unattended, Bionic stops and pages an engineer with a full report of what it found and what it did.

> [!WARNING]
> Bionic is in early development. The workflow engine has been selected and the first adapter for collecting failure signals has been built. Development currently takes place in private repositories, and the code will be published here with the first release. The release date will be announced later. Bionic is not ready for production use.

The features that distinguish Bionic from plain automation are:

* **Verified remediation:** every action has preconditions and a post-condition that must hold before the workflow continues
* **Safe stop and rollback:** failed verification halts the workflow, rolls back where possible and escalates to a human
* **Bounded actions:** each action declares what it may change and how many systems it may affect
* **Human approval** for high-risk steps
* **Bring your own tools:** integrates with the alerting, incident and compute systems you already run
* **Workflows as code:** teams write, review and reuse resolution workflows for their own systems
* **Full audit trail:** every signal, decision, action and result is recorded and reported

## Why Bionic?

Most incidents are still resolved by hand: an engineer is paged, compares data across several tools, applies a fix and watches to see whether it worked. That is slow and error-prone. Many of the largest recent outages were caused by a change or an automated action that nobody checked or contained, among them AT&T in February 2024, CrowdStrike in July 2024 and AWS us-east-1 in October 2025. Meanwhile, the maximum life of a TLS certificate is dropping to 47 days, and AI-assisted development is shipping changes faster than ever. Automation is necessary, but only if it is **safe**.

See [docs/motivation.md](docs/motivation.md) for the full background.

## Architecture overview

```mermaid
flowchart LR
    Telemetry["📡 Telemetry"]
    User(("👤 User"))
    PagerDuty["🚨 PagerDuty"]

    subgraph Bionic["Bionic"]
        direction TB
        Core["⚠️ Bionic core<br/>(Data Collection + Workflow Engine)"]
        Reporting["⚙️ Reporting Workflow"]
        Resolution["⚙️ Resolution Workflows"]
        Core --- Reporting
        Core --- Resolution
    end

    subgraph External["External Systems"]
        direction TB
        Ticketing["Incident / Ticketing"]
        Schedulers["Schedulers"]
        Compute["Compute Platforms"]
        Storage["Storage APIs (e.g. HDFS)"]
    end

    Telemetry -- "❗ Alert" --> Core
    Core <--> External
    Reporting -- "📄 Report" --> User
    User -- "Manage workflows" --> Resolution

    Core --> Resolved{"Alert<br/>resolved?"}
    Resolved -- "Yes" --> Done["🎉 Resolved"]
    Resolved -- "No" --> PagerDuty
    PagerDuty -- "❗ Alert" --> User
```

1. **Telemetry** raises an alert and sends it to Bionic.
2. The **workflow engine** matches the alert to a resolution workflow and runs it.
3. Workflow steps act on **external systems**, such as incident and ticketing tools, job schedulers, compute platforms and storage APIs. Each step reads state, acts, then reads state again to verify the result.
4. If the alert is **resolved**, the incident is closed without paging anyone. If it is **not resolved**, or a safety check failed, Bionic stops and PagerDuty pages the on-call engineer.
5. Either way, the **reporting workflow** sends the user a summary of what was investigated and done, so an engineer who is paged starts with context.
6. Users **manage the resolution workflows** through the dashboard.

### Components

| Component | Description |
|---|---|
| 🔍 **Data Collection** | Adapters that receive alerts and signals from monitoring, logging and incident tools (PagerDuty, Splunk and New Relic first) and normalise them into a common incident model. |
| 📊 **Reporting** | Records what was investigated, what was decided, which actions ran and what each verification showed. The report goes to the user whether the incident was resolved or escalated. |
| ⚙️ **Workflow Engine** | Runs resolution workflows (rules, actions and safety checks for each incident type) and reporting workflows. Built on an existing open-source workflow engine. |
| 🖥️ **Dashboard** | Lets users browse incidents and reports and create, review and manage workflows. |

### Initial incident types

| Incident type | Remediation |
|---|---|
| Faulty change | Correlate the alerts with a recent deployment or configuration change, roll it back, and confirm that error rates return to normal. |
| Expiring TLS certificate | Track expiry dates, renew well ahead of time, and confirm the new certificate is served and connections succeed. |
| Regional failure | Move traffic away from an unhealthy region only after confirming that the target region has the capacity to take it. |
| Failed data-processing job | Diagnose and retry or reconfigure failed Apache Spark jobs. |
| Resource limits | Adjust resource limits in a controlled way, so services get the capacity they need without starving the systems they share. |

## Install

There are no releases yet. Development is under way in private repositories, and the release date will be announced later. Install instructions, container images and build-from-source steps will be added here with the first release.

## Roadmap

| Phase | Goals |
|---|---|
| **1. Foundation** | Adapt the workflow engine for remediation. Build adapters for PagerDuty, Splunk and New Relic, plus workflows and safety checks for the first 5 incident types and the reporting channel. Publish the first open-source release and start pilots with early adopters. |
| **2. Proven results** | Grow the library to 20+ incident types, prioritised by real incident data. Welcome outside contributors and publish measured results. |
| **3. Wider adoption** | Broader adoption, with a focus on critical sectors. Move the project to a neutral open-source foundation such as the [CNCF](https://cncf.io), so that no single company controls it. Publish training material for engineers. |

Success is measured against each adopter's incident history from before Bionic was enabled. The measures are the share of incidents resolved without an engineer, the reduction in time before the first remediation step, and **zero automated steps that make an incident worse without being detected and stopped**.

## Get involved

Bionic is an open-source project and contributions are welcome, including ideas for incident types, safety checks and integrations. Many useful contributions do not require any coding. Open an issue to start a discussion.

## License

To be defined.
