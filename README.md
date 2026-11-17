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
1. Tech stack
Layer	Technology / approach	Role
Developer interface	VS Code extension, TypeScript	Initiates integration flows, surfaces status/conflicts, and keeps AI-assisted resolution inside the developer workflow
Core backend	Python	Implements integration logic, orchestration, repository operations, validation, and context preparation
API boundary	REST / FastAPI-style services	Separates the thin VS Code frontend from orchestration and integration logic
Source control	Git + Gerrit	Patch retrieval, branch analysis, cherry-picking, conflict detection, repository state and commit analysis
Agentic layer	GitHub Copilot Chat / LLM-assisted reasoning	Analyzes complex merge conflicts and supports code-review/reasoning tasks
Context generation	Python-based targeted context builder	Packages defect/conflict details, affected code, commits, Git state and relevant surrounding context for AI
Deterministic tools	Git CLI + Python services	Handles repository operations that do not require model reasoning
Validation	Dry-run cherry-pick + Git validation + project-specific testing	Determines whether integration succeeds before AI/human escalation
Configuration	YAML/config-driven workflow concepts	Keeps repository/project/workflow configuration outside orchestration logic
State / persistence	Backend workflow state	Tracks integration stage, outputs, failures and next actions

The important resume/interview point is that the LLM was only one component of the system. Most of the architecture concerned deciding how the AI interacted with deterministic engineering tools.

2. High-level agentic architecture

Conceptually, your architecture looked like:

VS Code / Developer

↓

Orchestration Layer

↓

Integration Workflow / State Machine

↓

Tool & Service Layer

Gerrit/Patch discovery
Repository analysis
Branch comparison
Dependency analysis
Workspace management
Cherry-pick engine
Conflict detector
Context builder
Validation

↓

Decision

Deterministic path

Git/Python operation succeeds
 → validate
 → report result

Agentic path

Conflict/complex condition detected
 → collect targeted context
 → AI reasoning / Copilot-assisted analysis
 → developer reviews proposed resolution
 → approved modification
 → re-validation

Escalation path

Insufficient context / complex conflict / uncertain result
 → stop autonomous workflow
 → developer intervention

That separation is probably the most important architectural decision you made.

3. Orchestration layer

Rather than having the VS Code extension independently invoke Git commands, repository analysis, AI, etc., you moved the intelligence into a central backend orchestration layer.

Conceptually:

Request

→ Orchestrator
 → determine current workflow state
 → invoke appropriate tool/service
 → inspect result
 → determine next step
 → update state/context
 → continue / invoke AI / require human intervention / terminate.

So the orchestrator was responsible for questions such as:

What stage of integration are we currently in?
Which repository does this patch belong to?
What source/target branches are involved?
Are dependent commits missing?
Can the cherry-pick be performed normally?
Has a conflict occurred?
Is AI reasoning actually necessary?
What context should be supplied to AI?
Does the result require developer approval?
What validation must run afterward?
Can execution continue or should it stop?

This is what makes the design meaningfully agentic/orchestrated, rather than simply adding an LLM call to an automation script.

4. Key design decision: deterministic first, AI when necessary

One of your strongest technical decisions was:

Do not use an LLM for something that Git or deterministic Python logic can answer reliably.

For example:

Deterministic

Python/Git handles:

repository detection
commit lookup
branch comparison
workspace creation
branch checkout
missing commit identification
cherry-pick execution
conflict detection
repository status
file identification
validation commands
AI reasoning

The LLM/Copilot layer is useful for:

understanding why conflicting changes differ
analyzing intent across conflicting implementations
reasoning about surrounding code
suggesting conflict-resolution strategies
assisting developers with difficult merge conflicts
reviewing an integration result for contextual problems

This has several benefits:

Lower model usage + smaller context + greater determinism + easier debugging + lower hallucination risk.

It is a strong AI-system design decision because you weren't trying to make the entire workflow “AI-powered.”

You were determining where AI actually adds value.

5. Context engineering

Another technically important part of your implementation was controlling what information was sent to the AI.

You explicitly moved away from the concept of:

"Let Copilot search/analyze the repository."

Instead, deterministic tooling first identifies the relevant area.

For example:

Integration fails

→ Git detects conflicting files

→ backend identifies:

source commit
target branch
conflicting files
Git conflict markers
relevant diff
surrounding implementation
commit metadata

→ context builder produces a focused problem description

→ AI receives only the relevant context

rather than an entire repository.

This makes your work relevant to context engineering, not merely prompt engineering.

The principle becomes:

Use deterministic retrieval to reduce the AI reasoning space before invoking the model.

That reduces tokens/context size and makes the AI's task far more constrained.

6. Human-in-the-loop architecture

You also made a deliberate design decision that Copilot would not autonomously resolve and commit merge conflicts.

Instead:

Conflict detected

→ backend gathers evidence/context

→ Copilot Chat assists with reasoning

→ developer reviews proposed change

→ developer accepts/modifies/rejects

→ automation resumes

→ validation executes

This matters because integration conflicts can reflect:

architectural changes
changed interfaces
modified APIs
different branch evolution
dependency changes
safety-relevant behavior

A syntactically correct resolution can still be semantically wrong.

Therefore your agentic model was fundamentally:

AI recommends → human decides → deterministic tools validate.

That's a strong engineering story.

7. Thin frontend / intelligent backend

Another architectural decision was keeping the TypeScript VS Code extension thin.

The extension should largely handle:

workflow initiation
user input
progress/status
displaying analysis
showing conflicts
developer interaction

while the Python backend owns:

Git/Gerrit operations
workflow state
integration logic
context preparation
validation
orchestration

So instead of:

VS Code extension = entire application

you designed:

VS Code UX

↕ REST/API contract

Python orchestration platform

↕

Git/Gerrit + Integration services + AI

That separation allows the backend to evolve independently of the UI and keeps integration logic testable outside VS Code.

8. Agent/tool specialization

The architecture also naturally decomposed the integration problem into specialized capabilities instead of one huge AI agent.

Conceptually these capabilities were:

Repository / Patch Analysis

Determines repositories, commits, branches and patch relationships.

Dependency Analysis

Determines prerequisite commits or missing dependencies.

Integration / Cherry-pick

Executes controlled Git operations.

Conflict Analysis

Collects and structures conflict information.

AI reasoning

Analyzes cases where deterministic logic is insufficient.

Validation

Checks whether the resulting integration is viable.

Orchestrator

Coordinates all of the above.

That is a more scalable architecture than a single agent receiving:

“Integrate this patch.”

The orchestration layer controls which capability gets invoked and when.

9. Optimization philosophy

This is worth explicitly mentioning in interviews because it's different from ordinary AI integration.

Your optimization happened at workflow level, not just prompt level.

You were optimizing:

1. Tool routing

Use Git/Python when the answer is deterministic.

2. AI invocation

Call AI only for reasoning-heavy scenarios.

3. Context

Pass only relevant files/diffs/commits.

4. Human involvement

Escalate consequential decisions instead of blindly automating them.

5. Modularity

Keep agents/services individually replaceable.

6. Failure handling

Treat errors and conflicts as workflow states rather than uncontrolled exceptions.

This turns the project into an AI systems engineering problem, not just an LLM integration problem.
<!--
