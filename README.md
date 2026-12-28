# Surface Heat Islands and Industry Between Fos-sur-Mer and Vitrolles

Landsat and ECOSTRESS Surface Temperature, Land Cover, Morphology and Social Exposure (2005-2025)

**[Open the interactive map](https://mo-soidridine.github.io/fos-vitrolles-heat-map/)**

## Research question

The area between Fos-sur-Mer, the Étang de Berre and Vitrolles has one of the largest industrial and port complexes in Europe, right next to medium-sized towns. Summers are hot and dry there.

Once the effects of weather, overpass time and sensor are removed, does heavy industry heat the ground more than residential areas, in every season and over twenty years? And who lives close to this heat?

Three hypotheses are tested:

- **H1, morphology:** industrial and port sites are warmer than residential areas at equal built-up share.
- **H2, dynamics:** areas built up between 2005 and 2025 warm faster than areas that did not change.
- **H3, seasonality:** the strength of the heat island changes with the season, the time of day and how buildings are used.

## Data

| Theme | Dataset | Period |
|---|---|---|
| Surface temperature, day | Landsat 5, 7, 8 and 9, Collection 2 Level 2 | summers 2005-2025, all seasons 2013-2025 |
| Surface temperature, night | ECOSTRESS L2T LSTE v002 | summers 2019-2025 |
| Land cover | Random Forest classification, 30 m, checked against CORINE Land Cover | 2005 and 2025 |
| Morphology | Local climate zones, GHSL built-up share and height | 2018-2020 |
| Weather at overpass | ERA5-Land | 2005-2025 |
| Income | INSEE Filosofi, 200 m squares | 2019 |
| CO₂ emissions | IREP register | 2013-2024 |
| Industrial sites | Classified installations, Géorisques | 2026 |
| Buildings (map only) | IGN BD TOPO | 2026 |

## Method

1. **Cleaning.** Clouds, shadows and pixels with an uncertainty above 5 K are removed. An image is kept only if at least half of the land and half of the reference vegetation are visible.
2. **Comparison within each image.** Raw temperatures from different days cannot be compared. Each pixel is compared with the natural vegetation that stayed stable between 2005 and 2025, in the same image:

   `gap = temperature − median temperature of stable natural vegetation`

   A gap of +3 °C means that the ground is 3 °C warmer than vegetation on that day.
3. **Common grid.** Temperatures are put on a 100 m grid (UTM 31N), then compared by land-cover class, built-up share and local climate zone.
4. **Change over time.** Summers 2005-2009 are compared with summers 2021-2025. The effect of land conversions is measured by difference in differences.
5. **Seasons.** Cells with the same behaviour over the year are grouped into five types with k-means.
6. **People and industry.** The heat gap is averaged by income fifth, weighted by the number of residents, and within 500 m of each CO₂ emitter.
7. **Spatial models.** Regressions on 500 m cells test which variables explain the heat, taking neighbouring cells into account.

The processing was done in Google Earth Engine and Python.

## Results

**Industry is the hottest surface (H1 confirmed).** In summer, industrial ground is 5.2 °C warmer than vegetation, against 2.1 °C for residential areas. The gap is still there at equal built-up share.

**The gap between industry and housing has hardly changed.** In cells that kept the same class, industry went from +4.4 to +5.3 °C between 2005-2009 and 2021-2025, and residential areas from +1.6 to +2.6 °C. Half of the raw rise of 3.8 °C measured on vegetation between the two periods comes from the weather on the selected days.

**Building on land adds about 1 to 2 °C (H2 only partly supported).** The effect is clear on small areas only, because the classification often confuses industry, bare soil and housing.

**Industry stays warm all year (H3 confirmed).** In winter it is still 1.2 °C warmer than vegetation, while the daytime heat island of residential areas disappears.

**At night the gaps shrink.** Industry leads housing by only 0.5 °C, and old town centres are as warm as heavy industry.

**The poorest residents live on the hottest ground.** The poorest fifth lives on ground 3.0 °C warmer than vegetation, against 1.8 °C for the wealthiest fifth. At night the difference between them is 0.7 °C.

**CO₂ emissions do not tell where the ground is hottest.** Over 28 sites, there is no link between the amount emitted and the ground temperature. Vegetation explains the pattern best.

## Limits

- Surface temperature is not air temperature.
- The Landsat thermal band sees areas of about 100 m, so it cannot tell buildings apart.
- The land-cover maps have an overall accuracy of 74% in 2005 and 78% in 2025.
- INSEE data describe squares, not individual people.
- The results above cover the study area, about 39 × 22 km. The map goes further: around that area, the same calculations were redone with the same reference vegetation, and the land cover is less reliable there.
