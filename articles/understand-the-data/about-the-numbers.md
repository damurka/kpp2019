# About the numbers

Where kpp2019's numbers come from, how they were checked against KNBS's workbook, and what they can't tell you.

## Where they come from

The Kenya National Bureau of Statistics (KNBS) counted everyone in 2019, then worked out how the population should change. This package has the numbers from that report's workbook, laid out for R. [How KNBS makes a projection](https://kpp2019.damurka.com/articles/understand-the-data/population-projection.md)

| Table | Years |
|---|---|
| `pop5` | Every five years, 2020 to 2045 |
| `pop1` | Every year, 2020 to 2035 |
| `components` | Five periods, 2020 to 2045 |

## The years in between

KNBS works out the population every five years. For the years in between, it draws a straight line:

``` r
kenya <- subset(pop1, county == "Kenya" & age == "All Ages" & gender == "Total")

diff(kenya$pop[kenya$year %in% 2025:2030])
```

```output
[1] 896036.4 896036.4 896036.4 896036.4 896036.4
```

The same number of people is added each year.

> **What this means for you**
>
> Use `pop1` for a target or a rate in any year. Don't use it to ask which single year grew fastest: within each five years, they all grow the same.

## Why there are decimals

``` r
subset(pop5, county == "Lamu" & age == "80+" & gender == "Total" & year == 2030)$pop
```

```output
[1] 1864.444
```

Nobody is 0.4 of a person. A projection is a calculation, and the package keeps KNBS's numbers as they are, so your sums come out right. Round at the end:

```r
round(sum(rows$pop))
```

## What was checked

Every number was compared with KNBS's workbook. They're all the same, except one.

For women aged 80 and over in Busia, in 2030, the workbook has 5,799 in two places and 3,120 in a third. The package uses 5,799, because it fits the total.

These are also true:

- Women and men add up to the total
- The age groups add up to `All Ages`
- Births, less deaths, plus migration is how much each county grows

## Women and men, by county and for Kenya

Add up the 47 counties and you get Kenya's total. For women or men alone, you don't:

``` r
people <- subset(pop5, age == "All Ages" & year == 2045)
counties <- subset(people, county != "Kenya")
kenya <- subset(people, county == "Kenya")

data.frame(
  gender = kenya$gender,
  kenya = round(kenya$pop),
  counties = round(tapply(counties$pop, counties$gender, sum)[as.character(kenya$gender)])
)
```

```output
       gender    kenya counties
Male     Male 34845841 34589962
Female Female 35334102 35589964
Total   Total 70179943 70179926
```

It's the same in KNBS's workbook. The gap starts with children born after 2020: the country's numbers have more boys than the counties' do. By 2045 it's under 1% of all women or men, and close to 2% of young children. In 2020 there's no real gap.

> **Choose one and stay with it**
>
> For all of Kenya, use the `"Kenya"` rows. Don't mix them with a sum of counties when you look at women or men.

## What they can't tell you

- **No sub-counties** The smallest place is a county
- **No single ages** The groups are five years wide, and end with `80+`
- **No town or village** There's no split between urban and rural

They're also a projection, not a count. They say what happens if births, deaths and movement go as KNBS expects. A drought, an epidemic or a new policy can change that, and the further ahead, the less sure they are.

> **Moving in and out of Kenya**
>
> For the whole country, migration is projected as zero. Between counties it isn't: people move from Vihiga to Nairobi, for example.

## Questions

**Which one do I quote in a report?**

Any of them, with the source. Say *projected*, and give the census it comes from: "Kenya's population is projected to reach 57.8 million in 2030 (KNBS, 2019 census)."

**Do pop1 and pop5 agree?**

Yes, in the years they share: 2020, 2025, 2030 and 2035.

**Will the numbers change?**

Only if KNBS corrects them, or if a mistake is found here. The changelog, under **About**, would say so. The next census will bring a new projection.

**May I use this at work?**

Yes, for anything, as long as you say where it came from. The license is CC BY 4.0.
