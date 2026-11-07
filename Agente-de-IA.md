# Agente de IA

El agente es **basado en utilidad** y arma un **plan de 3 días** (una receta por día) con lo que hay en el inventario,
priorizando lo que vence primero, dentro de un presupuesto total. Se modela como un **problema de satisfacción de
restricciones con optimización (COP)**.

Evaluación completa: [`docs/ia/evaluacion-agente.md`](https://github.com/ZhairG/Smartfood/blob/master/docs/ia/evaluacion-agente.md).

## Formulación

| Elemento | Definición |
|---|---|
| Variables | `D1`, `D2`, `D3`: la receta de cada día |
| Dominio | Las recetas del catálogo (70) que cumplen tiempo máximo, "Sin picante", restricciones alimentarias, **Cocina Favorita** y costo ≤ presupuesto |
| Restricciones | Tres recetas distintas; inventario compartido entre los días; compras que suman ≤ presupuesto; máximo 3 ingredientes por comprar al día |
| Objetivo | Maximizar `U = 1,0·rescate − 0,3·(costo / 10.000) − 0,5·desperdicio` |

*Rescate* es lo que el plan usa de los productos que vencen en 3 días o menos, ponderado por urgencia. *Desperdicio* es lo que
se pierde de ellos.

## Cómo busca

| Técnica | Qué hace |
|---|---|
| Consistencia de nodo | Quita antes de buscar las recetas que nunca podrían servir (incluida la cocina) |
| *Backtracking* día por día | Prueba una receta por día, con el inventario y el presupuesto que dejaron los días anteriores |
| *Forward checking* | Abandona una rama si no quedan recetas para los días que faltan |
| Orden por utilidad | Prueba primero la receta que más aporta |
| Ramificación y poda | Una cota optimista descarta las ramas que no pueden superar al mejor plan |

La cota es **admisible**: nunca subestima lo que falta por ganar, así que la poda no descarta el óptimo. Se comprobó contra una
búsqueda exhaustiva (fuerza bruta) en 825 estados, sin violaciones.

## Comparado con otros algoritmos

Se compararon sobre el mismo catálogo y las mismas restricciones: **A\***, **recocido simulado** y un algoritmo **voraz**. El
agente y A\* hallan siempre el óptimo; el voraz es el más rápido pero queda lejos de él, y el recocido es rápido pero no
garantiza el óptimo. El agente se mantiene por su memoria mínima: solo guarda la rama actual.

## Cocina Favorita

La Cocina Favorita del Perfil es una **restricción dura**: si eliges cocinas, solo entran recetas de ellas. Sin cocinas no
filtra nada; con varias, sirve cualquiera; la dieta siempre manda. Si no hay plan, la app sugiere **"Quita tu cocina favorita
en el Perfil"** cuando quitarla sí lo permitiría.

## Resultados

| Método | Planes completos | Aprovechamiento del plan | Desperdicio medio | Costo medio |
|---|---|---|---|---|
| **Agente (CSP)** | 30/30 | **88,9 %** | **0,80** | **COP 18.696** |
| Línea base: vencimiento | 30/30 | 85,0 % | 0,94 | COP 51.305 |
| Línea base: coincidencias | 30/30 | 74,7 % | 1,21 | COP 47.813 |

30 inventarios sintéticos, COP 100.000 y 4 porciones. **Cumple la meta de ≥ 80 %** y supera a las dos líneas base.

## Limitaciones

- **Con una cocina elegida a menudo no hay plan.** Con 6 inventarios sintéticos hubo plan en Italiana 3, Mediterránea 2,
  Asiática 1 y Mexicana 1: cada cocina tiene pocas recetas y el límite de 3 ingredientes por comprar es estricto.
- **Inventarios enormes:** con todos los ingredientes en el inventario y 8 por vencer, el agente tardó unos 8 segundos en un
  portátil (la meta es 2 s). No se midió en el teléfono. Con inventarios normales, el peor plan tardó 537 ms.
- Los inventarios de evaluación son sintéticos; falta una prueba con usuarios reales.
