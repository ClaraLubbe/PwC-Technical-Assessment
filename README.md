# GameVault Publishing - Game Acquisition Analysis

## Executive Summary

This project analyzes 14,617 Steam reviews across 23 games to help GameVault Publishing identify acquisition opportunities by distinguishing **sustained player engagement** from **short-term buzz**.

**Key Finding:** Games with high momentum loss (>90% decline from peak review volume) represent buzz-driven trends. Games with stable review patterns and consistent sentiment represent lasting commercial potential.

---

## Problem Statement

GameVault Publishing acquires proven, successful games but struggles to:
1. **Distinguish real success from short-term hype** - High ratings don't guarantee longevity
2. **Analyze player engagement at scale** - Manual review of thousands of games is inefficient
3. **Identify sustained appeal signals** - Current approaches miss temporal patterns that reveal true player commitment

This assessment delivers a **data-driven scoring system** that surfaces acquisition targets based on engagement depth and sustainability.

---

## Approach & Methodology

### 1. **Data Focus: What I Measured**

We analyzed **four core metrics** to evaluate game quality and player commitment:

#### Review Volume Over Time
- **Why it matters:** Tracks game momentum and community engagement
- **What we tracked:** Monthly review counts from 2010-2019
- **Insight:** Games with flat review volume show sustained appeal; games with sharp peaks then crashes show buzz

#### Sentiment Analysis
- **Why it matters:** Distinguishes quality games from broken ones
- **What we tracked:** 
  - % of reviews marked "Recommended"
  - Trends in recommendation % month-over-month
  - Sentiment changes from Early Access → Full Release
- **Insight:** Games with declining sentiment post-launch had quality issues; stable sentiment indicates reliability

#### Player Commitment (Hours Played)
- **Why it matters:** Hours played indicates depth of engagement, not casual reviewing
- **What we tracked:** Total and average hours played per review, per month
- **Insight:** Deep engagement (50+ hours) signals serious players; low engagement signals casual reviews of questionable value

#### Early Access vs Full Release Dynamics
- **Why it matters:** Transition quality predicts post-launch success
- **What we tracked:** Review Sentiment in early access

---

### 2. **Tools & Methodology**

#### Data Exploration & Processing: SQLite
- **Purpose:** Explore 14,617 reviews, identify patterns, create derived tables
- **Process:**
  1. Loaded steam_reviews.csv into SQLite database
  2. Created multiple views for different analytical perspectives
  3. Wrote SQL queries to aggregate reviews by month, game, and early access status
  4. Exported clean datasets for Power BI visualization
- **Output:** 
  - SQL queries stored in `/docs/` directory
  - Processed tables stored in `/data/` directory
  - Views included: review_flow, momentum_loss_ranking, avg_hours_played_per_month_ea (early access), avg_hours_played_per_month.csv (post early access)

#### Dashboard & Visualization: Power BI
- **Purpose:** Transform raw metrics into actionable insights
- **Process:**
  1. Imported SQLite tables into Power BI
  2. Created calculated columns (momentum %, sentiment change, engagement score)
  3. Built interactive visualizations with slicers
  4. Designed dashboard layout for GameVault decision-making


#### Documentation & Iteration: AI Assistance
- **Purpose:** Create clear documentation and Help with Power Bi quirks
- **Process:**
  1. Used AI to create README and technical documentation
  2. Used AI to troubleshoot Power BI DAX calculations
- **Transparency:** All AI usage is disclosed; human judgment applied to findings and recommendations

---



## Data & Documentation Structure

### `/data/` Directory
Contains processed tables exported from SQLite:
- `review_flow.csv` - Monthly review counts by game
- `early_access_reviews.csv` and `avg_hours_played_per_month_ea.csv` - Early Access Data
- `avg_hours_played_per_month.csv` - Post Early Acces Data
- `momentum_loss_ranking.csv` - Games ranked by momentum los%

### `/docs/` Directory
Contains SQL queries used for analysis

### `/dashboard/`
Contains Power BI file.

---

## Tools & Technologies

| Tool | Purpose | Usage |
|------|---------|-------|
| **SQLite** | Data storage & exploration | Created tables, views, aggregations |
| **SQL** | Data querying & transformation | 15+ queries for different analytical perspectives |
| **Power BI** | Visualization & dashboarding | Created 4 dashboard pages with filters and interactivity |
| **Claude (AI)** | Documentation & Power Bi optimisation | created README, troubleshot Power BI |

---

## Conclusion

This analysis provides GameVault with a **data-driven framework** for identifying acquisition targets. Rather than relying on surface-level metrics (star ratings), we analyze **temporal patterns** that reveal which games have genuine, sustained player engagement.

**Bottom Line:** Acquire games with stable momentum and engaged players. Avoid games with >90% momentum loss unless positioning as revival opportunities.

---

**Assessment Date:** 2026  
**Data Period:** 2010-12 to 2019-02  
**Total Reviews Analyzed:** 14,617  
**Games Analyzed:** 23  
**Dashboard Created:** Power BI
