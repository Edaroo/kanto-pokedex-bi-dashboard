# Dashboard Pokémon Gen 1 — ETL & Business Intelligence (Power BI)

Proyecto de extracción de datos, modelado relacional y visualización interactiva sobre los **151 Pokémon de la Primera Generación (Región de Kanto, IDs 1 a 151)** utilizando **PokéAPI v2**, **Python**, **Power Query** y **Power BI Desktop**.

## Estructura del repositorio

* `extraccion_pokemon.ipynb`: Notebook en Python (18 celdas) que consulta PokéAPI v2, limpia y normaliza los datos, genera el archivo Excel estructurado y enriquece las fichas con íconos de tipos, habilidades, movimientos de Gen 1 y relaciones de combate.
* `Datos_Pokemon_Gen1.xlsx`: Libro Excel normalizado con **5 hojas** (`Dim_Pokemon`, `Bridge_Pokemon_Tipos`, `Dim_Tipos`, `Ficha_Pokedex` y `Relaciones_Combate_Pokemon`).
* `Dashboard_Pokemon_Gen1.pbix`: Reporte interactivo de Power BI Desktop con modelo en estrella, medidas DAX en tabla dedicada, parámetro de campo, páginas navegables, marcadores y página de *tooltip* personalizada.
* `README.md`: Documentación general del proyecto.

## Fase 1 — Extracción, Transformación y Carga (ETL)

El proceso se ejecuta desde `extraccion_pokemon.ipynb` con `requests`, `pandas` y `openpyxl`:

* **Alcance estricto:** Consulta los IDs del `1` al `151` para garantizar los 151 Pokémon clásicos de Kanto sin duplicados ni formas alternativas fuera de rango.
* **Estandarización y formato:** Convierte altura de decímetros a metros (`height / 10`) y peso de hectogramos a kilogramos (`weight / 10`), formatea nombres y habilidades en formato Título y extrae `official-artwork` (con respaldo a `front_default`).
* **Relaciones de tipos y combate:** Resuelve Pokémon de uno o dos tipos mediante tabla puente (`Orden_Tipo` 1 y 2), obtiene íconos de tipos desde la API y consolida habilidades, ataques especiales, movimientos de Gen 1 (`red-blue` / `yellow`) y relaciones `Vence_A` / `Lo_Vencen`.
* **Controles de calidad:** Validación de 151 IDs únicos, cero valores nulos en `Dim_Pokemon` y cálculo de `Total_Stats` como suma de las 6 estadísticas base.

## Fase 2 — Modelado de Datos y Visualización en Power BI

* **Modelo y DAX:** Esquema en estrella con relaciones de cardinalidad muchos a uno y filtro único, apoyado en `CROSSFILTER` explícito en las medidas cuando se cruzan tipos duales. Incluye una tabla dedicada `_Medidas` (38 medidas DAX), parámetro de campo `Métrica Seleccionada`, tabla auxiliar `Dim_Stat` y tabla desconectada `Dim_Pokemon_Rival` para simular enfrentamientos.
* **Medidas clave:** Totales y promedios de estadísticas base (`HP`, `Ataque`, `Defensa`, `Ataque_Especial`, `Defensa_Especial`, `Velocidad`, `Total_Stats`), `IMC Promedio`, rankings dinámicos con `RANKX`, `% Participación Pokédex` con `CALCULATE` y `REMOVEFILTERS`, y motor de puntaje/estado para el simulador de batalla.
* **Páginas e interactividad:**
  * **Vista General:** 5 KPIs principales, filtros (tipo, rol del tipo, buscador por nombre, rango de `Total_Stats` y parámetro de métrica), barras horizontales por tipo con título dinámico, dispersión Ataque vs. Velocidad y tabla de ranking.
  * **Pokédex:** Explorador individual con imagen oficial, datos físicos, estadísticas base, habilidades, movimientos y ventajas/desventajas de tipo.
  * **Batalla:** Simulador cara a cara entre `Dim_Pokemon` y `Dim_Pokemon_Rival` con puntajes, indicador de ganador/perdedor con formato condicional, imagen del ganador y comparativa de las 6 estadísticas.
  * **Tooltip:** Página emergente personalizada con imagen, datos básicos y desglose de estadísticas al pasar el cursor.
  * **UX y ajustes finales:** Navegación mediante botones con acciones y marcadores asignados (incluyendo limpiar filtros), escala de imágenes ajustada sin deformaciones y formato condicional en los estados de batalla.

## Requisitos y ejecución

* **Python:** Instalar `requests`, `pandas` y `openpyxl` (`pip install requests pandas openpyxl`) para ejecutar `extraccion_pokemon.ipynb` si deseas regenerar `Datos_Pokemon_Gen1.xlsx`.
* **Power BI Desktop:** Abrir `Dashboard_Pokemon_Gen1.pbix` (se recomienda mantener `Datos_Pokemon_Gen1.xlsx` junto al archivo `.pbix` y contar con conexión a internet para cargar las imágenes desde URL).
