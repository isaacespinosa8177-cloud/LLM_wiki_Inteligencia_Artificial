---
title: Machine Learning Paradigms
type: concept
tags: [machine-learning, supervised, unsupervised, reinforcement-learning]
sources: [slides-07-introduction-to-machine-learning, slides-genai-03-pretraining-alignment, slides-genai-01-bayes-generative-discriminative, book-russell-norvig-aima]
updated: 2026-12-07
---
# Machine Learning Paradigms (Tipos de aprendizaje automático)

> **Summary (EN):** Machine learning lets computers learn from data instead of being explicitly programmed. The three classic paradigms differ in the signal the learner receives. Supervised learning gets labeled examples and learns to predict the label (classification for categories, regression for numbers). Unsupervised learning gets only inputs and finds structure (clustering, dimensionality reduction). Reinforcement learning gets rewards from acting in an environment and learns a policy. Self-supervised learning, used to pretrain LLMs, creates its own labels from the data, for example the next token.

> **En palabras simples (ES):** Hay tres maneras de enseñarle a una máquina, según lo que le das. **Supervisado:** le das ejemplos con la respuesta correcta, como un profesor que corrige ("esto es spam, esto no"). **No supervisado:** le das datos sin respuestas y ella busca grupos o patrones sola. **Por refuerzo:** la dejas probar y le das premios o castigos, como al entrenar a una mascota.

## Términos clave

| English | Español | Significado (en simple) |
|---|---|---|
| Machine learning (ML) | Aprendizaje automático | Que la computadora aprenda de datos en vez de seguir reglas escritas a mano. |
| Label | Etiqueta | La respuesta correcta de un ejemplo ("spam", "7", "gato"). |
| Supervised learning | Aprendizaje supervisado | Aprender de ejemplos **con** etiqueta. |
| Classification / regression | Clasificación / regresión | Predecir una categoría / predecir un número. |
| Training set / test set | Conjunto de entrenamiento / de prueba | Datos para aprender / datos guardados aparte para comprobar si aprendió de verdad. |
| Overfitting / underfitting | Sobreajuste / subajuste | Memorizar los ejemplos y fallar con datos nuevos / ser tan simple que falla hasta en los ejemplos. |
| Unsupervised learning | Aprendizaje no supervisado | Aprender de datos **sin** etiqueta: encontrar grupos o estructura. |
| Clustering | Agrupamiento | Juntar los datos parecidos en grupos (K-means, jerárquico). |
| Dimensionality reduction | Reducción de dimensionalidad | Describir los datos con menos números perdiendo poco (PCA). |
| Reinforcement learning (RL) | Aprendizaje por refuerzo | Aprender actuando, a partir de recompensas. |
| Reward / policy | Recompensa / política | El "premio" que da el entorno / la estrategia: qué acción tomar en cada situación. |
| Self-supervised learning | Aprendizaje auto-supervisado | Las etiquetas salen de los mismos datos (por ejemplo, la siguiente palabra del texto). |

## Explicación

### 1. ¿Qué es aprender? (slides 07, s2)

En la IA simbólica (Unidad 3), una persona escribe las reglas. En el **aprendizaje automático**, la máquina las **saca de los datos**. Según el curso de IA Generativa, la historia del área es "lo que se escribía a mano fue subiendo de nivel": primero se escribían las reglas, después solo las características y, con el deep learning, ni eso ([sesión 01](../sources/slides-genai-01-bayes-generative-discriminative.md), p. 3).

### 2. Los tres tipos (s3–s6)

| | **Supervisado** | **No supervisado** | **Por refuerzo** |
|---|---|---|---|
| Qué recibe | Entradas **con** etiqueta | Solo entradas | Recompensas al actuar |
| Qué aprende | Entrada → etiqueta | Grupos, estructura, densidad | Una política (estrategia) |
| Subtipos | Clasificación, regresión | Agrupamiento, reducción de dimensionalidad | — |
| Algoritmos de la slide | Regresión lineal, árboles de decisión, SVM | K-means, agrupamiento jerárquico, PCA | Deep Q-Network (DQN), Policy Gradients, Q-learning |
| Ejemplos de la slide | Detectar spam, reconocer dígitos escritos a mano | Segmentar clientes, detectar anomalías | Juegos, autos autónomos, robots |
| Analogía | Profesor que corrige | Ordenar fotos sin saber de quién son | Entrenar a una mascota con premios |

**Ejemplo para ver la diferencia (s5):** con los mismos puntos en un plano, el **no supervisado** los agrupa en 5 nubes de colores sin saber qué son; el **supervisado** ya recibe cada punto pintado de verde o rojo y aprende la **frontera** que los separa.

### 3. Entrenamiento, prueba y sobreajuste (s3)

Para saber si un modelo aprendió de verdad, se guarda una parte de los datos (el **conjunto de prueba**) cuyas etiquetas el modelo **no ve** durante el entrenamiento.
- **Sobreajuste (*overfitting*):** acierta casi todo en entrenamiento y falla en prueba. Memorizó en vez de generalizar, como un alumno que se aprende las respuestas del examen pasado.
- **Subajuste (*underfitting*):** falla en los dos. El modelo es demasiado simple; por ejemplo, una recta para datos con forma de círculo (ver [GA perceptron](../sources/code-class-ga-perceptron.md)).

### 4. Aprendizaje por refuerzo y agentes (s6)

El RL usa el vocabulario de la Unidad 1: un **agente** en un **entorno** elige **acciones** y recibe **recompensas**. Su objetivo es una **política** (qué hacer en cada estado) que maximice la recompensa total. Es "prueba y error, práctica y entrenamiento". Ver [Intelligent Agents](intelligent-agents.md) y [Agent Types](agent-types.md) (el agente que aprende).

### 5. Un cuarto tipo: auto-supervisado (IA Generativa, sesión 03)

Los LLM se preentrenan sin anotadores humanos: la etiqueta es **el siguiente token del texto**, así que "la etiqueta se fabrica sola". Técnicamente es supervisado (hay entrada y etiqueta), pero las etiquetas salen de los mismos datos. Después, el alineamiento con **RLHF** vuelve a usar aprendizaje por refuerzo. Ver [LLM Pretraining and Alignment](llm-pretraining-and-alignment.md).

### 6. ¿Y la optimización de la Unidad 4?

Entrenar casi cualquier modelo es **minimizar una función de pérdida** (el error) cambiando sus parámetros. Normalmente se hace con [descenso de gradiente](gradient-descent.md), pero también con metaheurísticas: el curso entrena un perceptrón con un [algoritmo genético](../sources/code-class-ga-perceptron.md), y Kennedy y Eberhart lo hicieron con [PSO](particle-swarm-optimization.md).

## Errores comunes y tips de examen

- **Clasificación ≠ agrupamiento (*clustering*).** Clasificar es supervisado (las clases se conocen de antemano); agrupar es no supervisado (los grupos se descubren).
- **Regresión** predice un número (el precio de una casa), aunque el nombre suene a "volver atrás".
- En RL **no hay etiquetas** por ejemplo: la recompensa puede llegar mucho después de la acción (al final de la partida).
- Nunca evaluar con los mismos datos de entrenamiento: así no se detecta el sobreajuste.

## Relacionado

- [Neural Networks](neural-networks.md)
- [Gradient Descent](gradient-descent.md)
- [Generative vs. Discriminative Models](generative-vs-discriminative-models.md)
- [LLM Pretraining and Alignment](llm-pretraining-and-alignment.md)
- [Intelligent Agents](intelligent-agents.md)
- [Statistical vs. Causal Models](statistical-vs-causal-models.md)

## Fuentes

- [Slides 07](../sources/slides-07-introduction-to-machine-learning.md), slides 2–6.
- [IA Generativa · sesión 01](../sources/slides-genai-01-bayes-generative-discriminative.md), p. 3 (historia: reglas → características → representaciones).
- [IA Generativa · sesión 03](../sources/slides-genai-03-pretraining-alignment.md), p. 4 (auto-supervisión).
- [AIMA 4e](../sources/book-russell-norvig-aima.md) cap. 19 (*Learning from Examples*) y cap. 22–23, complemento (pendientes de ingestar).
