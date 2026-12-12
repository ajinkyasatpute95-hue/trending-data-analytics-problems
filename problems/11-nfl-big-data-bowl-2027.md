# 11 · NFL Big Data Bowl 2027: Combine → NFL performance

**Level:** Advanced · **Skills:** Player-tracking data, metric design, sports analytics writeups
**Source:** [Kaggle Featured Hackathon: NFL Big Data Bowl 2027](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027). $100,000 prize pool (Open and University tracks), ~1,000 teams, final submission deadline 6 Jan 2027 (UTC)

## Context

Every spring, top college prospects are tested at the NFL Scouting Combine: 40-yard dash, short shuttle, 3-cone drill and more. Stopwatch times only capture a fraction of how an athlete moves. In 2027 the NFL provides **10 Hz sensor tracking data from Combine drills** alongside **regular-season game tracking data**. The question: *which movement traits in drills actually translate to NFL performance?*

## Data

Combine drill tracking data plus NFL regular-season tracking data (see the Data tab for files and schemas). Tracking data means x/y position, speed, acceleration and direction, 10 times per second.

**Tips from the organisers:** go narrow. Focus on one position group, one drill or one movement trait rather than trying to evaluate every prospect.

## Tasks

### Level 1 · Warm-up
1. Load one drill for one player and animate or plot the path. Compute peak speed, time to peak speed, and peak deceleration.
2. Compare sensor-based numbers with the official stopwatch time for the same drill. How closely do they agree?

### Level 2 · Core analysis
3. Pick one focus, for example:
   - **Route running / coverage:** deceleration into breaks and acceleration out of cuts (WR, DB) vs. in-game separation
   - **Trench play:** first-step quickness and lateral agility (OL, DL) vs. pass-rush or run-block outcomes
   - **Drill translation:** where tracking adds information beyond traditional drill times
4. Design 1 to 3 movement metrics with precise definitions. Link them to an in-game outcome you also compute from game tracking data.
5. Test the relationship properly: control for position and body size, show uncertainty (bootstrap CIs or a mixed model), and check that you aren't just rediscovering the 40-yard dash.

### Level 3 · Stretch
6. Build a "hidden talent" list: players whose drill movement profile beat their stopwatch numbers, and how they performed as rookies.
7. Write the result up for a coaching audience: how would a scout use this metric next spring?

## Deliverable

A Kaggle notebook plus a writeup of **≤ 2,000 words and < 10 tables or figures** (the competition's limits are good discipline).

## Self-review rubric (mirrors the competition's)

| Criterion | Weight | Good looks like |
|---|---|---|
| Football | 30% | Usable week to week; handles football's complexity; novel |
| Data science | 30% | Correct, backed by data, appropriate models |
| Writeup | 20% | Clear motivation, easy to follow |
| Data visualisation | 20% | Accessible, accurate, inventive charts |
