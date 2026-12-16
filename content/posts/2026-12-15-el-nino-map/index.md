---
title: "Where to map before the worst arrives: OpenStreetMap priorities for the El Niño season in Ecuador"
date: 2026-12-15
tags: ["GIS", "Geography", "Open Data", "OpenStreetMap", "El Niño", "Ecuador"]
draft: false
summary: "A weekly map of the Ecuadorian parroquias with the most rain impact and the fewest buildings in OpenStreetMap."
---

Since September, following the national red alert declaration, Ecuador's risk agency (SNGR) has [reported](https://alertasecuador.gob.ec/el_nino/#dashboard-el-nino) El Niño-related events across much of the country.

<div style="max-width: 400px; margin: 0 auto;">
{{< x user="Riesgos_Ec" id="2093860667027599625" >}}
</div>

When events like these hit, responders need to know where homes, roads, schools, health centers and other affected infrastructure are. In many rural parroquias of Ecuador, that information doesn't exist or is out of date. One alternative is OpenStreetMap, the free map used by response organizations around the world, although its data can be out of date too.

> [!NOTE]+ What is OpenStreetMap?
> [OpenStreetMap (OSM)](https://www.openstreetmap.org/) is a free map of the world built by a global community of volunteers, in the spirit of Wikipedia. Anyone can edit it, and its data is open (ODbL license): emergency responders, governments, universities and companies all use it.
{icon="globe"}

The OSM community can close that gap in days with [collaborative mapping campaigns](https://www.hotosm.org/en/impact-areas/disaster-response/). The question is **where to start**.

![National map of candidate parroquias for collaborative mapping, 14 December 2026 cut](featured_elnino.png)

## An answer that updates every week

I built a map that answers that question with open data and updates every Monday. The idea is simple: a parroquia is a good candidate if it **has been hit hard by the rains** and **most of its buildings are not yet in OpenStreetMap**.

{{< button href="https://felipevaldez.com/mapeo-el-nino-ec/" target="_blank" >}}
See the map
{{< /button >}}

To measure the first, I use SNGR event reports and local press coverage. For the second, I compare [Overture Maps](https://overturemaps.org/) buildings, which cover almost the whole country, with those already in OSM. Multiplying both indices gives the priority. I also drop areas that already have a recent project in the [HOT Tasking Manager](https://tasks.hotosm.org/) and flag those too large for a community campaign.

> [!NOTE]+ What is HOT?
> The [Humanitarian OpenStreetMap Team (HOT)](https://www.hotosm.org/en/) is an international nonprofit that promotes open mapping for humanitarian action and development. Its Tasking Manager splits an area into a grid so many people can map at once without duplicating effort.
{icon="globe"}

The result is two lists: a **reactive** list, with areas hit in the last three weeks, and a **preparedness** list, with areas hit again and again during the season.

## What the 14 December cut shows

- **34 candidate parroquias**, with **133,710 buildings left to map**.
- **14** have a priority area with events in the last 21 days.
- Most are in **Los Ríos, Guayas and Manabí**, around Babahoyo and along the coast.

Five parroquias joined the list this week:

| Parroquia | List | Buildings left to map |
| --- | --- | --- |
| El Salitre (Guayas) | Preparedness | 5,889 |
| Atuntaqui (Imbabura) | Reactive | 5,594 |
| Colimes (Guayas) | Reactive and preparedness | 3,441 |
| Puerto López (Manabí) | Reactive | 3,323 |
| Chanduy (Santa Elena) | Preparedness | 3,032 |

Atuntaqui is a good reminder that El Niño is not only a coastal problem: heavy rain also hits the northern highlands.

## One brief per parroquia

Each parroquia has a one-page brief with what a campaign organizer needs. The brief shows where to map, why now, how many buildings are missing, which projects exist nearby, and which IGM orthophotos can serve as reference. Areas can be downloaded as GeoJSON and loaded straight into the Tasking Manager.

One important point: **the map decides nothing**. It is a guide for prioritizing. Opening a campaign is the community's decision, since it knows the territory and its own capacity.

## How to get involved

**[Open the map of candidate areas](https://felipevaldez.com/mapeo-el-nino-ec/)**

- **If you map in OSM:** check the priority areas and start with buildings in zones with recent events.
- **If you work at a local government, university or organization in Ecuador:** these briefs can help organize a mapathon with students or volunteers.
- **If you're interested in the method:** the full case study explains the sources, thresholds and limitations: [El Niño 2026: mapping priorities for OSM Ecuador](https://felipevaldez.com/projects/elninomap/).

The rainy season is just beginning. Mapping before the emergency is cheaper and more useful than mapping during it.
