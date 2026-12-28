# Îlots de chaleur de surface et industrie entre Fos-sur-Mer et Vitrolles

Température de surface Landsat et ECOSTRESS, occupation du sol, morphologie et exposition sociale (2005-2025)

**[Ouvrir la carte interactive](https://mo-soidridine.github.io/fos-vitrolles-heat-map/)** (en anglais)

## Problématique

Entre Fos-sur-Mer, l'étang de Berre et Vitrolles se trouve l'un des plus grands ensembles industriels et portuaires d'Europe, juste à côté de villes moyennes. Les étés y sont chauds et secs.

Une fois retirés les effets de la météo, de l'heure de passage du satellite et du capteur, l'industrie lourde chauffe-t-elle le sol plus que les zones habitées, en toute saison et sur vingt ans ? Et qui vit près de cette chaleur ?

Trois hypothèses sont testées :

- **H1, morphologie :** les sites industriels et portuaires sont plus chauds que les zones habitées à part de bâti égale.
- **H2, évolution :** les zones construites entre 2005 et 2025 se réchauffent plus vite que celles qui n'ont pas changé.
- **H3, saisons :** l'intensité de l'îlot de chaleur change avec la saison, l'heure de la journée et l'usage des bâtiments.

## Données

| Thème | Source | Période |
|---|---|---|
| Température de surface, jour | Landsat 5, 7, 8 et 9, Collection 2 niveau 2 | étés 2005-2025, toutes saisons 2013-2025 |
| Température de surface, nuit | ECOSTRESS L2T LSTE v002 | étés 2019-2025 |
| Occupation du sol | Classification Random Forest à 30 m, contrôlée avec CORINE Land Cover | 2005 et 2025 |
| Morphologie | Zones climatiques locales, part de bâti et hauteur (GHSL) | 2018-2020 |
| Météo au moment du passage | ERA5-Land | 2005-2025 |
| Niveau de vie | INSEE Filosofi, carreaux de 200 m | 2019 |
| Émissions de CO₂ | Registre IREP | 2013-2024 |
| Sites industriels | Installations classées, Géorisques | 2026 |
| Bâtiments (carte seulement) | BD TOPO de l'IGN | 2026 |

## Méthodologie

1. **Nettoyage.** Les nuages, les ombres et les pixels dont l'incertitude dépasse 5 K sont retirés. Une image n'est gardée que si au moins la moitié des terres et la moitié de la végétation de référence sont visibles.
2. **Comparaison dans chaque image.** Les températures brutes de deux jours différents ne se comparent pas directement. Chaque pixel est donc comparé à la végétation naturelle restée stable entre 2005 et 2025, dans la même image :

   `écart = température − température médiane de la végétation naturelle stable`

   Un écart de +3 °C veut dire que le sol est 3 °C plus chaud que la végétation ce jour-là.
3. **Grille commune.** Les températures sont ramenées sur une grille de 100 m (UTM 31N), puis comparées par classe d'occupation du sol, par part de bâti et par zone climatique locale.
4. **Évolution.** Les étés 2005-2009 sont comparés aux étés 2021-2025. L'effet des changements d'occupation du sol est mesuré par double différence.
5. **Saisons.** Les cellules qui se comportent de la même façon au cours de l'année sont regroupées en cinq types par k-means.
6. **Habitants et industrie.** L'écart de température est calculé par cinquième de niveau de vie, en tenant compte du nombre d'habitants, et dans un rayon de 500 m autour de chaque émetteur de CO₂.
7. **Modèles spatiaux.** Des régressions sur des cellules de 500 m cherchent quelles variables expliquent la chaleur, en tenant compte des cellules voisines.

Les traitements ont été faits avec Google Earth Engine et Python.

## Résultats

**L'industrie est la surface la plus chaude (H1 confirmée).** En été, le sol des sites industriels est 5,2 °C plus chaud que la végétation, contre 2,1 °C pour les zones habitées. L'écart entre les deux existe aussi à part de bâti égale.

**L'écart entre industrie et habitat n'a presque pas changé.** Dans les cellules restées dans la même classe, l'industrie passe de +4,4 à +5,3 °C entre 2005-2009 et 2021-2025, et l'habitat de +1,6 à +2,6 °C. La moitié de la hausse brute de 3,8 °C mesurée sur la végétation entre les deux périodes vient de la météo des jours retenus.

**Construire sur un terrain ajoute environ 1 à 2 °C (H2 en partie confirmée).** L'effet n'est net que sur de petites surfaces, car la classification confond souvent l'industrie, le sol nu et l'habitat.

**L'industrie reste chaude toute l'année (H3 confirmée).** En hiver, elle est encore 1,2 °C plus chaude que la végétation, alors que l'îlot de chaleur des zones habitées disparaît en journée.

**La nuit, les écarts se réduisent.** L'industrie ne dépasse plus l'habitat que de 0,5 °C, et les centres anciens sont aussi chauds que l'industrie lourde.

**Les habitants les plus modestes vivent sur les sols les plus chauds.** Le cinquième le plus modeste vit sur un sol 3,0 °C plus chaud que la végétation, contre 1,8 °C pour le cinquième le plus aisé. La nuit, la différence entre eux est de 0,7 °C.

**Les émissions de CO₂ n'indiquent pas où le sol est le plus chaud.** Sur 28 sites, il n'y a pas de lien entre la quantité émise et la température du sol. C'est la végétation qui explique le mieux la répartition de la chaleur.

## Limites

- La température du sol n'est pas celle de l'air.
- Le capteur thermique de Landsat voit des surfaces d'environ 100 m : il ne distingue pas les bâtiments un par un.
- Les cartes d'occupation du sol ont une précision globale de 74 % en 2005 et de 78 % en 2025.
- Les données de l'INSEE décrivent des carreaux, pas des personnes.
- Ces résultats portent sur la zone d'étude, d'environ 39 km sur 22. La carte va plus loin : autour de cette zone, les mêmes calculs ont été refaits avec la même végétation de référence, et l'occupation du sol y est moins sûre.
