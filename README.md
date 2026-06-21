# Lab 3 — BM25 y evaluación de búsqueda
**MINERÍA DE DATOS · UNIDAD 2 · SEMANA 5 · UPCh 2026A**

Implementación desde cero de BM25 y métricas de IR para compararlo contra TF-IDF.

---

## Estructura del repositorio

```
lab3_bm25.ipynb          ← Notebook principal (ejecutado con salidas)
corpus_procesado.json    ← Corpus del Lab 1 (14 documentos tokenizados)
requirements.txt         ← Dependencias del entorno virtual
AI_USAGE.md              ← Declaración de uso de IA
README.md                ← Este archivo
```

---

## Requisitos previos

- Python 3.10 o superior
- `venv` (incluido en Python estándar)

La lógica del lab no requiere librerías de NLP/IR: todo BM25, TF-IDF y las métricas
se implementan con la **biblioteca estándar** (`json`, `math`, `re`, `unicodedata`,
`collections`). El único paquete externo es **Jupyter** para ejecutar el notebook.

---

## Configuración del entorno virtual

### Linux / macOS

```bash
# 1. Clonar el repositorio
git clone <url-del-repo>
cd lab3-bm25

# 2. Crear el entorno virtual
python3 -m venv .venv

# 3. Activar el entorno
source .venv/bin/activate

# 4. Instalar dependencias
pip install -r requirements.txt

# 5. Abrir el notebook
jupyter notebook lab3_bm25.ipynb
```

### Windows (PowerShell)

```powershell
# 1. Clonar el repositorio
git clone <url-del-repo>
cd lab3-bm25

# 2. Crear el entorno virtual
python -m venv .venv

# 3. Activar el entorno
.venv\Scripts\Activate.ps1

# 4. Instalar dependencias
pip install -r requirements.txt

# 5. Abrir el notebook
jupyter notebook lab3_bm25.ipynb
```

> Si PowerShell bloquea la activación, ejecuta primero:
> `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

### Windows (CMD)

```cmd
.venv\Scripts\activate.bat
```

---

## Ejecutar el notebook

Una vez abierto en el navegador:

```
Kernel → Restart & Run All
```

O desde terminal (sin abrir el navegador):

```bash
jupyter nbconvert --to notebook --execute lab3_bm25.ipynb --output lab3_bm25.ipynb
```

---

## Desactivar el entorno virtual

```bash
deactivate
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
| **B.4** | Barrido de hiperparámetros por NDCG@5 y decisión justificada para producción |

---

## Decisión de producción

**Sistema elegido:** BM25 con k₁=1.5, b=0.75
**Métrica de decisión:** NDCG@5 (relevancia graduada + sensibilidad al orden)

---

*Hugo Francisco Luis Inclán — IDS-HUGO — UPCh 2026A*
