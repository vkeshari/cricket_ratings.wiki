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
  <summary> View Table 0.1 </summary>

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
  <summary> View Table 0.2 </summary>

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

> [!IMPORTANT]
> Unless stated otherwise, all analyses in future sections will only be on this reduced dataset. For example, if we say "average rating over all days of the year" we are taking the average over only those days where a rating change took place and for only those players who had a rating above zero on the respective days.

### That's a Lot of Data
In total we have more than 1.4 million data points to analyse.

To make sense of it all, we will be using a lot of graphs to visualise our dataset. Many of these graphs will come in 6 variations: One each for pairs of the 3 formats and 2 types, similar to table 0.2 above.

Graphs that only cover past time periods will only come in those formats that were played at that time. For example, graphs from the 1990s may only be for Tests, ODIs or both. Similarly, those from the 1960s may only come in 2 variations (Batting and Bowling for Test Cricket only).

The data from Table 0.1 is shown in Figure 0.1 below, but instead of total days for each decade, we have plotted the total days for every year on a bar chart. This graph comes in 3 variations: one each for Test cricket, ODIs and T20s.

### Figure 0.1

<details><summary> About this Figure </summary><br>

  * On the horizontal axis (bottom scale) is time. There is one green bar for every year.
  * On the vertical axis (left scale) is the number of days when there was a change in ratings. The taller a bar, the more days in that year had a change in ratings.
  * The height of bars should approximately match the total number of games played in each year, assuming that the ratings were updated after every match and no two matches ended on the same day.
</details>

<details><summary> View Figure 0.1 </summary><br>

  * <details><summary> Test Cricket </summary><br>
      <img src="images/bar/datapoints/test_1901_2024.png" width = 960 height = 540>
    </details>
  * <details><summary> ODIs </summary><br>
      <img src="images/bar/datapoints/odi_1975_2024.png" width = 540 height = 540>
    </details>
  * <details><summary> T20Is </summary><br>
      <img src="images/bar/datapoints/t20_2007_2024.png" width = 540 height = 540>
    </details>
</details>

> **Figure 0.1**: Data points in each year by format

#### Observations
* Note the empty years between 1915-1920 and 1940-1945 for Test cricket. Those are the two World Wars. No international cricket was played during those years. We will skip these years from our analysis.
* Note how little Test cricket was played in the years before 1950, and how much of it was played after 1990. The same can be seen for ODIs as well. This can be explained by more teams gaining full member status over the years and more frequent international tours since the advent of air travel.
* Test cricket peaked in 2002, and ODIs in 2007.
* 1970 and 2020 were the worst years for Test cricket, and 2018 and 2020 for ODIs.

## What to expect
In each section and subsection below, you will see graphs and their accompanying explanations similar to figure 0.1 above. This will be followed by observations that we made from the data in the graph, and any conclusions depending on what we were looking for in the graph.

In addition to graphs, we will use some basic terms from the field of statistics to talk about the data, e.g., averages, medians, percentiles, quartiles, distributions, etc. Every attempt has been made to use simple language where possible. However, some prior knowledge of basic statistics and reading graphs will help in fully understanding this analysis.

With all this understood, let’s dive right in. This is going to be a long read, so sit back and relax with a cup of tea 🍵.

# Chapter 1: It's Lonely at the Top

Let’s warm-up with some simple graphs over time about the players at the top. The ICC has made claims about the meaning of 500+, 750+ and 900+ ratings, so let’s look into them.

## A “Good, Solid" Rating

How many players have had a 500+ rating throughout history? Take a look at Figure 1.1 below.

### Figure 1.1

<details><summary> About this Figure </summary><br>

* On the horizontal axis (bottom scale) is time: starting in 1901 for Test cricket, in 1975 for ODIs and in 2007 for T20Is. Each scale ends on 2024-07-01. Data for every date in these time periods is plotted.
* On the vertical axis (left scale) is the number of players that have a rating above a threshold on each date.
  * The blue line at the top is the number of players with a rating above 0 on each date, or in other words, the total number of players we have non-zero ratings for.
  * The red line at the bottom is the number of players with a rating of at least 500 on each date, or what the ICC describes as a “good, solid rating”. Solid red bars show the average number of players per decade for Test cricket and per 5 years for ODIs and T20Is.
</details>

<details><summary> View Figure 1.1 </summary><br>

  * <details><summary>Test Batsmen</summary><br>
      <img src="images/line/aboverating/1_500_decadal_test_batting_1901_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>Test Bowlers</summary><br>
      <img src="images/line/aboverating/1_500_decadal_test_bowling_1901_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>ODI Batsmen</summary><br>
      <img src="images/line/aboverating/1_500_fiveyearly_odi_batting_1975_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>ODI Bowlers</summary><br>
      <img src="images/line/aboverating/1_500_fiveyearly_odi_bowling_1975_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>T20I Batsmen</summary><br>
      <img src="images/line/aboverating/1_500_fiveyearly_t20_batting_2007_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>T20I Bowlers</summary><br>
      <img src="images/line/aboverating/1_500_fiveyearly_t20_bowling_2007_2024.png" width = 960 height = 540>
    </details>
</details>

> **Figure 1.1**: No. of players with ratings above 0 (blue) and 500 (red). Average no. of players above 500 are shown as solid red bars.

#### Observations
* Not surprisingly, the total number of players caps at 100 for each format and type except for test batsmen before 1950 and test bowlers before 1990. This is because, as mentioned above under Data Limitations, we only have access to the top 100 players in each format and type on any given date.
* Test cricket
  * There were about ~60% as many bowlers as there were batsmen in Test cricket between 1901 and 1950 (see blue line on top). Similarly, we see about ~60% as many bowlers with ratings above 500 compared to batsmen, a trend that continues beyond 1950 to present day.

    | Time span | Batsmen over 500 | Bowlers over 500 |
    | :-- | --: | --: |
    | 1900s - 1940s | 10 ~ 15 | ~ 5 |
    | 1950s - 1990s | 25 ~ 35 | 15 ~ 20 |
    | 2000s - 2010s | 45 ~ 50 | 25 ~ 30 |
    | 2020s (ongoing) | ~ 55 | ~ 35 |

* ODIs
  * The number of players with ratings above 500 is small to start with but stabilises after 1985. After that, it seems to grow gradually as more teams start playing ODI cricket, but only for batsmen.
    * The number of batsmen with ratings above 500 has grown gradually from ~40 in the 1980s to ~65 since 2015.
    * The number of bowlers with ratings above 500, on the other hand, has stayed consistent at around 40 ~ 45 since 1995.
  * Unlike Test cricket, we don’t see a 60% ratio between the number of batsmen and bowlers with ratings above 500.
* T20Is
  * Player counts above a rating of 500 stabilised around 2010-2012.
  * Both batsmen and bowlers have similar player counts above a rating of 500: about 25 ~ 30 up to 2015 and 35 ~ 40 after 2015. These numbers haven’t changed much in recent years even though about 70+ teams have been playing enough T20 internationals since 2019 to feature in ICC’s official team rankings.

In summary, the number of players with a “good, solid rating” of 500 is not consistent across formats. It has grown over time as expected, but even in recent years we see a wide range between batting and bowling and across formats. Here is a summary for recent years:

| Format | Batsmen over 500 | Bowlers over 500 |
| :-- | --: | --: |
| Test cricket | 45 ~ 55 | 25 ~ 35 |
| ODIs | 60 ~ 65 | 40 ~ 45 |
| T20Is | 35 ~ 40 | 35 ~ 40 |

## A “World Top 10" Rating?
How many players have had a rating above 750 throughout history? And how many above 900? Take a look at figure 1.2 below.

### Figure 1.2

<details><summary> About this Figure </summary><br>

These graphs are similar to those in figure 1.1, except for the rating thresholds of the lines.
* The blue line at the top is the number of players with a rating of at least 750, or what ICC describes as “usually in the top 10”. Solid blue bars show the average number of players per decade for Test cricket and per 5 years for ODIs and T20Is.
* The red line at the bottom is the number of players with a rating of at least 900, or what the ICC describes as a “supreme achievement”.
</details>

<details><summary> View Figure 1.2 </summary><br>

  * <details><summary>Test Batsmen</summary><br>
      <img src="images/line/aboverating/750_900_decadal_test_batting_1901_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>Test Bowlers</summary><br>
      <img src="images/line/aboverating/750_900_decadal_test_bowling_1901_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>ODI Batsmen</summary><br>
      <img src="images/line/aboverating/750_900_fiveyearly_odi_batting_1975_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>ODI Bowlers</summary><br>
      <img src="images/line/aboverating/750_900_fiveyearly_odi_bowling_1975_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>T20I Batsmen</summary><br>
      <img src="images/line/aboverating/750_900_fiveyearly_t20_batting_2007_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>T20I Bowlers</summary><br>
      <img src="images/line/aboverating/750_900_fiveyearly_t20_bowling_2007_2024.png" width = 960 height = 540>
    </details>
</details>

> **Figure 1.2**: No. of players with ratings above 750 (blue) and 900 (red). Average no. of players above 750 are shown as solid blue bars.

#### Observations
* Test cricket
  * There have been about 10 test batsmen above a rating of 750 on most days since the 2000s, but there were only 3-5 on average for the majority of years during 1950-2000.
  * About 10 test bowlers have had a rating above 750 on most days since 2015, but only about 5 did for most of the years during 1950-2015. 
  * Between 1-2 test batsmen frequently breach the 900 mark. 1-2 test bowlers have breached the 900 mark on several occasions, and more of them seem to be doing it in recent years.
* ODIs
  * There were 10 or more ODI batsmen above a rating of 750 during 2017-2021, but on most other days throughout history only 4-8 ODI batsmen on average had a rating above 750.
  * Only 3-5 ODI bowlers have a rating above 750 on most days up to 2008. Since 2008, it has been so rare that a rating of 750 by itself can be considered a “supreme achievement”.
  * Between 1-3 ODI batsmen and 1-2 ODI bowlers frequently had a rating above 900 during the 1980s in spite of fewer teams playing ODIs at that time. It has been very rare since then and non-existent for ODI bowlers since 2009.
* T20Is
  * Only 4 T20I batsmen on average have a rating above 750. T20I batsmen have breached the 900 mark on only 3 occasions.
  * Only 1-2 T20I bowlers on average have a rating above 750. No T20I bowler has had a rating above 750 since mid-2022. No T20I bowler has ever had a rating above 900.

In summary, we find the ICC’s claim that a 750+ rating is “usually world top 10” to be incorrect for most years that cricket has been played. It certainly holds true for test cricket in recent years, but in all other formats today and in all formats throughout history there have been far fewer players with a rating above 750. Limited-overs bowlers in particular hardly ever have a 750+ rating. The “supreme achievement” of a 900+ rating is only supreme for Test batsmen and bowlers, and ODI batsmen. For everyone else, it is more of an “impossible achievement”.

Here is a summary for recent years:

| Format | Batsmen over 750 | Bowlers over 750 |
| :-- | --: | --: |
| Test cricket | 9 ~ 11 | 8 ~ 11 |
| ODIs | 3 ~ 12 | 1 ~ 2 |
| T20Is | 3 ~ 5 | 1 ~ 2 |

## The Real Top-10 Rating
So what rating threshold actually makes a top 10 player? Or top 5? Or the top player? Take a look at figure 1.3 below.

### Figure 1.3

<details><summary> About this Figure </summary><br>

* Similar to figures 1.1 and 1.2, the horizontal axis (bottom scale) represents time.
* The vertical axis (left scale) represents the player rating for whoever has the 1st, 5th and 10th ranks on each date. Note that this scale starts at 500 because we are only looking at the ratings of highly ranked players.
  * The top line in blue is the rating of the top-ranked player, or the player with the highest rating on each day.
  * The pink-red line in the middle is the rating of the player ranked 5th on each day.
  * The orange-yellowish line at the bottom is the rating of the player ranked 10th on each day.
* Average values are shown as bars for each line, per decade for Test cricket and per 5 years for ODIs and T20Is.
</details>

<details><summary> View Figure 1.3 </summary><br>

  * <details><summary>Test Batsmen</summary><br>
      <img src="images/line/comparison/1_5_10_test_batting_1901_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>Test Bowlers</summary><br>
      <img src="images/line/comparison/1_5_10_test_bowling_1901_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>ODI Batsmen</summary><br>
      <img src="images/line/comparison/1_5_10_odi_batting_1975_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>ODI Bowlers</summary><br>
      <img src="images/line/comparison/1_5_10_odi_bowling_1975_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>T20I Batsmen</summary><br>
      <img src="images/line/comparison/1_5_10_t20_batting_2007_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>T20I Bowlers</summary><br>
      <img src="images/line/comparison/1_5_10_t20_bowling_2007_2024.png" width = 960 height = 540>
    </details>
</details>

> **Figure 1.3**: Ratings for players with ranks 1 (blue), 5 (pink-red) and 10 (orange-yellow). Average ratings at each rank are shown as solid bars.

#### Observations
* Here is a summary of the actual rating thresholds above which players have usually qualified as Top 10 and Top 5 for each type and format in recent years (since around 2010) as per the graph.

  | Format | Type | Top 10 Rating<br>Threshold | Top 5 Rating<br>Threshold |
  | :-- | :-- | --: | --: |
  | Test | Batting | 750 | 825 |
  | Test | Bowling | 725 | 800 |
  | ODI | Batting | 725 | 775 |
  | ODI | Bowling | 650 | 675 |
  | T20I | Batting | 650 | 725 |
  | T20I | Bowling | 650 | 675 |

* We see a drop in ratings for all three ranks of ODI bowlers around 2008, similar to that in figure 1.2. The top rating dropped from 850+ to ~750, along with corresponding drops in Ranks 5 and 10, and these ratings have stayed there since then. Did the ICC make an unannounced change in the way they calculate ODI bowlers rating in 2008 that made it harder to get ratings at the top end of the rating scale?
* Similarly, we see an increase in Test batting ratings in the years 1994-2008, and a temporary drop in ODI batting ratings during 2002-2010. However, these are more gradual changes that might be explained by the changing balance between bat and bowl in international cricket.

In summary:
* T20I rating thresholds at both ranks are lower than those for Test cricket and ODIs.
* Bowling ratings thresholds are lower than batting ratings across formats. They are especially low for T20I and ODI bowlers.
* In 2008, something strange happened to how ODI bowling ratings were calculated.

# Chapter 2: Far from Normal

With that warm-up round out of the way, let’s dive into our full dataset and see what the entire range of ratings looks like.

When we started this study we went in with the assumption that the ratings would be more or less normally distributed (more players in the middle with mean at 500 and less on both sides around it), especially because the ICC had given interpretations of ratings above 500, 750 and 900 which we thought were based on standard deviations above the mean. This assumption was (very) incorrect. Let’s see what the rating distribution actually looks like.

## When can we study Rating Distributions?
To study the full range of ratings, we are looking for periods of time with the following criteria:
* It was long enough (at least one decade),
* Enough cricket was played (10 or more matches per year) during the period,
* Enough players were playing international cricket (50+ batsmen and 30+ bowlers) during the period, and
* Not more than 100 players with non-zero ratings were playing each day during the period (because we cannot build a full distribution without lower than 100th ranked players).

Take a look at figure 1.1 again. Only the blue line at the top this time.

### Figure 1.1 (revisited)

<details><summary> View Figure 1.1 </summary><br>

  * <details><summary>Test Batsmen</summary><br>
      <img src="images/line/aboverating/1_500_decadal_test_batting_1901_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>Test Bowlers</summary><br>
      <img src="images/line/aboverating/1_500_decadal_test_bowling_1901_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>ODI Batsmen</summary><br>
      <img src="images/line/aboverating/1_500_fiveyearly_odi_batting_1975_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>ODI Bowlers</summary><br>
      <img src="images/line/aboverating/1_500_fiveyearly_odi_bowling_1975_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>T20I Batsmen</summary><br>
      <img src="images/line/aboverating/1_500_fiveyearly_t20_batting_2007_2024.png" width = 960 height = 540>
    </details>
  * <details><summary>T20I Bowlers</summary><br>
      <img src="images/line/aboverating/1_500_fiveyearly_t20_bowling_2007_2024.png" width = 960 height = 540>
    </details>
</details>

> **Figure 1.1**: No. of players with ratings above 0 (blue) and 500 (red). Average no. of players above 500 are shown as solid red bars.

#### Observations
No time period fits all our criteria for both ODI and T20I formats. There are always 100 or more players in these formats except during short periods at the very beginning of each format, which are all much shorter than a decade. We therefore cannot use ODI and T20I ratings for analysing the full distribution of ratings.

For Test cricket, we make the following observations:
* Not enough cricket was played in the 1900s, 1910s, 1920s and 1940s due to the two World Wars and because there were a small number of total teams (see figure 0.1). There were also less than 50 batsmen and 30 bowlers active in international cricket in those decades (see figure 1.1).
* The 1930s fits all our criteria for both batsmen and bowlers. There are about 60-95 batsmen and 45-60 bowlers active on all days during this period, and we have 85 total days of rating changes to aggregate over.
* There were more than 100 test batsmen but less than 100 bowlers during 1950-1990, so those four decades fit our criteria for bowlers only.
* There were more than 100 test batsmen and bowlers each after 1990, so those years don’t fit our criteria.

We have therefore identified the following decades to do our analysis:
* The 1930s for test batsmen
* The 1930s, 50s, 60s, 70s and 80s for test bowlers

Let’s continue.
