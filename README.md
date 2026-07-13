Data Science Final Project: Historical Trends for World Cup
================
Zhiao Hong Toh
2026-07-01

# Analysis of the FIFA World Cup trends

------------------------------------------------------------------------

Prepared by Zhiao Hong Toh

# Introduction

------------------------------------------------------------------------

The FIFA World Cup is the most widely watched sporting event on earth,
especially this year 2026, as the host countries are in Canada, Mexico,
and the United States. It is the first time in history the tournament is
co-hosted by three nations, featuring 16 host cities across North
America with matches taking place from June 11 to July 19, 2026. Aside
from determining the winner, World Cup tournaments offer a rich record
of how the game has evolved throughout a nearly century of matches. Many
enthusiast of the world cup studies different factors contribute to the
team’s success, including the team’s offensive and defensive strategies,
tournament structure, and the match outcomes among the various teams.

The goal of this report is to explore the historical data insight of the
FIFA World Cup to analyse the scoring pattern, matches, goal scored,
host-nation performance, women’s and men’s tournament differences and
changes in the championship across the tournament’s history.

In pursuit of the stated goal, I will explore the following four
research questions to guide the analysis:

1.  Do women’s World Cup tournaments have a higher average number of
    goals per match compared to men’s World Cup tournaments?

2.  Do host countries have a higher win percentage and goal difference
    compared to non-host teams in World Cup matches?

3.  How has the increase of the World Cup tournament size affected
    scoring patterns over time?

4.  How strongly does scoring the first goal influence the outcome of
    World Cup matches?

# Data

------------------------------------------------------------------------

## Structure

The data originates from Joshua Fjelstul’s comprehensive GitHub
repository compiled into the `worldcup` database R package. The link to
the dataset is : <https://github.com/jfjelstul/worldcup.git>

The Fjelstul World Cup Database is a comprehensive database about the
FIFA World Cup created by Joshua C. Fjelstul, Ph.D. that covers all 22
men’s tournaments (1930-2022) and all 9 women’s tournaments (1991-2019).
The database includes 27 datasets (over 1.5 million data points) that
cover all aspects of the World Cup.

The database has been featured by The BBC, Sky Sports, The Washington
Post, The Times, FiveThirtyEight, The Markup, Data is Plural, Agence
France-Presse (AFP), Barron’s, Latinometrics, The National, Hindustan
Times, DataCamp, and Neo4J. I read the tables directly from the package
so the report is fully reproducible.

### Dataset selection

Utilizing all of the csv would have introduced too many variables, so I
choose the targeted cvs named ‘tournament’,‘matches’,‘host_countries’,
and ‘goals’.

- ‘tournament’ tables describes how each tournament was organized and
  how each tournament progressed over the years, including the host
  country, the winner, the dates of the tournament, and information
  about the format of each tournament.

- ‘matches’ has all the records of the World cup matches and is one
  observation per tournament. It includes the home team, the away team,
  the country that the match was played, the final score, the result of
  the match (home team win, away team win, draw, replayed), and the
  winner.

- ‘host_countries’ gives the record of all host countries over the world
  cup history since a tournament can have a multiple host countries.
  This data set will be helpful to look into the final performance of
  the host country, and tournament_standings gives the finishing
  position of teams.

- ‘goals’ will provides all the details of the goal scored by the team,
  the player who scored the goal, or the player of the team who scored
  the goal. However, this data set does not include converted penalties
  in a penalty shootout

# Cleaning the data set

First, I need to import the library on the ‘worldcup’ package into my
file to access the files. Since the ‘worldcup’ package already contains
all required data sets, the data can be loaded directly into R without
importing individual CSV files. Although the data sets are already well
structured, only a subset of variables is required for this analysis.
Therefore, the data cleaning part will focus on selecting the relevant
variables, derived variables, and combining related data sets into data
frame, allowing clear and organized manner to answer the following
questions.

### Loading data packages and world cup data sets

### Exploring the data structure

I inspected key variables to understand their structure and verify that
important variables, such as tournament gender, were recorded
consistently. By using the function str(),summary(), View(), and
unique(), I will understand the available variables and identify those
needed for my analysis.

#### Tournament dataset

``` r
unique(tournaments$gender)
```

    ## NULL

``` r
str(tournaments)
```

    ## tibble [30 × 18] (S3: tbl_df/tbl/data.frame)
    ##  $ key_id            : int [1:30] 1 2 3 4 5 6 7 8 9 10 ...
    ##  $ tournament_id     : chr [1:30] "WC-1930" "WC-1934" "WC-1938" "WC-1950" ...
    ##  $ tournament_name   : chr [1:30] "1930 FIFA Men's World Cup" "1934 FIFA Men's World Cup" "1938 FIFA Men's World Cup" "1950 FIFA Men's World Cup" ...
    ##  $ year              : num [1:30] 1930 1934 1938 1950 1954 ...
    ##  $ start_date        : Date[1:30], format: "1930-07-13" "1934-05-27" ...
    ##  $ end_date          : Date[1:30], format: "1930-07-30" "1934-06-10" ...
    ##  $ host_country      : chr [1:30] "Uruguay" "Italy" "France" "Brazil" ...
    ##  $ winner            : chr [1:30] "Uruguay" "Italy" "Italy" "Uruguay" ...
    ##  $ host_won          : num [1:30] 1 1 0 0 0 0 0 1 0 1 ...
    ##  $ count_teams       : num [1:30] 13 16 15 13 16 16 16 16 16 16 ...
    ##  $ group_stage       : num [1:30] 1 0 0 1 1 1 1 1 1 1 ...
    ##  $ second_group_stage: num [1:30] 0 0 0 0 0 0 0 0 0 1 ...
    ##  $ final_round       : num [1:30] 0 0 0 1 0 0 0 0 0 0 ...
    ##  $ round_of_16       : num [1:30] 0 1 1 0 0 0 0 0 0 0 ...
    ##  $ quarter_finals    : num [1:30] 0 1 1 0 1 1 1 1 1 0 ...
    ##  $ semi_finals       : num [1:30] 1 1 1 0 1 1 1 1 1 0 ...
    ##  $ third_place_match : num [1:30] 0 1 1 0 1 1 1 1 1 1 ...
    ##  $ final             : num [1:30] 1 1 1 0 1 1 1 1 1 1 ...

``` r
#View(tournaments)
```

The table gives the information about the tournament information, which
contains 19 variables. Mainly is about the tournament name, year, start
and end date, host country, winner of the tournament, the number of
teams, the rounds the team made it to, and type of competition. The
function ‘unique(tournaments\$gender)’ does not work as it leads to NULL
because there is no gender column, but there is ‘competition’ variable
that identify the men’s or women’s competition, which is helpful to
answer the question 1.

#### Matches dataset

``` r
str(matches)
```

    ## tibble [1,248 × 37] (S3: tbl_df/tbl/data.frame)
    ##  $ key_id                   : int [1:1248] 1 2 3 4 5 6 7 8 9 10 ...
    ##  $ tournament_id            : chr [1:1248] "WC-1930" "WC-1930" "WC-1930" "WC-1930" ...
    ##  $ tournament_name          : chr [1:1248] "1930 FIFA Men's World Cup" "1930 FIFA Men's World Cup" "1930 FIFA Men's World Cup" "1930 FIFA Men's World Cup" ...
    ##  $ match_id                 : chr [1:1248] "M-1930-01" "M-1930-02" "M-1930-03" "M-1930-04" ...
    ##  $ match_name               : chr [1:1248] "France vs Mexico" "United States vs Belgium" "Yugoslavia vs Brazil" "Romania vs Peru" ...
    ##  $ stage_name               : chr [1:1248] "group stage" "group stage" "group stage" "group stage" ...
    ##  $ group_name               : chr [1:1248] "Group 1" "Group 4" "Group 2" "Group 3" ...
    ##  $ group_stage              : num [1:1248] 1 1 1 1 1 1 1 1 1 1 ...
    ##  $ knockout_stage           : num [1:1248] 0 0 0 0 0 0 0 0 0 0 ...
    ##  $ replayed                 : num [1:1248] 0 0 0 0 0 0 0 0 0 0 ...
    ##  $ replay                   : num [1:1248] 0 0 0 0 0 0 0 0 0 0 ...
    ##  $ match_date               : Date[1:1248], format: "1930-07-13" "1930-07-13" ...
    ##  $ match_time               : chr [1:1248] "15:00" "15:00" "12:45" "14:50" ...
    ##  $ stadium_id               : chr [1:1248] "S-240" "S-239" "S-239" "S-240" ...
    ##  $ stadium_name             : chr [1:1248] "Estadio Pocitos" "Estadio Gran Parque Central" "Estadio Gran Parque Central" "Estadio Pocitos" ...
    ##  $ city_name                : chr [1:1248] "Montevideo" "Montevideo" "Montevideo" "Montevideo" ...
    ##  $ country_name             : chr [1:1248] "Uruguay" "Uruguay" "Uruguay" "Uruguay" ...
    ##  $ home_team_id             : chr [1:1248] "T-30" "T-83" "T-87" "T-61" ...
    ##  $ home_team_name           : chr [1:1248] "France" "United States" "Yugoslavia" "Romania" ...
    ##  $ home_team_code           : chr [1:1248] "FRA" "USA" "YUG" "ROU" ...
    ##  $ away_team_id             : chr [1:1248] "T-46" "T-06" "T-09" "T-56" ...
    ##  $ away_team_name           : chr [1:1248] "Mexico" "Belgium" "Brazil" "Peru" ...
    ##  $ away_team_code           : chr [1:1248] "MEX" "BEL" "BRA" "PER" ...
    ##  $ score                    : chr [1:1248] "4–1" "3–0" "2–1" "3–1" ...
    ##  $ home_team_score          : num [1:1248] 4 3 2 3 1 3 4 3 1 1 ...
    ##  $ away_team_score          : num [1:1248] 1 0 1 1 0 0 0 0 0 0 ...
    ##  $ home_team_score_margin   : num [1:1248] 3 3 1 2 1 3 4 3 1 1 ...
    ##  $ away_team_score_margin   : num [1:1248] -3 -3 -1 -2 -1 -3 -4 -3 -1 -1 ...
    ##  $ extra_time               : num [1:1248] 0 0 0 0 0 0 0 0 0 0 ...
    ##  $ penalty_shootout         : num [1:1248] 0 0 0 0 0 0 0 0 0 0 ...
    ##  $ score_penalties          : Named chr [1:1248] "0-0" "0-0" "0-0" "0-0" ...
    ##   ..- attr(*, "names")= chr [1:1248] "France vs Mexico (1930-07-13)" "United States vs Belgium (1930-07-13)" "Yugoslavia vs Brazil (1930-07-14)" "Romania vs Peru (1930-07-14)" ...
    ##  $ home_team_score_penalties: num [1:1248] 0 0 0 0 0 0 0 0 0 0 ...
    ##  $ away_team_score_penalties: num [1:1248] 0 0 0 0 0 0 0 0 0 0 ...
    ##  $ result                   : chr [1:1248] "home team win" "home team win" "home team win" "home team win" ...
    ##  $ home_team_win            : num [1:1248] 1 1 1 1 1 1 1 1 1 1 ...
    ##  $ away_team_win            : num [1:1248] 0 0 0 0 0 0 0 0 0 0 ...
    ##  $ draw                     : num [1:1248] 0 0 0 0 0 0 0 0 0 0 ...

``` r
#View(matches)
```

The table gives the information about all the matches information, which
contains 37 variables. The structure of the data is more detail than the
previous because it records not just the tournament, it has the date,
stadium, city, country, home team details, away team details, score in
extra time and penalty shoot in either team, result, and performance.
This table is very important in the later analysis as there are many
relevant variables to help inform the possibility of home team win or
away team win, and their performance based on their result.

#### Goals dataset

``` r
str(goals)
```

    ## tibble [3,637 × 27] (S3: tbl_df/tbl/data.frame)
    ##  $ key_id           : int [1:3637] 1 2 3 4 5 6 7 8 9 10 ...
    ##  $ goal_id          : chr [1:3637] "G-0001" "G-0002" "G-0003" "G-0004" ...
    ##  $ tournament_id    : chr [1:3637] "WC-1930" "WC-1930" "WC-1930" "WC-1930" ...
    ##  $ tournament_name  : chr [1:3637] "1930 FIFA Men's World Cup" "1930 FIFA Men's World Cup" "1930 FIFA Men's World Cup" "1930 FIFA Men's World Cup" ...
    ##  $ match_id         : chr [1:3637] "M-1930-01" "M-1930-01" "M-1930-01" "M-1930-01" ...
    ##  $ match_name       : chr [1:3637] "France vs Mexico" "France vs Mexico" "France vs Mexico" "France vs Mexico" ...
    ##  $ match_date       : Date[1:3637], format: "1930-07-13" "1930-07-13" ...
    ##  $ stage_name       : chr [1:3637] "group stage" "group stage" "group stage" "group stage" ...
    ##  $ group_name       : chr [1:3637] "Group 1" "Group 1" "Group 1" "Group 1" ...
    ##  $ team_id          : chr [1:3637] "T-30" "T-30" "T-30" "T-46" ...
    ##  $ team_name        : chr [1:3637] "France" "France" "France" "Mexico" ...
    ##  $ team_code        : chr [1:3637] "FRA" "FRA" "FRA" "MEX" ...
    ##  $ home_team        : num [1:3637] 1 1 1 0 1 1 1 1 1 1 ...
    ##  $ away_team        : num [1:3637] 0 0 0 1 0 0 0 0 0 0 ...
    ##  $ player_id        : chr [1:3637] "P-05470" "P-99087" "P-60620" "P-94135" ...
    ##  $ family_name      : chr [1:3637] "Laurent" "Langiller" "Maschinot" "Carreño" ...
    ##  $ given_name       : chr [1:3637] "Lucien" "Marcel" "André" "Juan" ...
    ##  $ shirt_number     : num [1:3637] 0 0 0 0 0 0 0 0 0 0 ...
    ##  $ player_team_id   : chr [1:3637] "T-30" "T-30" "T-30" "T-46" ...
    ##  $ player_team_name : chr [1:3637] "France" "France" "France" "Mexico" ...
    ##  $ player_team_code : chr [1:3637] "FRA" "FRA" "FRA" "MEX" ...
    ##  $ minute_label     : chr [1:3637] "19'" "40'" "43'" "70'" ...
    ##  $ minute_regulation: num [1:3637] 19 40 43 70 87 23 45 69 21 30 ...
    ##  $ minute_stoppage  : num [1:3637] 0 0 0 0 0 0 0 0 0 0 ...
    ##  $ match_period     : chr [1:3637] "first half" "first half" "first half" "second half" ...
    ##  $ own_goal         : num [1:3637] 0 0 0 0 0 0 0 0 0 0 ...
    ##  $ penalty          : num [1:3637] 0 0 0 0 0 0 0 0 0 0 ...

``` r
# View(goals)
```

#### Host countries dataset

``` r
str(host_countries)
```

    ## tibble [31 × 7] (S3: tbl_df/tbl/data.frame)
    ##  $ key_id         : int [1:31] 1 2 3 4 5 6 7 8 9 10 ...
    ##  $ tournament_id  : chr [1:31] "WC-1930" "WC-1934" "WC-1938" "WC-1950" ...
    ##  $ tournament_name: chr [1:31] "1930 FIFA Men's World Cup" "1934 FIFA Men's World Cup" "1938 FIFA Men's World Cup" "1950 FIFA Men's World Cup" ...
    ##  $ team_id        : chr [1:31] "T-84" "T-41" "T-30" "T-09" ...
    ##  $ team_name      : chr [1:31] "Uruguay" "Italy" "France" "Brazil" ...
    ##  $ team_code      : chr [1:31] "URY" "ITA" "FRA" "BRA" ...
    ##  $ performance    : chr [1:31] "champions" "champions" "quater-finals" "runners-up" ...

``` r
#View(host_countries)
```

Both the tables on goals and host countries are supporting data sets to
further understand the potential advantage of host countries and the
goals scored among the different teams and the matches. These four data
sets have the same ‘tournament_id’ and ‘team_id’ which are important to
the connect and merge the data set if necessary.

| Datasets | Unit of observation | Key variables used | Purpose |
|----|----|----|----|
| tournaments | One tournment | tournament_id, year, competition, winner | Tournament details, characteristics |
| matches | One match | match_id, tournament_id, home_team_score, away_team_score, home_team_win, away_team_win, draw | Match outcome, scoring between home team and away team |
| goals | One goal | match_id, team_id, minute_regulation | First goal analysis |
| host_countries | One tournament host | tournament_id, team_id, team_name | Host nation performance |

This table provides an overview of the datasets that are used in the
project, which highlights the key observations, selected variables used
in the analysis, and the corresponding question that would be answered.
Understanding how these datasets are related to one another enable
smooth data cleaning process and deep analysis.

To manage a concise data set, I clean and select the necessary variables
that are needed to be in the final data frame to avoid clustering all
the variables. I choose the targeted variables required in my analysis
such as the gender, year, tournament_id, and others. I engineered the
variable ‘competition’ to extract the events between the Women’s and
Men’s team.

### Create Tournament information data set

The tournament dataset was cleaned to retain variables describing each
tournament. A new variable, ‘`competition`’, was created to classify
tournaments as either men’s or women’s competitions based on the
tournament name. A ‘`gender_lookup`’ table is created to simplify later
joins with match-level data.

``` r
# Structure cleaning of the tournaments
tournaments <- tournaments |>
  mutate(competition = if_else(str_detect(tournament_name, "Women"),
                               "Women's", "Men's"),
         year = as.integer(year))

gender_lookup <- tournaments |> 
  select(tournament_id, competition, year, winner)
```

To keep the Workspace organized and easy to look at, in this final
master dataset, I selected only the the important tracking columns from
the raw matches dataset.

``` r
# Select relevant columns from matches to avoid clutter
matches_select <- matches |> 
  select(match_id, tournament_id, home_team_id, away_team_id, home_team_name, 
         away_team_name, home_team_score, away_team_score, home_team_win, away_team_win, draw)

#View(matches_select)
```

### Create First-goal data set

To determine which team scored the first goal in a match, I created a
new `first_goals` dataset. By grouping the events by match and filtering
for the minimum recorded time (`minute_regulation`), then succesfully
choose the opening goal of each game. I also applied `slice(1)` to
handle any rare simultaneous events. Finally, I selected the specific
team and match IDs needed to connect this data back to our main dataset,
because that id is a key to reference to the team that scored the first
goal of the match.

``` r
# Determine who scored the first goal
first_goals <- goals |>
  group_by(match_id) |>
  filter(minute_regulation == min(minute_regulation)) |>
  slice(1) |>
  select(match_id,first_goals_team_id = team_id) |>
  ungroup()
```

### Create Match-Level Dataset

This filtered dataset is my master dataset, where I joined the
previously engineered `gender_lookup` and `first_goals` tables into our
main matches records. I merged the tournament information using
`tournament_id` and the first goal information using `match_id`.
Finally, I mutated the dataset to calculate additional match-level
details, including the `total_goals` scored, the `goal_difference`, and
a clean text label for the `match_result` to streamline our exploratory
analysis.

``` r
df_matches <-
  matches_select |>
  left_join(gender_lookup,
            by = "tournament_id") |>
  left_join(first_goals,
            by = "match_id") |>
  mutate(
    total_goals = home_team_score + away_team_score,
    goal_difference = abs(home_team_score - away_team_score),
    match_result = case_when(
      home_team_win == 1 ~ "Home win",
      away_team_win == 1 ~ "Away win",
      TRUE ~ "Draw"
    )
  )
```

# Results

------------------------------------------------------------------------

### Do women’s World Cup tournaments have a higher average number of goals per match compared to men’s World Cup tournaments?

To answer this question, I will look into the summary statistics to
understand the mean and median goals scored across both the tournament
types instead of relying a single average score. This is because
high-scoring matches could cause a skew in the data. Then, I will create
a boxplot to show the distribution of the scored goals and identify any
outliers.

``` r
# Calculate summary statistics
q1_summary <- df_matches |>
  group_by(competition) |>
  summarise(
    Avg_Goals = round(mean(total_goals), 2),
    Median_Goals = median(total_goals),
    Max_Goals = max(total_goals),
    .groups = "drop"
  )

# Display the summary table
knitr::kable(q1_summary, caption = "Summary Statistics: Goals per Match by Competition")
```

| competition | Avg_Goals | Median_Goals | Max_Goals |
|:------------|----------:|-------------:|----------:|
| Men’s       |      2.82 |            3 |        12 |
| Women’s     |      3.23 |            3 |        13 |

Summary Statistics: Goals per Match by Competition

#### Goals per match, men’s vs. women

``` r
# Visualization of the boxplot about the goals scored
df_matches |>
 ggplot(aes(x = competition, y = total_goals, fill = competition)) +
  geom_boxplot(alpha = 0.7, outlier.colour = "red", outlier.shape = 16, show.legend = FALSE) +
  scale_fill_manual(values = c("Men's" = "#1f77b4", "Women's" = "#e377c2")) +
  labs(
    title = "Distribution of Total Goals per Match",
    subtitle = "Red dots highlight extreme high-scoring outlier matches",
    x = "Gender", 
    y = "Total Goals per Match"
  ) +
  theme_minimal(base_size = 12)
```

![](README_files/figure-gfm/unnamed-chunk-10-1.png)<!-- -->

This graph shows the differences of total goals scored per match between
the Men’s and Women’s Cup Team across the different tournament. I use
boxplot to see the summary of the differences and the distribution of
the goal scored. From the boxplot, I can infer that the women’s
distribution has a few more outliers than the Men’s Team, could be due
to the fact that women’s participation in the world cup since 1991.

The median score line for both types of tournaments is identical at
exactly 3.0 goals per match. The higher mean in the Women’s tournament
is driven by severe positive skewness, represented by the red outlier
dots reaching as high as 13 goals in a single match.

``` r
df_matches |>
  group_by(competition) |>
  summarise(matches = n(),
            total_goals_scored = sum(total_goals),
            goals_per_match = round(mean(total_goals), 2),
            .groups = "drop"
            )
```

    ## # A tibble: 2 × 4
    ##   competition matches total_goals_scored goals_per_match
    ##   <chr>         <int>              <dbl>           <dbl>
    ## 1 Men's           964               2720            2.82
    ## 2 Women's         284                917            3.23

Interpretation: Women’s tournaments average 3.23 goals per match versus
2.82 for men’s, a difference of about 0.4 goals. However, the men’s
matches are significantly higher than of women’s matches across the
history of the tournament, meaning there is a bias toward the average
goals per matches.

Conclusion: While women’s tournaments average more goals, this metric is
inflated by early historical blowouts where massive skill and funding
disparities existed between competing nations. Across different and
modern matches, the baseline scoring expectancy is structurally
identical between the men’s and women’s games.

### Do host countries have a higher win percentage and goal difference compared to non-host teams in World Cup matches?

The dataset for this question is reshaped to isolate individual
performance and determine the playing team is the tournament host. Then,
compare their average match win rates and goal difference against those
non-host teams. Using this comparison, I can evaluate the team’s
performance of host team and non-host team.

``` r
# Reshape data to evaluate team-match performance and hosts
team_matches <- df_matches |>
  pivot_longer(cols = c(home_team_name, away_team_name), 
               names_to = "home_away", values_to = "team_name") |>
  mutate(
    team_id = if_else(home_away == "home_team_name", home_team_id, away_team_id),
    goals_scored = if_else(home_away == "home_team_name", home_team_score, away_team_score),
    goals_conceded = if_else(home_away == "home_team_name", away_team_score, home_team_score),
    goal_diff = goals_scored - goals_conceded,
    is_win = if_else((home_away == "home_team_name" & match_result == "Home win") |
                     (home_away == "away_team_name" & match_result == "Away win"), 1, 0)
  ) |>
  left_join(host_countries |> select(tournament_id, host_team_id = team_id), by = "tournament_id") |>
  mutate(is_host = if_else(team_id == host_team_id, "Host", "Non-Host")) |>
  # Filter out NA hosts (some early tournaments or unique structures might lack a clear single host ID)
  filter(!is.na(is_host))
```

A standard match dataset puts the home team and away team on the same
row. I use pivot_longer() to split every game into two separate rows
(one for Team A, one for Team B). This way to calculate goal_diff and
is_win from the perspective of each individual team. Finally, using
left_join() with the host_countries table to tag whether that specific
team was the “Host” or a “Non-Host” for that tournament.

``` r
# Calculate summary stats
host_summary <- team_matches |>
  group_by(is_host) |>
  summarise(
    matches_played = n(),
    win_percentage = round(mean(is_win) * 100, 1),
    avg_goal_diff = round(mean(goal_diff), 2),
    .groups = "drop"
  )
```

The grouped new team-level dataset by the ‘is_host’ tag. Using the
summarise() function, I calculated the total matches played, the win
percentage (the mean of is_win variable multiplied by 100), and the
average goal difference. This compresses thousands of rows into a clean,
two-row comparison table.

I mapped the is_host categories to the x-axis and their win_percentage
to the y-axis. The geom_text() layer automatically pastes the exact
percentage numbers right on top of the bars.

``` r
ggplot(host_summary, aes(x = is_host, y = win_percentage, fill = is_host)) +
  geom_col(width = 0.5, show.legend = FALSE, alpha = 0.8) +
  scale_fill_manual(values = c("Host" = "#2ca02c", "Non-Host" = "#7f7f7f")) +
  geom_text(aes(label = paste0(win_percentage, "%")), vjust = -0.5) +
  labs(
    title = "Match Win Percentage: Host Nations vs. Visitors",
    x = "Team Status",
    y = "Win Percentage (%)"
  ) +
  theme_minimal(base_size = 12)
```

![](README_files/figure-gfm/unnamed-chunk-14-1.png)<!-- -->

Interpretation: The summary table helps to build the plot - a bar chart
that illustrate the match win percentage between a host nation and a
non-host nation. The visualization of the bar chart strongly suggest a
great home-field advantage, revealing that host team typically win about
66% of their matches, which outperformed the winning rate of the
non-host teams.

### How has the increase of the World Cup tournament size affected scoring patterns over time?

To understand how tournament expansion impacts gameplay, I track the
average goals scored per match chronologically. I will restrict this
analysis to the Men’s tournament to maintain a long, consistent
historical timeline (dating back to 1930). By mapping the number of
participating teams to the size of the data points on a line graph, then
it allows observing the relationship between tournament expansion and
scoring rates.

Since I focus on the Men’s tournament, I filtered the matches data frame
to just “Men” matches as it has a consistent timeline. Then, I pull
count_teams from the original tournament table to obtain the number of
teams across the history of matches. By grouping the men’s matches by
year, it is easier to calculate the average goals per match.

``` r
# Filter for men's historical data and calculate goals per match by year
q3_data <- df_matches |>
  filter(competition == "Men's") |>
  # Join the count_teams variable from the tournaments dataset
  left_join(select(tournaments, tournament_id, count_teams), by = "tournament_id") |>
  group_by(year, count_teams) |>
  summarise(gpm = round(mean(total_goals), 2), .groups = "drop")
```

Plotting the summarize data using line plot can help to establish a
trend over the years to determine the effect of the expansion of
tournament size over the history.

``` r
# Visualize the trend over time
ggplot(q3_data, aes(x = year, y = gpm)) +
  geom_line(color = "grey60", linewidth = 1) +
  geom_point(aes(size = count_teams), color = "#2c3e50", alpha = 0.8) +
  scale_size_continuous(range = c(3, 8)) +
  labs(
    title = "Goals per match declines as the Men's World Cup expands",
    subtitle = "Dot size represents the total number of participating teams",
    x = "Tournament Year", 
    y = "Average Goals per Match", 
    size = "Total Teams"
  ) +
  theme_minimal(base_size = 12)
```

![](README_files/figure-gfm/unnamed-chunk-16-1.png)<!-- -->

Interpretation: The visualization illustrates a downward trend in
scoring from the early 20th century to modern day. In the earliest
tournaments (the smaller dots on the left), matches frequently averaged
between 4 to 5 goals. However, as the tournament continually expanded
its roster of teams (shown by the increasingly larger dots moving to the
right), the average goals per match steadily plummeted before
stabilizing roughly between 2.5 and 3.0 in the recent years.

Takeaways: Expanding the World Cup size does not increase overall
scoring. In fact, as more teams were invited over the decades, global
football tactics evolved to become highly defensive and organized. The
massive skill disparities that caused blowouts in the 1930s and 1950s
have largely disappeared, resulting in tighter, lower-scoring matches
despite the larger pool of competitors.

### How strongly does scoring the first goal influence the outcome of World Cup matches?

To determine the impact of scoring the opening goal, I isolate the first
recorded goal of every match and connect it back to the final match
outcome. By using `inner_join()` to filter out 0-0 draws (since no first
goal was scored), then I can determine whether the team that scored
first ultimately won, lost, or drew, and visualize the proportional
breakdown.

Since I focus on the first goal scored, I isolate the goals data set by
using ‘slice_min()’ in the minute regulation to choose the earliest goal
scored event per match. After the filter, I join back the matches data
frame where all the necessary information is stored, to compare the
scored goals. Additionally, using ‘case_when’ function compares the
first goalscorer’s ID against the winning team’s ID to determine the
outcome to be win, loss, or draw.

The filtered dataframe will help to build a bar chart, mapping the
percentages onto the bar using ‘geom_text()’, to allow quick and easy to
read plot.

``` r
# Isolate the exact team ID that scored the first goal in each match
first_goal <- goals |>
  filter(!is.na(minute_regulation)) |>
  group_by(match_id) |>
  slice_min(minute_regulation, n = 1, with_ties = FALSE) |>
  ungroup() |>
  select(match_id, first_scoring_team_id = team_id)

# Merge with match data and calculate the final outcome for the first-scoring team
q4_data <- df_matches |>
  inner_join(first_goal, by = "match_id") |>
  mutate(first_scorer_result = case_when(
    first_scoring_team_id == home_team_id & home_team_win == 1 ~ "Won",
    first_scoring_team_id == away_team_id & away_team_win == 1 ~ "Won",
    draw == 1 ~ "Drew",
    TRUE ~ "Lost"
  ))
```

``` r
# Calculate shares and visualize the results
q4_summary <- q4_data |> 
  count(first_scorer_result) |>
  mutate(share = n / sum(n))

ggplot(q4_summary, aes(x = first_scorer_result, y = share, fill = first_scorer_result)) +
  geom_col(show.legend = FALSE, alpha = 0.8) +
  scale_fill_manual(values = c("Won" = "#2ca02c", "Drew" = "#a6cee3", "Lost" = "#e31a1c")) +
  scale_y_continuous(labels = scales::percent_format()) +
  geom_text(aes(label = scales::percent(share, accuracy = 1)), vjust = -0.5) +
  labs(
    title = "Match Outcome for the Team That Scores First",
    subtitle = "Excludes 0-0 draws where no goals were scored",
    x = "Match Result for First Scorer", 
    y = "Percentage of Matches"
  ) +
  theme_minimal(base_size = 12)
```

![](README_files/figure-gfm/unnamed-chunk-18-1.png)<!-- -->

Interpretation: The bar chart shows the match result for the first
scorer and the team that scores first. It reveals a predictive advantage
for the team that gets on the first goal on the score board first. The
team that scores the opening goal has a highly chance to win an
approximately 70% of their matches. While they lost about 12% of the
time, the remainder ends with a draw with their opposite team.

Conclusion: Scoring the first goal is one of the strongest statistical
predictors of a World Cup victory. Once a team takes the lead, tactical
momentum shifts entirely. The opposite team, however, is then forced to
adopt a more aggressive, offensive posture to fight against them, which
inevitably leaves gaps in their defense that the leading team can take
advantage on the counter-attack, compounding their initial advantage.

# Conclusion

------------------------------------------------------------------------

In my final analysis, I was able to deconstruct the databases and
evaluate the information on what variables drive the success in the FIFA
world cup. I selected these four questions because they provide a
holistic view of the tournament’s dynamics: examining the demographic
differences between Men’s and Women’s tournament, environmental
advantages (host nation advantages), historical evolution of tournament
expansion, and finally in-game momentum with first goal scored. These
dynamics could help a football enthusiast or beginner to world cup to
get a overall picture of the importance and the significant history of
FIFA World Cup, which involved different environment and strategies of
team players, coaches, managers, and predictors to participate in the
success of a championship of a world cup tournament.

My exploratory data analysis has shown four core insights based on the
four questions. Firstly, while women’s tournament is average slightly
more goals per match than men’s tournament, it is driven by outliers and
early skill disparities. Not to mention, the women’s tournament started
later than men’s tournament. Despite that, the median expectancy for
either gender is similar at 3.0 goals per match. When it comes to
host-team advantage against those who are non-host team, host nation
possess a statistically a higher advantage winning about 66% of their
matches compared to a 39.9% of winning rate by the non-host team, while
simultaneously have a higher goal difference. Hence, environmental
factor does play a role on the success on a winning team.

Furthermore, expanding the world cup did not necessarily lead to
significantly more goals. Instead, as more number of teams participated
in the world cup over the decades, the global strategies organization
improved with resources and talent agency. With the improved support and
abundance of resources, the driving average goals per match reduced from
4 to 5 in the early 1900s to a stable 2.5-3.0 in the modern day. While
maintaining the good average goals scored, first goal often decides the
momentum that a team can move forward the overall match. Scoring first
goal is the most highly anticipated, a dominant predictor of the match
success. This could result in a victory of approximately 70% of the
time, highlighting the severe disadvantage of falling behind on the
world stage.

Overall, the data analysis proves that success at the World Cup is not
just about raw talent; it is heavily influenced by structural
formatting, home-field environment, and critical early-game momentum.
