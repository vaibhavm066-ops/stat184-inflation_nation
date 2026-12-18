# stat184-inflation_nation

**Inflation Nation: Has the Link Between U.S. Unemployment and Inflation
Changed?**

STAT 184, Section 004: Introduction to R (Fall 2026)

**Group members:** Vaibhav Mittal (working solo)

## The question

Has the relationship between the U.S. unemployment rate and year-over-year
CPI inflation changed between 1960-1989 and 1990 to the present?

## Data sources

| Dataset | Source | Link | Terms |
|---|---|---|---|
| Civilian Unemployment Rate (UNRATE) | U.S. Bureau of Labor Statistics, via FRED (Federal Reserve Bank of St. Louis) | <https://fred.stlouisfed.org/series/UNRATE> | Public U.S. government data, free to use; FRED asks that the source be cited |
| Consumer Price Index for All Urban Consumers (CPIAUCSL) | U.S. Bureau of Labor Statistics, via FRED | <https://fred.stlouisfed.org/series/CPIAUCSL> | Public U.S. government data, free to use; FRED asks that the source be cited |

Both series are monthly, seasonally adjusted, and cover the United States
as a whole. One row in each raw file is one month of national data. Both
files were downloaded as CSV from FRED and are committed unchanged in
`data/raw/`, so the report renders without downloading anything.

## The plan

Written before coding, and followed in the report.

**Question.** Is the unemployment-inflation relationship the same before
and after 1990? The Phillips curve says low unemployment should come with
high inflation. I wanted to check whether that holds in every era or only
in some.

**Data.** Two monthly FRED series that share a `date` column: the
unemployment rate (already a percentage) and the CPI (an index, not a
rate). Both go back to the 1940s, which leaves room to spare before the
1960 start of the analysis.

**Steps.**

1. Read both CSVs with a small function that renames the columns by
   position, so the code works whether FRED labels the first column `DATE`
   or `observation_date`.
2. Join the two series by month with `inner_join()`, and check the row
   count before and after.
3. Convert the CPI index to year-over-year inflation with
   `mutate()` and `lag(cpi, 12)`. The index is a price *level* that almost
   always rises, so comparing it directly with unemployment would mostly
   measure the passage of time. A 12-month change also removes any
   leftover seasonal pattern.
4. `filter()` to 1960 onward and drop the twelve months that cannot have
   an inflation value, then label each month's era with `case_when()`.
5. `pivot_longer()` both series into one column so they can share a
   summary table and a faceted figure.
6. Describe each era: a five-number summary plus mean and standard
   deviation for both variables, and a histogram of inflation by era.
7. Test two things fixed in advance: whether mean inflation differs
   between the eras (`t.test()`), and whether the unemployment-inflation
   correlation differs between them (`cor.test()` in each era, comparing
   the two confidence intervals).
8. Draw three figures: the distribution of inflation by era, both series
   over time, and a scatterplot of unemployment against inflation coloured
   by era as the narrative graphic.

**Expected limitation, noted from the start.** Monthly economic series are
autocorrelated, so each month carries much less new information than an
independent observation would. The confidence intervals and p-values are
therefore approximate, and the report says so where the results are
reported.

## How to render

1. Open `stat184-inflation_nation.Rproj` in RStudio or Posit Cloud.
2. Install the packages once, in the Console, if they are not already
   present:

   ```r
   install.packages(c("tidyverse", "knitr"))
   ```

3. Choose **Session > Restart R**.
4. Run `quarto render report.qmd` in the Terminal to produce both output
   formats, or click **Render** in RStudio for HTML only.

The report reads its data with relative paths from `data/raw/`, so it
renders from a clean start using only the files in this repository.

## Guide to the files

```
stat184-inflation_nation/
  README.md                      this file: question, data sources, plan
  report.qmd                     the Quarto report (all analysis code)
  report.html                    rendered report, HTML
  report.docx                    rendered report, Word
  ai-log.md                      links to my AI conversations
  data/
    raw/
      UNRATE.csv                 unemployment rate, downloaded from FRED
      CPIAUCSL.csv               consumer price index, downloaded from FRED
  stat184-inflation_nation.Rproj RStudio project file
  .gitignore
```

`data/raw/` holds the original downloads and is never edited. All cleaning
happens in code inside `report.qmd`; no cleaned copy is saved, because
every wrangling step runs at render time.

## AI use

I used Claude (Anthropic) for help with some steps. I wrote all of the code
myself. Every conversation is recorded in [ai-log.md](ai-log.md), with a
share link for each one I still have access to. I no longer have access to
one conversation, so its entry is written from memory.

## Other sources of code

All code in this repository was written for this project. No code was
adapted from outside sources. The R packages used are cited in the
References section of the report.
