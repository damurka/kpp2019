# Work out coverage

Join Kenya's population projections to your own county data, to turn counts into coverage or rates.

A count alone doesn't say much. 40,000 women seen is a lot in Lamu and very few in Nairobi. Dividing by the people who live there makes counties comparable:

$$
\text{coverage} = \frac{\text{people reached}}{\text{people who should be reached}} \times 100
$$

kpp2019 gives you the number at the bottom.

### 1. Have your counts ready
You need one row for each county and year. These are made up:

``` r
library(kpp2019)
library(dplyr)

seen <- tibble(
  county = c("Lamu", "Kisumu", "Nairobi"),
  year = 2025,
  women = c(9200, 101000, 402000)
)
```

### 2. Find who should be reached
Here, women aged 25 to 49:

``` r
target <- pop1 |>
  filter(gender == "Female", age %in% c("25-29", "30-34", "35-39", "40-44", "45-49")) |>
  summarise(target = sum(pop), .by = c(county, year)) |>
  mutate(county = as.character(county))
```

### 3. Check that the names match
`anti_join()` shows the rows that won't find a partner:

``` r
anti_join(seen, target, by = c("county", "year"))
```

```output
# A tibble: 1 × 3
  county   year  women
  <chr>   <dbl>  <dbl>
1 Nairobi  2025 402000
```

KNBS writes Nairobi as `Nairobi City`. Change yours to match:

``` r
seen$county[seen$county == "Nairobi"] <- "Nairobi City"
```

### 4. Join and divide

``` r
seen |>
  left_join(target, by = c("county", "year")) |>
  mutate(target = round(target), coverage = round(100 * women / target, 1))
```

```output
# A tibble: 3 × 5
  county        year  women target coverage
  <chr>        <dbl>  <dbl>  <dbl>    <dbl>
1 Lamu          2025   9200  25850     35.6
2 Kisumu        2025 101000 226148     44.7
3 Nairobi City  2025 402000 957182     42
```

## If you get more than 100%

It happens, and it doesn't always mean a mistake:

- People come from other counties to be seen
- The same person is counted at two visits
- Your count includes ages outside your target
- The real population isn't what was projected

## For data by month or quarter

The projection is for a year. For a part of a year, take that part of the target when each person should be reached once a year:

```r
mutate(target_so_far = target * months / 12)
```

> **Working with cancer screening?**
>
> The [cancerscreening](https://cancerscreening.damurka.com) package already does all this, with the national targets.
