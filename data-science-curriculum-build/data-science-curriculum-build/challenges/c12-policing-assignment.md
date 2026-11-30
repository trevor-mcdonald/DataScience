Massachusetts Highway Stops
================
Trevor McDonald
2026-11-29

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Go to the Stanford Open Policing Project page and download
    the Massachusetts State Police records in `Rds` format. Move the
    data to your `data` folder and match the `filename` to load the
    data.](#q1-go-to-the-stanford-open-policing-project-page-and-download-the-massachusetts-state-police-records-in-rds-format-move-the-data-to-your-data-folder-and-match-the-filename-to-load-the-data)
- [EDA](#eda)
  - [**q2** Do your “first checks” on the dataset. What are the basic
    facts about this
    dataset?](#q2-do-your-first-checks-on-the-dataset-what-are-the-basic-facts-about-this-dataset)
  - [**q3** Check the set of factor levels for `subject_race` and
    `raw_Race`. What do you note about overlap / difference between the
    two
    sets?](#q3-check-the-set-of-factor-levels-for-subject_race-and-raw_race-what-do-you-note-about-overlap--difference-between-the-two-sets)
  - [**q4** Check whether `subject_race` and `raw_Race` match for a
    large fraction of cases. Which of the two hypotheses above is most
    likely, based on your
    results?](#q4-check-whether-subject_race-and-raw_race-match-for-a-large-fraction-of-cases-which-of-the-two-hypotheses-above-is-most-likely-based-on-your-results)
  - [Vis](#vis)
    - [**q5** Compare the *arrest rate*—the fraction of total cases in
      which the subject was arrested—across different factors. Create as
      many visuals (or tables) as you need, but make sure to check the
      trends across all of the `subject` variables. Answer the questions
      under *observations*
      below.](#q5-compare-the-arrest-ratethe-fraction-of-total-cases-in-which-the-subject-was-arrestedacross-different-factors-create-as-many-visuals-or-tables-as-you-need-but-make-sure-to-check-the-trends-across-all-of-the-subject-variables-answer-the-questions-under-observations-below)
- [Modeling](#modeling)
  - [**q6** Run the following code and interpret the regression
    coefficients. Answer the the questions under *observations*
    below.](#q6-run-the-following-code-and-interpret-the-regression-coefficients-answer-the-the-questions-under-observations-below)
  - [**q7** Re-fit the logistic regression from q6 setting `"white"` as
    the reference level for `subject_race`. Interpret the the model
    terms and answer the questions
    below.](#q7-re-fit-the-logistic-regression-from-q6-setting-white-as-the-reference-level-for-subject_race-interpret-the-the-model-terms-and-answer-the-questions-below)
  - [**q8** Re-fit the model using a factor indicating the presence of
    contraband in the subject’s vehicle. Answer the questions under
    *observations*
    below.](#q8-re-fit-the-model-using-a-factor-indicating-the-presence-of-contraband-in-the-subjects-vehicle-answer-the-questions-under-observations-below)
  - [**q9** Go deeper: Pose at least one more question about the data
    and fit at least one more model in support of answering that
    question.](#q9-go-deeper-pose-at-least-one-more-question-about-the-data-and-fit-at-least-one-more-model-in-support-of-answering-that-question)
  - [Further Reading](#further-reading)

*Purpose*: In this last challenge we’ll focus on using logistic
regression to study a large, complicated dataset. Interpreting the
results of a model can be challenging—both in terms of the statistics
and the real-world reasoning—so we’ll get some practice in this
challenge.

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

*Background*: We’ll study data from the [Stanford Open Policing
Project](https://openpolicing.stanford.edu/data/), specifically their
dataset on Massachusetts State Patrol police stops.

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(broom)
```

# Setup

<!-- -------------------------------------------------- -->

### **q1** Go to the [Stanford Open Policing Project](https://openpolicing.stanford.edu/data/) page and download the Massachusetts State Police records in `Rds` format. Move the data to your `data` folder and match the `filename` to load the data.

*Note*: An `Rds` file is an R-specific file format. The function
`readRDS` will read these files.

``` r
## TODO: Download the data, move to your data folder, and load it
filename <- "./data/ma_patrol_data.rds"
df_data <- readRDS(filename)
```

# EDA

<!-- -------------------------------------------------- -->

### **q2** Do your “first checks” on the dataset. What are the basic facts about this dataset?

``` r
df_data
```

    ## # A tibble: 3,416,238 × 24
    ##    raw_row_number date       location      county_name  subject_age subject_race
    ##    <chr>          <date>     <chr>         <chr>              <int> <fct>       
    ##  1 1              2007-06-06 MIDDLEBOROUGH Plymouth Co…          33 white       
    ##  2 2              2007-06-07 SEEKONK       Bristol Cou…          36 white       
    ##  3 3              2007-06-07 MEDFORD       Middlesex C…          56 white       
    ##  4 4              2007-06-07 MEDFORD       Middlesex C…          37 white       
    ##  5 5              2007-06-07 EVERETT       Middlesex C…          22 hispanic    
    ##  6 6              2007-06-07 MEDFORD       Middlesex C…          34 white       
    ##  7 7              2007-06-07 SOMERVILLE    Middlesex C…          54 hispanic    
    ##  8 8              2007-06-07 HOPKINTON     Middlesex C…          31 hispanic    
    ##  9 9              2007-06-07 SOMERVILLE    Middlesex C…          21 white       
    ## 10 10             2007-06-06 BARNSTABLE    Barnstable …          56 white       
    ## # ℹ 3,416,228 more rows
    ## # ℹ 18 more variables: subject_sex <fct>, type <fct>, arrest_made <lgl>,
    ## #   citation_issued <lgl>, warning_issued <lgl>, outcome <fct>,
    ## #   contraband_found <lgl>, contraband_drugs <lgl>, contraband_weapons <lgl>,
    ## #   contraband_alcohol <lgl>, contraband_other <lgl>, frisk_performed <lgl>,
    ## #   search_conducted <lgl>, search_basis <fct>, reason_for_stop <chr>,
    ## #   vehicle_type <chr>, vehicle_registration_state <fct>, raw_Race <chr>

``` r
df_data%>%glimpse()
```

    ## Rows: 3,416,238
    ## Columns: 24
    ## $ raw_row_number             <chr> "1", "2", "3", "4", "5", "6", "7", "8", "9"…
    ## $ date                       <date> 2007-06-06, 2007-06-07, 2007-06-07, 2007-0…
    ## $ location                   <chr> "MIDDLEBOROUGH", "SEEKONK", "MEDFORD", "MED…
    ## $ county_name                <chr> "Plymouth County", "Bristol County", "Middl…
    ## $ subject_age                <int> 33, 36, 56, 37, 22, 34, 54, 31, 21, 56, 56,…
    ## $ subject_race               <fct> white, white, white, white, hispanic, white…
    ## $ subject_sex                <fct> male, male, female, male, female, male, mal…
    ## $ type                       <fct> vehicular, vehicular, vehicular, vehicular,…
    ## $ arrest_made                <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ citation_issued            <lgl> TRUE, FALSE, FALSE, FALSE, TRUE, TRUE, TRUE…
    ## $ warning_issued             <lgl> FALSE, TRUE, TRUE, TRUE, FALSE, FALSE, FALS…
    ## $ outcome                    <fct> citation, warning, warning, warning, citati…
    ## $ contraband_found           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_drugs           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_weapons         <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_alcohol         <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ contraband_other           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ frisk_performed            <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ search_conducted           <lgl> FALSE, TRUE, FALSE, FALSE, FALSE, FALSE, FA…
    ## $ search_basis               <fct> NA, other, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ reason_for_stop            <chr> "Speed", NA, NA, NA, NA, "Speed", NA, NA, N…
    ## $ vehicle_type               <chr> "Passenger", "Commercial", "Passenger", "Co…
    ## $ vehicle_registration_state <fct> MA, MA, MA, MA, MA, MA, MA, MA, MA, MA, MA,…
    ## $ raw_Race                   <chr> "White", "White", "White", "White", "Hispan…

``` r
df_data%>%summary()
```

    ##  raw_row_number          date              location         county_name       
    ##  Length:3416238     Min.   :2007-01-01   Length:3416238     Length:3416238    
    ##  Class :character   1st Qu.:2009-04-22   Class :character   Class :character  
    ##  Mode  :character   Median :2011-07-08   Mode  :character   Mode  :character  
    ##                     Mean   :2011-07-16                                        
    ##                     3rd Qu.:2013-08-27                                        
    ##                     Max.   :2015-12-31                                        
    ##                                                                               
    ##   subject_age                     subject_race     subject_sex     
    ##  Min.   :10.00    asian/pacific islander: 166842   male  :2362238  
    ##  1st Qu.:25.00    black                 : 351610   female:1038377  
    ##  Median :34.00    hispanic              : 338317   NA's  :  15623  
    ##  Mean   :36.47    white                 :2529780                   
    ##  3rd Qu.:46.00    other                 :  11008                   
    ##  Max.   :94.00    unknown               :  17017                   
    ##  NA's   :158006   NA's                  :   1664                   
    ##          type         arrest_made     citation_issued warning_issued 
    ##  pedestrian:      0   Mode :logical   Mode :logical   Mode :logical  
    ##  vehicular :3416238   FALSE:3323303   FALSE:1244039   FALSE:2269244  
    ##                       TRUE :92019     TRUE :2171283   TRUE :1146078  
    ##                       NA's :916       NA's :916       NA's :916      
    ##                                                                      
    ##                                                                      
    ##                                                                      
    ##      outcome        contraband_found contraband_drugs contraband_weapons
    ##  warning :1146078   Mode :logical    Mode :logical    Mode :logical     
    ##  citation:2171283   FALSE:28256      FALSE:36296      FALSE:53237       
    ##  summons :      0   TRUE :27474      TRUE :19434      TRUE :2493        
    ##  arrest  :  92019   NA's :3360508    NA's :3360508    NA's :3360508     
    ##  NA's    :   6858                                                       
    ##                                                                         
    ##                                                                         
    ##  contraband_alcohol contraband_other frisk_performed search_conducted
    ##  Mode :logical      Mode :logical    Mode :logical   Mode :logical   
    ##  FALSE:3400070      FALSE:51708      FALSE:51029     FALSE:3360508   
    ##  TRUE :16168        TRUE :4022       TRUE :3602      TRUE :55730     
    ##                     NA's :3360508    NA's :3361607                   
    ##                                                                      
    ##                                                                      
    ##                                                                      
    ##          search_basis     reason_for_stop    vehicle_type      
    ##  k9            :      0   Length:3416238     Length:3416238    
    ##  plain view    :      0   Class :character   Class :character  
    ##  consent       :   6903   Mode  :character   Mode  :character  
    ##  probable cause:  25898                                        
    ##  other         :  18228                                        
    ##  NA's          :3365209                                        
    ##                                                                
    ##  vehicle_registration_state   raw_Race        
    ##  MA     :3053713            Length:3416238    
    ##  CT     :  82906            Class :character  
    ##  NY     :  69059            Mode  :character  
    ##  NH     :  51514                              
    ##  RI     :  39375                              
    ##  (Other): 109857                              
    ##  NA's   :   9814

``` r
df_data%>%count(county_name)
```

    ## # A tibble: 15 × 2
    ##    county_name            n
    ##    <chr>              <int>
    ##  1 Barnstable County  97767
    ##  2 Berkshire County  127399
    ##  3 Bristol County    188396
    ##  4 Dukes County        4677
    ##  5 Essex County      259037
    ##  6 Franklin County    99730
    ##  7 Hampden County    371722
    ##  8 Hampshire County   85024
    ##  9 Middlesex County  523257
    ## 10 Nantucket County    5781
    ## 11 Norfolk County    271020
    ## 12 Plymouth County   166702
    ## 13 Suffolk County    548017
    ## 14 Worcester County  661043
    ## 15 <NA>                6666

``` r
df_data%>%count(subject_race)
```

    ## # A tibble: 7 × 2
    ##   subject_race                 n
    ##   <fct>                    <int>
    ## 1 asian/pacific islander  166842
    ## 2 black                   351610
    ## 3 hispanic                338317
    ## 4 white                  2529780
    ## 5 other                    11008
    ## 6 unknown                  17017
    ## 7 <NA>                      1664

``` r
df_data%>%count(type)
```

    ## # A tibble: 1 × 2
    ##   type            n
    ##   <fct>       <int>
    ## 1 vehicular 3416238

``` r
df_data%>%count(outcome)
```

    ## # A tibble: 4 × 2
    ##   outcome        n
    ##   <fct>      <int>
    ## 1 warning  1146078
    ## 2 citation 2171283
    ## 3 arrest     92019
    ## 4 <NA>        6858

``` r
df_data%>%count(reason_for_stop)
```

    ## # A tibble: 8 × 2
    ##   reason_for_stop                n
    ##   <chr>                      <int>
    ## 1 ChildRest                   8160
    ## 2 SeatBelt                  173645
    ## 3 SeatBelt,ChildRest          2322
    ## 4 Speed                    1516016
    ## 5 Speed,ChildRest             3638
    ## 6 Speed,SeatBelt             52361
    ## 7 Speed,SeatBelt,ChildRest     507
    ## 8 <NA>                     1659589

**Observations**:

- What are the basic facts about this dataset?
- This data set tracks all the encounters Massachusetts state patrol had
  with drivers.
- It tracks some basic data of each person, like their age and race, the
  reason for each person being pulled over, and what type of vehicle
  they were driving
- All of the encounters are vehicle encounters
- Most of the outcomes were either warnings or citations
- There’s a lot of missing data points marked with NA
- White people were pulled around 7 times more than any other race, this
  makes sense due to the fact that white people make up 76.3% of the
  Massachusetts population (<https://www.census.gov/quickfacts/MA>)
- …

Note that we have both a `subject_race` and `race_Raw` column. There are
a few possibilities as to what `race_Raw` represents:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

Let’s try to distinguish between these two possibilities.

### **q3** Check the set of factor levels for `subject_race` and `raw_Race`. What do you note about overlap / difference between the two sets?

``` r
## TODO: Determine the factor levels for subject_race and raw_Race
df_subject<-df_data%>%count(subject_race)
df_raw<-df_data%>%count(raw_Race)
df_subject
```

    ## # A tibble: 7 × 2
    ##   subject_race                 n
    ##   <fct>                    <int>
    ## 1 asian/pacific islander  166842
    ## 2 black                   351610
    ## 3 hispanic                338317
    ## 4 white                  2529780
    ## 5 other                    11008
    ## 6 unknown                  17017
    ## 7 <NA>                      1664

``` r
df_raw
```

    ## # A tibble: 9 × 2
    ##   raw_Race                                            n
    ##   <chr>                                           <int>
    ## 1 A                                                   2
    ## 2 American Indian or Alaskan Native               11006
    ## 3 Asian or Pacific Islander                      102292
    ## 4 Black                                          351610
    ## 5 Hispanic                                       338317
    ## 6 Middle Eastern or East Indian (South Asian)     64550
    ## 7 None - for no operator present citations only   17017
    ## 8 White                                         2529780
    ## 9 <NA>                                             1664

**Observations**:

- What are the unique values for `subject_race`?
  - Asian/pacific islander, black, hispanic, white, other, unknown, NA
- What are the unique values for `raw_Race`?
  - A, American Indian or Alaskan native, Asian or Pacific Islander,
    Black, Hispanic, Middle Eastern or East Indian (South Asian), None -
    for no operator present citations only, White, NA
- What is the overlap between the two sets?
  - The overlap is all of the known unique values in `subject_race`.
    Asian/pacific islander, black, hispanic, white, NA. Not Other, or
    unknown
- What is the difference between the two sets?
  - `raw_Race` doesn’t include any unknown data points. It still has the
    same number of NA data points

### **q4** Check whether `subject_race` and `raw_Race` match for a large fraction of cases. Which of the two hypotheses above is most likely, based on your results?

*Note*: Just to be clear, I’m *not* asking you to do a *statistical*
hypothesis test.

``` r
## TODO: Devise your own way to test the hypothesis posed above.
df_data %>%
  filter(subject_race %in% c("white", "black", "hispanic", "asian/pacific islander")) %>%
  mutate(
    raw_clean = tolower(raw_Race),
    raw_clean = if_else(raw_clean == "asian or pacific islander",
                        "asian/pacific islander", raw_clean),
    match = raw_clean == as.character(subject_race)
  ) %>%
  count(subject_race, match)
```

    ## # A tibble: 5 × 3
    ##   subject_race           match       n
    ##   <fct>                  <lgl>   <int>
    ## 1 asian/pacific islander FALSE   64550
    ## 2 asian/pacific islander TRUE   102292
    ## 3 black                  TRUE   351610
    ## 4 hispanic               TRUE   338317
    ## 5 white                  TRUE  2529780

**Observations**

Between the two hypotheses:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

which is most plausible, based on your results?

- `race_Raw` could be an unprocessed version of `subject_race`. This is
  because the values of white, hispanic, black, match exactly across
  both datasets. The number of asian/pacific islander isn’t a perfect
  match like the others, but the general trend suggests that race_raw is
  an unprocessed version of subject_race. This number would vary if it
  was the race of the police officer in the stop.

## Vis

<!-- ------------------------- -->

### **q5** Compare the *arrest rate*—the fraction of total cases in which the subject was arrested—across different factors. Create as many visuals (or tables) as you need, but make sure to check the trends across all of the `subject` variables. Answer the questions under *observations* below.

(Note: Create as many chunks and visuals as you need)

``` r
df_data %>%
  mutate(age_group = cut(subject_age, breaks = c(0, 20, 30, 40, 50, 60, 70, 80, 90, 100))) %>%
  group_by(age_group) %>%
  summarize(arrest_rate = mean(arrest_made, na.rm = TRUE)) %>%
  ggplot(aes(age_group, arrest_rate)) +
  geom_col()
```

![](c12-policing-assignment_files/figure-gfm/q5-1.png)<!-- -->

``` r
df_data %>%
  group_by(subject_sex) %>%
  summarize(arrest_rate = mean(arrest_made, na.rm = TRUE), n = n()) %>%
  ggplot(aes(subject_sex, arrest_rate)) +
  geom_col()
```

![](c12-policing-assignment_files/figure-gfm/q5-2.png)<!-- -->

``` r
df_data %>%
  filter(!is.na(subject_race), subject_race != "unknown") %>%
  group_by(subject_race) %>%
  summarize(arrest_rate = mean(arrest_made, na.rm = TRUE), n = n()) %>%
  ggplot(aes(subject_race, arrest_rate)) +
  geom_col()
```

![](c12-policing-assignment_files/figure-gfm/q5-3.png)<!-- -->

**Observations**:

- How does `arrest_rate` tend to vary with `subject_age`?
  - Younger drivers (in their 20s and 30s) have the highest arrest rate.
    Teenagers have a noticably lower arrest rate than 20 and 30 year
    olds. Generally though, the younger the age, the higher the arrest
    rate. This makes sense to me as I don’t think most 80 year olds are
    doing things on the road that would warrant an arrest.
    Interestingly, 90-100 year olds have a higher arrest rate than 80-90
    and 70-80 year olds.
- How does `arrest_rate` tend to vary with `subject_sex`?
  - Men have double the arrest rate of women.
- How does `arrest_rate` tend to vary with `subject_race`?
  - The arrest rate of hispanics is the highest. Almost double that of
    any other race. The arrest rate of black people is next highest,
    followed by other, then white, then asian/pacific islander. I have
    not accounted for NA or unknown in my analysis.

# Modeling

<!-- -------------------------------------------------- -->

We’re going to use a model to study the relationship between `subject`
factors and arrest rate, but first we need to understand a bit more
about *dummy variables*

### **q6** Run the following code and interpret the regression coefficients. Answer the the questions under *observations* below.

``` r
## NOTE: No need to edit; inspect the estimated model terms.
fit_q6 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q6 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.67    0.0132      -202.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_racehispanic   0.513   0.0119        43.3 0        
    ## 4 subject_racewhite     -0.380   0.0103       -37.0 3.12e-299
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` levels are included in fitting the model?
  - white, black, and hispanic
- Which `subject_race` levels have terms in the model?
  - hispanic and white

You should find that each factor in the model has a level *missing* in
its set of terms. This is because R represents factors against a
*reference level*: The model treats one factor level as “default”, and
each factor model term represents a change from that “default” behavior.
For instance, the model above treats `subject_sex==male` as the
reference level, so the `subject_sexfemale` term represents the *change
in probability* of arrest due to a person being female (rather than
male).

The this reference level approach to coding factors is necessary for
[technical
reasons](https://www.andrew.cmu.edu/user/achoulde/94842/lectures/lecture10/lecture10-94842.html#why-is-one-of-the-levels-missing-in-the-regression),
but it complicates interpreting the model results. For instance; if we
want to compare two levels, neither of which are the reference level, we
have to consider the difference in their model coefficients. But if we
want to compare all levels against one “baseline” level, then we can
relevel the data to facilitate this comparison.

By default `glm` uses the first factor level present as the reference
level. Therefore we can use
`mutate(factor = fct_relevel(factor, "desired_level"))` to set our
`"desired_level"` as the reference factor.

### **q7** Re-fit the logistic regression from q6 setting `"white"` as the reference level for `subject_race`. Interpret the the model terms and answer the questions below.

``` r
## TODO: Re-fit the logistic regression, but set "white" as the reference
## level for subject_race
fit_q7 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ) %>%
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q7 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -3.05    0.0109      -279.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_raceblack      0.380   0.0103        37.0 3.12e-299
    ## 4 subject_racehispanic   0.893   0.00859      104.  0        
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` level has the highest probability of being
  arrested, according to this model? Which has the lowest probability?
  - According to this model, subject_race hispanic has the highest
    proability of being arrested, white has the lowest.
- What could explain this difference in probabilities of arrest across
  race? List **multiple** possibilities.
  - There are multiple possible reasons. One reason could be the reason
    for being stopped. If stops for some groups are more often serious
    offenses it could result in more arrests. Another reason could be
    the search rate. If patrols are prejudiced to be more suspicious of
    a group, it could result in more arrests.
- Look at the set of variables in the dataset; do any of the columns
  relate to a potential explanation you listed?
  - search_conducted and search_basis point to a search, and so is
    reason_for_stop. These relate to the two possible reasons I stated.

One way we can explain differential arrest rates is to include some
measure indicating the presence of an arrestable offense. We’ll do this
in a particular way in the next task.

### **q8** Re-fit the model using a factor indicating the presence of contraband in the subject’s vehicle. Answer the questions under *observations* below.

``` r
## TODO: Repeat the modeling above, but control for whether contraband was found
## during the police stop
fit_q8 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex + contraband_found,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ) %>%
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )
fit_q8 %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -1.72    0.0339      -50.8  0        
    ## 2 subject_age            0.0225  0.000866     26.0  2.19e-149
    ## 3 subject_raceblack     -0.0511  0.0270       -1.90 5.80e-  2
    ## 4 subject_racehispanic   0.221   0.0237        9.31 1.32e- 20
    ## 5 subject_sexfemale     -0.306   0.0257      -11.9  1.06e- 32
    ## 6 contraband_foundTRUE   0.609   0.0192       31.7  4.29e-221

**Observations**:

- How does controlling for found contraband affect the `subject_race`
  terms in the model?
  - Hispanics are still more likely to be arrested, but now the least
    likely race to be arrested in the model are black people
- What does the *finding of contraband* tell us about the stop? What
  does it *not* tell us about the stop?
  - The finding of contraband tells us that there was a reason behind
    the arrest, but it still doesn’t get into the details I mentioned
    before, like the steps leading up to finding contrabnad (being
    searched).

### **q9** Go deeper: Pose at least one more question about the data and fit at least one more model in support of answering that question.

``` r
df_data %>% count(search_conducted)
```

    ## # A tibble: 2 × 2
    ##   search_conducted       n
    ##   <lgl>              <int>
    ## 1 FALSE            3360508
    ## 2 TRUE               55730

``` r
df_data %>% count(search_basis)
```

    ## # A tibble: 4 × 2
    ##   search_basis         n
    ##   <fct>            <int>
    ## 1 consent           6903
    ## 2 probable cause   25898
    ## 3 other            18228
    ## 4 <NA>           3365209

``` r
fit_q9 <-
  glm(
    formula = search_conducted ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_basis <-
  glm(
    formula = (search_basis == "consent") ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        search_conducted,
        !is.na(search_basis),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q9 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.30    0.0168      -137.  0        
    ## 2 subject_age           -0.0379  0.000406     -93.2 0        
    ## 3 subject_racehispanic   0.225   0.0148        15.2 5.59e- 52
    ## 4 subject_racewhite     -0.461   0.0124       -37.1 1.84e-301
    ## 5 subject_sexfemale     -0.728   0.0114       -63.8 0

``` r
fit_basis %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic  p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>    <dbl>
    ## 1 (Intercept)          -1.92      0.0495    -38.7   0       
    ## 2 subject_age           0.00416   0.00122     3.41  0.000641
    ## 3 subject_racehispanic  0.0371    0.0430      0.862 0.389   
    ## 4 subject_racewhite    -0.111     0.0368     -3.01  0.00258 
    ## 5 subject_sexfemale     0.00651   0.0347      0.187 0.851

**Observations**:

Question: How often are different races searched during traffic stops
and was the search consensual?

Observations: - By race, the most likely race to have a search conducted
on them is hispanic people, followed by black people, and the least
likely to have a search performed on were white people. - The consent
rate for hispanic and black people are relatively close, and the consent
rate for white people is a little lower. There doesn’t seem to be a huge
difference in consensual searches though.

## Further Reading

<!-- -------------------------------------------------- -->

- Stanford Open Policing Project
  [findings](https://openpolicing.stanford.edu/findings/).
