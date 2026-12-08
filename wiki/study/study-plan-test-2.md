---
title: Study plan — second test (2 days)
type: study
tags: [study, plan, test-2]
sources: [slides-07-introduction-to-machine-learning, slides-06-probabilistic-reasoning, slides-04-optimization, slides-02-problem-solving, slides-genai-01-bayes-generative-discriminative, slides-genai-02-transformer, slides-genai-03-pretraining-alignment, slides-genai-04-inference-prompting]
updated: 2026-12-08
---
# Study plan — second test (Plan de estudio — segunda prueba)

> **Summary (EN):** A two-day plan for the second test (cumulative, focused on the new topics), revised with Isaac. The instructor announced a hand-solved non-linear perceptron problem, so the plan centers on gradient descent (computing gradients with the chain rule), the non-linear perceptron and the probability that can appear. It then moves to a GA for the perceptron and composite exercises. Logic and Prolog are skipped. Every session is its own chat and ends with operational exercises at the level of the first test.

## Decisiones (acordadas con Isaac)

- **Dato del profesor:** el examen tendrá, **a mano** y con el formato de la primera prueba, un **perceptrón no lineal**. Por eso el centro del plan es el **descenso de gradiente** (calcular gradientes con la regla de la cadena) aplicado a neuronas con activación no lineal.
- **"Perceptrón no lineal" puede significar tres cosas**, y las tres se practican:
  1. una neurona con activación **sigmoide** (o tanh) entrenada con descenso de gradiente;
  2. una red de **varias capas** (por ejemplo, 2-2-1 para XOR): pasada hacia adelante + backpropagation;
  3. un perceptrón con **características no lineales** (x1² + x2², como en el código de clase con GA).
- **Primero lo nuevo**, después el GA y al final **ejercicios compuestos** (que combinan dos temas).
- **Fuera:** lógica y Prolog (ya evaluados). La búsqueda solo aparece si sobra tiempo.
- **Nivel:** igual que en la primera prueba ([práctica de la Unidad 4](practice-unit-4-optimization.md)): problemas cortos con números, resueltos a mano paso a paso.

## El plan

Una conversación nueva por sesión: **(1) repaso conceptual breve → (2) ejercicios a mano → (3) corrección**. Los ejercicios se guardan en `wiki/study/`.

### Día 1 (hoy): lo nuevo

| # | Sesión | Repaso conceptual | Práctica a mano |
|---|---|---|---|
| S1 | **Descenso de gradiente y cómo calcular un gradiente** | Derivadas parciales, regla de la cadena, w ← w − η·∂L/∂w; pérdida cuadrática (MSE) y entropía cruzada; derivada de la sigmoide σ′ = σ(1 − σ) | Un paso de gradiente sobre la función del curso; el gradiente de una neurona sigmoide para un ejemplo; actualizar w y b |
| S2 | **Perceptrón no lineal a mano** | Perceptrón clásico frente a neurona sigmoide; por qué XOR necesita una capa oculta o una característica nueva; backpropagation | Pasada hacia adelante + backprop de un paso en una red 2-2-1; entrenar una neurona sigmoide 2 épocas; XOR con x1·x2 o x1² + x2²; regla ±1 de Luger para comparar |
| S3 | **Probabilidad que puede entrar** | Conjunta, marginal y condicional; Bayes; valor esperado; ecualización de histograma (slides 06); la sigmoide y el softmax como probabilidades | Tabla conjunta; un problema de Bayes; E[X] y Var; ecualizar un histograma pequeño; entropía cruzada de una predicción |

### Día 2 (mañana): GA, ejercicios compuestos y simulacro

| # | Sesión | Repaso conceptual | Práctica a mano |
|---|---|---|---|
| S4 | **GA para el perceptrón y ejercicios compuestos** | GA: codificar, aptitud, selección, cruce, mutación; GA frente a descenso de gradiente (cuándo cada uno) | Decodificar el cromosoma de 24 bits del perceptrón y contar sus errores; una generación; **compuestos**: GA + perceptrón no lineal, gradiente + probabilidad (sigmoide con entropía cruzada) |
| S5 | *(Si hay tiempo)* **IA Generativa express** | Tokens, softmax con temperatura, atención | Softmax con T; el ejemplo de atención de 3 tokens |
| S6 | **Simulacro mezclado** (60–90 min) | — | Perceptrón no lineal + gradiente + probabilidad + GA, respondido en inglés y corregido |

**Noche del día 2:** Anki (`unit5-probability-ml`) y la [errata](errata.md) (perceptrón: convenciones 0/1 y ±1).
**Mañana del examen:** la hoja de [pseudocódigo intuitivo](intuitive-pseudocode.md) (perceptrón, descenso de gradiente, GA, Bayes) y las frases "Say it in the exam".

## Mensajes para iniciar cada conversación

- **S1:** "Sesión S1 del plan de la segunda prueba (wiki/study/study-plan-test-2.md): descenso de gradiente y cómo calcular gradientes (regla de la cadena, neurona sigmoide). Repaso breve y después ejercicios a mano al nivel de la primera prueba."
- **S2:** "Sesión S2 del plan de la segunda prueba: perceptrón no lineal a mano (neurona sigmoide, red 2-2-1 con backprop, XOR con características). Repaso y ejercicios a mano."
- **S3:** "Sesión S3 del plan de la segunda prueba: la probabilidad que puede entrar (tabla conjunta, Bayes, E[X], ecualización de histograma, entropía cruzada). Repaso y ejercicios a mano."
- **S4:** "Sesión S4 del plan de la segunda prueba: GA para el perceptrón y ejercicios compuestos (GA + perceptrón no lineal, gradiente + probabilidad)."
- **S5:** "Sesión S5 del plan de la segunda prueba: IA Generativa express (tokens, softmax con temperatura, atención)."
- **S6:** "Sesión S6 del plan de la segunda prueba: simulacro de examen mezclado con corrección."

## Páginas de apoyo

[Gradient Descent](../concepts/gradient-descent.md) · [Neural Networks](../concepts/neural-networks.md) · [GA perceptron](../sources/code-class-ga-perceptron.md) · [Genetic Algorithms](../concepts/genetic-algorithms.md) · [Probability](../concepts/probability-basics.md) · [Bayes](../concepts/bayes-theorem.md) · [Functions of r.v.](../concepts/functions-of-random-variables.md) · [ML Paradigms](../concepts/machine-learning-paradigms.md) · [Pretraining (entropía cruzada)](../concepts/llm-pretraining-and-alignment.md) · [Transformer](../concepts/transformer-and-attention.md) · [Decoding](../concepts/llm-decoding-and-prompting.md)

> Nota: **S1 hecha (2026-12-07)** → [Practice — computing gradients](practice-unit-5-gradients.md): neurona sigmoide, cadena en una red 1-1-1 y característica x1² + x2², resueltos. 
> **S2 hecha (2026-12-07)** → [Practice — non-linear perceptron](practice-unit-5-nonlinear-perceptron.md): perceptrón clásico frente a sigmoide, pasada hacia adelante + backprop de la red 2-2-1, XOR con x1·x2 y con capa oculta (OR y no AND), 2 épocas de una neurona sigmoide y la regla ±1 de Luger. Isaac resolvió los problemas 1–4 bien. Hallazgo: **x1² + x2² no resuelve XOR** con entradas 0/1 (x² = x) ni con ±1 (vale siempre 2); la característica de XOR es x1·x2. Siguiente: S3.
> **S4 preparada (2026-12-08)** → [Practice — GA for the perceptron + composite](practice-unit-5-ga-perceptron-composite.md): codificar/decodificar el cromosoma de 24 bits, aptitud = errores, una generación a mano (K = 2, cruce en el bit 16, mutación), por qué contar errores no tiene gradiente, GA de 32 bits con x1² + x2² (frontera circular), neurona sigmoide con entropía cruzada leída como probabilidad y la sigmoide como Bayes. Pendiente: que Isaac los intente y corregir. Siguiente: S6 (S5 va en otra conversación).
