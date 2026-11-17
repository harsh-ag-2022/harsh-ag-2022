# Harsh Agrawal
**AI & Software Engineering | B.Tech CS @ VIT (2026)**

[LinkedIn](https://linkedin.com/in/harsh-agrawal-4a3090230) | [Email](mailto:agrawalharsh.info@gmail.com)

I am an engineering student focused on developing production-ready artificial intelligence and machine learning solutions. I specialize in building secure, full-stack applications that translate complex data into actionable insights, with a strong emphasis on on-device inference, RAG pipelines, and privacy-first architectures.

### 🚀 Featured Projects

* **[AI-Powered Autism Screening & Companion App](https://autism-screener.vercel.app/)**
    * Privacy-first mobile application utilizing on-device machine learning (MobileViT-S, Wav2Vec2.0).
    * Features a custom conversational AI agent (LangChain) for personalized, explainable guidance.
    * *Stack: Flutter, LangChain, PyTorch, TFLite*

* **[Vision-Based AI Recipe Generator](https://github.com/harsh-ag-2022)**
    * End-to-end computer vision assistant automating recipe generation to reduce household food waste.
    * Real-time object detection processing live video feeds for ingredient identification.
    * *Stack: Python, YOLO, OpenCV*

### 💻 Technical Arsenal

* **Artificial Intelligence:** Large Language Models (LLMs), Computer Vision (YOLO), NLP, MLOps, On-Device ML.
* **Software Engineering:** Python, Java, JavaScript, C++, SQL, Next.js, FastAPI, Flutter/React Native.
* **Data & Infrastructure:** PostgreSQL, Vector Databases (FAISS), Web Scraping (Scrapy), Docker, Git.

### 📈 Experience Highlights
* **Cloudfinch Pvt Ltd:** Engineered a full-stack Knowledge Management System and an AI-driven search pipeline (RAG), reducing technical issue resolution time by 30%.
* **Bharat Petroleum (BPCL):** Automated critical market data extraction using Scrapy, processing 25,000 data points and saving 20 hours of manual aggregation weekly.
<!--
**harsh-ag-2022/harsh-ag-2022** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
<!--
### QNX / Qualcomm Integration Automation — Agentic AI & Integration Automation

- **Designed the agentic AI architecture for the QNX/Qualcomm Integration Automation solution**, defining how specialized automation and AI capabilities interact across patch discovery, repository analysis, dependency analysis, integration planning, conflict detection, conflict resolution assistance, code review, validation, and reporting.
- Developed the **orchestration architecture as the central coordination layer** between the developer\-facing VS Code interface, backend automation services, Git/Gerrit operations, integration workflows, and AI\-assisted capabilities, enabling individual components to operate as part of a controlled end\-to\-end integration process.
- Designed the orchestration layer to **dynamically coordinate deterministic tools and AI\-driven reasoning**, using conventional automation for predictable operations such as repository preparation, branch analysis, cherry\-picking, and validation while reserving AI/agentic capabilities for context\-heavy activities such as conflict analysis, resolution recommendations, and code review.
- Contributed to the evolution of the solution from a **linear automation pipeline toward an agentic workflow**, where integration state and tool outcomes determine the next action rather than relying exclusively on a predefined sequence of operations.
- Architected the workflow around **specialized responsibilities and clearly defined interfaces**, allowing repository operations, dependency analysis, integration execution, conflict analysis, validation, and AI reasoning capabilities to evolve independently while being coordinated through a common orchestration layer.
- Designed the orchestration strategy to **optimize AI usage by routing tasks according to complexity and determinism**, preventing unnecessary AI/model invocation for operations that could be reliably solved through Git, APIs, or Python logic and reserving model\-driven reasoning for scenarios where contextual understanding adds value.
- Established a **human\-in\-the\-loop agentic workflow for merge\-conflict resolution**, where automation detects and gathers conflict context, AI assists with analysis and proposed resolutions, and the developer remains responsible for reviewing and approving consequential source\-code changes.
- Designed the agentic workflow to provide AI with **targeted repository and integration context rather than unrestricted codebase access**, reducing unnecessary context processing and focusing reasoning on identified conflicts, affected code, relevant commits, and the specific integration problem.
- Developed the architecture for **AI\-assisted code review following integration or conflict resolution**, enabling changes to move through additional reasoning and validation stages instead of considering a successful cherry\-pick alone as sufficient evidence of integration correctness.
- Incorporated **confidence\-aware escalation and controlled decision points** into the proposed AI workflow, allowing uncertain or complex situations to be routed back to the developer rather than forcing autonomous modification of safety\- or integration\-critical software.
- Worked on the **technical implementation of the orchestration and backend layers**, translating the architecture into Python\-based services responsible for coordinating Git/Gerrit operations, repository validation, patch\-porting workflows, conflict handling, execution state, and interaction with the developer\-facing tooling.
- Defined the integration boundary between a **thin TypeScript/VS Code frontend and the Python orchestration backend**, keeping integration intelligence and workflow state in backend services while allowing developers to initiate workflows, inspect results, and interact with AI\-assisted conflict\-resolution processes directly from their development environment.
- Implemented and validated foundational automation including **branch comparison, missing/unmatched commit identification, repository validation, dry\-run cherry\-pick execution, and conflict detection**, providing deterministic tools that the higher\-level orchestration and agentic workflows can invoke.
- Designed the system so that **agentic capabilities augment rather than replace the existing engineering toolchain**, combining Python automation, Git/Gerrit, backend APIs, VS Code and AI\-assisted reasoning within a single integration workflow.
- Helped establish a phased architecture in which **deterministic integration automation forms the reliable foundation and agentic AI is layered on top for higher\-complexity decision support**, reducing implementation risk and making AI adoption incremental and testable.
- Designed the overall solution with **modularity, traceability, rollback, controlled execution, and human review** as architectural requirements, making agent/tool actions observable and keeping consequential integration decisions auditable rather than creating an opaque autonomous agent.

### Impact & Engineering Outcomes

- **Transformed a traditionally manual integration problem into an orchestrated automation and agentic\-AI architecture**, covering activities from patch and repository discovery through integration execution, conflict handling, AI\-assisted review, validation, and reporting.
- Progressed the work across the **complete engineering lifecycle: understanding the existing integration process → requirements decomposition → architecture development → orchestration design → AI workflow design → backend implementation → Git workflow implementation → validation and iterative optimization**.
- Established an architecture aimed at reducing effort in a process where **pre\-integration activities were estimated at approximately 2–4 weeks and the broader integration lifecycle at 1–3 months**, targeting repetitive discovery, preparation, analysis, and porting activities for automation while retaining human control over complex engineering decisions.
- Reduced the amount of work requiring AI reasoning by **separating deterministic and non\-deterministic tasks at the architecture level**, creating a more efficient approach in which Git/Python automation handles predictable operations and AI resources are concentrated on activities such as conflict reasoning and contextual code analysis.
- Reduced unnecessary model context by designing **targeted context generation around identified files, conflicts, commits, dependencies, and integration state**, rather than requiring an AI assistant to repeatedly analyze an entire repository.
- Created a **reusable orchestration foundation** capable of supporting additional integration agents, validation steps, review mechanisms, and automation services without requiring the complete workflow to be redesigned.
- Improved **developer control and safety of AI\-assisted software integration** by keeping merge\-conflict resolution human\-in\-the\-loop and positioning AI as an engineering assistant that analyzes and recommends rather than autonomously committing potentially unsafe changes.
- Established a technical foundation for measuring further impact through **integration lead time, automated integration steps, conflicts automatically classified, AI escalations versus successful recommendations, model/context utilization, validation pass rate, and developer intervention per integration**.



### Billing Automation using RTC/EWM — Additional Impact & Outcomes

- **Converted a manual billing\-data preparation problem into a structured automation pipeline**, defining how RTC/EWM work\-item data should move from retrieval through filtering, project\-scope identification, MCR mapping, task\-level mapping, grouping, and final reporting.
- Reduced the need for **manual collection and reconciliation of engineering work\-item information** by designing automated retrieval of relevant RTC attributes including ownership, project/team area, iteration, project scope, resolution information, parent relationships, and work\-item metadata.
- Designed a **batch\-oriented RTC data\-processing approach** instead of repeatedly querying information on a per\-user basis, providing a more scalable foundation for processing work items across teams and billing cycles.
- Accounted for **work\-item reassignment and organizational changes** in the data\-processing design, reducing the risk of billing information being incorrectly attributed solely on the basis of the work item's current owner.
- Established a clear **Project Scope → MCR ID → Task ID** mapping concept for transforming engineering activity data into billing\-relevant information, creating a traceable relationship between source RTC records and downstream billing outputs.
- Progressed the solution from requirements and feasibility analysis into a **working collaborative implementation**, with development managed through feature branches, pull requests, peer testing, fixes, and controlled merging.
- Identified and tested **real RTC integration constraints**, including authentication, TLS/certificate handling, configuration context, custom attributes, and organization\-specific RTC schemas, moving the project beyond a conceptual prototype toward an implementation grounded in the actual enterprise environment.
- Improved maintainability by treating billing automation as a **data\-processing and rules problem rather than a collection of hard\-coded manual steps**, allowing retrieval, mapping, transformation, and reporting logic to evolve independently.
- Created a technical foundation for **repeatable billing\-cycle execution**, where the same rules and mappings can be applied consistently across successive cycles instead of manually rebuilding the analysis each time.
- The resulting architecture provides a pathway for measuring future business impact through **manual hours saved per billing cycle, number of RTC work items processed automatically, mapping accuracy, exception rate, and reduction in manual corrections** once production usage data becomes available.

### RTC/EWM Workflow Monitoring & Intelligent Automation — Additional Impact & Outcomes

- Conducted a **technical feasibility study before implementation**, evaluating multiple integration approaches including Python, RTC Reportable REST APIs, OSLC, Power Automate, and Microsoft Teams Workflows, helping avoid premature commitment to an architecture before authentication, API, deployment, and data\-access constraints were understood.
- Designed a modular monitoring solution separating the **RTC client, rule\-processing engine, working\-time calculation, persistent state/deduplication, scheduling, and Microsoft Teams notification layers**, reducing coupling between business rules and external systems.
- Extended the monitoring logic beyond simple elapsed\-time alerts by accounting for **working hours, workflow\-state transitions, reopened work items, configurable thresholds, scheduling, and duplicate\-notification prevention**, addressing operational edge cases that could otherwise create inaccurate or repeated alerts.
- Introduced **SQLite\-based state tracking and deduplication** to make monitoring state persistent between executions and prevent the system from repeatedly notifying users about the same condition.
- Designed thresholds and business rules to be **configuration\-driven rather than embedded directly in implementation logic**, allowing monitoring behavior to be changed without significant code modifications.
- Identified production\-critical dependencies including **RTC authentication, API/schema discovery, credential management, corporate network/proxy access, team filtering, persistent state, scheduling, and deployment**, providing a clearer implementation path and reducing downstream integration surprises.
- Designed Microsoft Teams notifications as a **separate delivery layer using Workflows/Adaptive Cards**, creating the possibility of reusing the underlying RTC monitoring and rule engine with different notification channels in the future.
- Established measurable operational metrics that can be collected after deployment, including **number of monitored work items, threshold violations detected, duplicate alerts suppressed, average detection latency, and manual monitoring effort avoided**.

### Overall Automation & AI Engineering Impact

- Demonstrated an ability to work across the **full automation solution lifecycle: understanding an existing manual process → gathering and decomposing requirements → evaluating feasibility → designing architecture and data flow → implementing technical components → testing integration behavior → planning AI\-assisted extensions**.
- Applied **AI selectively rather than treating it as a replacement for deterministic automation**, using conventional Python/Git/API automation for predictable operations while positioning AI for context\-heavy activities such as conflict analysis, resolution assistance, and code review.
- Designed automation systems with emphasis on **human\-in\-the\-loop governance, modularity, auditability, error handling, configuration\-driven behavior, and controlled execution**, particularly important for software\-integration workflows where incorrect automated changes can affect multiple repositories and downstream components.
- Built practical experience combining **Python, Git/Gerrit, RTC/EWM, REST/OSLC APIs, backend service architecture, VS Code extension concepts, SQLite, Microsoft Teams Workflows, Power Automate, CI/CD, testing, and AI\-assisted engineering workflows** to address real engineering\-process automation problems.
- Developed experience working not only at the implementation level but also at the **system\-design and requirements level**, converting loosely defined engineering pain points into technical architectures, modules, interfaces, phased implementation plans, validation strategies, and measurable deliverables.

<!--
