# Hi, I'm Zach 👋
Passionate about AI, machine learning, and data science, I thrive on learning and sharing new technologies.

I work at Neo4j, where I have the privilege of contributing to amazing AI and Knowledge Graph projects. Whether it's developing coded examples, creating demo apps, writing blogs, supporting sales & solutions, or delivering technical presentations, I love sharing knowledge and helping others leverage emerging technology.

Off the clock, you'll find me tinkering with new projects or trying to stay young by lifting progressively heavier things (powerlifting). Feel free to check out my projects below or connect with me if you want to chat!

## Technical Project Highlights

### AI, Agents, and Retrieval

#### Software Dev & Research
- __AIP — Agent Instruction Protocol__: [paper](https://arxiv.org/abs/2606.04781), [spec + meta skill](https://github.com/zach-blumenfeld/aip), [benchmark harness + run data](https://github.com/zach-blumenfeld/aip-skillbench) - Compiles agent skills into a typed, schema-validated **execution graph** for performance, governance and portability across procedural knowledge representations. Paper found that compiling skills to AIP raised Claude Sonnet's pass rate from 53% → 67% across 27 SkillsBench tasks.
- __ki (knowledge-index)__: [code](https://github.com/zach-blumenfeld/knowledge-index) - An opinionated CLI for personal knowledge graphs. Point it at a folder of markdown and it builds a searchable graph in Neo4j; your agent queries the structure through `ki search` and `ki tree` instead of ad-hoc RAG.
- __knowledge-base-wiki__ *(in progress)*: [code](https://github.com/zach-blumenfeld/llm-kb-graph) - A Claude skill that builds and maintains a Karpathy-style, self-compiling markdown knowledge base — ingesting raw sources into cross-linked wiki articles, powered by `ki` for graph-based retrieval.
- __graph-nd (Knowledge in Graphs, not Documents)__: [code](https://github.com/zach-blumenfeld/graph-nd), [docs](https://graph-nd.readthedocs.io/en/latest/), [video walkthrough](https://youtu.be/YWoqqbSR6UI?si=e12cjEJ_UzHz77iI) - a Python package for building end-to-end GraphRAG systems with a simple, intuitive API
- __Boosting Q&A accuracy__ with __graph DBs__ & graph neural networks (__GNNs__) + LLM fine-tuning with __G-Retriever__:
   - [NVIDIA blog](https://developer.nvidia.com/blog/boosting-qa-accuracy-with-graphrag-using-pyg-and-graph-databases/)
   - [code](https://github.com/neo4j-product-examples/neo4j-gnn-llm-example)
 
#### Presentations & Demos
- __Why use Knowledge Graphs for Agentic AI?__: [8-minute demo](https://youtu.be/7_uAojo6y3Q?si=PVZCrmYUe87lyh_1)
- __Neo4j Aura Agent__: [5-minute demo](https://youtu.be/rdtP73IT6tc?si=178oMxf98epOQtQa), [website](https://neo4j.com/product/aura-agent/), [blog](https://neo4j.com/blog/agentic-ai/neo4j-launches-aura-agent/) - An end-to-end platform for building intelligent agents grounded in Knowledge Graphs
- __Agentic GraphRAG: Simplifying Retrieval Across Structured & Unstructured Data__: [15-minute presentation](https://youtu.be/CzM3cW6FdBs?si=v3WBSQiNXf6iRzzz)
- __Intro to GraphRAG Workshop__: [80-minute workshop](https://youtu.be/J-9EbJBxcbg?si=T92YrSIDpTEnFZv1)
- __Why Neo4j for RAG?__: [8-minute demo](https://www.youtube.com/watch?v=7kbHw7dniUc)

#### Applied Examples
- __Agentic AI for employee & HR knowledge assistance__: [code](https://github.com/neo4j-product-examples/neo4j-employee-graph) - Skills analysis, talent search, team formation, employee analytics, and related tasks
- __Agentic AI for supply chain & bill of materials__: [code](https://github.com/neo4j-product-examples/neo4j-supplier-graph) - Supplier substitution search, country & trade dependency analytics for complex BOMs with mixed intel, parts search and comparisons, etc. End-to-end example with deployment on GCP
- __Agentic AI for customer & retail analytics__ [dev guide](https://neo4j.com/developer/genai-ecosystem/customer-graph-agent/) & [code](https://github.com/neo4j-product-examples/graphrag-examples/tree/main/customer-graph) - leverages mixed data with GraphRAG. End-to-end example from data loading, to designing retrieval tools, and building an agent
- __Improving customer experiences with AI & GraphRAG applications__: [dev guide](https://neo4j.com/developer/genai-ecosystem/ai-for-customer-experiences/) & [code](https://github.com/neo4j-product-examples/graphrag-customer-experience)
- __[Hands-on AI & graph workshops](https://github.com/neo4j-product-examples/genai-workshop)__, run globally for in-person events with prospects & customers
- __Demo application for GraphRAG patterns__: [code](https://github.com/neo4j-product-examples/graphrag-examples/tree/main/patterns-app) & [webinar recording](https://www.youtube.com/watch?v=OuyTENdRcNs)

### Graph Data Science & ML
- Graph Data Science for fraud detection: [blog](https://neo4j.com/developer-blog/exploring-fraud-detection-neo4j-graph-data-science-summary/) & [code](https://github.com/neo4j-product-examples/demo-fraud-detection-with-p2p)
- Graph Data Science for recommendation systems: [blog](https://towardsdatascience.com/exploring-practical-recommendation-engines-in-neo4j-ff09fe767782) & [code](https://github.com/neo4j-product-examples/ds-recommendation-use-cases/tree/main/news-recommendation-mind/mind-large-collab-filtering)
- [Graph machine learning overview (blog)](https://towardsdatascience.com/graph-machine-learning-an-overview-c996e53fab90)
- A [collection of technical resources for Graph Neural Networks (GNNs) with Neo4j Graph Data Science](https://github.com/neo4j-product-examples/graph-machine-learning-examples/tree/main/gnns-with-neo4j) including graph feature engineering for improving model performance in [inductive](https://github.com/neo4j-product-examples/graph-machine-learning-examples/blob/main/inductive-node-classifiaction-ml-integration/example.ipynb) and [transductive](https://github.com/neo4j-product-examples/graph-machine-learning-examples/blob/main/transductive-node-classifiaction-ml-integration/example.ipynb) settings.
