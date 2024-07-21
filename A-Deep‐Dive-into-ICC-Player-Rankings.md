# Introduction

## What are Player Rankings?

The ICC maintains and publishes a list of batting, bowling and all-rounder rankings for each format on their [Rankings Website](https://www.icc-cricket.com/rankings). Players are assigned ratings on a scale of 0 to 1000 based on their recent performances, and then ranked in decreasing order of rating. These ratings (and therefore rankings) are updated regularly: usually at least once a week per format when international cricket is being played in that format. At any given time, the top 100 ranked batsmen, bowlers and all-rounders and their ratings in each format, and for both men’s and women’s cricket, can be viewed on the rankings website.

> [!NOTE]
> Note that player rankings are independent from team rankings, which are also published by the ICC on the same website and used to determine qualification for certain tournaments including World Cups.

## Why dive deep into rankings?

As an official list published by ICC, the player rankings are often referenced by professionals and journalists covering cricket. They may even affect players’ impression on selectors and other leaders in their clubs and associations, thereby impacting their chances of selection for various tournaments, or their longevity, status and/or compensation.

**We believe that a rating system that can have real-world consequences on players’ careers must be held up to scrutiny by independent, third-party analysis.**

In this document we are going to do a deep-dive into what these rankings look like, how they are distributed, and how they change over time. In this process, we will identify some quirks about the rating system that can impact players’ rankings in unexpected ways. Finally, we are going to recommend some changes to the rating system that can address these concerns.

## How are Player Ratings calculated?

The ICC does not disclose the algorithms used for calculating players’ ratings. However, we can gather the following information from the “About Rankings” and “Player Rankings FAQs” pages on their website:
* After each game, each player involved in the game is assigned two scores between 0 and 1000, one each for their batting and bowling   performances in that game. Let’s call these the player’s batting and bowling r-scores for that match.
> [!IMPORTANT]
> **R-Score** is not a term officially used by the ICC. We are defining it here specifically as the rating points assigned to a player for their individual innings. This is to distinguish these rating points for individual innings from the overall Ratings of a player that we see on the Rankings list.
* The r-scores assigned for each inning can depend on several factors such as strength of opposition and playing conditions. All of these   are “pre-programmed” mathematical calculations and no subjective assessment is made by humans in assigning these r-scores. There is a   different set of calculations for Tests, ODI and T20Is.
* A player’s overall batting and bowling ratings at any time in each format is a “sophisticated moving average” of their respective   batting and bowling r-scores in each game that they have played in the recent past in that format. As a moving average of r-scores in   individual games, the overall rating also falls on a scale of 0 to 1000. An all-rounder's ratings are calculated by combining their batting and bowling ratings.
* Players lose rating points for each game they miss for their team, and are removed from rankings if they haven’t played any games from   their team for about a year, or if they announce retirement. Similarly, new players don’t appear on the rankings list until they have   played enough games to have a high enough moving average of r-scores.
* A rating of 500 or more is considered a “good, solid rating”, 750 or more usually means “world top 10”, and 900 or more is a “supreme   achievement”.
  > These aren’t our opinions. We are summarising and quoting from what’s written on the official website.

# Our Dataset
We do not have any details about the rating algorithm, so we cannot rebuild current or historical ratings data ourselves.
> Let’s assume that there is a complex set of calculations involved in the calculation of ratings that are backed by strong statistical methods, and that the ratings are calculated and published accurately and in good faith.

We can, however, do the next best thing. These ratings have been calculated back in time all the way to the first international games in each format, and the ICC makes all-time best ratings, as well as date-specific top 100 ratings, for both batting and bowling and for each format available publicly. With some computer internet magic, we were able to obtain a full history of ratings for every day going back to the year 1901.

Our dataset contains ratings for each format on every day in the following time periods:
| Format | Start Date | End Date |
| :-- | --: | --: |
| Test Cricket | 1901-01-01 | 2024-07-01 |
| ODIs | 1975-01-01 | 2024-07-01 |
| T20Is | 2007-01-01 | 2024-07-01

## Data Limitations
We would like to point out the following limitations of our dataset:
* We only have ratings for the top 100 batsmen and bowlers on any given date. If there were more than 100 players playing in a format on any date, we are missing data at the lower end of the rating scale. For ODIs and T20Is, this means that most of our analyses will be restricted to players with ratings higher than 500. For Test cricket, it depends on the decade. More on this later.
* We don’t have data for inning-by-inning r-scores for players, but only for the ratings as they appear in the charts after the “sophisticated moving average” of r-scores has been calculated. Therefore, we cannot do any analysis on the distribution of r-scores assigned to individual innings.
* We don’t have data for dates when the ratings weren’t updated or published online. This is particularly true for dates after 2021, when the rating update schedule was officially changed to once a week only, which means that we may not have data on match-by-match changes during periods when a lot of matches were played, for example during a World Cup. However, we will be doing aggregate analysis on long time periods (one year or longer), so this should not be an issue for us.

## Understanding the Data
We have a large dataset spanning 124 years. Let us trim it down to only the useful bits first.

First, we remove those dates when there was no change in ratings in each format, i.e., no international games were played in that format or the ratings weren’t updated on those days for other reasons. Table 0.1 below shows the total number of days remaining per decade in each format. This is also quite a good indication of how much cricket was played in each format over time.

### Table 0.1
<details>
  <summary> View Table </summary>

| Decade | Test Cricket | ODIs | T20Is |
| --: | --: | --: | --: |
| 1900s | 42 |   |  |
| 1910s | 29 |   |  |
| 1920s | 50 |   |  |
| 1930s | 85 |   |  |
| 1940s | 44 |   |  |
| 1950s | 164 |   |  |
| 1960s | 175 |   |  |
| 1970s | 188 | 48 |  |
| 1980s | 254 | 459 |  |
| 1990s | 314 | 817 |  |
| 2000s | 419 | 1191 | 77 |
| 2010s | 386 | 948 | 583 |
| 2020s | 143 | 400 | 537 |
| TOTAL | 2293 | 3863 | 1197 |
</details>

> **Table 0.1**: No. of days of rating changes by decade for each format.

Next, we remove all players that have a rating of zero from each day’s ratings. Table 0.2 below contains a summary of how many total data points we are left with in our dataset for each format and type.

### Table 0.2
<details>
  <summary> View Table </summary>

| Format | Type | Total Data Points |
| :-- | :-- | --: |
| Test | Batting | 221 022 |
| Test | Bowling | 193 897 |
| ODI | Batting | 386 166 |
| ODI | Bowling | 383 345 |
| T20I | Batting | 119 700 |
| T20I | Bowling | 114 351 |
</details>

> **Table 0.2**: Total data points by Format (Test, ODI, T20I) and type (Batting, Bowling).

### That's a Lot of Data
In total we have more than 1.4 million data points to analyse.

To make sense of it all, we will be using a lot of graphs to visualise our dataset. Many of these graphs will come in 6 variations: One each for pairs of the 3 formats and 2 types, similar to table 0.2 above.

Graphs that only cover past time periods will only come in those formats that were played at that time. For example, graphs from the 1990s may only be for Tests, ODIs or both. Similarly, those from the 1960s may only come in 2 variations (Batting and Bowling for Test Cricket only).

The data from Table 0.1 is shown in Figure 0.1 below, but instead of total days for each decade, we have plotted the total days for every year on a bar chart. This graph comes in 3 variations: one each for Test cricket, ODIs and T20s.

### Figure 0.1

<details>
  <summary> About this Graph </summary>

  * On the horizontal axis (bottom scale) is time. There is one bar for every year between 1901 and 2024.
  * On the vertical axis (left scale) is the number of days when there was a change in ratings. The taller the bar, the more days in the year had a change in ratings. These should match the total number of games played in each year, assuming that the ratings were updated after every match and no two matches ended on the same day.
</details>

<details><summary> Test Cricket </summary>
  <img src="images/bar/datapoints/test_1901_2024.png" style="width:640px;height:360px;overflow:scroll">
</details>

<details><summary> ODIs </summary>
  <img src="images/bar/datapoints/odi_1975_2024.png" style="width:360px;height:360px;overflow:scroll">
</details>

<details><summary> T20Is </summary>
  <img src="images/bar/datapoints/t20_2007_2024.png" style="width:360px;height:360px;overflow:scroll">
</details>

> **Figure 0.1**: Data points in each year by format

#### Observations
* Note the empty years between 1915-1920 and 1940-1945. Those are the two World Wars. No international cricket was played during those years. We will skip these years from our analysis.
* Note how little cricket was played in the years before 1950, and how much of it was played after 1990. The same can be seen for ODIs as well. This can be explained by more teams gaining full member status over the years and more frequent international tours.
* Test cricket peaked in 2002, and ODIs in 2007.
* 1970 and 2020 were the worst years for Test cricket, and 2018 and 2020 for ODIs.

## What to expect
In each section and subsection below, you will see graphs and their accompanying explanations similar to figure 0.1 above. This will be followed by observations that we made from the data in the graph, and any conclusions depending on what we were looking for in the graph.

In addition to graphs, we will use some basic terms from the field of statistics to talk about the data, e.g., averages, medians, percentiles, quartiles, distributions, etc. Every attempt has been made to use simple language where possible. However, some prior knowledge of basic statistics and reading graphs will help in fully understanding this analysis.

With all this understood, let’s dive right in. This is going to be a long read, so sit back and relax with a cup of tea 🫖 .


