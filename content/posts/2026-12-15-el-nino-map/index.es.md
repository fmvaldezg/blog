---
title: "¿Dónde mapear antes de que llegue lo peor? Prioridades de OpenStreetMap para la temporada de El Niño"
date: 2026-12-15
tags: ["GIS", "Geography", "Open Data", "OpenStreetMap", "El Niño", "Ecuador"]
draft: true
summary: "Un mapa semanal de las parroquias del Ecuador con más impacto por las lluvias y menos edificaciones en OpenStreetMap."
---

Desde septiembre, el SNGR ha reportado inundaciones, deslizamientos y hundimientos en buena parte del litoral y de la sierra. Cuando un evento así ocurre, quienes responden necesitan saber dónde están las casas, las vías, las escuelas y los centros de salud. En muchas parroquias rurales del Ecuador esa información todavía no existe en OpenStreetMap, el mapa libre que usan organismos de respuesta en todo el mundo.

{{< alert >}}
**¿Qué es OpenStreetMap?** OpenStreetMap (OSM) es un mapa libre del mundo, construido por una comunidad global de voluntarios, al estilo de Wikipedia. Cualquier persona puede editarlo, y sus datos son abiertos (licencia ODbL): los usan organismos de respuesta a emergencias, gobiernos, universidades y empresas.
{{< /alert >}}

La comunidad de OSM puede cerrar esa brecha en pocos días con campañas de mapeo colaborativo. La pregunta es **dónde empezar**.

![Mapa nacional de parroquias candidatas para mapeo colaborativo, corte del 14 de diciembre de 2026](featured_elnino.png)

## Una respuesta que se actualiza cada semana

Armé un mapa que responde esa pregunta con datos abiertos y se actualiza cada lunes: **[ver el mapa](https://felipevaldez.com/mapeo-el-nino-ec/)**. La idea es sencilla: una parroquia es buena candidata si **ha sido muy afectada por las lluvias** y si **la mayor parte de sus edificaciones todavía no está en OpenStreetMap**.

Para medir lo primero uso los reportes de eventos del SNGR y la cobertura de prensa local. Para lo segundo comparo las edificaciones de Overture Maps, que cubren casi todo el país, con las que ya están en OSM. Multiplicar ambos índices da la prioridad. También descarto las zonas que ya tienen un proyecto reciente en el Tasking Manager de HOT y marco las que son demasiado grandes para una campaña comunitaria.

{{< alert >}}
**¿Qué es HOT?** El Humanitarian OpenStreetMap Team (HOT) es una organización internacional sin fines de lucro que promueve el mapeo abierto para la acción humanitaria y el desarrollo. Su Tasking Manager divide un área en cuadrículas para que muchas personas mapeen a la vez sin duplicar esfuerzos.
{{< /alert >}}

El resultado son dos listas: una **reactiva**, con zonas afectadas en las últimas tres semanas, y una de **preparación**, con zonas golpeadas una y otra vez durante la temporada.

## Lo que muestra el corte del 14 de diciembre

- **34 parroquias candidatas**, con **133 710 edificaciones por mapear**.
- **14** tienen un área prioritaria con eventos de los últimos 21 días.
- La mayoría están en **Los Ríos, Guayas y Manabí**, alrededor de Babahoyo y en el litoral.

Cinco parroquias entraron a la lista esta semana:

| Parroquia | Lista | Edificaciones por mapear |
| --- | --- | --- |
| El Salitre (Guayas) | Preparación | 5 889 |
| Atuntaqui (Imbabura) | Reactiva | 5 594 |
| Colimes (Guayas) | Reactiva y preparación | 3 441 |
| Puerto López (Manabí) | Reactiva | 3 323 |
| Chanduy (Santa Elena) | Preparación | 3 032 |

Atuntaqui es un buen recordatorio de que El Niño no es solo un problema de la costa: las lluvias intensas también afectan a la sierra norte.

## Una ficha por parroquia

Cada candidata tiene una ficha de una página con lo que necesita quien organiza una campaña: dónde mapear, por qué ahora, cuántas edificaciones faltan, qué proyectos existen cerca y qué ortofotos del IGM sirven de referencia. Las áreas se pueden descargar en GeoJSON para cargarlas directamente en el Tasking Manager.

Un detalle importante: **el mapa no decide nada**. Es una guía para priorizar. Abrir una campaña es una decisión de la comunidad, que conoce el territorio y sus propias capacidades.

## Cómo sumarse

**[Abrir el mapa de áreas candidatas](https://felipevaldez.com/mapeo-el-nino-ec/)**

- **Si mapeas en OSM:** revisa las áreas prioritarias y empieza por las edificaciones de las zonas con eventos recientes.
- **Si trabajas en un GAD, una universidad o una organización local:** estas fichas pueden servir para organizar un mapatón con estudiantes o voluntarios.
- **Si te interesa el método:** el estudio de caso completo explica las fuentes, los umbrales y las limitaciones: [El Niño 2026: prioridades de mapeo para OSM Ecuador](https://felipevaldez.com/es/projects/elninomap/).

La temporada de lluvias recién empieza. Mapear antes de la emergencia es más barato y más útil que mapear durante ella.
