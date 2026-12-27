# Recipes

Short pieces of R for common questions about Kenya's population, with their results. Copy one and change the county or the year.

Every recipe uses these packages:

``` r
library(kpp2019)
library(dplyr)
library(ggplot2)
```

## Draw an age pyramid

Women on one side, men on the other. Making the men's numbers negative puts them on the left:

``` r
pop5 |>
  filter(county == "Kenya", year == 2045, gender != "Total", age != "All Ages") |>
  mutate(people = ifelse(gender == "Male", -pop, pop) / 1e6) |>
  ggplot(aes(people, age, fill = gender)) +
  geom_col(width = 0.9) +
  scale_x_continuous(labels = abs) +
  scale_fill_manual(values = c(Female = "#0a6b3b", Male = "#b8792a")) +
  labs(x = "People (millions)", y = NULL, fill = NULL, title = "Kenya in 2045") +
  theme_minimal()
```

![An age pyramid for Kenya in 2045, widest between ages 15 and 40](</vignettes/articles/figure/recipes/unnamed-chunk-3-1.png>)

## Find the fastest-growing counties

``` r
growth <- pop5 |>
  filter(county != "Kenya", age == "All Ages", gender == "Total", year %in% c(2020, 2045)) |>
  summarise(percent = 100 * (pop[year == 2045] / pop[year == 2020] - 1), .by = county) |>
  arrange(desc(percent))

head(growth, 5)
```

```output
# A tibble: 5 × 2
  county     percent
  <fct>        <dbl>
1 Samburu       83.8
2 Tana River    81.2
3 Narok         79.1
4 Lamu          76.5
5 Wajir         75.1
```

And the slowest:

``` r
tail(growth, 5)
```

```output
# A tibble: 5 × 2
  county    percent
  <fct>       <dbl>
1 Machakos     20.2
2 Kirinyaga    19.2
3 Kisii        17.5
4 Vihiga       17.4
5 Nyamira      11.9
```

## Count people of school age

The groups are five years wide, so take the ones that fit best. For ages 5 to 14:

``` r
pop1 |>
  filter(county == "Turkana", age %in% c("5-9", "10-14"), gender == "Total") |>
  summarise(children = round(sum(pop)), .by = year) |>
  head()
```

```output
# A tibble: 6 × 2
   year children
  <int>    <dbl>
1  2020   285898
2  2021   286948
3  2022   287998
4  2023   289048
5  2024   290097
6  2025   291147
```

## Count women aged 15 to 49

This is the usual group for family planning and maternal health:

``` r
ages <- c("15-19", "20-24", "25-29", "30-34", "35-39", "40-44", "45-49")

pop1 |>
  filter(county == "Kisumu", year == 2027, gender == "Female", age %in% ages) |>
  summarise(women = round(sum(pop)))
```

```output
# A tibble: 1 × 1
   women
   <dbl>
1 376218
```

## Compare counties

``` r
pop1 |>
  filter(county %in% c("Kiambu", "Kisumu", "Mombasa", "Nakuru"), age == "All Ages", gender == "Total") |>
  ggplot(aes(year, pop / 1e6, colour = county)) +
  geom_line(linewidth = 1) +
  labs(x = NULL, y = "People (millions)", colour = NULL) +
  theme_minimal()
```

![Lines for Kiambu, Kisumu, Mombasa and Nakuru from 2020 to 2035. Kiambu and Nakuru are highest](</vignettes/articles/figure/recipes/unnamed-chunk-8-1.png>)

## Work out the dependency ratio

This is how many children and older people there are for every 100 people of working age:

``` r
young <- c("0-4", "5-9", "10-14")
older <- c("65-69", "70-74", "75-79", "80+")

pop5 |>
  filter(county == "Kenya", gender == "Total", age != "All Ages") |>
  summarise(
    ratio = round(100 * sum(pop[age %in% c(young, older)]) / sum(pop[!age %in% c(young, older)])),
    .by = year
  )
```

```output
# A tibble: 6 × 2
   year ratio
  <int> <dbl>
1  2020    70
2  2025    63
3  2030    58
4  2035    54
5  2040    51
6  2045    49
```

It falls as there are fewer children for each adult.

## See who moves where

`CNMR` is the people who move in each year, less those who leave, for every 1,000 people:

``` r
components |>
  filter(component == "CNMR", year == "2020-25", county != "Kenya") |>
  slice_max(abs(value), n = 12) |>
  ggplot(aes(value, reorder(county, value), fill = value > 0)) +
  geom_col(show.legend = FALSE) +
  scale_fill_manual(values = c("#b8792a", "#0a6b3b")) +
  labs(x = "People gained or lost each year, for every 1,000", y = NULL) +
  theme_minimal()
```

![Bars of net migration. Kajiado gains the most people and Vihiga loses the most](</vignettes/articles/figure/recipes/unnamed-chunk-10-1.png>)

## Put years side by side

``` r
pop5 |>
  filter(county %in% c("Garissa", "Mandera", "Wajir"), age == "All Ages", gender == "Total") |>
  mutate(pop = round(pop)) |>
  tidyr::pivot_wider(id_cols = county, names_from = year, values_from = pop)
```

```output
# A tibble: 3 × 7
  county  `2020`  `2025`  `2030`  `2035`  `2040`  `2045`
  <fct>    <dbl>   <dbl>   <dbl>   <dbl>   <dbl>   <dbl>
1 Garissa 861201  970917 1075926 1175079 1267672 1353654
2 Wajir   803882  915139 1037827 1164812 1289502 1407640
3 Mandera 887280 1007207 1139779 1276744 1411270 1541077
```

## Save it for Excel

```r
write.csv(pop5, "kenya-population.csv", row.names = FALSE)
```

For an Excel file with a sheet for each table:

```r
writexl::write_xlsx(list(pop1 = pop1, pop5 = pop5, components = components), "kenya-population.xlsx")
```
