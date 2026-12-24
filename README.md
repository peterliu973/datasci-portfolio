<h1 align="center">Peter Liu</h1>

<p align="center"><b>Data Scientist · Machine Learning &amp; AI Engineer · UC Berkeley MIDS</b></p>

<p align="center">I build forecasting models, LLM and multi-agent systems, and end-to-end data pipelines,<br>
and I measure them against honest baselines.</p>

<p align="center"><a href="https://www.linkedin.com/in/peter-liu-datasci">LinkedIn</a> · <a href="https://github.com/peterliu973">GitHub</a> · <a href="mailto:peterliu88@gmail.com">peterliu88@gmail.com</a></p>

---

## Skills

| Area | Skills |
|---|---|
| **Machine&nbsp;learning&nbsp;&&nbsp;statistics** | Forecasting, time series, Monte Carlo simulation, regression, ensemble methods, deep learning |
| **AI & LLM systems** | RAG, GraphRAG, multi-agent systems, LLM-as-judge and RAGAS evaluation |
| **Data engineering** | PySpark, Databricks (Medallion architecture), SQL, Neo4j |
| **Apps & visualization** | Flask, Dash, Plotly, Databricks Lakeview |
| **Languages** | Python, R, SQL, Cypher |

---

## Professional Projects

<table>
<tr>
<td width="300" valign="top">
<a href="https://peterliu973.github.io/datasci-portfolio/professional-development/nfl-playoff-chance/"><img src="professional-development/nfl-playoff-chance/league-view.png" width="280" alt="NFL Playoff Odds app"></a>
</td>
<td valign="top">
<h3><a href="https://peterliu973.github.io/datasci-portfolio/professional-development/nfl-playoff-chance/">NFL Playoff Odds</a></h3>
<p>A live web app that simulates the rest of the NFL season thousands of times to estimate each team's chance of making the playoffs, winning its division, or earning the #1 seed. It blends betting lines, ridge-regression team ratings, Elo, and weather, and applies the official tiebreaker rules.</p>
<p><b>Result:</b> Replays any week since 2021 with no look-ahead and scores its forecasts with Brier score and log loss.</p>
<p><code>Python</code> <code>Monte Carlo</code> <code>Ridge Regression</code> <code>Elo</code> <code>Flask</code></p>
<p><a href="https://nfl-playoff-chance.onrender.com/">Live demo</a> · <a href="https://peterliu973.github.io/datasci-portfolio/professional-development/nfl-playoff-chance/">Project details</a> · <a href="https://github.com/peterliu973/nfl-playoff-chance">Code</a></p>
</td>
</tr>
<tr>
<td width="300" valign="top">
<a href="https://peterliu973.github.io/datasci-portfolio/professional-development/nba-sportsbet/"><img src="professional-development/nba-sportsbet/live-app.png" width="280" alt="NBA Sports Betting Model web page"></a>
</td>
<td valign="top">
<h3><a href="https://peterliu973.github.io/datasci-portfolio/professional-development/nba-sportsbet/">NBA Sports Betting Model</a></h3>
<p>Benchmarks a leak-free NBA win-probability model against Vegas betting lines. Elo ratings and a logistic regression on rest and home court produce probabilities, which are turned into moneylines and point spreads and compared game by game with the market.</p>
<p><b>Result:</b> Within 0.02 log loss of the market over a 13-season, 15,668-game walk-forward backtest. Adding official NBA injury reports closes 39% of the remaining gap.</p>
<p><code>Python</code> <code>nba_api</code> <code>Elo</code> <code>Logistic Regression</code> <code>scikit-learn</code></p>
<p><a href="https://peterliu973.github.io/nba-sportsbet/web/">Live demo</a> · <a href="https://peterliu973.github.io/datasci-portfolio/professional-development/nba-sportsbet/">Project details</a> · <a href="https://github.com/peterliu973/nba-sportsbet">Code</a></p>
</td>
</tr>
<tr>
<td width="300" valign="top">
<a href="https://peterliu973.github.io/datasci-portfolio/professional-development/ca-gov-analysis/"><img src="professional-development/ca-gov-analysis/dashboard.png" width="280" alt="CA Water Risk dashboard"></a>
</td>
<td valign="top">
<h3><a href="https://peterliu973.github.io/datasci-portfolio/professional-development/ca-gov-analysis/">CA Water Risk Prioritization</a></h3>
<p>An end-to-end analytics pipeline that turns fragmented enforcement records into a facility risk ranking for California water regulators. Built on a Databricks Medallion architecture, it uses LLMs to extract severity signals from enforcement narratives and a Random Forest to predict risk.</p>
<p><b>Result:</b> Runs end to end in 5–7 minutes and delivers an interactive dashboard, a risk data mart, and an explainable model for quarterly prioritization.</p>
<p><code>Python</code> <code>Databricks</code> <code>LLM</code> <code>Random Forest</code> <code>Lakeview</code></p>
<p><a href="https://peterliu973.github.io/datasci-portfolio/professional-development/ca-gov-analysis/">Project details</a></p>
</td>
</tr>
</table>

---

## Graduate Projects · UC Berkeley MIDS

<table>
<tr>
<td width="300" valign="top">
<a href="https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds210-spring26/"><img src="mids-coursework/ds210-spring26/banner_ds210.jpg" width="280" alt="Court Logic app"></a>
</td>
<td valign="top">
<h3><a href="https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds210-spring26/">Court Logic</a></h3>
<p>A multi-agent debate platform where AI justices argue a legal question in rounds, each grounded in passages from real opinions with links to the sources. Three formats range from prompted personas to LangGraph coalition debates, and the server verifies quotes and counts the votes.</p>
<p><b>Result:</b> Outcome accuracy rose from 15% to 46.2% on a 13-case 2024–25 Supreme Court benchmark across 22 experiment runs, driven by retrieval and prompt optimization rather than a larger model.</p>
<p><code>Python</code> <code>LangGraph</code> <code>RAG</code> <code>FAISS</code> <code>Multi-Agent</code> <code>Flask</code></p>
<p><a href="https://www.court-logic.com">Live demo</a> · <a href="https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds210-spring26/">Project details</a> · <a href="https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds210-spring26/code/">Code</a></p>
</td>
</tr>
<tr>
<td width="300" valign="top">
<a href="https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds261-spring26/"><img src="mids-coursework/ds261-spring26/banner_ds261.jpg" width="280" alt="Delaydar delay drivers"></a>
</td>
<td valign="top">
<h3><a href="https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds261-spring26/">Delaydar</a></h3>
<p>Predicts whether a flight will leave 15+ minutes late, using only information available two hours before departure. Distributed feature engineering on 25M+ flight records combines weather, aircraft history, airport congestion, and network effects.</p>
<p><b>Result:</b> XGBoost was the best production model on F2 score. Delay propagation and congestion predicted delays better than weather did.</p>
<p><code>Python</code> <code>PySpark</code> <code>XGBoost</code> <code>Transformers</code></p>
<p><a href="https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds261-spring26/">Project details</a></p>
</td>
</tr>
<tr>
<td width="300" valign="top">
<a href="https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds267-fall25/"><img src="mids-coursework/ds267-fall25/banner_ds267.jpg" width="280" alt="RAG evaluation charts"></a>
</td>
<td valign="top">
<h3><a href="https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds267-fall25/">Multi-Persona RAG System</a></h3>
<p>One knowledge base serving two very different audiences: research engineers who need technical precision and marketing staff who need ready-to-use content, each through its own RAG endpoint and template.</p>
<p><b>Result:</b> Tuned chunk size, retrieval depth, and prompts separately for each persona, evaluated with RAGAS and an LLM judge.</p>
<p><code>Python</code> <code>LangChain</code> <code>RAGAS</code> <code>LLM-as-Judge</code></p>
<p><a href="https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds267-fall25/">Project details</a></p>
</td>
</tr>
</table>

### More Graduate Work

| Project | Focus | Tools |
|---|---|---|
| **[Marathon&nbsp;Structural&nbsp;Breaks](https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds271-fall25/)** | Detected the 1976 NYC Marathon course change as a structural break in finish times (Zivot-Andrews test) | Python, Statsmodels |
| **[Fed&nbsp;Interest&nbsp;Rate&nbsp;Policy](https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds271-fall25/lab_2.html)** | Estimated the Taylor Rule on quarterly U.S. data; OLS and VAR generalized best | R, ARIMA, VAR, ECM |
| **[Video&nbsp;Game&nbsp;Engagement](https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds203-spring25/)** | Regression on 97,000+ Steam games to find what drives playtime | R, OLS |
| **[Cart&nbsp;Abandonment&nbsp;Prediction](https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds207-summer25/)** | Purchase prediction on heavily imbalanced session data; tuned Random Forest reached F1 0.86 | Python, Random Forest, DNN |
| **[Tariffs&nbsp;&&nbsp;Trade&nbsp;Networks](https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds205-spring25/)** | Graph analysis of tariff effects on global trade with PageRank, community detection, and shortest paths | Python, Neo4j, Cypher |
| **[County&nbsp;Health&nbsp;&&nbsp;Voting&nbsp;Patterns](https://peterliu973.github.io/datasci-portfolio/mids-coursework/ds200-fall24/)** | Exploratory analysis of county health measures and election results | Python, Plotly, Dash |
