# Invest Logic: Multi-Agent Investment Debate Platform

**[Live App](https://invest-logic.onrender.com/)** · **[Code](https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds210-spring26/code/#court-or-invest)**

## Abstract

**Background and Motivation:** Investment decisions benefit from hearing the strongest case on each side, but most people only see one view at a time, and a single AI model tends to give a balanced but bland answer. Famous investors disagree in useful ways: a value investor, a growth investor, and a macro trader will read the same company very differently. Invest Logic asks whether AI agents, each grounded in one investor's own writings, can stage that disagreement on any investment question and make the reasoning behind each side easy to trace.

**Methodology:** Invest Logic is built on the same engine as [Court Logic](https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds210-spring26/), a UC Berkeley MIDS capstone. After the course, the engine was generalized so that a debate's subject is a template: a module that defines the speakers, prompts, documents, and wording, while the debate formats, search, and vote counting stay shared. Investment is the second subject. Six investors take part: Warren Buffett, Peter Lynch, Cathie Wood, Michael Burry, Ray Dalio, and George Soros, each labeled Bull or Bear and backed by 22 of their own letters, essays, and interviews in total. Users can pit two investors against each other, each arguing a fixed side from only their own writings, or choose one of three formats: **Persona** debates, where prompted speakers can draw on any investor's passages, found with BM25 keyword search; **Individual** panels where each investor relies only on their own writings, found with FAISS semantic search; and **Coalition** debates where Bulls and Bears pool their writings and argue over several rounds, chaired by Ray Dalio, in a LangGraph workflow. Every debate first looks up background on its topic from Wikipedia and the news. The server checks quotes against the retrieved passages and counts the votes itself, and each argument links to the pages its passages came from.

**Results:** The result is a second live site, deployed separately on Render from the same codebase. Users pose an investment question, such as whether to buy an unprofitable growth company or put 10% of a portfolio into gold, and watch the investors argue it out. In a panel, each investor votes Invest or Don't Invest, the server counts the votes, and a neutral summary follows. Answers can be pitched at five reading levels, from an everyday saver to a formal investment-committee memo. The site runs on free OpenRouter models and states clearly that it is an AI simulation, not the investors' actual views, and not financial advice.

**Implications:** Separating what a debate is about from how a debate runs turned a single-purpose legal reasoning tool into a reusable multi-agent debate platform. The same grounding, quote checks, and server-side vote counting carry over to any topic where people argue from documents, as the examples below show.

## Beyond Investing: Any Debate Topic

The core idea is to capture expert opinion through what experts have published. Their writings, such as letters, papers, speeches, and books, are collected and built into a search index, and that index becomes the speaker. One expert's writings create an individual persona that argues from that person's own words, and the combined writings of a like-minded group create a coalition that argues as a bloc. Because each argument draws on passages from the index, a debate stays anchored to what the experts actually wrote, not to what a model assumes they think.

Investment is one template, and the engine is not tied to it. A new subject is mainly one module that defines its speakers, their prompts and documents, and its own wording, plus a way to load those documents into the search index. The debate formats, search, quote checks, vote counting, and web interface are reused without changes. Some subjects the same template could host:

| Subject | Example question | Speakers | Grounded in |
|---|---|---|---|
| **Medicine** | Should this patient start a statin? | Physicians from different specialties | Clinical guidelines, trial results, and review articles |
| **Religion** | What do different traditions teach about forgiveness? | Scholars of several faith traditions | Scripture, commentaries, and theological writings |
| **Politics** | Should the federal minimum wage rise? | Lawmakers and commentators across the spectrum | Speeches, voting records, and policy papers |
| **Philosophy** | Is it ever right to lie? | Thinkers such as Aristotle, Kant, and Mill | Their own works |
| **Science** | Is a new drug target worth pursuing? | Researchers on opposite sides of an open question | Papers, preprints, and data reports |
| **Product strategy** | Should we build this feature now? | Product, engineering, and finance leads | Roadmaps, user research, and financial reports |

In every subject, each speaker can quote only passages that were actually retrieved, each argument links to its sources, and the server, not the model, counts the votes. That keeps debates on sensitive topics such as health, faith, and politics traceable to what each side actually wrote.

<p align="center">
  <a href="https://invest-logic.onrender.com/">
    <img src="live-app.png" alt="Invest Logic live app">
  </a>
</p>

<p align="center">
  <em>The Invest Logic app: pick investors, each labeled Bull or Bear, pose an investment question, or start from one of the suggested topics.</em>
</p>

<p align="center">
  <img src="../../mids-coursework/ds210-spring26/coalition_debate_graph.svg" alt="LangGraph steps of a coalition debate: open, speak (each coalition), next_round (while rounds are left), chair_vote, count_votes, close" width="620">
</p>

<p align="center">
  <em>The shared LangGraph workflow behind a coalition debate. In Invest Logic, Ray Dalio chairs, the Bull and Bear coalitions argue in rounds, and the server counts the votes.</em>
</p>
