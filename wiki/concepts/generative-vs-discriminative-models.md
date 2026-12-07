---
title: Generative vs. Discriminative Models
type: concept
tags: [generative-ai, machine-learning, probability, mmia-6013]
sources: [slides-genai-01-bayes-generative-discriminative, slides-genai-03-pretraining-alignment, slides-06-probabilistic-reasoning]
updated: 2026-12-07
---
# Generative vs. Discriminative Models (Modelos generativos frente a discriminativos)

> **Summary (EN):** A generative model learns how the data itself is distributed, P(X) or the joint P(X, Y), so it can sample new inputs and classify through Bayes' theorem. A discriminative model learns only P(Y | X), the label given the input, or a direct decision function f(x). Bishop splits classifiers into three approaches (generative, discriminative, discriminant function). Ng & Jordan (2001) show there is no single winner: the discriminative model has the lower asymptotic error, but the generative one (Naive Bayes) reaches its asymptote with far fewer examples. Modeling P(X) is what enables sampling, outlier detection and training without labels, the basis of foundation models.

> **En palabras simples (ES):** Imagina que quieres distinguir gatos de perros. Un modelo **discriminativo** solo aprende **la frontera**: "si tiene tal forma de oreja, es gato". Un modelo **generativo** aprende **cómo es** un gato y cómo es un perro, tan bien que podría **dibujar uno nuevo**. Para clasificar, pregunta: "¿a cuál de los dos se parece más esta foto?" (con Bayes).

## Términos clave

| English | Español | Significado (en simple) |
|---|---|---|
| Generative model | Modelo generativo | Aprende cómo son los datos, P(X) o P(X, Y); puede crear datos nuevos. |
| Discriminative model | Modelo discriminativo | Aprende solo P(Y \| X): la etiqueta dada la entrada. |
| Discriminant function | Función discriminante | Aprende directamente una regla f(x) → clase, sin probabilidades (por ejemplo, una SVM). |
| Joint distribution P(X, Y) | Distribución conjunta | Qué tan probable es cada pareja (entrada, etiqueta). |
| Posterior P(Y \| X) | Posterior | Probabilidad de la etiqueta sabiendo la entrada. |
| Sampling | Muestreo | Generar ejemplos nuevos al azar siguiendo la distribución aprendida. |
| Asymptotic error | Error asintótico | El error que queda con infinitos datos. |
| Foundation model | Modelo fundacional | Un modelo preentrenado con un corpus enorme sin etiquetas, que sirve de base para muchas tareas. |
| Maximum likelihood (MLE) | Máxima verosimilitud | Elegir los parámetros que hacen más probables los datos. |

## Explicación

### 1. P(X) frente a P(Y | X) (sesión 01, pp. 5–6)

Bishop separa tres maneras de construir un clasificador:

| Enfoque | Qué aprende | Cómo clasifica | Ejemplos |
|---|---|---|---|
| (a) **Generativo** | p(x \| C_k) y p(C_k), es decir, la conjunta p(x, C_k) | Con [Bayes](bayes-theorem.md): p(C_k \| x) ∝ p(x \| C_k) p(C_k) | Naive Bayes, GMM, HMM, VAE, GPT |
| (b) **Discriminativo** | p(C_k \| x) directamente | Elige la clase más probable | Regresión logística |
| (c) **Función discriminante** | f(x) → clase | Aplica f; no hay probabilidades | SVM, perceptrón |

En clase, (b) y (c) se agrupan como "discriminativos", siguiendo a Ng y Jordan.

**Dos definiciones de "generativo":** la de Bishop (modela P(X) y puede **muestrear entradas nuevas**) y la de Huyen (2025): "produce salidas abiertas", que clasifica por el **tipo de salida** y no dice qué se modela. En el curso se usa la de Bishop.

**Pregunta de clase (p. 7):** un BERT ajustado para clasificar sentimiento es **discriminativo**. Aprende P(etiqueta | texto) y no puede producir texto nuevo, aunque su arquitectura sea de la misma familia que GPT.

### 2. No hay ganador: dos regímenes (p. 8, Ng & Jordan 2001)

- Con **infinitos datos**, el discriminativo tiene error **≤** que el generativo (por eso Vapnik decía que estimar la conjunta "para solo clasificar" es gastar datos).
- Pero el generativo **aprende más rápido**: Naive Bayes llega a su error final con unos **log n** ejemplos (n = número de características), y la regresión logística necesita unos **n**.
- Resultado: **con pocos datos gana el generativo; con muchos, el discriminativo lo alcanza y lo supera**. Las curvas de error se **cruzan**.

Ejemplo de escala: con n = 1 000 características, log n ≈ 7 (en base e), frente a 1 000. Son órdenes de magnitud, no cifras exactas.

### 3. Lo que P(X) compra (p. 8)

Modelar los datos completos permite tres cosas que un discriminativo no puede hacer:
1. **Muestrear** datos nuevos: es la "IA generativa".
2. **Detectar valores atípicos** (*outliers*): si P(x) es muy baja, x es raro.
3. **Entrenar sin etiquetas**: un LLM se preentrena solo con texto. Un **foundation model** es exactamente eso: preentrenado sin etiquetas y luego adaptado a muchas tareas ([LLM Pretraining and Alignment](llm-pretraining-and-alignment.md)).

### 4. Entrenar = máxima verosimilitud (pp. 10–11)

Los dos tipos se entrenan eligiendo parámetros θ que hacen probables los datos. El generativo maximiza P(X | θ) (o P(X, Y | θ)); el discriminativo, P(Y | X, θ). El −log de esa probabilidad es la **función de pérdida**. Naive Bayes y la regresión logística son "la misma familia con dos objetivos de ajuste distintos" (p. 13).

## Errores comunes y tips de examen

- "Generativo" **no** significa "red neuronal grande". Naive Bayes, de los años 60, es generativo.
- Un modelo con arquitectura de transformer **puede ser discriminativo** (BERT clasificador). Lo que cuenta es **qué distribución modela**.
- No digas "el discriminativo siempre es mejor": depende de **cuántos datos** hay (las curvas se cruzan).
- Generativo ⇒ puede clasificar (con Bayes). Discriminativo ⇏ puede generar.

## Relacionado

- [Bayes' Theorem](bayes-theorem.md)
- [Classical Generative Models](classical-generative-models.md)
- [Probability Basics](probability-basics.md)
- [Machine Learning Paradigms](machine-learning-paradigms.md)
- [Neural Networks](neural-networks.md) (perceptrón y SVM: funciones discriminantes)

## Fuentes

- [IA Generativa · sesión 01](../sources/slides-genai-01-bayes-generative-discriminative.md), pp. 5–8 (Bishop §1.5.4, pp. 43–44; Ng & Jordan 2001 §§1–4; Huyen 2025 cap. 1), pp. 10–11 y 13.
- [IA Generativa · sesión 03](../sources/slides-genai-03-pretraining-alignment.md), p. 5 (preentrenar = MLE).
