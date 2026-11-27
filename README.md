# Rigel Chuliá Ortega

**AI Engineer · Gestor de proyectos técnicos**

Ingeniero Técnico de Telecomunicación. Trece años dirigiendo proyectos y analizando procesos: diez en
ingeniería de telecomunicaciones (Arca Ingenieros y Consultoría) y más de tres en Accenture, en inteligencia
artificial aplicada con sistemas en producción: integración de BigQuery con modelos de
lenguaje (Azure OpenAI y Gemini, a través de sus APIs), mantenimiento de un modelo de previsión en Vertex AI
y cuadros de mando sobre los que se tomaban decisiones.

Si un proceso se repite, acabo haciendo una herramienta para él. Casi todo lo que he construido por mi
cuenta es software para procesos con normativa y con alguien que tiene que verificar el resultado.

📍 Zaragoza · Abierto a puestos de **AI Engineer**, **Responsable / AI Delivery Lead** o **Data & AI
Consultant**, en remoto o híbrido.

---

## Proyectos

### 📦 [Trastero AR](https://github.com/RigelChuliaO/trasteroar-privacidad) · publicada en [Google Play](https://play.google.com/store/apps/details?id=com.wezen.trasteroar)
App Android para inventariar cajas de mudanza o trastero y encontrarlas con la cámara. Diseño, desarrollo y
publicación propios.

- **Detector de marcadores propio** en C#, en un hilo aparte: lee etiquetas de 60 mm a 5 m, donde el
  seguimiento de imágenes de ARCore dejaba de reconocerlas a unos 60 cm.
- Funciona sin conexión (SQLite), copias de seguridad que se restauran solas si fallan, y PDF de etiquetas a
  tamaño físico exacto.
- **Modelo de negocio definido por mí:** plan gratuito y dos ampliaciones de pago único con Google Play Billing.
- Sin cuentas, sin anuncios y sin analítica; solo informes de fallos técnicos, que el usuario puede desactivar.

`Unity 6` · `C#` · `AR Foundation` · `ARCore` · `SQLite` · `Unity IAP` · `Firebase Crashlytics`

*El código es privado porque la app está a la venta.*

### 📚 [Asistente de normativa técnica (RAG)](https://github.com/RigelChuliaO/RAG-normainst-zaragoza) · *en desarrollo*
Proyecto de aprendizaje: un RAG (generación aumentada por recuperación) que construyo para entender sus
conceptos de principio a fin: troceado de documentos, embeddings, búsqueda vectorial, generación con citas y
evaluación. Responde preguntas sobre el RITE citando el artículo exacto en que se apoya, todo en local.

Lo hice primero en Python sin frameworks, para ver qué hace cada pieza, y el siguiente paso es rehacerlo con
LangChain y compararlo con las mismas métricas. Está **medido**: 42 preguntas de evaluación, resultados
publicados y un análisis de dónde falla y por qué.

🎬 **Vídeos explicativos** (resúmenes generados con NotebookLM a partir de la documentación del proyecto):
[1 · Anatomía de un RAG](https://youtu.be/34I0Dvcxy8s)

`Python` · `sentence-transformers` · `Chroma` · `Ollama` · `pytest`

### ⏱️ [TiempoPorMates](https://github.com/RigelChuliaO/TiempoPorMates)
*Proyecto fin de ciclo DAM - calificación: 9.*
App Android para que niños y niñas practiquen operaciones matemáticas y ganen tiempo para otras actividades.
Se adapta a cada niño: registra sus errores y prepara los siguientes ejercicios con los números en los que más
falla. Genera problemas de comprensión con la API de Gemini.

`Kotlin` · `Jetpack Compose` · `MVVM` · `SQLite` · `API de Gemini`

### ✨ [Análisis astrométrico del catálogo HYG v4.2](https://github.com/RigelChuliaO/hyg-star-catalog-analysis)
*Proyecto de máster (VIU) - calificación: sobresaliente.*
Deriva temperatura, color, radio y distancia de más de cien mil estrellas a partir de relaciones físicas y
las **valida contra casos de control** (el Sol sale con menos de un 0,3 % de error), con una sección de
limitaciones que dice dónde deja de ser fiable el método.

`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn`

### Otros
- **Trabajo Fin de Máster: detección de ataques de presentación facial** (*live* vs *spoof*, CelebA-Spoof).
  CNN diseñada en PyTorch y rediseñada contra el sobreajuste. Calificación: 8,5.
- **Aprendizaje por refuerzo profundo (Atari)** — DQN, Double DQN y Dueling DQN sobre Space Invaders.
  Proyecto de máster en equipo.
- **Cálculo de cargas térmicas** (2025) — app en Kotlin que aplica el procedimiento del RITE para dimensionar
  la calefacción de una vivienda.
- **Milla Aérea** — registro y certificación de horas de vuelo: app Android, API REST propia en PHP y MySQL,
  con geovallado como control antifraude. Estuvo en uso en una escuela de vuelo hasta su cierre, hacia 2021.
- **Herramientas de cálculo en ingeniería** — estabilidad de torres de telecomunicaciones y dimensionado de
  acometidas de baja tensión, en Excel, VBA y Python, utilizadas en proyectos entregados a cliente.

---

## Tecnologías

Las separo por dónde las he usado, porque no es lo mismo:

| | |
|---|---|
| **En entorno profesional** | Python · SQL · BigQuery · Vertex AI · APIs de Azure OpenAI y Gemini · APIs REST · ETL/ELT · Looker Studio · Power BI · Power Platform · Git |
| **En proyectos y formación** | PyTorch · Pandas · NumPy · scikit-learn · Gradio · sentence-transformers · Chroma · Ollama · Kotlin · Jetpack Compose · Unity · C# · AR Foundation · SQLite |
| **Herramientas de IA** | Claude (asistente de programación) · Google Stitch (diseño visual) · integración de servidores MCP con Blender y AutoCAD |

---

## Formación

- **Máster Universitario en Inteligencia Artificial** — Universidad Internacional de Valencia (VIU), 2025–2026 · TFM: 8,5
- **Técnico Superior en Desarrollo de Aplicaciones Multiplataforma (DAM)** — ILERNA, 2026 · nota final 8,8
- **Ingeniero Técnico de Telecomunicación**, especialidad Sistemas Electrónicos — Universidad de Zaragoza, 2008
- **Técnico Superior en Prevención de Riesgos Laborales** — IMF, 2009

---

## Contacto

📫 [rigelchulia@gmail.com](mailto:rigelchulia@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/rigel-chulia-ortega/)

<details>
<summary><b>In English</b></summary>

Technical telecommunications engineer based in Zaragoza, Spain. Thirteen years leading projects and analysing
processes: ten in telecom engineering and over three at Accenture, on applied AI with systems in
production — BigQuery integrated with language models (Azure OpenAI and Gemini, through their APIs), upkeep of
a forecasting model on Vertex AI, and the dashboards behind operational decisions.

On my own I build tools for processes that come with regulations and someone who has to verify the result:
**Trastero AR**, an Android AR app published on Google Play with a custom marker detector; a local assistant
that answers questions on Spanish building regulations citing the exact article, with published evaluation
metrics; and earlier, a flight-hours certification app with its own REST API.

MSc in Artificial Intelligence (VIU, 2026). Open to **AI Engineer**, **AI Delivery Lead** and **Data & AI
Consultant** roles, remote or hybrid.

</details>
