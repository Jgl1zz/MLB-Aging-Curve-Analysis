## Project Overview

This project analyzes MLB position players from 2001–2026
to determine when different player archetypes reach their
statistical peak, how long their primes last, and how
rapidly their performance declines.

The study compares five groups:

- MLB Average
- Power
- Contact
- Speed
- Defense

Using 6,845 qualifying player seasons and 4,685 consecutive
season comparisons, this project applies statistical
modeling, quadratic regression, LOWESS smoothing, and
bootstrap simulations to identify differences in aging
patterns.

The objective is to better understand how different player
skill sets age and how these findings can be applied to
player projections, contract evaluations, roster
construction, and MLB front office decision making.


## Data Sources

- FanGraphs: MLB batting and fielding statistics
- Lahman Database: Player birth dates
- PyBaseball: Player identification mapping

## Dataset Overview

| Category | Sample Size |
|---|---:|
| Study Period | 2001–2026 |
| Minimum PA per Season | 300 |
| Qualifying Player-Seasons | 6,845 |
| Unique Players in Paired Analysis | 1,107 |
| Consecutive Season Pairs | 4,685 |
| Modeled Age Range | 21–36 |

## Sample Sizes by Group

| Group | Unique Players | Season Pairs |
|---|---:|---:|
| MLB Average | 1,107 | 4,685 |
| Power | 157 | 960 |
| Contact | 168 | 990 |
| Speed | 206 | 1,052 |
| Defense | 136 | 644 |

Groups are not mutually exclusive.

## Statistical Methodology

- WAR normalized to 600 plate appearances
- Consecutive season delta method
- Weighted quadratic regression
- LOWESS smoothing
- 1,000 player level bootstrap simulations per group
- Age-range sensitivity testing
- Smoothing sensitivity testing
- Minimum sample size sensitivity testing

The delta method measures changes in performance between
consecutive seasons rather than comparing different
players at each age. This helps reduce, but does not
eliminate, survivorship bias.

A player's prime is defined as the estimated age range
within 0.5 WAR per 600 PA of their group's peak
performance under the LOWESS model.


## Player Classification

Players were grouped based on their statistical profiles
across their first three qualifying seasons within
the dataset.

| Group | Metric | Threshold |
|---|---|---:|
| Power | Isolated Power (ISO) | .2145 or higher |
| Contact | Strikeout Rate (K%) | 13.35% or lower |
| Speed | Baserunning Value | 2.9267 or higher |
| Defense | Defensive Value | 6.7489 or higher |

Catchers were excluded from the defensive classification
sample due to the unique nature of their position.

## Research Findings

| Group | Quadratic Peak | LOWESS Peak | Prime Ages | WAR/600 PA Lost by 35 |
|---|---:|---:|---|---:|
| MLB Average | 24.16 | 25 | 22–28 | 3.78 |
| Power | 25.95 | 26 | 23–29 | 3.27 |
| Contact | 25.24 | 26 | 24–28 | 3.29 |
| Speed | 22.32 | 25 | 23–27 | 4.18 |
| Defense | 23.32 | 24 | 23–27 | 5.30 |

## Aging Curve Visualizations

### LOWESS Aging Curves

![LOWESS Aging Curves](figures/lowess_aging_curves.png)

### Quadratic Aging Curves

![Quadratic Aging Curves](figures/quadratic_aging_curves.png)

### Estimated Prime Windows

![Prime Windows](figures/prime_age_windows.png)

### Sample Size Distribution

![Sample Sizes](figures/sample_size_heatmap.png)


## Individual Player Case Studies

### Adam Dunn — Power

![Adam Dunn](figures/adam_dunn_aging_curve.png)

### Michael Brantley — Contact

![Michael Brantley](figures/michael_brantley_aging_curve.png)

### Billy Hamilton — Speed

![Billy Hamilton](figures/billy_hamilton_aging_curve.png)

### Andrelton Simmons — Defense

![Andrelton Simmons](figures/andrelton_simmons_aging_curve.png)

### Andrelton Simmons — Defensive Performance

![Simmons Defense](figures/simmons_defensive_curve.png)

## Key Findings

- Power consistently peaked around age 26 across
  different statistical models.
- Power and Contact experienced the smallest estimated
  performance declines by age 35.
- Defense experienced the greatest estimated decline,
  losing 5.30 WAR per 600 PA from its LOWESS peak.
- Speed demonstrated the largest difference in estimated
  peak age between the two statistical models.
- Estimated performance declines were generally more
  consistent across models than estimated peak ages.

## Research Limitations

- Survivorship bias is reduced but not eliminated.
- The 300 PA requirement excludes many injury-shortened
  seasons.
- Strikeout rate is used as a proxy for contact ability.
- Baserunning value is used as a proxy for speed.
- Defensive value includes positional adjustments.
- Sample sizes are smaller at younger and older ages.
- Fielding data begins in 2002, while batting data
  begins in 2001.
- Player classifications are based on qualifying seasons
  within the dataset, not necessarily career beginnings.
- Bootstrap intervals exclude simulations without
  valid peak estimates.
- Some 2026 players were excluded due to missing
  birth date information.
- Player case studies are illustrative and do not
  independently validate the models.

## Baseball Operations Applications

The findings from this project could help inform:

- Free-agent evaluations
- Contract extensions
- Player projections
- Trade evaluations
- Roster construction
- Long-term payroll allocation

These findings should supplement individual player
evaluations rather than replace them.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- PyBaseball
- Jupyter Notebook
- Visual Studio Code

## Repository Contents

- aging_curves.ipynb — Statistical analysis
- figures/ — Research visualizations
- results/ — Statistical results and sensitivity tests

Raw FanGraphs datasets are not publicly distributed
with this project.

## Author

Jonah Glazov // Logical.Baseball on youtube

Independent Baseball Analytics Research