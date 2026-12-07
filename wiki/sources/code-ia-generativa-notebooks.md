---
title: "Code — IA Generativa notebooks (GPT-2 attention and sampling)"
type: source
tags: [code, python, generative-ai, transformer, mmia-6013]
sources: [code-ia-generativa-notebooks, slides-genai-02-transformer, slides-genai-04-inference-prompting]
updated: 2026-12-07
---
# Code — IA Generativa notebooks (Notebooks de IA Generativa: GPT-2 por dentro)

> **Summary (EN):** The folder `raw/code/ia-generativa/` holds five Colab exports from MMIA 6013. Two are the instructor's **ungraded support notebooks**, run locally on GPT-2 small (124 M parameters, no API key): one opens the attention heads and checks softmax(QKᵀ/√d_k)V against the model on an indirect-object sentence; the other moves temperature, top-k and top-p by hand. The other three are Isaac's own week-1 activity notebooks; they are covered on a separate page under the AI-use policy.

## Ficha

| Archivo | Qué es | Dónde se trata |
|---|---|---|
| [atencion_gpt2_mis_pruebas.py](../../raw/code/ia-generativa/atencion_gpt2_mis_pruebas.py) | Apoyo de la semana 1: las cabezas de atención de GPT-2 (738 líneas) | Esta página |
| [muestreo_gpt2_mis_pruebas.py](../../raw/code/ia-generativa/muestreo_gpt2_mis_pruebas.py) | Apoyo de la sesión 04: temperatura, top-k y top-p (361 líneas) | Esta página |
| `s1_lun_estudiante_isaac.py`, `s1_mar_estudiante_isaac.py`, `s1_mie_estudiante_isaac.py` | Notebooks de actividad de Isaac (lunes, martes, miércoles) | [Notebooks de la semana 1](../assignments/genai-week-1-notebooks.md) |

Los dos notebooks de apoyo dicen en sus notas docentes: "**No es una actividad calificada** ni aparece en ningún taller". El sufijo `_mis_pruebas` indica que es la copia de Isaac. No se ejecutaron en esta wiki, porque necesitan `torch`, `transformers` y descargar GPT-2 (~500 MB).

## Resumen

### `atencion_gpt2_mis_pruebas.py`: las cabezas de atención de GPT-2

Su objetivo es **verificar** sobre un modelo real lo que las sesiones 01–02 dibujan a mano. La tarea es el **complemento indirecto** (Wang et al. 2022): en *"When Tom and Anna went to the park, Tom gave a ball to ___"* el modelo debe responder **Anna**, el nombre que aparece una sola vez.

| § | Qué muestra |
|---|---|
| 0 | La arquitectura de GPT-2 (solo decoder), con las cifras leídas del modelo cargado. |
| 1 | De palabra a vector: la matriz de embedding, la geometría que codifica significado y que la posición **se suma** (no se concatena). `texto.split()` no es la tokenización de GPT-2. |
| 2 | La fórmula softmax(QKᵀ/√d_k)·V **reconstruida a mano** y comparada número a número con la del modelo mediante un `assert`. |
| 3 | Qué es exactamente el softmax y tres consecuencias. |
| 4–5 | Una cabeza dibujada sobre la frase; las **12 cabezas de una capa no hacen lo mismo** (unas miran el token anterior, otras el primero, otras la palabra repetida). |
| 6 | Las cabezas que resuelven el complemento indirecto se **descubren midiendo** cuánto peso pone el último token sobre "Anna" en las 144 cabezas (12 capas × 12), y coinciden con las del paper. |
| 7 | En español no funciona: GPT-2 se entrenó casi solo con inglés. |

**Cierre del notebook:** (1) nada se entrenó, todo es inferencia con pesos congelados; (2) **atención no es comprensión**: una cabeza que mira a "Anna" transporta información, no "sabe" quién es Anna; (3) es un modelo de 2019, y es legible justamente porque es pequeño.

### `muestreo_gpt2_mis_pruebas.py`: temperatura, top-k y top-p a mano

Muestra que la decodificación es **una función sobre la distribución** que ocurre después del softmax y no toca ningún peso.

| § | Qué muestra |
|---|---|
| 1 | La distribución de GPT-2 sobre las 50 257 posibilidades del siguiente token. |
| 2 | **T divide los logits, no la distribución**. T = 0 no existe en la fórmula: es una rama aparte que devuelve el argmax. |
| 3 | **Top-k** conserva un número fijo de tokens. |
| 4 | **Top-p** conserva una **masa**, así que el número de tokens cambia con cada palabra. |
| 5 | Los tres a la vez, con deslizadores (`ipywidgets`, necesita un kernel activo). |
| 6 | El texto generado: temperatura no es creatividad. T alta sube la probabilidad de tokens **raros**. |
| 7 | Con T > 0 una salida es **una muestra, no una medición**: cinco corridas con T = 0.9 dan cinco textos; tres con T = 0 son idénticas. |

**Cierre del notebook:** (1) nada cambió el modelo; (2) T = 0 es otra rama, y es la única configuración reproducible; (3) top-k pregunta "¿cuántos candidatos?" y top-p "¿cuánta probabilidad?"; (4) **para medir, T = 0**. Comparar modelos con T > 0 y una sola corrida es una anécdota, no una medición.

## Conceptos que alimenta

- [Transformer and Attention](../concepts/transformer-and-attention.md)
- [LLM Decoding and Prompting](../concepts/llm-decoding-and-prompting.md)
- [LLM Pretraining and Alignment](../concepts/llm-pretraining-and-alignment.md) (inferencia frente a ajuste)

## Notas

- GPT-2 **no** está en la tabla de modelos del semestre del curso. Se usa porque corre local, sin clave, y sus cabezas están documentadas en la literatura.
