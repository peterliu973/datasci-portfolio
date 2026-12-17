# NFL Playoff Odds: Monte Carlo Playoff Simulator

**🌐 [Live App](https://nfl-playoff-chance.onrender.com/)** · **🐙 [Source Code](https://github.com/peterliu973/nfl-playoff-chance)**

## Abstract

**Background and Motivation:** Each week of the NFL season, fans and analysts ask the same question: what are my team's chances of making the playoffs? The answer depends on more than the standings. It turns on the strength of every remaining opponent, weather, home field, and the NFL's layered seeding and tiebreaker rules, which are hard to reason about by hand. Published odds rarely show how they were made or let users test "what if" scenarios.

**Methodology:** The app runs a Monte Carlo simulation of the rest of the season, playing out every remaining game thousands of times from the current standings and schedule and applying the official seeding and tiebreaker rules to each simulated season. Each game's win chance comes from a hierarchy of models: (1) the **betting line** (DraftKings via ESPN), converted to a win chance with a normal model, when one is posted; (2) otherwise, a **ridge-regression offense/defense rating model** fit to this season's scores, adjusted for home-field advantage and **weather** (wind against pass-heavy offenses, cold, dome and warm-weather teams playing in the cold, heavy rain or snow), using Open-Meteo forecasts within 10 days and typical stadium weather for the date after that; and (3) an **Elo** fallback carried over from last season and pulled one-third of the way back to the mean. Each simulated season also gives every team a season-long strength shift and updates ratings after each simulated game, so streaks carry forward and uncertainty is realistic.

**Results:** The project delivers a deployed, interactive web app (Flask behind gunicorn on Render) that reports each team's chance of making the playoffs, winning its division, and earning the #1 seed, along with a projected record and a seed distribution. Users can view the whole league or focus on one team, which shows that team's finishing-seed breakdown, model ratings, and remaining games. Users can lock in game results to see **"what if" odds**, adjust home-field advantage and team-strength noise, and switch the betting-line and weather models on or off. A **replay mode** rebuilds the odds as they stood at the start of any week since 2021 using only information available at that time, and scores the forecasts against actual results with **Brier score and log loss** compared with coin-flip and base-rate baselines. Clicking a team charts its odds week by week across the season.

**Implications:** This work shows how betting markets, statistical ratings, and contextual signals such as weather can be combined in a transparent simulation framework. The replay scorecard measures forecast calibration honestly, without look-ahead bias. The same approach applies to other domains where outcomes depend on many uncertain events and complex rules for turning those outcomes into results.

<p align="center">
  <a href="https://nfl-playoff-chance.onrender.com/" target="_blank">
    <img src="league-view.png" alt="NFL Playoff Odds whole-league view">
  </a>
</p>

<p align="center">
  <em>Whole-league view: AFC playoff, division, and #1 seed odds with projected records and seed distributions, sorted around the playoff line, alongside the "What if..." panel, where locking in game results updates the odds.</em>
</p>

<p align="center">
  <a href="https://nfl-playoff-chance.onrender.com/" target="_blank">
    <img src="team-view.png" alt="NFL Playoff Odds single-team view for the New York Giants">
  </a>
</p>

<p align="center">
  <em>Single-team view (New York Giants): headline odds, projected record, the distribution of where the team finishes by seed, model ratings (Elo, offense, defense, pass rate), and a "What if..." panel limited to the team's remaining games.</em>
</p>

<p align="center">
  <em><a href="https://nfl-playoff-chance.onrender.com/" target="_blank">🏈 Try the Live App</a> — It runs on Render's free plan, so the first load may take about a minute while the server wakes up.</em>
</p>
