# Court Logic: Multi-Agent AI Debate Platform

**[Live App](https://www.court-logic.com)** · **[Project Report](https://www.court-logic.com/report)** · **[Knowledge Graph](https://www.court-logic.com/knowledge-graph)** · **[Code](https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds210-spring26/code/)**

## Abstract

**Background and Motivation:** Large language models write fluent text, but they often lack structured, evidence-based reasoning: they can state a conclusion without showing which sources support it. Legal reasoning makes this gap obvious, because a Supreme Court decision depends on precedent, on competing judicial philosophies, and on a clear vote. Court Logic began as a UC Berkeley MIDS capstone that asked whether a panel of AI agents, each grounded in real legal text, could reason more like a court than a single model does.

**Methodology:** Court Logic runs debates between AI speakers who are backed by passages from real documents, with links to the sources. Every debate uses one of three formats. In **Persona** debates, speakers follow a prompt and draw on any passage, found with BM25 keyword search. In **Individual** debates, each speaker relies only on their own writings, such as a justice's past opinions, found with FAISS semantic search over bge-small embeddings. In **Coalition** debates, two groups pool their writings and argue over several rounds, steered by a chair, in a LangGraph workflow (diagram below). Every debate first looks up background on its topic from Wikipedia and the news. The server, not the model, checks and counts the votes, and it removes quotation marks from any quote that does not appear in the retrieved passages, because models misquote. The same engine supports two subjects: **Court**, with Supreme Court justices and their 2021–2024 opinions, and **Invest**, with investors and their writings. It runs on OpenRouter's free models or AWS Bedrock, served by Flask and deployed on Render.

**Results:** The capstone system was evaluated on a 13-case benchmark from the 2024–2025 Supreme Court term on **Outcome Accuracy**, **Ideology Alignment**, **Key-Point Coverage**, and **Realism** (scored by an LLM judge), alongside RAGAS retrieval metrics. Across 22 experiment runs, outcome accuracy rose from 15% to 46.2%, with matching gains in reasoning quality. The gains came from **optimizing the RAG system** (chunking strategy, retrieval depth, and prompt design) rather than from a larger model. The platform has since grown into a live web app with nine-justice panels, coalition debates, source-linked arguments, and podcast-style audio of a debate.

**Implications:** Effective AI for complex decisions depends less on model size than on **how knowledge is structured, retrieved, and checked**. Grounding each speaker in their own documents, verifying quotes, and counting votes in code rather than in the model make the system's reasoning traceable. The design carries over to other domains, as the investment subject shows.

<p align="center">
  <a href="https://www.court-logic.com">
    <img src="banner_ds210.jpg" alt="Court Logic live app">
  </a>
</p>

<p align="center">
  <em>The Court Logic app: pick a bench of AI justices and a debate format, then pose a legal question.</em>
</p>

<p align="center">
  <img src="coalition_debate_graph.svg" alt="LangGraph steps of a coalition debate: open, speak (each coalition), next_round (while rounds are left), chair_vote, count_votes, close" width="620">
</p>

<p align="center">
  <em>The LangGraph workflow behind a coalition debate. The chair opens after a Wikipedia and news lookup, the coalitions argue in rounds, the chair votes last, and the server counts the votes. Dashed arrows depend on who has spoken and which round it is.</em>
</p>

<p align="center">
  <a href="https://www.court-logic.com/knowledge-graph">
    <img src="knowledge_graph.png" alt="GraphRAG knowledge graph visualization">
  </a>
</p>

<p align="center">
  <em>The GraphRAG knowledge graph from the capstone maps relationships across Supreme Court cases, legal doctrines, and judicial opinions. <a href="https://www.court-logic.com/knowledge-graph">Explore it interactively</a>.</em>
</p>
