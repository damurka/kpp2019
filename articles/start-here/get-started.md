# Get started

Install kpp2019, learn how its tables are laid out, and answer your first question about Kenya's population.

## Install

#### From CRAN

```r
install.packages("kpp2019")
```

#### The newest version

```r
install.packages("pak")
pak::pak("damurka/kpp2019")
```

There's nothing to download afterwards. The data is in the package, so it works without the internet.

## Look at the data

``` r
library(kpp2019)
head(pop5)
```

```output
  county age year gender     pop
1  Kenya 0-4 2020   Male 3123737
2  Kenya 0-4 2020 Female 3156282
3  Kenya 0-4 2020  Total 6280019
4  Kenya 0-4 2025   Male 3221623
5  Kenya 0-4 2025 Female 3111637
6  Kenya 0-4 2025  Total 6333261
```

Each row is one group of people: a county, an age group, a year and a gender. `pop` is how many there are.

## Three things to choose

Most mistakes come from forgetting one of these. The totals are rows in the same table, so adding up a whole column counts people more than once.

- **Where** `county`: one of the 47 counties, or `"Kenya"` for the whole country
- **Age** `age`: one group such as `"0-4"`, or `"All Ages"`
- **Gender** `gender`: `"Female"`, `"Male"`, or `"Total"` for both

How many people will live in Kenya in 2030?

``` r
subset(pop5, county == "Kenya" & age == "All Ages" & gender == "Total" & year == 2030)$pop
```

```output
[1] 57811161
```

> **Don't add up everything**
>
> This counts each person **eight** times, because it adds totals to the parts they're made of:
>
>
> ``` r
> sum(pop5$pop[pop5$year == 2030]) / 57811161
> ```
>
> ```output
> [1] 7.999999
> ```

## Which table?

```mermaid
flowchart TD
  A{What do you want to know?} -->|How many people| B{Which years?}
  A -->|Births, deaths or migration| C[components]
  B -->|Each year to 2035| D[pop1]
  B -->|Up to 2045| E[pop5]
```

`pop1` and `pop5` have the same columns, so code for one works with the other.

## Write a county's name

Names are written as KNBS writes them. A few that catch people out:

| Use | Not |
|---|---|
| `"Nairobi City"` | Nairobi |
| `"Murang'a"` | Muranga |
| `"Taita-Taveta"` | Taita Taveta |
| `"Tharaka-Nithi"` | Tharaka Nithi |
| `"Trans-Nzoia"` | Trans Nzoia |
| `"Elgeyo-Marakwet"` | Elgeyo Marakwet |

A name that's wrong gives you an empty table, not an error. To look for one:

``` r
grep("nairobi", levels(pop5$county), value = TRUE, ignore.case = TRUE)
```

```output
[1] "Nairobi City"
```

## Draw something

``` r
nairobi <- subset(pop5, county == "Nairobi City" & age == "All Ages" & gender == "Total")

plot(nairobi$year, nairobi$pop / 1e6,
  type = "b", pch = 19, col = "#0a6b3b", bty = "l",
  xlab = "", ylab = "People (millions)", main = "Nairobi City")
```

![A line showing Nairobi City growing from 4.5 million people in 2020 to 6.2 million in 2045](</vignettes/articles/figure/get-started/unnamed-chunk-6-1.png>)

## Next

- [Recipes](https://kpp2019.damurka.com/articles/start-here/recipes.md): Age pyramids, fastest-growing counties, and people of school age.
- [Work out coverage](https://kpp2019.damurka.com/articles/start-here/coverage.md): Use the numbers as the bottom of a percentage.
- [About the numbers](https://kpp2019.damurka.com/articles/understand-the-data/about-the-numbers.md): Where they come from, and what they can't tell you.
