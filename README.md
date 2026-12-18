# Federico Ramos

**Analista de datos · Automatización con Python e IA**

Montevideo, Uruguay · Abierto a oportunidades de análisis de datos y automatización, remotas o en Uruguay.

[LinkedIn](https://www.linkedin.com/in/federico-ramos-904024281) · [Email](mailto:federicoramos6767@gmail.com)

Transformo datos y tareas repetitivas en herramientas para decidir: análisis de fuentes públicas, calculadoras y procesos que recolectan, filtran y publican información. Trabajo con Python y APIs de modelos de lenguaje; separo las reglas del código de las sugerencias del modelo y documento qué se puede concluir y qué no.

## Proyectos seleccionados

### 1. [Cotizar con margen — compras públicas de Uruguay](https://github.com/federicoramos67/cotizar-con-margen-uruguay)

**¿Conviene preparar una oferta si el precio de mercado no sostiene tu margen?**

Construí un análisis de adjudicaciones de ARCE y una calculadora Excel para contrastar precios históricos con el costo y el margen que ingresa el proveedor.

- **Datos y método:** verificación de productos comparables, limpieza y evaluación temporal usando únicamente adjudicaciones publicadas antes del cierre de cada llamado.
- **Resultado:** en 16 procesos de prueba, el error medio absoluto pasó de **UYU 21,92 a UYU 16,71 por resma** al incorporar volumen y recencia. Es evidencia de esa muestra, no una garantía de rentabilidad ni una probabilidad de ganar.
- **Entrega:** resultados por proceso, metodología, pruebas y un Excel que se puede usar sin correr Python.

`Python` · `Pandas` · `Validación temporal` · `Excel`

[Ver metodología y resultados](https://github.com/federicoramos67/cotizar-con-margen-uruguay#readme) · [Descargar calculadora](https://github.com/federicoramos67/cotizar-con-margen-uruguay/raw/refs/heads/main/Cotizar-con-margen-ARCE.xlsx)

### 2. [Radar Mutuo — automatización editorial con IA](https://github.com/federicoramos67/Radar-Mutuo)

**¿Qué novedades de IA merecen atención y con qué respaldo?**

Construí un proceso que recoge feeds, agrupa historias, aplica reglas de clasificación y genera un brief con fuentes, puntajes y advertencias. El modelo ayuda con la redacción; las piezas para redes quedan sujetas a revisión humana.

- **Implementación:** pipeline en Python, manejo de fuentes caídas y modo de respaldo cuando el modelo no responde.
- **Evidencia:** brief publicado, archivo de ediciones, salidas JSON y ejecuciones de GitHub Actions. La suite incluye **32 pruebas sin red**, con fuentes y modelo simulados.
- **Límite:** las reglas de corroboración y los controles de redacción no sustituyen una revisión periodística ni garantizan exactitud.

`Python` · `APIs de LLM` · `GitHub Actions` · `GitHub Pages`

[Ver última edición publicada](https://federicoramos67.github.io/Radar-Mutuo/) · [Inspeccionar ejecuciones](https://github.com/federicoramos67/Radar-Mutuo/actions)

### 3. [ContextForge — herramienta para preparar contexto de una IA](https://github.com/federicoramos67/Contextforge)

**¿Qué archivos, ejemplos y restricciones conviene incluir antes de hacer una consulta?**

Desarrollé una aplicación web que recomienda contexto a partir de un prompt. Funciona con reglas locales en el navegador y ofrece un modo IA opcional, con sus propios requisitos de proveedor.

- **Implementación:** React y Vite, interfaz en español e inglés y separación entre lógica y presentación.
- **Calidad:** pruebas de lógica y workflow de integración continua para revisión automática de código y build.
- **Alcance:** demuestra desarrollo de una herramienta; no se presenta como una mejora medida de la calidad de todos los modelos.

`React` · `JavaScript` · `Vite` · `Pruebas automatizadas`

[Probar modo local en el navegador](https://federicoramos67.github.io/Contextforge/) · [Ver código y requisitos](https://github.com/federicoramos67/Contextforge#readme)

## Cómo trabajo

- **Resultados inspeccionables:** incluyo datos de entrada o su procedencia, método, salidas y limitaciones.
- **Pruebas distintas de una corrida real:** identifico cuándo uso datos simulados y cuándo hay ejecución contra fuentes o proveedores.
- **Reglas explícitas para automatizar:** documento validaciones, descartes y qué sucede si una dependencia falla.
- **Herramientas libres primero:** priorizo software abierto y explico los requisitos, cuotas y costos de los servicios externos.

## Herramientas

- **Aplicadas en estos proyectos:** Python, Pandas, NumPy, Matplotlib, Excel, APIs de LLM, GitHub Actions, Git, React y Vite.
- **Formación y otras herramientas:** SQL (PostgreSQL/MySQL), Power BI, n8n, Bash y Linux.

## Formación

- **UTEC** — Linux, Shell, Git y fundamentos de ingeniería *(en curso)*.
- **Analista de Datos Jr.** — Fundación Telefónica Movistar · UCU · INEFOP · 300 h · 2024–2025.
- **Power BI: Dashboards y Reportes** — Educantel / ANTEL · 25 h · 2025.

¿Buscás a alguien que conecte análisis de datos con automatización? [Conversemos](mailto:federicoramos6767@gmail.com).
