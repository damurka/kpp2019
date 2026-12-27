# Kenya's population projections, 2020 to 2045

An R package with Kenya's population projections for the country and its 47 counties, by age and sex, from the 2019 census.

## Kenya's population, from 2020 to **2045**

The projections made from the 2019 census, ready to use in R: the country and all 47 counties, by age and sex.

- [Get started](https://kpp2019.damurka.com/articles/start-here/get-started.md)
- [See the datasets](https://kpp2019.damurka.com/reference.md)

![Kenya's projected population in millions: 48.8 in 2020, 53.3 in 2025, 57.8 in 2030, 62.2 in 2035, 66.3 in 2040 and 70.2 in 2045](https://kpp2019.damurka.com/images/growth.svg)

- **70.2 million** people in 2045, which is 44% more than in 2020
- **27% children** under 15 in 2045, down from 37% in 2020
- **6.4 million** people aged 60 or over in 2045, up from 2.7 million

## More people, and older

The number of children hardly changes. Most of the growth is in people aged 25 and over.

![People in each age group in 2020 and 2045. The groups under 15 barely change, and every group from 25 up grows a lot](https://kpp2019.damurka.com/images/ages-light.svg#light)
![People in each age group in 2020 and 2045. The groups under 15 barely change, and every group from 25 up grows a lot](https://kpp2019.damurka.com/images/ages-dark.svg#dark)

## Ask your own questions

Install the package once, then load it:

```r
install.packages("kpp2019")
library(kpp2019)
```

#### Largest counties

Which counties will have the most people in 2045?

```r
counties <- subset(pop5, year == 2045 & age == "All Ages" &
  gender == "Total" & county != "Kenya", c(county, pop))

head(counties[order(-counties$pop), ], 5)
```

```output
            county     pop
15552 Nairobi City 6180029
7452        Kiambu 3717358
10692       Nakuru 3371874
12312     Kakamega 2654106
12960      Bungoma 2264762
```

#### Children

What percentage of people are under 15?

```r
kenya <- subset(pop5, county == "Kenya" & gender == "Total")
everyone <- subset(kenya, age == "All Ages")
children <- subset(kenya, age %in% c("0-4", "5-9", "10-14"))

share <- tapply(children$pop, children$year, sum) / everyone$pop
round(100 * share)
```

```output
2020 2025 2030 2035 2040 2045 
  37   35   33   30   29   27
```

#### Births

How many births are there a year, for every 1,000 people?

```r
rates <- subset(components, county == "Kenya" & component == "CBR")

data.frame(years = rates$year, births = round(rates$value, 1))
```

```output
    years births
1 2020-25   25.1
2 2026-30   23.2
3 2031-35   21.6
4 2036-40   20.1
5 2041-45   18.8
```

## Choose a dataset

- [pop1: every year](https://kpp2019.damurka.com/reference/pop1.md): People by county, age and sex, for each year from 2020 to 2035. 41,472 rows.
- [pop5: every five years](https://kpp2019.damurka.com/reference/pop5.md): People by county, age and sex, from 2020 to 2045. 15,552 rows.
- [components: why it changes](https://kpp2019.damurka.com/reference/components.md): Births, deaths, natural increase and migration, with their rates. 1,920 rows.

## Do more with it

- [Recipes](https://kpp2019.damurka.com/articles/start-here/recipes.md): Age pyramids, fastest-growing counties, people of school age.
- [Work out coverage](https://kpp2019.damurka.com/articles/start-here/coverage.md): Turn your own counts into percentages.
- [About the numbers](https://kpp2019.damurka.com/articles/understand-the-data/about-the-numbers.md): How they were checked, and what they can't tell you.

## About the data

| | |
|---|---|
| **Source** | Kenya National Bureau of Statistics (KNBS), [2019 census report on population projections](https://www.knbs.or.ke/wp-content/uploads/2023/09/2019-Kenya-population-and-Housing-Census-Analytical-Report-on-Population-Projections.pdf) |
| **Places** | Kenya and its 47 counties |
| **Method** | Cohort-component. [How it works](https://kpp2019.damurka.com/articles/understand-the-data/population-projection.md) |
| **Migration** | Projected as zero for the whole country |
| **License** | [CC BY 4.0](https://kpp2019.damurka.com/about/license.md): use it for anything, and [cite it](https://kpp2019.damurka.com/about/citation.md) |

> **Note**
>
> This package is made independently. KNBS and the government of Kenya don't run or endorse it.
