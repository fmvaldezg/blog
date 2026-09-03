---
title: "TuTi's Supermarket Strategy in Ecuador*"
date: 2026-05-24
draft: false
summary: "An analysis of the data sources on TuTi supermarkets in Ecuador, comparing data available from OpenStreetMap, Overture Maps, and the chain's official website."
tags: ["GIS", "geography", "open data", "supermarkets"]
---

<small>*Translated from the [original post in Spanish](https://blog.felipevaldez.com/es/posts/2026-05-23-tuti1/).*</small>

TuTi is a discount supermarket chain that has operated in Ecuador since early 2020. It belongs to the El Rosado corporation, which also owns other supermarket chains within its conglomerate: HiperMarket, Mi Comisariato, and Mini.

This chain in particular has become famous not only for its rapid expansion but also for its aggressive strategy[^1]. With more than 800 stores nationwide in 2026, TuTi is characterized by leasing small and medium-sized commercial spaces. According to some experts, this strategy has driven the disappearance of neighborhood corner stores ("tiendas de barrio").

But are all these stores mapped? Where are they located, and how have they affected neighborhood stores?

Here, we analyze three data sources that can reflect this phenomenon: OpenStreetMap, Overture Maps, and TuTi's official website.

## TuTi's strategy

According to some experts[^2][^3], the strategy that has allowed TuTi to grow extraordinarily fast focuses on selling large volumes at low prices. This is made possible by several practices, such as the size of its stores, the brands of the products it offers, and cash-only payments, among others.

From a spatial perspective, this strategy rests on the following pillars:

1. Leasing small stores without additional services such as parking.
2. Proximity to areas with higher population density.
3. Not selling fresh produce such as fruits and vegetables.
4. A limited offering of private-label products.

The first two are the most significant in spatial terms. First, leasing commercial spaces creates a pricing dynamic in neighborhoods and city areas where such a large corporate player did not previously exist. This can, in turn, affect commercial rental prices. Second, the supermarkets' own location strategy — much closer to where mass demand is concentrated, unlike large supermarkets — directly affects neighborhood stores[^4][^5]. Back in 2023, Gabriela Coba of Primicias published an interesting analysis of TuTi's strategy and the presence of other supermarket chains in Ecuador[^6].

To analyze the impact TuTi has on neighborhood stores and the local economy, it is necessary to have data with disaggregated store locations — that is, not just the total number of stores at the provincial or cantonal level, but their specific coordinates or addresses.

Below, I analyze the availability of this information in three sources: OpenStreetMap, Overture Maps, and TuTi's website.

## TuTi on OpenStreetMap

[OpenStreetMap](www.osm.org) is a worldwide collaborative map that offers open, free-to-use data. The data is added and updated by its community of users. OSM data can be accessed directly from its website, where it can be queried on a Google Maps-style interactive map. Other tools exist for running more complex queries. Overpass Turbo is one of them. It lets you query the database efficiently and download or use the data in different formats.

For example, in [Overpass Turbo](overpass-turbo.eu) you can use a query like this one to get all the supermarkets in Ecuador named TuTi.

```html
[out:json][timeout:300];
area["ISO3166-1"="EC"][admin_level=2]->.ec;
nwr[shop=supermarket]["name"~"^tuti",i](area.ec);
out center;
```

| Province   | Number of TuTi stores |
|------------|-----------:|
| Guayas     |         57 |
| Pichincha  |         25 |
| Manabí     |         12 |
| Azuay      |          6 |
| Carchi     |          5 |
| Cotopaxi   |          2 |
| Los Ríos   |          4 |
| Imbabura   |          3 |
| Bolívar    |          2 |
| Tungurahua |          2 |
| Chimborazo |          2 |
| Napo       |          1 |
| **Total**  |    **121** |

<iframe title="TuTi on OpenStreetMap" aria-label="Choropleth map" id="datawrapper-chart-dr0hC" src="https://datawrapper.dwcdn.net/dr0hC/1/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="531" data-external="1"></iframe><script type="text/javascript">(function(){function e(){window.addEventListener(`message`,function(e){if(e.data[`datawrapper-height`]!==void 0){var t=document.querySelectorAll(`iframe`);for(var n in e.data[`datawrapper-height`])for(var r=0,i;i=t[r];r++)if(i.contentWindow===e.source){var a=e.data[`datawrapper-height`][n]+`px`;i.style.height=a}}})}e()})();</script>

{{< button href="https://overpass-ultra.us/#map&m=6.55/-1.8446/-78.6032&q=LQhQBcEtwGwUwFwAIAqBXKSDKaAOcAnAWwEMCBrOcAZyUgDskBRAYzRIBMB7A0XL3HgDy9ABJcAboWTgCaOHwF4UcIrhglwiJACIA3ntwEBhKHGoA6eiSJwAvnZ2gWXerK4xqCUEiTAk4ACe+MgAciQSkADmmpCuAMKu7jA+vkgCUK5eqWlIkdTsMJAAXnAACtAsABYycgq5-NTQcfQyAsAE0VXgqf5BIUgA4nAeXCyacIluxim5GS3Zub6Nza5CuJn0i0u+cNYARvCiXQCCLGwEJCyBtfI5abJX5ACq1IQAMmOxrrcK1EHwby+DSBQjbXx9YLaFiQAgseD3XwwuHwDqcSBoLxIACciKQyPhcGALhgPGQoJgpIA7niCaj-sZKMTRgRkAByADEAGYeWzabDCcAGVwmVTIBxwDUkABGe6QgbUQJEfYePGQFz0YCQUhRbS4BhVOCcBDUKoCfX0KIAfXGBB6O3VrmZpNZSEOdwdGqFJW0AAYLABWNVeySEDS4ZAkGBUkiBajBp3Reg8InqK6qPbgX6pOAADy09A4WO64FwXgA9OWSPqLEYuOAuKQyxYXERy-9AvBqOWJAHy1FLnHxvBy3sLAAraiuAD8lECAF4AGYADjgLDgRs4ADZl9ityxsQAmUAgYCgADaXAwCEnrgAuueoLYr1npb7fXeANygMhG886ABJLAhC5aUty3YBpR0ecdCYeIdAfTgiAYK14CkGB50PO9gAAPgsNdv3oKkCHPU0BHnAp8GIMhKHAB8dGsWwdAAPx0AA9cAMEgHQABpIDvAAKX8SHwlgAEpvxffFM0IT8gA" target="_blank" >}}
View map
{{< /button >}}

## TuTi on Overture Maps

[Overture Maps](https://overturemaps.org/), on the other hand, is an open-data initiative involving data giants such as Meta, Microsoft, Amazon, and TomTom. The idea is to share a data ecosystem that, instead of creating competition among them, unifies their efforts into one. Overture Maps aggregates, cleans, and standardizes data from various sources (including OSM). The most interesting part is that the data is freely accessible. They offer a web explorer from which data can be queried and downloaded, but it can also be done programmatically.

For this case, a Python script was created to query and download data on supermarkets named TuTi in Ecuador, using packages such as DuckDB, GeoPandas, and Shapely.

Surprisingly, fewer results were obtained from Overture Maps than from OSM.

| Province   | Number of TuTi stores |
|------------|-----------:|
| Guayas     |         34 |
| Pichincha  |          4 |
| Manabí     |          7 |
| Carchi     |          5 |
| Imbabura   |          2 |
| Azuay      |          1 |
| El Oro     |          1 |
| Napo       |          1 |
| **Total**  |     **55** |

<iframe title="TuTi on Overture Maps" aria-label="Choropleth map" id="datawrapper-chart-uG44K" src="https://datawrapper.dwcdn.net/uG44K/1/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="531" data-external="1"></iframe><script type="text/javascript">(function(){function e(){window.addEventListener(`message`,function(e){if(e.data[`datawrapper-height`]!==void 0){var t=document.querySelectorAll(`iframe`);for(var n in e.data[`datawrapper-height`])for(var r=0,i;i=t[r];r++)if(i.contentWindow===e.source){var a=e.data[`datawrapper-height`][n]+`px`;i.style.height=a}}})}e()})();</script>

## TuTi on its official website

Finally, there is the option of extracting data directly from TuTi's website using a web-scraping script. We ran two extraction passes on TuTi's website, one in April 2025 and one in April 2026. As shown in the table, the number of stores rose from 654 to 808 — an increase of more than 23% in a single year. TuTi now has a presence in 18 of Ecuador's 24 provinces. Guayas and Pichincha remain the provinces with the highest concentration.

| Province   | Number of TuTi stores (April 2025) | Number of TuTi stores (2026) |
|------------|-----------:|-----------:|
| Guayas     |        227 |        273 |
| Pichincha  |        160 |        193 |
| Manabí     |         73 |         83 |
| Azuay      |          4 |         22 |
| Carchi     |          1 |          2 |
| Cotopaxi   |          7 |         13 |
| Los Ríos   |         31 |         36 |
| Imbabura   |         22 |         25 |
| Bolívar    |          6 |          7 |
| Tungurahua |         21 |         32 |
| Chimborazo |         21 |         27 |
| Napo       |          3 |          5 |
| Cañar      |          3 |          4 |
| EL Oro     |         33 |         31 |
| Esmeraldas |          4 |          5 |
| Pastaza    |          1 |          4 |
| Santa Elena|         21 |         23 |
| Santo Domingo|       16 |         23 |
| **Total**  |    **654** |    **808** |

<iframe title="TuTi stores by province 2026" aria-label="Choropleth map" id="datawrapper-chart-Sk222" src="https://datawrapper.dwcdn.net/Sk222/1/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="541" data-external="1"></iframe><script type="text/javascript">(function(){function e(){window.addEventListener(`message`,function(e){if(e.data[`datawrapper-height`]!==void 0){var t=document.querySelectorAll(`iframe`);for(var n in e.data[`datawrapper-height`])for(var r=0,i;i=t[r];r++)if(i.contentWindow===e.source){var a=e.data[`datawrapper-height`][n]+`px`;i.style.height=a}}})}e()})();</script>

## Summary table

| Province      | OSM | Overture Maps | Website 2025 | Website 2026 |
|---------------|----:|-------------:|-------------:|-------------:|
| Guayas        |  57 |           34 |          227 |          273 |
| Pichincha     |  25 |            4 |          160 |          193 |
| Manabí        |  12 |            7 |           73 |           83 |
| Los Ríos      |   4 |            0 |           31 |           36 |
| Tungurahua    |   2 |            0 |           21 |           32 |
| El Oro        |   0 |            1 |           33 |           31 |
| Chimborazo    |   2 |            0 |           21 |           27 |
| Imbabura      |   3 |            2 |           22 |           25 |
| Santa Elena   |   0 |            0 |           21 |           23 |
| Santo Domingo |   0 |            0 |           16 |           23 |
| Azuay         |   6 |            1 |            4 |           22 |
| Cotopaxi      |   2 |            0 |            7 |           13 |
| Napo          |   1 |            1 |            3 |            5 |
| Esmeraldas    |   0 |            0 |            4 |            5 |
| Pastaza       |   0 |            0 |            1 |            4 |
| Cañar         |   0 |            0 |            3 |            4 |
| Bolívar       |   2 |            0 |            6 |            7 |
| Carchi        |   5 |            5 |            1 |            2 |
| **Total**     | **121** |       **55** |        **654** |       **808** |

Although the data extracted from TuTi's website far exceeds that of the other platforms, it contains some inconsistencies, especially in the geographic coordinates. This suggests that TuTi probably has no verification or quality-control process for the data it stores about its own stores. Some points had to be manually relocated using the address as a reference.

<!--The script used to extract the data is this one.

{{< gist "fmvaldezg" "ed386e63d063d3fdd635bacbad108fcf" >}}-->

In any case, with the data obtained, a more detailed analysis of store distribution in each city and its possible impact on neighborhood stores and the local economy can be carried out. In an upcoming post, I will share some thoughts on this type of analysis.

## Preliminary conclusions

As a conclusion, the most reliable and complete data source for this type of analysis is the company's own website. Despite TuTi's popularity in Ecuador, it appears that users have not added the full set of stores to the OSM platform.

The company's data has some inconsistencies, especially in the stored geographic coordinates. With the data obtained, we have been able to create some tools and results that will be useful for a deeper analysis.

## References

[^1]: [Ayala Sarmiento, S. (2025, Diciembre 29). TuTi roza las 800 tiendas tras siete años de su creación en ecuador y de una expansión agresiva. Primicias.](https://www.primicias.ec/economia/empresas/tuti-locales-tienda-descuento-supermercado-santamaria-tia-112709/)

[^2]: [Almeida, C. (2025, October 22). El discounter en Ecuador: La Nueva fuerza que está reconfigurando el retail. Kantar. Shape your brand future.](https://www.kantar.com/latin-america/inspiracion/consumidor/2025/el-discounter-en-ecuador-esta-reconfigurando-el-retail )

[^3]: [Vivar Espinosa, E. (2025, March 17). El Fenómeno Tuti: ¿Cuál es su estrategia?. Forbes Ecuador.](https://www.forbes.com.ec/negocios/el-fenomeno-tuti-cual-su-estrategia-n68943 )

[^4]: [Hualca, A. (2025, Mayo 19). Tuti quiebra a las tiendas de barrio. La Naranja Ec.](https://lanaranjaec.com/tutiquiebra/)

[^5]: [Ayala, S. (2025, February 17). La inseguridad y Tuti Ponen en Terapia intensiva a las tiendas de barrio. Primicias.](https://www.primicias.ec/primicias-empresas/inseguridad-tuti-tiendas-barrio-89846/)

[^6]: [Coba, G. (2023, Septiembre 16). El Formato de Tuti desata una guerra de precios y promociones. Primicias.](https://www.primicias.ec/noticias/economia/promociones-precios-supermercados-descuentos-tuti/)
