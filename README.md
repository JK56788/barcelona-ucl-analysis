# Evaluating Barcelona’s Champions League Chances (2025/26) Using Performance Metrics

## Project Overview
This project evaluates Barcelona’s chances of winning the UEFA Champions League in the 2025/26 season using performance-based metrics.

Rather than relying solely on results, the analysis compares Barcelona’s current campaign to:
- Recent Champions League winners (2023/24 and 2024/25)
- Barcelona’s own performances in the previous two seasons

The objective is to determine whether Barcelona’s underlying performance aligns with the statistical profile of title-winning teams.

---

## Dataset

The dataset includes team-level performance data across three Champions League seasons:

- 2023/24  
- 2024/25  
- 2025/26 (ongoing)

### Team Selection
Only teams that reached at least the **Quarter-Final (QF)** stage were included in the dataset. This ensures that the analysis focuses on high-performing teams and maintains consistency across seasons.

⚠️ Note:
- The 2025/26 season is still in progress, and not all knockout matches have been played.
- Barcelona’s current data reflects matches played so far in the competition.

---

## Data Sources

The dataset was compiled using multiple sources:

- **Expected Goals (xG) and Expected Goals Against (xGA)**  
  Sourced from *FootyStats*  
  → Used to measure underlying attacking and defensive performance.

- **Goals Scored and Goals Conceded**  
  Sourced from the official UEFA Champions League website  
  → Used for calculating finishing efficiency and validating outcomes.

- **Match Results (Wins, Draws, Losses)**  
  Derived from official match records.

---

## Metrics Used

To enable fair comparison across teams and seasons, raw totals were converted into per-game and efficiency metrics:

- **win_rate** = wins / matches_played  
  Measures how often a team wins.

- **xg_per_game** = xG / matches_played  
  Measures attacking chance creation.

- **xga_per_game** = xGA / matches_played  
  Measures defensive strength.

- **xg_diff_per_game** = (xG − xGA) / matches_played  
  Measures overall team dominance.

- **finishing_efficiency** = goals_scored / xG  
  Indicates whether a team is overperforming or underperforming relative to expected goals.

---

## Methodology

The analysis follows a structured approach:

1. **Metric Creation**  
   Convert raw totals into per-game and efficiency-based metrics.

2. **Benchmark Construction**  
   Build an average performance profile from recent UCL winners.

3. **Barcelona Historical Analysis**  
   Calculate Barcelona’s average performance across previous seasons.

4. **Current Season Evaluation**  
   Extract Barcelona’s 2025/26 performance data.

5. **Comparison**  
   Compare Barcelona’s current performance against:
   - UCL winners benchmark  
   - Barcelona past performance  

6. **Visualisation**  
   Use bar charts to highlight differences across key metrics.

---

## Key Findings

- Barcelona’s **xG dominance (xg_diff_per_game)** is at or above the level of recent Champions League winners.
- Their **chance creation (xg_per_game)** is also higher than the benchmark.
- Defensive performance is broadly comparable to winners.
- However, Barcelona’s **win rate is slightly lower**, indicating less efficient conversion of performance into results.
- Their **finishing efficiency is significantly higher**, suggesting potential overperformance and possible regression.

---

## Conclusion

Barcelona’s current Champions League campaign demonstrates strong underlying performance consistent with top-level teams.

They exceed recent winners in key performance indicators such as chance creation and overall dominance, indicating genuine contender-level quality.

However, their lower win rate and unusually high finishing efficiency introduce uncertainty, suggesting that part of their performance may not be fully sustainable.

Overall, Barcelona can be considered **strong contenders**, though not without risk.

---

## Tools Used

- Python  
- Pandas  
- Matplotlib  
- Visual Studio Code  

---

## Project Structure

- `ucl_data(Sheet1).csv` → Dataset  
- `analysis.ipynb` → Data analysis and visualisation  
- `README.md` → Project documentation  

---

## Notes

- The dataset is intentionally limited to three seasons to maintain a controlled comparison.
- Filtering UCL winners automatically returns the last two winners due to this scope.
- The analysis focuses on performance metrics rather than points-based systems, as knockout-stage matches do not follow a league structure.

  ## Author

**Joseph Rgbejule**   
Project: Barcelona UCL Analysis (2025/26)
