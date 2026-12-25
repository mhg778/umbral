<p align="center">
  <img
    src="assets/umbral.png"
    alt="UMBRAL — Simular, Analizar, Aprender, Decidir."
    width="800"
  />

# UMBRAL
¿Que es UMBRAL?

UMBRAL es un simulador de dirección y gestión de proyectos que evalúa la toma de decisiones bajo presión, información incompleta, recursos limitados y restricciones normativas.

Combina un cuestionario psicométrico, doce escenarios sectoriales interactivos y una vista de contraste que cruza lo declarado con lo observado en la simulación para preparar entrevistas estructuradas.

La aplicación se distribuye en un único archivo HTML autocontenido (por debajo de 2 MB), sin instalación, sin dependencias externas y con ejecución 100 % local en el navegador. Está diseñada para formación, demostración y evaluación experimental del instrumento. **No está validada** para tomar decisiones automáticas de contratación, diagnosticar rasgos psicológicos ni clasificar personas.

---

## Inicio rápido

Abre la aplicación en [https://mhg778.github.io/umbral/](https://mhg778.github.io/umbral/) o descarga `index.html` y ábrelo directamente en el navegador . No utilices visores integrados de repositorios ni vistas previas en la nube. Usa datos ficticios para explorar el prototipo.

El portal se organiza en dos carriles:

* **Modo Selección de Personal:** orienta la sesión con código de convocatoria, duración fija de **25 minutos**, retroalimentación silenciosa durante el turno y flujo completo (**Cuestionario psicométrico + BID-1**).
* **Modo Entrenamiento:** permite elegir cualquiera de los 12 escenarios, seleccionar la duración en un desplegable (**20, 25, 40 o 50 minutos**), alternar variante narrativa (A/B) y consultar el historial local en **Progresión y métricas**.

Antes de iniciar el reloj puedes abrir la **Práctica previa** (un paso sin puntuación) y volver atrás para cambiar la estrategia inicial si lo necesitas. Durante la partida, el botón **Volver al portal** permite elegir entre seguir en la simulación (`Esc`), **Salir sin guardar** (descartando la partida) o **Salir y guardar** (conservando el avance local 24 horas).

Para revisar el funcionamiento sin jugar una partida completa, abre **Modo demo** (dos perfiles precargados) o carga entre dos y cinco archivos JSON en **Comparativa de candidatos**.

---

## Catálogo de escenarios

Los doce escenarios comparten estructura operativa —bandeja de comunicaciones con fichas de datos clave, documentación normativa, matriz de recursos, cronograma Gantt interactivo, escena operativa, dos crisis, cuatro retos técnicos y acta de cierre— adaptada a la casuística de cada sector y con dos ramas narrativas (A y B).

| Código | Sector | Enfoque operativo |
| :--- | :--- | :--- |
| **BID-1** | Consultoría y licitaciones | Preparar y defender una oferta tecnológica con límites de autoridad, margen, plazo, mesa de riesgos y respuestas abiertas. |
| **GDP-5** | Dirección de proyectos | Gobernar dependencias, recursos limitados y cambios de alcance en un consorcio con análisis PERT/CPM. |
| **ASTER-7** | Defensa | Coordinar un programa crítico bajo plazos cerrados de embarque, control de calidad y seguridad industrial. |
| **MUTHUR-6** | Sistemas sintéticos | Gobernar la automatización sin ceder la supervisión ni la responsabilidad humana. |
| **LOGISER-3** | Logística | Gestionar la puesta en marcha de una plataforma de cadena de frío, capacidad y flujos WMS/TMS. |
| **QUIRO-7** | Sanidad | Mantener la continuidad asistencial durante una transición clínica multicentro. |
| **ENDER-11** | Ciberseguridad | Contener un incidente de identidad, preservar evidencias y dirigir la recuperación bajo presión. |
| **GRID-10** | Energía | Modernizar una red eléctrica insular sin comprometer reservas operativas ni protecciones. |
| **VAULT-8** | Banca | Ejecutar una escisión bancaria garantizando conciliación, segregación de funciones y resiliencia. |
| **FORGE-2** | Industria | Industrializar una línea de producción sin trasladar defectos ni cuellos de botella. |
| **HYDRO-4** | Infraestructura hídrica | Gestionar maniobras en una red de agua controlando presión, calidad y efectos aguas abajo. |
| **APOLO-9** | Aeronáutica | Congelar y defender una configuración de aeronave con evidencias de integración y ensayo. |

No compares directamente resultados obtenidos bajo modalidades temporales o escenarios distintos.

---

## Cuestionario, contraste y entrevistas

* **Cuestionario psicométrico:** reúne 48 afirmaciones en escala 1–5 y 24 dilemas de elección forzada sobre seis competencias (*estructuración, rigor normativo, adaptación a la incertidumbre, regulación bajo presión, coordinación y límites con cliente*). En el flujo de selección oculta las puntuaciones al participante antes de pasar a la simulación.
* **Contraste de resultados:** cruza las respuestas del cuestionario, los dilemas y la conducta observada en la simulación sin fusionar escalas ni convertir ausencias de oportunidad en ceros. Presenta un resumen ejecutivo, gráficos comparativos, una **Guía de entrevista** con tres preguntas sugeridas y valoración 1–4, y agrupa los indicadores técnicos (semilla, EVM, ritmo de lectura, trazabilidad) en un bloque desplegable.
* **Comparativa de candidatos:** carga de dos a cinco exportaciones JSON en memoria local para revisarlas en paralelo, con **Modo ciego** e impresión A4. No ordena candidatos ni emite recomendaciones automáticas.

---

## Informes, datos locales y privacidad

* **Cierre y exportación:** al finalizar (completo o parcial) puedes consultar el resumen en pantalla, guardar el informe en **TXT**, imprimir o guardar en **PDF (A4)** y, dentro del bloque *Auditoría y datos técnicos (avanzado)*, habilitar la descarga del **JSON técnico** completo.
* **Autoguardado:** la aplicación guarda el estado en `localStorage` del navegador durante 24 horas si el usuario elige *Salir y guardar* o cierra la sesión en curso. Si un guardado está dañado o corresponde a una versión incompatible, UMBRAL evita restaurarlo hasta que se descarte desde el portal.
* **Privacidad y límites de seguridad:** UMBRAL no envía datos a servidores externos. Sin embargo, los archivos exportados contienen decisiones, tiempos y respuestas abiertas que pueden identificar a una persona; revísalos antes de compartirlos. Al ejecutarse como HTML local, las claves y reglas son inspeccionables en el código fuente: el prototipo no garantiza antifraude ni intento único. Los indicadores de ritmo (respuestas rápidas, pegado de texto o cambio de pestaña) son únicamente señales de contexto para la entrevista.

---

## Accesibilidad, compilación y verificación

La interfaz soporta navegación completa por teclado, selector de tamaño de texto (`Aa`), reducción de movimiento, **Modo oscuro** y **Modo claro de escritorio** con paridad geométrica y contraste verificado **WCAG 2.1 AA**.

El entregable final (`dist/UMBRAL_v13.html`, publicado como `index.html`) tiene un peso inferor a 2mb para poder adjuntarse a cualquier email sin problemas, por antiguo que sean los servidores, como artefacto encapsulado monolítico.

# Contribución

Al abrir una incidencia, indica el archivo, el navegador, el escenario, la modalidad, los pasos y el resultado esperado. Adjunta una captura o una exportación sin datos identificables si ayuda a reproducir el fallo. Si propones cambiar una opción, una penalización o una dimensión, explica qué problema resuelve y cómo se comprobará.

# Licencia y autoría

GNU General Public License.
Autor: Manuel Hernández. Para citar el artefacto, indica el nombre del proyecto, la versión documentada y el fichero utilizado.

UMBRAL está diseñado y dirigido por su autor. Concepto, arte, estructura, árbol de decisiones, módulos y contenido son suyos. La implementación de código se ha realizado con asistencia de IA generativa bajo su dirección supervisión y revisión. El autor es responsable del resultado.
