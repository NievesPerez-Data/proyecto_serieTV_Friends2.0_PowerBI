
# The One with the Data: Análisis de las bodas que marcaron una era ☕️📊

Este proyecto nace como un trabajo de estudio para **[Adalab](https://adalab.es/)**. 
Hemos transformado el universo de la serie *Friends* en un modelo de datos analítico, aplicando un filtro estratégico: analizar exclusivamente las temporadas que contienen bodas.

¿Por qué? Porque las bodas en *Friends* son los hitos de máxima presión; el momento donde la estabilidad (el compromiso) y el caos chocan frontalmente y los personajes muestran su verdadera cara bajo el estrés.

## 👥 Colaboración

Proyecto desarrollado de forma colaborativa por:

* **[Nieves Pérez]** - [[Link a tu GitHub](https://github.com/NievesPerez-Data)]
* **[Claudia Cervantes]** - [[Link a su GitHub](https://github.com/cloud9international)]

---

## 🏗️ Estructura del Dashboard

### 1. The One with the Data (Contexto y Macro-tendencias)

Introducción al marco general de la serie. Permite introducirnos en el contexto de las bodas mediante filtros de **Impacto por Temporadas** y la **Evolución de visualizaciones (M)**, estableciendo cómo el interés del público crece en estos puntos de inflexión.

### 2. The One with the Wedding Effect (El "Efecto Altar")

Análisis profundo del comportamiento y el rendimiento durante el compromiso:

* **El Rating de Ross:** Ross representa el motor del drama matrimonial. Observamos cómo el "Efecto Altar" mantiene un éxito constante (puntos entre 7 y 10), concentrando promedios de **9** en los capítulos cercanos al evento.
* **Análisis de Reacción:** Medimos la volatilidad masculina frente a la estabilidad femenina. Ross y Chandler generan picos de inestabilidad verbal por pánico o miedo, mientras Rachel procesa el impacto mediante decisiones internas y una línea de datos más estable.
* **El Círculo de Lealtad:** Matriz interactiva que escanea roles (*Padrinos, Damas de Honor, etc.*) para medir quién es el amigo más fiel, demostrando quién dio un paso al frente por el grupo.

### 3. The One with the Interruptions (El Lenguaje del Caos)

Las bodas en *Friends* nunca salen bien a la primera. En esta sección filtramos los diálogos buscando signos de puntuación de interrupción (`--` o `...`) y palabras clave de pánico para entender cómo el caos se traduce en el guion.

## 🎙️ Densidad de Guion: ¿Se habla más en las bodas?

Nuestra hipótesis era que las bodas serían caóticas, pero los datos revelan una **eficiencia narrativa** sorprendente:

* **Episodio Común:** ~3,974 palabras.
* **Episodio de Boda:** ~3,872 palabras.

**Conclusión:** En las bodas, el guion cede espacio a la imagen. Los besos y las miradas cargan con la emoción. Bajo la presión del reloj televisivo de los 90, la serie lograba mayor impacto hablando menos y mostrando más.


### 4. The One with the Themes (Mapa Gastronómico, Alcohol y Estilo)

* **Alcoholismo Social:** Rastreo de términos como *"Champagne"* o *"Drunk"* para identificar quién bebe más bajo estrés nupcial.
* **Mapa Gastronómico:** Análisis de términos desde *"Cake"* hasta el clásico *"Chicken or Fish"*.
* **Vestuario y Obsesión:** Medimos la importancia de la apariencia mediante términos como *"Dress"*, *"Tux"* o *"Shoes"*.

### 5. The One with the Wedding Destination (Geolocalización del Éxito)

Las bodas de *Friends* no se quedan solo en el Central Perk.

* **Zoom de Precisión:** Filtros que nos trasladan directamente desde las calles de Nueva York hasta Londres o las luces de Las Vegas.
* **KPIs Dinámicos (Big Numbers):** Al interactuar con el mapa, dos indicadores principales se actualizan al instante con el **Recuento de lugares** y la **Temporada exacta**.

---

## 🛠️ Arquitectura Técnica en Power BI

Para construir este tablero de precisión, hemos utilizado las herramientas más potentes del ecosistema BI:

* **Modelado de Datos:** Estructuración de tablas de hechos y dimensiones para garantizar un rendimiento óptimo.
* **DAX Avanzado:** Creación de medidas inteligentes para calcular promedios de rating, densidad de palabras y KPIs dinámicos que alimentan los indicadores principales.
* **Power Query (M Language):** Limpieza profunda de los scripts originales para realizar la minería de texto (detección de palabras clave y signos de puntuación).
* **Interactividad:** Implementación de filtros cruzados, tooltips personalizados y navegación por marcadores para una experiencia de usuario fluida.

---

## 🏁 Conclusión Final

Hemos transformado el caos de las bodas de *Friends* en un tablero de precisión. Porque aunque los personajes no siempre supieran a dónde iban, nuestro Power BI siempre supo encontrarlos. Cerramos este análisis con el recuento exacto de una historia que, boda tras boda, marcó a una generación.
