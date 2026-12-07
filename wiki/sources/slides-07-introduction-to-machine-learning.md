---
title: "Slides 07 — Introduction to Machine Learning"
type: source
tags: [slides, machine-learning, neural-networks]
sources: [slides-07-introduction-to-machine-learning, book-luger-ai, book-russell-norvig-aima]
updated: 2026-12-07
---
# Slides 07 — Introduction to Machine Learning (Introducción al aprendizaje automático)

> **Summary (EN):** A 15-slide overview of machine learning. It defines ML as learning from data without explicit programming and contrasts supervised (labeled data; classification and regression), unsupervised (no labels; clustering and dimensionality reduction) and reinforcement learning (an agent maximizing reward). It then traces the perceptron (Rosenblatt, late 1950s) with Luger's learning rule Δwᵢ = c(d − sign(Σxᵢwᵢ))xᵢ, its failure on XOR (not linearly separable), the multilayer answer, and deep learning (layers, gradient descent, loss). It closes with computer vision (CNNs), NLP (RNNs, transformers) and an ethics discussion.

## Ficha

| Campo | Valor |
|---|---|
| Archivo | [raw/slides/07_Introduction to Machine Learning.pptx](../../raw/slides/07_Introduction%20to%20Machine%20Learning.pptx) |
| Tipo | Diapositivas de clase, 15 slides, sin notas del orador |
| Unidad | 5: Probabilidad y aprendizaje automático |
| Contenido en imagen | Figura supervisado/no supervisado (s5), diagrama del perceptrón (s7), regla de aprendizaje (s8), tabla XOR (s9), figuras de AIMA 4e 22.1 y 22.3 (s11–12). Se leyeron renderizando las slides. |
| Fuentes del profesor | Las slides 7–9 copian el texto de **Luger 6e §11.2.1** (pp. 458–459, Tabla 11.2). Las slides 11–12 son las **Figs. 22.1 y 22.3 de AIMA 4e** (cap. 22, *Deep Learning*). |
| Código relacionado | [GA-trained perceptron](code-class-ga-perceptron.md) |

## Resumen por secciones

- **Slide 2 — Definición.** El aprendizaje automático (*machine learning*) es la rama de la IA que permite a una computadora **aprender de datos sin programarla explícitamente**. La slide pregunta "What makes them different?" para introducir los tres tipos.
- **Slide 3 — Aprendizaje supervisado.** Se dan entradas **con su etiqueta** correcta. Subtipos: clasificación y regresión. Algoritmos: regresión lineal, árboles de decisión, SVM. Conceptos: conjunto de entrenamiento y de prueba, sobreajuste (*overfitting*) y subajuste (*underfitting*). Ejemplos: spam, reconocimiento de imágenes y dígitos escritos a mano (las etiquetas se ocultan al modelo en el conjunto de prueba).
- **Slide 4 — Aprendizaje no supervisado.** Solo se dan entradas, y el modelo encuentra patrones o estructura. Subtipos: agrupamiento (*clustering*) y reducción de dimensionalidad. Algoritmos: K-means, agrupamiento jerárquico, PCA. Conceptos: medidas de distancia, estimación de densidad. Ejemplos: segmentación de mercado, detección de anomalías.
- **Slide 5 — Figura.** A la izquierda, puntos grises que el modelo agrupa en 5 grupos de colores (no supervisado). A la derecha, puntos verdes y rojos ya etiquetados y una frontera que los separa (supervisado).
- **Slide 6 — Aprendizaje por refuerzo.** Un agente aprende a decidir **actuando en un entorno para maximizar una recompensa**: prueba y error. Algoritmos: Deep Q-Network (DQN), Policy Gradients. Conceptos: agente, entorno, acciones, recompensas, **política (= estrategia)**, función de valor, Q-learning. Ejemplos: juegos, autos autónomos, navegación de robots.
- **Slide 7 — Perceptrón (finales de los 50).** Es el bloque básico del ML y la IA. Trabaja con valores de entrada, niveles de activación y pesos, y usa una función umbral "dura" para la salida. El diagrama muestra Σ = x₁w₁ + x₂w₂ + b y una función escalón f(x) = 0 si x < 0, 1 si x ≥ 0.
- **Slide 8 — Regla de aprendizaje (Luger).** La salida es 1 si Σxᵢwᵢ ≥ t y −1 si Σxᵢwᵢ < t. La regla es **Δwᵢ = c(d − sign(Σxᵢwᵢ)) xᵢ**. Como la salida es ±1, la diferencia d − salida vale 0, 2 o −2: si acierta no hace nada; si dio −1 y debía dar 1, suma 2cxᵢ al peso; si dio 1 y debía dar −1, resta 2cxᵢ. Es aprendizaje supervisado "con un maestro" y minimiza el error promedio sobre el conjunto de entrenamiento.
- **Slide 9 — El límite.** La tabla de verdad de XOR (Tabla 11.2 de Luger). Un perceptrón **no puede** resolver problemas que no son linealmente separables. El análisis de Nils Nilsson llevó la investigación hacia arquitecturas simbólicas. La pregunta de la slide es "¿cómo lo resolvieron?", y la respuesta es: **se desarrollaron los perceptrones multicapa**.
- **Slide 10 — Deep learning.** Es el subcampo de la IA basado en redes neuronales artificiales, con muchas capas de neuronas interconectadas (entrada, ocultas, salida), donde cada capa recibe la salida de la anterior. Necesita muchos datos, se optimiza normalmente con **descenso de gradiente** y minimiza una **función de pérdida**. Incluye una figura de una red y de una superficie de pérdida con el camino del descenso.
- **Slide 11 — AIMA Fig. 22.1.** (a) Un modelo poco profundo (regresión lineal) tiene caminos cortos de entrada a salida. (b) Una lista de decisión tiene algunos caminos largos. (c) Una red profunda tiene caminos de cómputo largos que dejan interactuar a todas las variables.
- **Slide 12 — AIMA Fig. 22.3.** Una red de 2 entradas, una capa oculta de 2 unidades y 1 salida, y la misma red "desarmada" en su grafo de cómputo completo (pesos w, sesgos +1, sumas y funciones de activación g).
- **Slide 13 — Visión por computadora.** Enseña a las máquinas a interpretar el mundo visual: reconocimiento de imágenes, detección de objetos y segmentación semántica. Las **CNN** aprenden jerarquías espaciales de características.
- **Slide 14 — Procesamiento de lenguaje natural.** Busca que la máquina lea, entienda y dé sentido al lenguaje humano: traducción, análisis de sentimiento, reconocimiento de voz, segmentación por temas. Las **RNN** y los **transformers** tienen los mejores resultados (ver [Transformer and Attention](../concepts/transformer-and-attention.md)).
- **Slide 15 — Dilema ético.** Una pregunta abierta: ¿optimista o pesimista ("doomer")? ¿Qué te emociona o te preocupa?

## Ideas clave

1. Los tres tipos de ML se distinguen por la **señal que reciben**: etiquetas, nada o recompensas.
2. El perceptrón aprende con una regla de corrección de errores, pero solo separa con una línea (hiperplano). **XOR** es el contraejemplo clásico.
3. Más capas + descenso de gradiente sobre una pérdida = deep learning. Las CNN dominan en visión, y las RNN y los transformers en lenguaje.

## Conceptos que alimenta

- [Machine Learning Paradigms](../concepts/machine-learning-paradigms.md) (página nueva)
- [Neural Networks](../concepts/neural-networks.md) (regla de Luger, XOR, deep learning)
- [Gradient Descent](../concepts/gradient-descent.md)
- [Transformer and Attention](../concepts/transformer-and-attention.md)
- [History of AI](../concepts/history-of-ai.md)

## Notas y discrepancias

- **Slide 7: "Mark Rosenblatt"** es un error. El inventor del perceptrón es **Frank Rosenblatt** (1958), como dicen Luger §11.2.1 y [Slides 01](slides-01-introduction-to-ai.md). Está en [errata](../study/errata.md).
- **Dos convenciones del perceptrón.** La slide 7 usa salida 0/1 con sesgo b, y la slide 8 (Luger) usa salida ±1 con umbral t. Con 0/1 la regla es w ← w + η(t − y)x y el error vale 0 o ±1. Con ±1, el error vale 0 o ±2. Las dos aprenden lo mismo. Ojo: en la regla de Luger, **t es el umbral y d la salida deseada**, mientras que en la wiki η y t (*target*) se usan en la versión 0/1. Ver [Neural Networks](../concepts/neural-networks.md).
- **Slide 9: Nilsson y la investigación simbólica.** Es fiel a Luger (p. 459): Nilsson (1965) analizó los límites del perceptrón. El golpe más conocido fue el libro *Perceptrons* de Minsky y Papert (1969), que Luger menciona en el mismo párrafo y la slide omite.
- **Slide 8:** la frase "minimizes average error" es de Luger. El perceptrón garantiza encontrar pesos perfectos **solo si los datos son linealmente separables** (Minsky & Papert 1969, citado por Luger).
