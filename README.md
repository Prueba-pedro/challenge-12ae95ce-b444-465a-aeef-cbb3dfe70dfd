# Optimización de rendimiento web con Core Web Vitals

El equipo de desarrollo frontend de una fintech está trabajando en mejorar el rendimiento de la aplicación web para garantizar una experiencia de usuario óptima. Necesitan aplicar conceptos de Core Web Vitals para tomar decisiones de código que potencien las soluciones en el contexto de negocio. Los actores involucrados son el equipo de desarrollo, los usuarios finales y el sistema de monitoreo de rendimiento. Las propiedades operativas incluyen la latencia de carga de la página (LCP), la interactividad (FID) y la estabilidad visual (CLS). Los umbrales numéricos del dominio son: LCP < 2.5s, FID < 100ms, CLS < 0.1. La razón de negocio es mejorar la satisfacción del usuario y aumentar la retención.

## Informacion General

| Campo | Valor |
|-------|-------|
| **Tema** | Core Web Vitals |
| **Nivel** | trainee-l3 |
| **Tipo** | practical |
| **Tiempo estimado** | 8 horas |

## Fases del Reto

### Fase 0: Configuración del Proyecto

**Objetivo:** Obtener el proyecto base funcional enviando el Código Base a un asistente de IA, que lo analizará, corregirá errores y generará un ZIP listo para usar.

**Tiempo estimado:** 15-30 minutos

**Instrucciones:**

- Asegúrate de tener instalado para ejecutar el proyecto: Node.js 18+, npm, VS Code o similar.
- Copia todo el contenido del campo **Código Base** de este reto — incluyendo el texto de instrucciones que aparece al inicio.
- Abre un asistente de IA (Claude en claude.ai, ChatGPT o Gemini — se recomienda Claude), pega el contenido copiado en el chat y envíalo.
- El asistente analizará los archivos, corregirá errores y generará un archivo ZIP descargable. Descárgalo y extráelo en la carpeta donde quieras trabajar.
- Ejecuta `npm install && npm run build` (o `npm start`). Si no hay errores, estás listo.

**Entregable:** El proyecto compila/arranca sin errores.

<details>
<summary>Pistas de conocimiento</summary>

- Copia el Código Base completo incluyendo el texto de instrucciones al inicio — esas instrucciones le indican al asistente exactamente qué hacer con los archivos.
- Si el asistente no genera el ZIP automáticamente al terminar el análisis, escríbele: "genera el ZIP ahora".
- Si el proyecto tiene errores al arrancar, comparte el mensaje de error con el mismo asistente para que lo corrija.

</details>

### Fase 1: Análisis de métricas de rendimiento

**Objetivo:** Identificar las áreas de mejora en las métricas de Core Web Vitals

**Tiempo estimado:** 2 horas

**Instrucciones:**

- Analiza las métricas de rendimiento de la aplicación utilizando herramientas de monitoreo.
- Identifica las páginas o componentes que no cumplen con los umbrales de LCP, FID y CLS.

**Entregable:** Informe de análisis de métricas de rendimiento con áreas de mejora identificadas.

<details>
<summary>Pistas de conocimiento</summary>

- Herramientas de monitoreo de rendimiento web.
- Conceptos de LCP, FID y CLS.

</details>

### Fase 2: Implementación de mejoras de rendimiento

**Objetivo:** Aplicar decisiones de código para mejorar las métricas de Core Web Vitals

**Tiempo estimado:** 4 horas

**Instrucciones:**

- Implementa cambios en el código para optimizar el rendimiento de las áreas identificadas en la fase anterior.
- Asegúrate de que las mejoras cumplan con los umbrales de LCP, FID y CLS.

**Entregable:** Código optimizado con mejoras de rendimiento que cumplen con los umbrales de Core Web Vitals.

<details>
<summary>Pistas de conocimiento</summary>

- Técnicas de optimización de rendimiento web.
- Mejoras específicas para LCP, FID y CLS.

</details>

### Fase 3: Validación de mejoras de rendimiento

**Objetivo:** Verificar que las mejoras de rendimiento cumplen con los umbrales de Core Web Vitals

**Tiempo estimado:** 2 horas

**Instrucciones:**

- Realiza pruebas de rendimiento para validar que las mejoras implementadas cumplen con los umbrales de LCP, FID y CLS.
- Documenta los resultados y compara con los valores antes de las mejoras.

**Entregable:** Reporte de validación de mejoras de rendimiento con resultados de pruebas y comparación con valores anteriores.

<details>
<summary>Pistas de conocimiento</summary>

- Técnicas de pruebas de rendimiento web.
- Comparación de resultados antes y después de las mejoras.

</details>

## Dimensiones Evaluadas

- **queEs**: ¿Qué son las métricas de Core Web Vitals y por qué son importantes para el rendimiento web?
- **paraQueSirve**: ¿Cómo se utilizan las métricas de Core Web Vitals para tomar decisiones de código que mejoren el rendimiento web?
- **comoSeUsa**: ¿Qué técnicas y herramientas se pueden aplicar para mejorar las métricas de Core Web Vitals en una aplicación web?
- **erroresComunes**: ¿Cuáles son los errores comunes al intentar mejorar las métricas de Core Web Vitals y cómo se pueden evitar?
- **queDecisionesImplica**: ¿Qué decisiones de diseño y código implica la optimización de las métricas de Core Web Vitals en una aplicación web?

## Criterios de Evaluacion

- Identificar áreas de mejora en las métricas de Core Web Vitals.
- Implementar cambios en el código para optimizar el rendimiento.
- Validar que las mejoras cumplen con los umbrales de Core Web Vitals.

---

*Reto generado automaticamente por Challenge Generator - Pragma*
