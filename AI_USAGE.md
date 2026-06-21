# AI_USAGE.md — Lab 3: BM25 y evaluación de búsqueda

## Herramienta utilizada
- **Claude (claude.ai)** — modelo Claude Sonnet

---

## Uso declarado

Se utilizó IA **únicamente para pruebas puntuales** de verificación, no para la implementación central. El detalle por sección es el siguiente:

| Sección | Celda / actividad | Qué proporcionó la IA | Qué cambié o verifiqué yo |
|---------|-------------------|-----------------------|---------------------------|
| A.1 | Fórmula IDF BM25 | Se consultó si la variante `ln(1 + (N-df+0.5)/(df+0.5))` es la correcta para evitar valores negativos | Verifiqué derivando la fórmula original de Robertson & Spärck Jones y ajusté el nombre de variables para que coincidan con las del Lab 2 |
| A.2 | Función `bm25` | Se usó para confirmar que el denominador no puede ser 0 cuando tf=0 | Se añadió la guarda `if denominador else 0` de forma independiente |
| B.1 | Selección de qrels | Se preguntó si los juicios de relevancia graduada eran coherentes con los documentos del corpus | Las etiquetas (0-3) y las justificaciones fueron elaboradas leyendo manualmente cada documento |
| B.2 | Fórmula NDCG | Se consultó el índice del denominador (`log2(i+2)` vs `log2(i+1)`) para el caso base i=0 | Se revisó la definición canónica de Järvelin & Kekäläinen (2002) y se ajustó |

---

## Lo que NO se generó con IA

- Toda la lógica de preprocesamiento, TF-IDF y similitud coseno (Lab 2 propio).
- Los qrels: etiquetados manualmente leyendo los 14 documentos del corpus.
- La selección de consultas de prueba.
- La decisión de producción (Sección B.4).
- Este mismo documento.

---

*Hugo Francisco Luis Inclán — UPCh 2026A — Minería de Datos*
