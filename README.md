<h1 align="center">Hi, I'm Mahdi Akbari Zarkesh</h1>

<h3 align="center">Engineering Manager &middot; Hands-on Tech Lead &middot; Distributed Systems &amp; AI</h3>

<p align="center">I design systems for scale and still write the code, in Go and Python. Open to engineering manager and technical lead roles.</p>

<p align="center">
  <a href="https://mahdiakbarizarkesh.ir"><img src="https://img.shields.io/badge/mahdiakbarizarkesh.ir-2563eb?style=flat&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://www.linkedin.com/in/mahdiakbarizarkesh/"><img src="https://img.shields.io/badge/LinkedIn-0077b5?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:m_akbarizarkesh@yahoo.com"><img src="https://img.shields.io/badge/Email-1e293b?style=flat&logo=maildotru&logoColor=white" alt="Email" /></a>
  <a href="https://t.me/M_A_Z_1377"><img src="https://img.shields.io/badge/Telegram-0088cc?style=flat&logo=telegram&logoColor=white" alt="Telegram" /></a>
</p>

---

## Selected work

**[Alien Intellect](https://alienintellect.ai) · Jul 2025 to Dec 2026**

I led an AI agent platform from concept to private beta and owned its roadmap and architecture. In one month, I led the AI team through a full rewrite of the agent service. Five LangGraph contexts became one shared runtime on the Claude Agent SDK. I built persistent agent memory and retrieval-augmented generation (RAG) for a general-purpose agent, so users could carry context across chats and check answers against their documents.

I also built Skill Factory, an evaluation loop that takes an agent skill from draft to production. It cuts the cost and run time of agent tasks.

The engineering team grew from **2 to 11 in a year**. I introduced two-stage interviews with shared criteria, and gave each new hire a mentor, an architecture walkthrough and a first-week assignment. I co-designed an AI-native software development lifecycle to raise engineering productivity. We plan tests with QA before coding, and AI-assisted reviews run first with final approval by engineers. Every agent change needs production evidence on quality, cost and response time.

**Cafe Bazaar · Sep 2020 to Jul 2025**

- I designed the Go service for app updates and device compatibility. It processed data in memory and handled **10,000+ requests per second at peak**, with p99 latency under 70 ms and **99.9% uptime**. I also built the app-details backend, which called several microservices in parallel and kept pages loading when the ad service failed.
- I rewrote PySpark jobs in Scala and compared both versions' outputs for a week before switching. CPU use per job, measured in Grafana, fell to **about one-seventh of baseline**.
- Using domain-driven design, I merged microservices that depended on each other in business terms into single services. Average memory use fell **about 75%** and average response time **80%**, measured over one week before and after release.
- I designed a central A/B testing system for multiple teams. A shared library kept every user in the same group across **all Cafe Bazaar services**, without a network call.
- I designed the payment and wallet platform as a state machine, so invalid transitions could not happen, the system could recover from unexpected states, and support calls fell.
- I brought language models into the review workflow, cutting the time to answer user reviews from **about two days to under 15 minutes**.

---

## Tech stack

**Languages and frameworks**<br />
<img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
<img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
<img src="https://img.shields.io/badge/gRPC-244c5a?style=for-the-badge" alt="gRPC" />

**Data and messaging**<br />
<img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Redis-DD0031?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
<img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Kafka" />
<img src="https://img.shields.io/badge/Elasticsearch-007EC6?style=for-the-badge&logo=elasticsearch&logoColor=white" alt="Elasticsearch" />
<img src="https://img.shields.io/badge/Vector%20DBs-0f172a?style=for-the-badge" alt="Vector databases" />

**AI systems**<br />
<img src="https://img.shields.io/badge/AI%20Agents-0f172a?style=for-the-badge" alt="AI Agents" />
<img src="https://img.shields.io/badge/RAG-0f172a?style=for-the-badge" alt="RAG" />
<img src="https://img.shields.io/badge/LLM%20Evals-0f172a?style=for-the-badge" alt="LLM Evals" />
<img src="https://img.shields.io/badge/LangGraph-1c3c3c?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
<img src="https://img.shields.io/badge/Claude%20Agent%20SDK-d97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Agent SDK" />
<img src="https://img.shields.io/badge/MCP-0f172a?style=for-the-badge" alt="MCP" />

**Infrastructure**<br />
<img src="https://img.shields.io/badge/Kubernetes-326ce5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
<img src="https://img.shields.io/badge/Docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" />
<img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud" />
<img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="GitLab CI" />

---

## Writing

- [From Five Contexts to One: What Unifying a Production AI Agent Taught Me](https://mahdiakbarizarkesh.ir/blog/unifying-production-ai-agent)
- [Growing an engineering team from 2 to 11 while shipping OKTAI](https://mahdiakbarizarkesh.ir/blog/growing-a-team-and-reviewing-code)
- [Serving app updates at 10,000+ requests per second](https://mahdiakbarizarkesh.ir/blog/cafe-bazaar-update-service-at-10000-rps)
- [What changed when we merged services with domain-driven design](https://mahdiakbarizarkesh.ir/blog/cafe-bazaar-service-consolidation)
- [One A/B test standard across services](https://mahdiakbarizarkesh.ir/blog/one-ab-test-standard-across-services)
- [When is a production agent change done?](https://mahdiakbarizarkesh.ir/blog/when-a-production-agent-change-is-done)

More on the [blog](https://mahdiakbarizarkesh.ir/blog).

---

## Research

- **EdgeLinker: Practical Blockchain-Based Framework for Healthcare Fog Applications to Enhance Security in Edge-IoT Data Communications** &middot; IEEE CPSAT 2024, first author &middot; [10.1109/CPSAT64082.2024.10745419](https://doi.org/10.1109/CPSAT64082.2024.10745419) &middot; [arXiv:2408.15838](https://arxiv.org/abs/2408.15838)
- **Blockchain-Based IoT Framework with In-Depth Security Analysis and Performance Benchmarks for Real-World Healthcare Fog Applications** &middot; Scientia Iranica, Transactions D, 2025 &middot; [10.24200/sci.2025.66018.9798](https://doi.org/10.24200/sci.2025.66018.9798)
- **Energy-Aware Workflow Scheduling in Fog Computing Using a Hybrid Chaotic Algorithm** &middot; The Journal of Supercomputing (Springer), 2023 &middot; [10.1007/s11227-023-05330-z](https://doi.org/10.1007/s11227-023-05330-z)

---

## Talks and teaching

- **Cafe Bazaar's update service architecture** &middot; Sharif University Job Fair, 2024 &middot; [write-up](https://mahdiakbarizarkesh.ir/blog/bazaar-update-service-challenges)
- **Governance Models for Open Source Projects** &middot; Software Freedom Day Mashhad, 2023 &middot; [write-up](https://mahdiakbarizarkesh.ir/blog/software-freedom-day-mashhad)
- **Django and Go bootcamps at Quera** &middot; as a Cafe Bazaar instructor, 2024 &middot; [how I teach](https://mahdiakbarizarkesh.ir/blog/teaching-golang-python-bootcamps)

More on the [Research page](https://mahdiakbarizarkesh.ir/research/#talks).

---

## Selected repositories

- [userProfile](https://github.com/maze1377/userProfile) &middot; a gRPC user profile service in Go
- [pipeline-mips-verilog](https://github.com/maze1377/pipeline-mips-verilog) &middot; a five-stage, 32-bit MIPS processor in Verilog
- [CPP-object_oriented-tutorial-with-project](https://github.com/maze1377/CPP-object_oriented-tutorial-with-project) &middot; a C++ project for learning object-oriented programming
- [Pong-Client-Server-Monitor](https://github.com/maze1377/Pong-Client-Server-Monitor) &middot; a Python Pong game with a client, server and match monitor

---

<div align="center">
  <img height="170em" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=maze1377&theme=algolia" alt="GitHub stats" />
  <img height="170em" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=maze1377&theme=algolia" alt="Top languages by repository count" />
</div>
