# AI_USAGE.md — Lab 3: BM25 y evaluación de búsqueda

## Herramienta utilizada
- **Claude (claude.ai)** — modelo Claude Sonnet

---

## Uso declarado

Se utilizó IA **únicamente para pruebas puntuales** de verificación, no para la implementación central. El detalle por sección es el siguiente:

| Sección | Celda / actividad | Qué proporcionó la IA | Qué cambié o verifiqué yo |
|---------|-------------------|-----------------------|---------------------------|
| A.1 | Fórmula IDF BM25 | Se consultó si la variante `ln(1 + (N-df+0.5)/(df+0.5))` es la correcta para evitar valores negativos | Verifiqué contra Robertson & Spärck Jones (2009) y ajusté nombres de variables para coincidir con Lab 2 |
| A.2 | Función `bm25` | Se usó para confirmar el caso `f=0` en el denominador | Se añadió la guarda `if denominador else 0` de forma independiente |
| B.1 | Selección de qrels | Se verificó coherencia de los juicios de relevancia contra el corpus | Las etiquetas (0–3) y justificaciones fueron elaboradas leyendo manualmente los 14 documentos |
| B.2 | Fórmula NDCG | Se consultó el índice del denominador (`log₂(i+2)` vs `log₂(i+1)`) para el caso base i=0 | Se revisó la definición canónica de Järvelin & Kekäläinen (2002) — la variante `i+2` evita `log₂(1)=0` al iterar desde i=0 |
| B.4 | Criterio de selección en barrido | Se detectó que el `if` usaba MAP como criterio de selección, inconsistente con la justificación textual que usa NDCG@5 | Se corrigió el criterio a `NDCG@5` para consistencia con la decisión argumentada |

---

## Lo que NO se generó con IA

- Toda la lógica de preprocesamiento, TF-IDF y similitud coseno (Lab 2 propio).
- Los qrels: etiquetados manualmente leyendo los 14 documentos del corpus.
- La selección de consultas de prueba y las 3 consultas de comparación en A.3.
- La decisión de producción y su justificación (Sección B.4).
- Este mismo documento.

---

*Hugo Francisco Luis Inclán — UPCh 2026A — Minería de Datos*
