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
* The r-scores assigned to each player can depend on several factors such as strength of opposition and playing conditions. All of these   are “pre-programmed” mathematical calculations and no subjective assessment is made by humans in assigning these r-scores. There is a   different set of calculations for Tests, ODI and T20Is.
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
| :--- | ---: | ---: |
| Test Cricket | 1901-01-01 | 2024-07-01 |
| ODIs | 1975-01-01 | 2024-07-01 |
| T20Is | 2007-01-01 | 2024-07-01

## Data Limitations
We would like to point out the following limitations of our dataset:
* We only have ratings for the top 100 batsmen and bowlers on any given date. If there were more than 100 players playing in a format on any date, we are missing data at the lower end of the rating scale. For ODIs and T20Is, this means that most of our analyses will be restricted to players with ratings higher than 500. For Test cricket, it depends on the decade. More on this later.
* We don’t have data for inning-by-inning r-scores for players, but only for the ratings as they appear in the charts after the “sophisticated moving average” of r-scores has been calculated. Therefore, we cannot do any analysis on the distribution of r-scores assigned to individual innings.
* We don’t have data for dates when the ratings weren’t updated or published online. This is particularly true for dates after 2021, when the rating update schedule was officially changed to once a week only, which means that we may not have data on match-by-match changes during periods when a lot of matches were played, for example during a World Cup. However, we will be doing aggregate analysis on long time periods (one year or longer), so this should not be an issue for us.

