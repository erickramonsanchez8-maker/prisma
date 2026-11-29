# PRISMA Intelligence — notas de evolución del motor

## Alcance de esta entrega

Trabajo realizado sobre `PRISMA_INTELLIGENCE_CAFE_JHOON_DEER_ADAMS.html`, en la rama `experience/cafe-jhoon-deer-adams`. No se modificaron `main`, el Lab original ni la landing page.

La empresa Café Jhoon Deer Adams continúa identificada como una empresa ficticia de demostración. Sus cifras y relaciones no son evidencia de una empresa real.

## Arquitectura aplicada en esta iteración

Se formalizó una capa analítica central dentro del módulo existente:

1. **Data Layer:** series mensuales y variables base existentes.
2. **Validation Layer:** validación de longitud, tipo, finitud y no negatividad de series; validación de caja, deuda y límites de escenarios.
3. **Computation Engine:** `getAnalysisSnapshot()` centraliza los cálculos y conserva una instantánea por combinación de escenario.
4. **Relationship Graph:** 37 nodos y 44 relaciones con clasificación semántica explícita.
5. **Diagnosis / Risk Engine:** los seis factores de riesgo comparten la misma instantánea que los indicadores.
6. **Recommendation Engine:** recomendaciones deterministas activadas por umbrales y ordenadas por prioridad explicable.
7. **Simulation Engine:** cambios de precio, publicidad, energía, demanda, costo de insumos y caja se propagan por el mismo modelo.
8. **Presentation Layer:** el mapa, el panel de detalle, los riesgos y las simulaciones consumen el modelo central.

## Fórmulas principales

- Ventas: ventas base × factor de precio × factor de clientes × factor de demanda.
- Clientes: clientes base × (1 − 0.65 × variación de precio + respuesta publicitaria) × factor de demanda.
- Costo variable: costo variable base × proporción de clientes × variación del costo de insumos × ajuste energético.
- Gastos fijos: gastos fijos base + variación de publicidad.
- Utilidad: ventas − costos variables − gastos fijos + ahorro energético modelado.
- Margen: utilidad operativa / ventas.
- Caja simulada: caja base × (1 + variación de caja).

Los coeficientes de elasticidad, respuesta publicitaria y ahorro energético son supuestos demostrativos, no parámetros estimados con experimentos.

## Taxonomía de relaciones

Cada conexión se clasifica como una de las siguientes:

- Fórmula o identidad determinística.
- Supuesto de escenario.
- Hipótesis.
- Variable proxy.
- Indicador o desglose derivado.
- Asociación operativa.
- Dependencia modelada.

El valor numérico heredado del peso de una arista se presenta como **relevancia modelada**, no como confianza, probabilidad, correlación o evidencia causal. El panel muestra método, evidencia declarada, dirección descrita y limitaciones. El mapa incluye filtro por tipo de relación y navegación clicable de variables entrantes (posibles antecedentes dentro del modelo) y salientes (variables relacionadas aguas abajo).

## Diagnóstico, riesgos y recomendaciones

El índice de riesgo conserva seis factores y ponderaciones que suman 100%: margen 25%, liquidez 22%, deuda 18%, comercial 15%, merma 12% y energía 8%.

Los umbrales (margen 22%, liquidez 3 meses, deuda/ventas 1.5, gasto publicitario/ventas 48%, merma 3% e intensidad energética 18 kWh por cada $1,000 de ventas) son referencias internas ilustrativas. No son normas regulatorias ni están calibradas con una población de empresas.

Las recomendaciones se activan por reglas explícitas. Cada una presenta motivo, variables afectadas, impacto que puede calcularse, costo cualitativo, viabilidad, urgencia, dependencias, efectos secundarios y fundamento. No se promete un ROI que los datos disponibles no permiten calcular.

## Simulaciones

Controles disponibles y límites:

| Variable | Mínimo | Máximo |
|---|---:|---:|
| Cambio de precio | -10% | +15% |
| Cambio de publicidad | -50% | +100% |
| Reducción de energía | 0% | 40% |
| Cambio de demanda | -30% | +30% |
| Cambio de costo de insumos | -20% | +30% |
| Cambio de caja | -50% | +50% |

Los escenarios recalculan indicadores, nodos del mapa, riesgo y recomendaciones. Los seis controles cubren precio, publicidad, energía, demanda, costo de insumos y caja disponible. Son análisis de sensibilidad; no pronósticos garantizados.

## Validaciones ejecutadas en esta iteración

- Los tres bloques JavaScript embebidos pasan compilación sintáctica.
- Las siete series mensuales principales contienen 12 valores numéricos no negativos.
- Se verificaron 37 IDs de nodo sin duplicados.
- Se verificaron 44 relaciones y todos sus extremos corresponden a nodos existentes.
- Las ponderaciones del índice de riesgo suman 1.00.
- Se verificó la presencia de los seis controles de simulación y sus límites.
- Se verificó el filtro semántico de relaciones y la navegación de entradas/salidas desde cada nodo.
- Se verificó la integración de recomendaciones y la fórmula de prioridad (impacto relativo, urgencia, viabilidad y costo cualitativo).
- Se verificó que permanecen las funciones de renderizado del mapa y de la secuencia cinematográfica.

Estas verificaciones son estáticas y estructurales. No equivalen a una prueba de navegador real ni sustituyen pruebas con archivos de clientes reales.

## Limitaciones pendientes

1. No hay datos reales suficientes para estimar correlaciones estadísticas ni identificar causalidad. Las relaciones del grafo deben seguir etiquetadas según su evidencia.
2. Los umbrales y coeficientes de riesgo requieren calibración por industria y validación con especialistas.
3. Algunas variables operativas y comerciales continúan siendo supuestos o proxies del demo; deben convertirse en entradas verificadas o quedar explícitamente marcadas.
4. El mapa aún requiere pruebas de interacción en navegador y pruebas de usabilidad con personas no técnicas.
5. La publicación de GitHub Pages no se considera verificada hasta confirmar qué rama está configurada en Settings > Pages y abrir el archivo publicado.

## Siguientes fases

- **Fase 2 (primera entrega):** taxonomía de relaciones, filtro semántico, navegación entrante/saliente y trazabilidad ampliada de nodos. Pendiente enriquecer el esquema de metadatos de todas las variables.
- **Fase 3 (primera entrega):** recomendaciones por reglas, con prioridad explicable y desglose de impacto, costo, urgencia, viabilidad, dependencias y efectos secundarios. Pendiente calibrar umbrales y contrastar acciones con datos reales.
- **Fase 4 (primera entrega):** seis palancas what-if y propagación al mapa, riesgos y recomendaciones. Pendiente guardar/comparar escenarios y añadir pruebas de sensibilidad sistemáticas.
- **Fase 5:** separar el motor en módulos versionados, añadir pruebas automatizadas y preparar el esquema multiempresa.

## Elementos preservados

No se reescribieron las reglas CSS de animación, partículas, transiciones, el renderizador SVG del mapa ni la función de creación cinematográfica del universo. Los cambios se limitaron a lógica analítica, paneles de información y controles funcionales compatibles con la interfaz existente.
