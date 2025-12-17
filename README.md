RAINBOW SIX SIEGE DATA ANALYSIS PROJECT
========================================

OVERVIEW
--------
The dataset was collected from the Ubisoft platform. Its core file, dataDump_S5.csv, contains an in-depth record of played rounds, offering insights into attachments, team composition, counter strategies, duration, win conditions, and other relevant variables.
This project contains comprehensive data analysis of Rainbow Six Siege ranked match data from Season 5. The dataset includes over 24 million rounds of gameplay data across multiple platforms (PC, PS4, XONE), providing deep insights into operator performance, map strategies, rank distributions, and gameplay patterns.

DATASET INFORMATION
-------------------

Source: Kaggle - Rainbow Six Siege S5 Ranked Dataset


URL: https://www.kaggle.com/datasets/maxcobra/rainbow-six-siege-s5-ranked-dataset

URL: https://rainbow6.ubisoft.com/siege/en-us/news/152-293696-16/introduction-to-the-data-peek-velvet-shell-statistics

Dataset Size: Approximately 5.4 GB (6 CSV files, ~900MB each)
Total Rounds: 24+ million
Total Matches: 445,000+
Unique Operators: 35
Unique Maps: 16
Platforms: PC, PS4, XONE



Analysis 1: Operator Performance Analysis
- Win rates by operator
- K/D ratios by operator
- Operator pick rates
- Attack vs Defense performance
- Visualizations: Bar charts, scatter plots

Analysis 2: Rank & Skill Analysis
- Rank distribution across platforms
- Performance metrics by rank tier
- Win rates and K/D ratios by rank
- Platform-specific rank distributions
- Visualizations: Line plots, bar charts

Analysis 3: Map & Game Mode Analysis
- Map popularity and win rates
- Map win rates by side (Attack/Defense)
- Game mode distribution
- Round end reasons analysis
- Visualizations: Bar charts, pie charts

Analysis 4: Weapon & Loadout Analysis
- Primary weapon effectiveness
- Weapon K/D ratios and win rates
- Attachment preferences (sights, grips, barrels)
- Most popular weapon combinations

Analysis 5: Platform Comparison & Round Duration
- Platform performance differences
- Round duration statistics
- Duration by game mode and map
- Visualizations: Histograms, bar charts

Analysis 6: Operator-Map Synergy & Objective Locations
- Best operators for each map
- Objective location win rates
- Map-specific operator recommendations

Analysis 7: Match-Level & Round Progression Analysis
- Round-by-round performance trends
- Match statistics
- Performance by round number
- Visualizations: Line plots, bar charts

Analysis 8: Survival Analysis & Death Patterns
- Operator survival rates
- Death rates by rank and role
- Kills distribution analysis
- Visualizations: Scatter plots, histograms

Analysis 9: Advanced Insights & Key Relationships
- Round duration vs win rate correlation
- Kills vs win rate analysis
- Clearance level impact
- Platform-specific operator preferences
- Visualizations: Bar charts, line plots

Analysis 10: Comprehensive Summary Report
- Dataset overview statistics
- Top performers summary
- Key insights compilation

DATA COLUMNS
------------

The dataset includes 31 columns:

Match Information:
- dateid: Date identifier
- platform: PC, PS4, or XONE
- gamemode: BOMB, SECURE_AREA, or HOSTAGE
- mapname: Map name
- matchid: Unique match identifier
- roundnumber: Round number within match

Round Information:
- objectivelocation: Objective location
- winrole: Winning role
- endroundreason: How the round ended
- roundduration: Round duration in seconds

Player Information:
- clearancelevel: Player clearance level
- skillrank: Player rank (Unranked, Copper, Bronze, Silver, Gold, Platinum, Diamond)
- role: Attacker or Defender
- team: Team identifier
- haswon: Win indicator (1 = won, 0 = lost)
- operator: Operator name

Performance Metrics:
- nbkills: Number of kills
- isdead: Death indicator (1 = dead, 0 = alive)

Loadout Information:
- primaryweapon: Primary weapon name
- primaryweapontype: Primary weapon type
- primarysight: Primary weapon sight
- primarygrip: Primary weapon grip
- primaryunderbarrel: Primary weapon underbarrel attachment
- primarybarrel: Primary weapon barrel attachment
- secondaryweapon: Secondary weapon name
- secondaryweapontype: Secondary weapon type
- secondarysight: Secondary weapon sight
- secondarygrip: Secondary weapon grip
- secondaryunderbarrel: Secondary weapon underbarrel
- secondarybarrel: Secondary weapon barrel
- secondarygadget: Secondary gadget


