# How population projections are done

How KNBS works out Kenya's future population from births, deaths and movement, with the cohort-component method.

Counties need to know how many people to plan for: how many children will need a school, and how many mothers a clinic. A **projection** works that out from what is known today.

KNBS uses the **cohort-component method**. A cohort is a group of people born around the same time. The components are the three things that change its size.

- **Births** add people at age 0
- **Deaths** take people away at every age
- **Migration** moves people in or out

## Step by step

```mermaid
flowchart TD
  A[People in 2020<br>by age and sex] --> B[Take away<br>deaths]
  B --> C[Add people who move in,<br>take away those who leave]
  C --> D[Everyone is<br>5 years older]
  D --> E[Add the babies born<br>in those 5 years]
  E --> F[People in 2025]
  F -.->|Again, for 2030| B
```

Each round moves everybody up one age group. Someone in the `20-24` group in 2020 is in `25-29` in 2025.

## In numbers

$$
P_{t+n} = P_t + B_t - D_t + M_t
$$

| | |
|---|---|
| $P_{t+n}$ | People at the end |
| $P_t$ | People at the start |
| $B_t$ | Births in those years |
| $D_t$ | Deaths in those years |
| $M_t$ | People who moved in, less those who left |

You can check it with the package's own data. Start with 2025, and add what changes by 2030:

``` r
start <- subset(pop5, county == "Kenya" & year == 2025 & age == "All Ages" & gender == "Total")$pop
change <- subset(components, county == "Kenya" & year == "2026-30")
part <- function(name) change$value[change$component == name]

end <- start + part("Births") - part("Deaths") + part("Net Mig.")
round(end)
```

```output
[1] 57811161
```

That's the number in `pop5` for 2030:

``` r
round(subset(pop5, county == "Kenya" & year == 2030 & age == "All Ages" & gender == "Total")$pop)
```

```output
[1] 57811161
```

**Where do births and deaths come from?**

From rates, applied to each age group.

**Births** depend on how many women there are at each age, and how many children women of that age have:

$$
B_t = \sum_{x} f_x P_{x,t}
$$

Here $f_x$ is the fertility rate for women in age group $x$, and $P_{x,t}$ is how many women there are in it.

**Deaths** use the death rate at each age, $m_x$, for everybody:

$$
D_t = \sum_{x} m_x P_{x,t}
$$

**Migration** is people who arrive, less people who leave:

$$
M_t = I_t - E_t
$$

## What KNBS needs to begin

| What | Where from |
|---|---|
| People by age and sex | The 2019 census |
| Children per woman, by age | The census and surveys |
| Deaths, by age and sex | The census and surveys |
| Movement | Zero for the whole of Kenya. Between counties, people do move |

## What came out

![Three lines from 2020 to 2045. All ages rises from 49 to 70 million. Ages 15 to 24 stay near 10 to 12 million. Ages 60 and over rise from 2.7 to 6.4 million](</vignettes/articles/figure/population-projection/unnamed-chunk-4-1.png>)

- Everyone: from **48.8 million** in 2020 to **70.2 million** in 2045
- Young people aged 15 to 24: from **10.4** to **12.3 million**
- People aged 60 or over: from **2.7** to **6.4 million**

A projection is only as good as the rates it starts from. [What these numbers can't tell you](https://kpp2019.damurka.com/articles/understand-the-data/about-the-numbers.md#what-they-cant-tell-you)
