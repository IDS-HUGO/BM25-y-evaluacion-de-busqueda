# Lab 3 — BM25 y evaluación de búsqueda
**MINERÍA DE DATOS · UNIDAD 2 · SEMANA 5 · UPCh 2026A**

Implementación desde cero de BM25 y métricas de IR para compararlo contra TF-IDF.

---

## Estructura del repositorio

```
lab3_bm25.ipynb          ← Notebook principal (ejecutado con salidas)
corpus_procesado.json    ← Corpus del Lab 1 (14 documentos tokenizados)
AI_USAGE.md              ← Declaración de uso de IA
README.md                ← Este archivo
```

---

## Requisitos

Python 3.8+ estándar. **No se requieren librerías externas** para la lógica principal; todo se construye con la biblioteca estándar:

```
json, math, re, unicodedata, collections.Counter
```

> No se usa scikit-learn, rank_bm25, nltk, ni ninguna otra librería de NLP/IR.

---

## Cómo ejecutar

```bash
# 1. Clonar el repositorio
git clone <url-del-repo>
cd lab3-bm25

# 2. Colocar el corpus en la misma carpeta
#    (corpus_procesado.json del Lab 1)

# 3. Abrir el notebook
jupyter notebook lab3_bm25.ipynb

# 4. Kernel → Restart & Run All
```

---

## Contenido del notebook

| Sección | Descripción |
|---------|-------------|
| **0** | Carga del corpus procesado |
| **1** | Motor TF-IDF del Lab 2 (línea base): `tf`, `idf`, `tfidf`, `coseno`, `buscar_tfidf` |
| **A.1** | `idf_bm25` con variante suavizada + función `bm25` por documento |
| **A.2** | Buscador `buscar_bm25(consulta, k, k1, b)` |
| **A.3** | Comparación lado a lado top-5 para 3 consultas |
| **A.4** | Barrido de parámetros (k₁, b) y análisis del efecto |
| **B.1** | Qrels de 5 consultas con relevancia graduada 0–3 y justificación |
| **B.2** | Métricas desde cero: `precision_at_k`, `recall_at_k`, `mrr`, `average_precision`, `ndcg_at_k` |
| **B.3** | Tabla comparativa TF-IDF vs BM25 (P@5, R@5, MRR, MAP, NDCG@5) |
| **B.4** | Decisión de sistema y parámetros para producción, justificada con NDCG@5 |

---

## Decisión de producción

**Sistema elegido:** BM25 con k₁=1.5, b=0.75  
**Métrica de decisión:** NDCG@5 (captura relevancia graduada y posición)

---

*Hugo Francisco Luis Inclán — IDS-HUGO — UPCh 2026A*
