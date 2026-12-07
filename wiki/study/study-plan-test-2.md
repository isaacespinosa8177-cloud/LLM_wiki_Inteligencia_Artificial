---
title: Study plan — second test (2 days)
type: study
tags: [study, plan, test-2]
sources: [slides-07-introduction-to-machine-learning, slides-06-probabilistic-reasoning, slides-04-optimization, slides-02-problem-solving, slides-genai-01-bayes-generative-discriminative, slides-genai-02-transformer, slides-genai-03-pretraining-alignment, slides-genai-04-inference-prompting]
updated: 2026-12-07
---
# Study plan — second test (Plan de estudio — segunda prueba)

> **Summary (EN):** A two-day plan for the second test (cumulative, focused on the new topics), revised with Isaac. Logic and Prolog are skipped because they were already tested. The plan starts with a short recap of search and bio-inspired algorithms, linked to the new material. Probability and Bayes are not studied on their own: they are applied inside machine learning, the perceptron and generative AI. Every session is its own chat and ends with operational exercises at the level of the first test.

## Decisiones (acordadas con Isaac)

- **Fuera:** slides 05 (lógica, Prolog), porque ya se evaluaron y se relacionan poco con lo nuevo.
- **Recordatorio, no repaso completo:** búsqueda y algoritmos bioinspirados, **siempre con su enlace a lo nuevo**. Por ejemplo, Tree of Thoughts es una búsqueda en haz, y un GA o el descenso de gradiente sirven para entrenar el perceptrón.
- **Probabilidad y Bayes:** no se estudian aparte. Se **aplican** donde aparecen: Naive Bayes, softmax, pérdida y perplejidad, temperatura.
- **Nivel de la práctica:** igual que en la primera prueba ([práctica de la Unidad 4](practice-unit-4-optimization.md), [Unidad 2](practice-unit-2-search.md)). Son problemas operativos cortos con números, resueltos a mano paso a paso: un paso de gradiente, decodificar un cromosoma, una generación de GA, una traza, y "¿qué algoritmo usarías?".
- **Riesgo señalado:** las slides 06 (probabilidad, ecualización de histograma) son materia **nueva**. Si el examen pregunta sus fórmulas directamente, hace falta la sesión S5 express. Se recomienda no saltarla del todo.

## El plan

Una conversación nueva por sesión. En cada una: **(1) repaso conceptual breve → (2) ejercicios operativos tipo primera prueba → (3) corrección**, y los ejercicios buenos se guardan en `wiki/study/`.

### Día 1 (hoy)

| # | Sesión | Repaso conceptual | Práctica operativa (nivel primera prueba) |
|---|---|---|---|
| S1 | **Recordatorio de búsqueda y bioinspirados → enlace con lo nuevo** | Frontera, heurística, A\* (f = g + h), búsqueda en haz; GA (codificar, aptitud, selección, cruce, mutación); descenso de gradiente. Puentes con lo nuevo: entrenar = optimizar una pérdida; GA para los pesos del perceptrón; Tree of Thoughts = búsqueda en haz frente a A\*. | Decodificar el cromosoma de 24 bits del perceptrón con GA y calcular su aptitud (errores); una generación (selección por truncamiento, cruce de un punto, mutación); un paso de gradiente sobre una pérdida; "¿A\* o beam search?" |
| S2 | **Aprendizaje automático y el perceptrón** | Supervisado, no supervisado y por refuerzo (y auto-supervisado); sobreajuste; perceptrón 0/1 y regla ±1 de Luger; por qué no aprende XOR; MLP, backprop y deep learning; CNN y RNN. | Entrenar un perceptrón a mano varias épocas (AND/OR) con las dos reglas; demostrar con desigualdades que XOR es imposible; clasificar escenarios por tipo de ML; agregar la característica x1² + x2² |

### Día 2 (mañana)

| # | Sesión | Repaso conceptual | Práctica operativa |
|---|---|---|---|
| S3 | **IA Generativa I: de Bayes al transformer** | Generativo frente a discriminativo; Bayes aplicado (Naive Bayes); bigrama y autorregresión; tokens y BPE; atención Q/K/V, √d_k y máscara causal | Clasificar y generar con Naive Bayes (conteos y Laplace); tabla de bigramas y probabilidad de una frase; softmax a mano; el ejemplo de atención de 3 tokens |
| S4 | **IA Generativa II: entrenar y usar un LLM** | Preentrenamiento (entropía cruzada, perplejidad, paso de gradiente); SFT, RLHF, DPO; temperatura, top-k y top-p; few-shot, CoT, self-consistency; ToT frente a A\* | Pérdida y perplejidad a partir de logits; softmax con T = 0.5, 1 y 2; recortes top-k y top-p; costo en tokens; "¿qué palanca usarías?" |
| S5 | *(Express, 45 min, recomendado)* **Lo nuevo de las slides 06** | Conjunta, marginal y condicional; ecualización de histograma (g = F_X) | Una tabla conjunta con marginales y condicionales; ecualizar un histograma de 4 niveles |
| S6 | **Simulacro mezclado** (60–90 min) | — | Preguntas tipo primera prueba, respondidas en inglés, con corrección |

**Noche del día 2:** Anki (etiquetas `unit5-probability-ml` y `genai`) y la [errata](errata.md).
**Mañana del examen:** la hoja de [pseudocódigo intuitivo](intuitive-pseudocode.md) (perceptrón, GA, descenso de gradiente, atención, decodificación) y las frases "Say it in the exam".

## Mensajes para iniciar cada conversación

- **S1:** "Sesión S1 del plan de la segunda prueba (wiki/study/study-plan-test-2.md): recordatorio de búsqueda y bioinspirados con su enlace a lo nuevo. Repaso breve y después ejercicios operativos al nivel de la primera prueba."
- **S2:** "Sesión S2 del plan de la segunda prueba: aprendizaje automático y el perceptrón. Repaso y después ejercicios operativos al nivel de la primera prueba."
- **S3:** "Sesión S3 del plan de la segunda prueba: IA Generativa I, de Bayes al transformer (Naive Bayes, bigramas, tokens, atención). Repaso y ejercicios operativos."
- **S4:** "Sesión S4 del plan de la segunda prueba: IA Generativa II (pérdida, perplejidad, temperatura, top-k/top-p, prompting, RLHF). Repaso y ejercicios operativos."
- **S5:** "Sesión S5 express del plan de la segunda prueba: lo nuevo de las slides 06 (tabla conjunta, ecualización de histograma). 45 minutos."
- **S6:** "Sesión S6 del plan de la segunda prueba: simulacro de examen mezclado con corrección."

## Páginas de apoyo

[Gradient Descent](../concepts/gradient-descent.md) · [Genetic Algorithms](../concepts/genetic-algorithms.md) · [A\*](../concepts/a-star-search.md) · [Local Search](../concepts/local-search-hill-climbing.md) · [GA perceptron](../sources/code-class-ga-perceptron.md) · [ML Paradigms](../concepts/machine-learning-paradigms.md) · [Neural Networks](../concepts/neural-networks.md) · [Bayes](../concepts/bayes-theorem.md) · [Generative vs. Discriminative](../concepts/generative-vs-discriminative-models.md) · [Classical Generative Models](../concepts/classical-generative-models.md) · [Transformer](../concepts/transformer-and-attention.md) · [Pretraining](../concepts/llm-pretraining-and-alignment.md) · [Decoding](../concepts/llm-decoding-and-prompting.md) · [Probability](../concepts/probability-basics.md) · [Functions of r.v.](../concepts/functions-of-random-variables.md)
