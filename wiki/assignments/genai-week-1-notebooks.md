---
title: "IA Generativa — Week 1 activity notebooks (s1-lun, s1-mar, s1-mie)"
type: assignment
tags: [assignment, generative-ai, python, mmia-6013]
sources: [code-ia-generativa-notebooks, slides-genai-01-bayes-generative-discriminative, slides-genai-02-transformer, slides-genai-04-inference-prompting]
updated: 2026-12-07
---
# IA Generativa — Week 1 activity notebooks (Notebooks de actividad de la semana 1)

> **Summary (EN):** Three class-activity notebooks from MMIA 6013, week 1, filled in by Isaac: Monday (Naive Bayes used generatively, a GMM, and a bigram model), Tuesday (stable softmax and scaled dot-product attention with a causal mask, in NumPy) and Wednesday (temperature and top-p sampling from scratch). The slides say Monday's closing answer is "collected tomorrow". The AI-use policy of this course is not in the uploaded material, so this page only records what each notebook asks and the concepts it needs. It has no review, no run results and no answers.

## Ficha

| Campo | Valor |
|---|---|
| Curso | MMIA 6013: Generative AI and Agents (Riofrío), semana 1 (14–17 sep 2026) |
| Archivos | [s1_lun_estudiante_isaac.py](../../raw/code/ia-generativa/s1_lun_estudiante_isaac.py) · [s1_mar_estudiante_isaac.py](../../raw/code/ia-generativa/s1_mar_estudiante_isaac.py) · [s1_mie_estudiante_isaac.py](../../raw/code/ia-generativa/s1_mie_estudiante_isaac.py) (exports de Colab) |
| Faltan | El notebook del jueves (`s1-jue`), el taller del sábado (Taller 1) y el laboratorio (`plantilla_lab01.py`), que las slides mencionan pero no se subieron |
| Requisitos | `numpy`, `scikit-learn`, `matplotlib`; sin clave de API. La parte 5 del miércoles es opcional y usa Ollama. |
| ⚠️ Política de IA | **Desconocida.** Ninguna de las fuentes subidas dice si en MMIA 6013 se permiten agentes de IA, y la sesión 01 dice que la respuesta de cierre "se recoge mañana" (p. 21). Por la regla de CLAUDE.md §5, mientras Isaac no confirme la política o que ya está calificado, esta página **no** revisa, no ejecuta y no responde los ejercicios. |

## Enunciado

### Lunes (`s1-lun`): el puente generativo, de Naive Bayes a la autorregresión

Fuente: [sesión 01](../sources/slides-genai-01-bayes-generative-discriminative.md), pp. 20–21.

- **Parte 1 — Naive Bayes como modelo generativo.** Se entrena un clasificador de spam con un corpus de juguete y se usa "al revés". *Ejercicio 1.1:* muestrear `n_palabras` del vocabulario con P(palabra | spam) como pesos para "generar" un email.
- **Parte 2 — GMM.** P(X) = Σₖ πₖ N(X | μₖ, Σₖ); para generar, se elige el componente z y luego se muestrea x. *Ejercicio 2.1:* generar 200 puntos nuevos con `gmm.sample()` y graficarlos junto a los reales en dos colores.
- **Parte 3 — Bigramas, el primer modelo autorregresivo.** P(x_t | x_{t−1}). *Ejercicio 3.1:* construir la tabla `conteos[w1][w2]`. *Ejercicio 3.2:* generar 20 pasos de texto realimentando lo generado.
- **Pregunta de cierre:** ¿qué le falta al bigrama para ser un GPT? (al menos tres cosas).

### Martes (`s1-mar`): atención en NumPy

Fuente: [sesión 02](../sources/slides-genai-02-transformer.md), p. 24.

- *Ejercicio 1.1:* softmax numéricamente estable.
- **Parte 2:** verificar el ejemplo de tres tokens hecho a mano en clase.
- *Ejercicio 3.1:* `attention(Q, K, V, causal=False)` con la máscara causal (`np.triu`, −∞).
- **Parte 4:** mapa de calor de una mini-frase de seis tokens, con una pregunta sobre a qué token atiende uno de ellos.
- *Ejercicio 5.1:* experimento con d = 4, 64 y 256, con y sin dividir por √d, comparando el peso máximo promedio (saturación del softmax).

### Miércoles (`s1-mie`): muestreo, temperatura y top-p desde cero

Fuente: [sesión 04](../sources/slides-genai-04-inference-prompting.md), pp. 4–7.

- *Ejercicio 1.1:* graficar softmax(z/T) para T = 0.1, 1.0 y 2.0 sobre una distribución de juguete de 6 candidatos.
- *Ejercicio 2.1:* `filtrar_top_p(probs, p)`.
- *Ejercicio 3.1:* `muestrear(logits, temperatura, top_p)`, con T ≤ 0 tratado como argmax.
- Aplicarlo al modelo de bigramas del lunes. Parte 5 opcional con un LLM real vía Ollama.

## Qué se implementó · Resultados · Revisión

**Pendiente, a propósito.** Mientras no se conozca la política de IA de MMIA 6013 o Isaac no confirme que estas actividades ya fueron calificadas, el agente que mantiene la wiki no lee las soluciones, no ejecuta el código, no las corrige y no responde las preguntas (CLAUDE.md §5). Cuando Isaac lo confirme, aquí irán la revisión y los resultados, con la fecha y el motivo.

## Conceptos relacionados

Para estudiar la teoría que usan estos ejercicios (con ejemplos propios, no con los de estos notebooks):

- [Classical Generative Models](../concepts/classical-generative-models.md): Naive Bayes, GMM, bigramas
- [Generative vs. Discriminative Models](../concepts/generative-vs-discriminative-models.md)
- [Transformer and Attention](../concepts/transformer-and-attention.md): softmax, atención, máscara causal, √d_k
- [LLM Decoding and Prompting](../concepts/llm-decoding-and-prompting.md): temperatura, top-k, top-p
