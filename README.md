# Hi, I'm Zach 👋

<a href="https://ai.engineer/speakers/zach-blumenfeld"><img align="right" src="assets/ai-engineer-new-york.webp" width="34%" alt="Zach speaking at AI Engineer New York"></a>

[LinkedIn](https://www.linkedin.com/in/zachblumenfeld/) · [Talks at AI Engineer](https://ai.engineer/speakers/zach-blumenfeld)

**I’m working on reliable AI systems that amplify your expertise while preserving ownership and agency.**

I’m an AI Research Engineer at [Neo4j](https://neo4j.com/). We help customers capture their knowledge in graphs so they can build more accurate, explainable AI.

My job has changed a few times since I joined in 2021, but a lot of it still comes down to helping developers build things with Neo4j and making sure they enjoy doing it.

My latest project, [**AIP (Agent Instruction Protocol)**](https://aipgraph.org/), aims to standardize governance and reliability for autonomous agent workflows. It lets you capture your procedural knowledge in a graph any agent can follow. The procedure is portable like a skill, enforced like code, and 100% auditable by default. Individuals and teams can specify which steps an agent must follow and where it can use its judgment.

You can run the same procedure with any agent through the CLI, MCP or the SDK. AIP records every step so you can see what happened, learn, and improve over time.

## Selected projects and research

- [**AIP (Agent Instruction Protocol)**](https://aipgraph.org/) · An open standard for reliable, governed agent workflows via *graph programming*. [Website](https://aipgraph.org/) · [Code](https://github.com/zach-blumenfeld/aip) · [AI Engineer talk on graph engineering](https://www.youtube.com/watch?v=g_NgCLTibiM) · [VLDB workshop paper](https://vldb.org/2026/Workshops/VLDB-Workshops-2026/Agents%2BGraphs/AgentGraph26-4.pdf)
- [**An open child safety guardrail (via AIP)**](https://aipgraph.org/blog/child-safety-kora/) · I want parents, schools, developers and regulators to help shape the rules chatbots follow. Anyone can read these rules and suggest changes. I used the audit trail to [trace failures back to individual checks](https://aipgraph.org/blog/child-safety-kora/details/#graph-queries).
- [**AI on Your Lakehouse**](https://graphacademy.neo4j.com/courses/workshop-lakehouse) is a hands-on workshop for learning how to build your first lightweight knowledge layer on top of a lakehouse using agentic coding patterns and a car repair chain as an example. [Code](https://github.com/zach-blumenfeld/genai-workshop-lakehouse) · [Recording](https://www.youtube.com/watch?v=kRkcNOsRyYg)
- [**Knowledge Index**](https://github.com/zach-blumenfeld/knowledge-index) is a CLI for scaling personal knowledge graphs. Instead of using traditional RAG, it scales `grep` and other file ops while maintaining and improving upon their flexibility. It uses `tree` and `search` ops on a synchronized knowledge graph in Neo4j, so you can continue building out your LLM wiki and Markdown folders without performance loss. [How it works](https://neo4j.com/blog/agentic-ai/scaling-karpathy-llm-wiki-graph/)
- [**GraphRAG with NVIDIA**](https://developer.nvidia.com/blog/boosting-qa-accuracy-with-graphrag-using-pyg-and-graph-databases/) combines graph retrieval, a GNN and an LLM to answer questions. Our pipeline more than doubled Hits@1 on STaRK-Prime. [Code](https://github.com/neo4j-product-examples/neo4j-gnn-llm-example)
- [**Graph-ND**](https://github.com/zach-blumenfeld/graph-nd) was a Python package for building end-to-end GraphRAG systems with a simple, intuitive API. [Docs](https://graph-nd.readthedocs.io/en/latest/) · [Walkthrough](https://youtu.be/YWoqqbSR6UI)

<details>
<summary><strong>Why I care about intelligence ownership and agency</strong></summary>

What worries me is a future where intelligence becomes capital owned by a few and a lifetime of expertise becomes a commodity. If those same few set the safety rules, who gets to check their work?

I think specialization and individual agency are fundamental to human progress. We get really good at different things and build on each other’s work. To me, that’s part of what makes us human. For a lot of us, developing that expertise is also how we get ahead in life and find a sense of purpose.

Say you’ve spent 20 years designing distributed systems. You and I can use the exact same AI model. If I’m trying to scale a service, I’d still pay you to tell me which questions to ask and what to do with the answers.

Before I add more servers, you might ask how long each request spends waiting for a database connection. With AIP, you can turn that line of questioning into a procedure I can run with my agent. If you change a step, we can try both versions on logs from past incidents and see which one finds the bottleneck sooner.

You decide who can run the procedure and who can see how it works. For [the child safety guardrail I built](https://aipgraph.org/blog/child-safety-kora/), my answer to both is everyone.

</details>

<details>
<summary><strong>How I got to AIP and what I’ve tested</strong></summary>

I was originally much more interested in using AI to make decisions than to generate language. So naturally I ended up writing a domain-specific language. 🙃

I wanted a way to govern those decisions. Even when an agent gets a decision right, how do I know it followed the rules I gave it?

I started out trying to build a foundation model that could generate entire decision graphs. Turns out that’s pretty hard. Meanwhile, LLMs kept getting better at reasoning and writing code. If an LLM could write the procedure in a programming language, I could write a compiler to turn it into the very graph I’d been trying to predict.

That’s how I ended up building AIP. I call the approach [Graph Programming](https://aipgraph.org/#how). You write a procedure, compile it into a graph and run it. A single procedure can mix code, tasks for an agent and judgment calls from models like [Jev](https://typesafe.ai/).

I deliberately kept the [language](https://github.com/zach-blumenfeld/aip/blob/main/docs/language/spec.md) small. If one branch skips a question and a later step needs the answer, the compiler can catch that. The runtime enforces the control flow and records each step so you can audit the decision.

</details>

<details>
<summary><strong>More talks, workshops and demos</strong></summary>

- [Why your agents need decision traces](https://www.youtube.com/watch?v=B9h9ovW5H9U)
- [Why use knowledge graphs for agentic AI?](https://youtu.be/7_uAojo6y3Q)
- [Neo4j Aura Agent demo](https://youtu.be/rdtP73IT6tc) · [Product](https://neo4j.com/product/aura-agent/) · [Launch post](https://neo4j.com/blog/agentic-ai/neo4j-launches-aura-agent/)
- [Agentic GraphRAG across structured and unstructured data](https://youtu.be/CzM3cW6FdBs)
- [Intro to GraphRAG workshop](https://youtu.be/J-9EbJBxcbg) · [Why Neo4j for RAG?](https://www.youtube.com/watch?v=7kbHw7dniUc)
- [Hands-on AI and graph workshops](https://github.com/neo4j-product-examples/genai-workshop) · [GraphRAG patterns app](https://github.com/neo4j-product-examples/graphrag-examples/tree/main/patterns-app) · [Webinar](https://www.youtube.com/watch?v=OuyTENdRcNs)

<p align="center">
  <a href="https://ai.engineer/speakers/zach-blumenfeld"><img src="assets/ai-engineer-worlds-fair.webp" width="540" alt="Zach presenting at the AI Engineer World’s Fair"></a>
</p>

</details>

<details>
<summary><strong>More code and writing on agents, graph data science and ML</strong></summary>

- [Employee skills and team formation](https://github.com/neo4j-product-examples/neo4j-employee-graph) · [Supply chains and bills of materials](https://github.com/neo4j-product-examples/neo4j-supplier-graph)
- [Retail analytics](https://neo4j.com/developer/genai-ecosystem/customer-graph-agent/) ([code](https://github.com/neo4j-product-examples/graphrag-examples/tree/main/customer-graph)) · [Customer experience](https://neo4j.com/developer/genai-ecosystem/ai-for-customer-experiences/) ([code](https://github.com/neo4j-product-examples/graphrag-customer-experience))
- [Fraud detection](https://neo4j.com/developer-blog/exploring-fraud-detection-neo4j-graph-data-science-summary/) ([code](https://github.com/neo4j-product-examples/demo-fraud-detection-with-p2p)) · [Recommendation systems](https://medium.com/data-science/exploring-practical-recommendation-engines-in-neo4j-ff09fe767782) ([code](https://github.com/neo4j-product-examples/ds-recommendation-use-cases))
- [Graph machine learning overview](https://medium.com/data-science/graph-machine-learning-an-overview-c996e53fab90) · [Graph neural networks with Neo4j](https://github.com/neo4j-product-examples/graph-machine-learning-examples/tree/main/gnns-with-neo4j) · [Inductive](https://github.com/neo4j-product-examples/graph-machine-learning-examples/tree/main/inductive-node-classifiaction-ml-integration) and [transductive](https://github.com/neo4j-product-examples/graph-machine-learning-examples/tree/main/transductive-node-classifiaction-ml-integration) examples

</details>

---

Off the clock, you’ll find me tinkering with new projects or trying to stay young by lifting progressively heavier things (powerlifting). There’s nothing better than [this](https://youtube.com/shorts/7GrvCvEopgY) for resetting your mood after being overexposed to the AI hype! :)

<p align="center">
  <img src="assets/powerlifting.webp" width="220" alt="Zach deadlifting in the gym">
</p>
