<div align="center">
  <img src="assets/banner.svg" alt="IMBAZYX — Digital Project &amp; AI Operations Manager" width="100%">
</div>

<p align="center">
  <a href="https://t.me/imbazyx"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40imbazyx-22D3EE?style=for-the-badge&logo=telegram&logoColor=05070D&labelColor=0D1320"></a>
  <a href="https://h3363t.online"><img alt="Unclavix" src="https://img.shields.io/badge/Project-Unclavix-8B5CF6?style=for-the-badge&labelColor=0D1320"></a>
  <a href="README.ru.md"><img alt="Русская версия" src="https://img.shields.io/badge/Русский-версия-22D3EE?style=for-the-badge&labelColor=0D1320"></a>
</p>

## Introduction

I organize the development of digital products with AI tools and AI agents.

I take a product idea, define what it has to do, break the work into tasks with clear dependencies, coordinate the AI agents that implement those tasks, and review the result against the original requirements before it is accepted.

I do not write the source code myself. My work is the management structure around the code: requirements, decomposition, coordination, verification and acceptance.

I have two university degrees and a background in coordinating people and operational processes. I am preparing for international work. Russian version: [README.ru.md](README.ru.md).

## Professional Profile

- **Education:** Social Pedagogy (2008) and Management (2021).
- **Operational background:** social institutions, hotel and restaurant operations, work in a school and a children's home, order management and logistics.
- **Current focus:** AI-assisted digital product development — requirements, task decomposition, agent coordination, quality review and acceptance.
- **Practical experience:** organizing parallel work of 5–10 AI agents with a separate observer agent reviewing their output.

I am not a professional software developer and I do not present myself as one. What I bring is the ability to turn an idea into an organized, structured and functional digital product through requirements management, AI agent coordination, process control and result validation.

## Core Competencies

**Project and product management**

- Requirements definition and documentation
- Task decomposition and acceptance criteria
- Dependency tracking across parallel workstreams
- Project planning and progress control
- Prioritization and scope decisions
- Delivery and acceptance management

**AI operations**

- Coordination of 5–10 AI agents working in parallel
- Task specification for agent-driven implementation
- Organization of independent AI-assisted review
- Evaluation of validation reports
- Multi-agent workflow design

**Operations and coordination**

- Team coordination (10 staff in hotel operations)
- Order management and logistics coordination
- Customer and partner communication (cold and warm calls, email campaigns)
- Process organization, documentation and quality control

## AI Project Management Methodology

**1. Requirements.** I define the goals, purpose, required functionality, constraints, priorities and expected results of the project. I use AI tools to refine requirements and prepare documentation, but the decisions stay with me.

**2. Option analysis.** AI proposes implementation options. I analyze them, choose the preferred direction and make the project-level decision. I do not claim to perform professional software design at a developer level — I evaluate the options and select.

> I define product requirements, evaluate AI-proposed technical approaches, select the preferred direction and make project-level decisions.

**3. Decomposition.** The project is split into tasks. Each task gets a purpose, requirements, dependencies, expected result and acceptance criteria. All tasks live in one centralized list, so the whole scope is visible in one place.

**4. Agent coordination.** Separate AI agents work in parallel on separate tasks or workstreams. I set the task boundaries, sequence them by dependency and track that the interfaces between tasks stay consistent with what was agreed in the requirements.

**5. Independent review.** A separate observer agent analyzes the output of the working agents: compliance with the requirements, connections between components, errors, implementation quality, possible weaknesses and whether the stated conditions were met. This review is a control step, not a guarantee: it reduces risk, it does not prove that a product is free of all errors or vulnerabilities.

> I organize independent AI-assisted reviews, coordinate testing, evaluate validation reports and manage the acceptance process.

**6. Testing and acceptance.** When a task is delivered I organize functional checks and testing, run the automated checks the project provides, analyze the results, send problems back for correction and give final acceptance. The decision is based on reports and verification results, not on trust. After acceptance the next iteration starts from the requirements again.

```mermaid
flowchart LR
  A[Requirements] --> B[Option analysis]
  B --> C[Decomposition]
  C --> D[AI agent coordination]
  D --> E[Implementation by agents]
  E --> F[Independent review]
  F --> G[Testing]
  G --> H[Acceptance]
  F -->|issues found| D
  G -->|rework| D
  H --> A
```

## Featured Project — Unclavix

<a href="https://h3363t.online"><img src="assets/card-unclavix.svg" alt="Unclavix — AI-assisted product development case study" width="100%"></a>

**Unclavix is an independently initiated messenger and social communication platform developed through AI-assisted software development workflows. Work started in March 2026.**

The project site may lag behind this description; where it differs from the statements below, the statements below are correct.

I manage the project from the product and management perspective: defining requirements, evaluating proposed solutions, prioritizing functionality, coordinating AI agents, organizing implementation tasks, reviewing validation reports and managing product acceptance.

The project demonstrates my ability to organize and coordinate the development of a complex digital product using AI-powered tools without personally writing the source code.

The platform is currently functional and undergoing testing, with ongoing development and additional features planned.

**Confirmed functionality**

- Personal messages
- Social feed
- Voting
- Communities
- User connections
- User profiles

Video calls are not implemented yet.

**Status:** working product, undergoing testing and in ongoing development. Closed, invite-only network. No claims are made about commercial operation, user numbers, revenue or audience size.

**My role**

- Initiated the project and defined its concept
- Formed the requirements
- Made the decisions on development direction
- Organized the technical implementation with AI
- Coordinated task execution
- Organized testing
- Checked results against the requirements
- Managing product development on an ongoing basis

The project demonstrates AI-assisted digital product management, not personal software engineering.

## Other Projects

<a href="https://github.com/imbazyx/OpenFlux"><img src="assets/card-openflux.svg" alt="OpenFlux — tunnel over document-collaboration services" width="100%"></a>

**OpenFlux — tunnel over document-collaboration services**

- **Purpose:** connectivity for networks where an ordinary VPN is blocked.
- **Scope:** Android and Windows clients sharing one interface; exit-node operator build; per-app routing; in-app updates.
- **Status:** released builds, maintained fork. Upstream license GPL-3.0.
- **Role:** project organization, requirements and release coordination. The client interface comes from [meepo161](https://github.com/meepo161) and is used with the author's agreement; the core comes from [p1neappleXpress](https://github.com/p1neappleXpress) and parts of the protocol from [damnurmum](https://github.com/damnurmum). The core and protocol upstreams are GPL-3.0; the client interface is used with the author's agreement. Credits are recorded in the repository. I do not claim authorship of the upstream code.

<a href="https://github.com/imbazyx/openwrt-netctrl"><img src="assets/card-netctrl.svg" alt="OpenWrt NetCtrl — web panel for a fleet of routers" width="100%"></a>

**OpenWrt NetCtrl — web panel for a fleet of routers**

- **Purpose:** one web panel for a fleet of OpenWrt routers.
- **Scope:** real-time metrics, router map, SSH terminal in the browser, LuCI auto-login, metric history, UCI snapshots, configuration push, Telegram alerts, router agent, groups and tags, database backup.
- **Status:** working panel, deployed as a Docker container built from the Dockerfile in the repository.
- **Role:** project organization, requirements, task decomposition and acceptance of the delivered implementation. The implementation was produced with AI tools and reviewed against the requirements.

**OpenWrt NetCtrl Android — [imbazyx/openwrt-netctrl-android](https://github.com/imbazyx/openwrt-netctrl-android)**

- **Purpose:** native Android wrapper around the same panel — a login screen plus a WebView, so the interface updates without a new APK.
- **Status:** release v1.1.0.
- **Role:** project organization, requirements and acceptance.

## AI Tools & Workflow

The tools below are the execution layer. They are not the subject of the work; the management model around them is.

| Tool | Role in the workflow |
|---|---|
| ChatGPT | Requirements discussion, project framing, review of specifications, documentation |
| Claude Code | Implementation of scoped tasks by an AI coding agent under review |
| Qwen Code | Alternative implementation agent for separate task streams |
| DeepSeek Harness | Agent orchestration and tooling for agent-driven tasks |

A task is written as a specification, split into steps with explicit dependencies, assigned to an agent, then reviewed against the specification. A result is accepted only after it is compared with the original requirements. Findings are written down so that the next task starts from verified facts instead of assumptions.

This model does not claim that I write source code, review it line by line, or make architectural decisions on my own. Architecture options are proposed by the AI tools (and, for OpenFlux, by the upstream authors); I select, sequence and accept them against the product requirements.

## Professional Experience

**Independent digital project management — present**
Own digital products built with AI tools. Flagship project: Unclavix.

**DONMAF — Manager**
Order management, logistics coordination and operations management: cold calls, warm calls, email campaigns, communication with drivers, order support and control of the process from order intake to the delivery of small architectural forms.

**YouTube — content creator and streamer**
Content creation and live streaming on a YouTube channel.

**Children's Home No. 3, Taganrog — Social Educator, Educator**
Three years. Work with children in a children's home.

**School No. 29, Taganrog — Teacher**
One year.

**Hotel Malikon, Taganrog — Assistant Administrator**
January – April 2010. Coordinated 10 staff: one receptionist, three housekeepers and a restaurant team of two cooks and four waiters. Organized daily work processes and controlled service quality.

**Military service — completed.**

**Social shelter, Taganrog**
Work with children in a social institution.

## Education

- **Master's Degree in Management** — Southern Federal University (SFedU), Taganrog, 2021. Specialization: Political Management.
- **Specialist Degree in Social Pedagogy** — Taganrog State Pedagogical Institute (TGPI), 2008.

## Languages

- **Russian** — native (professional working language)
- **English** — learning; not yet at working level. All professional communication is currently in Russian.

## Career Interests

**Primary targets:** AI Project Coordinator, Digital Project Coordinator, AI Operations Coordinator, Project Coordinator, Digital Product Coordinator.

**Secondary targets:** Operations Coordinator, Business Process Coordinator, Logistics Coordinator, Administrative Coordinator, Junior Project Manager.

**Sectors:** IT, EdTech, digital transformation, operations, logistics, hospitality management, administrative management, international service companies.

**Conditions:** open to office, remote and hybrid work; ready to relocate; open to a Russian-speaking company abroad or an international team where the working communication is Russian; willing to learn the local language; open to starting below my current level; open to different industries.

**Relocation note:** relocation abroad requires a work permit and visa sponsorship from the employer.

## Contact

- Telegram: [@imbazyx](https://t.me/imbazyx)
- Unclavix: [h3363t.online](https://h3363t.online)

<sub>Unclavix is developed for research purposes.</sub>
