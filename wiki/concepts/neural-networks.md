---
title: Neural Networks
type: concept
tags: [machine-learning, neural-networks, history]
sources: [slides-01-introduction-to-ai, slides-07-introduction-to-machine-learning, code-class-ga-perceptron, paper-kennedy-eberhart-1995-pso, book-luger-ai, book-russell-norvig-aima]
updated: 2026-12-07
---
# Neural Networks (Redes neuronales: perceptrón, backprop, SVM, deep learning)

> **Summary (EN):** The "learning from data" side of AI as shown in the intro lecture. Rosenblatt's perceptron (1958) is an artificial neuron that stores what it learns in its weights. Backpropagation computes how much each weight of a multilayer network contributed to the error, so gradient descent can fix it; this lets networks learn XOR. SVMs (Vapnik, 1995) separate two classes leaving the widest possible gap. Deep learning (Bengio, Hinton, LeCun) uses networks with many layers trained by gradient descent on a loss; CNNs dominate vision and RNNs/transformers language. PSO or a genetic algorithm can also search for the weights.

> **En palabras simples (ES):** Un perceptrón es una "balanza" que suma las entradas, cada una multiplicada por su importancia (peso). Si la suma pasa de cero, dice "sí" (1); si no, dice "no" (0). Cuando se equivoca, ajusta un poco las importancias para no repetir el error. *(Abajo está el pseudocódigo paso a paso, en inglés y en español.)*

## Términos clave

| English | Español | Significado (en simple) |
|---|---|---|
| Perceptron | Perceptrón | Una neurona artificial: multiplica cada entrada por un peso, suma, y responde 1 o 0. |
| Weights | Pesos (sinápticos) | Números que dicen cuánto importa cada entrada; ahí se guarda lo aprendido. |
| Bias | Sesgo | Un número extra que facilita o dificulta que la neurona diga "sí". |
| Loss function | Función de pérdida | Mide qué tan equivocada está la red; se quiere hacer pequeña. |
| Backpropagation | Retropropagación | Método para calcular cuánta "culpa" tiene cada peso en el error. |
| Linearly separable | Linealmente separable | Datos que se pueden separar con una línea recta. |
| XOR problem | Problema XOR | Un caso que **no** se separa con una línea recta: un perceptrón solo no lo aprende. |
| Margin | Margen | El espacio libre entre la línea que separa y los puntos más cercanos (SVM). |
| Deep learning | Aprendizaje profundo | Redes con muchas capas de neuronas. |
| Threshold t | Umbral | En la versión de Luger: el valor que la suma debe alcanzar para responder +1. |
| sign(·) | Función signo | Devuelve +1 si el número es positivo (o cero) y −1 si es negativo. |
| Multilayer perceptron (MLP) | Perceptrón multicapa | Varias capas de neuronas; con capas ocultas sí aprende XOR. |
| CNN / RNN | Red convolucional / recurrente | Redes especializadas en imágenes / en secuencias (texto, voz). |

## Explicación

### 1. El perceptrón (1958): una neurona artificial

Está inspirado en las neuronas del cerebro. La clase la define como "un procesador paralelo distribuido formado por unidades simples que pueden almacenar conocimiento basado en experiencia" (slides 01, s8). En simple: muchas unidades pequeñas que aprenden de ejemplos y guardan lo aprendido en sus **pesos**.

**Cómo decide** (complemento: conocimiento general):

1. Multiplica cada entrada por su peso y suma todo, más el sesgo: `w·x + b`.
2. Si el resultado es mayor que 0 → responde **1**; si no → responde **0**.

**Cómo aprende:** si se equivoca, corrige los pesos con `w ← w + η (t − y) x`, es decir: peso nuevo = peso viejo + (tamaño del paso) × (error) × (entrada). Si acierta, el error es 0 y no cambia nada.

**Su límite:** solo puede separar datos con **una línea recta**. Por eso no aprende **XOR**: en XOR, los puntos (0,0) y (1,1) dan 0, y los puntos (0,1) y (1,0) dan 1; ninguna línea recta separa unos de otros.

### 2. Backpropagation: entrenar redes de varias capas

Si pones neuronas en **varias capas**, la red sí puede aprender XOR. El problema es saber cómo corregir los pesos de las capas de en medio. **Backpropagation** calcula, yendo de la salida hacia atrás, **cuánto contribuyó cada peso al error** (eso es el gradiente, ∂L/∂w). Después, el [descenso de gradiente](gradient-descent.md) corrige cada peso un poquito: `w ← w − η ∂L/∂w`.

En una red 2-2-1 con sigmoides y L = ½(y − t)² se hace así (complemento: AIMA cap. 21–22): (1) se calcula hacia adelante h₁, h₂ y la salida y; (2) la señal de error de la salida es δₒ = (y − t)·y(1 − y); (3) cada neurona oculta recibe δⱼ = δₒ·vⱼ·hⱼ(1 − hⱼ), es decir, el error vuelve por el peso vⱼ que la une con la salida; (4) el gradiente de cada peso es el δ de la neurona a la que llega por lo que entra por ese peso. Ejemplo numérico completo (x = (1, 0), t = 1, todos los z = 0): δₒ = −0.125, δ₁ = −0.0625, δ₂ = +0.03125, y el error baja de 0.125 a 0.094 en un paso. Ver [Practice — non-linear perceptron, Problem 2](../study/practice-unit-5-nonlinear-perceptron.md).

### 3. SVM (1995): la línea con más espacio

Una SVM también separa dos grupos con una línea (o un plano), como el perceptrón. Pero de todas las líneas posibles elige la que **deja el mayor espacio libre (margen)** entre los dos grupos, como trazar una carretera lo más ancha posible entre dos pueblos. La fórmula está como imagen en la slide; en su forma estándar es: minimizar ½‖w‖² cumpliendo yᵢ(w·xᵢ + b) ≥ 1 (complemento: conocimiento general).

### 4. Deep learning

Las ideas existían desde los años 60. El término "deep learning" aparece en 1986. Bengio, Hinton y LeCun mostraron cómo entrenar redes con **muchas capas** usando versiones mejoradas de backpropagation.

### 5. La versión de Luger que usa la clase (slides 07, s7–s8)

Las slides 07 copian el texto de Luger §11.2.1. Es el **mismo perceptrón** con otra convención: la salida es **+1 o −1** (no 1 o 0) y, en vez de sesgo, hay un **umbral t**:

- Salida = **+1** si Σxᵢwᵢ ≥ t, y **−1** si Σxᵢwᵢ < t.
- Regla de aprendizaje: **Δwᵢ = c · (d − sign(Σxᵢwᵢ)) · xᵢ**, donde c es la tasa de aprendizaje y d la salida deseada.

Se lee: "cambio del peso i = tasa × (salida deseada − salida real) × entrada i". Como las salidas son ±1, la diferencia d − salida solo puede valer **0, 2 o −2**:

| Salida real | Deseada d | d − salida | Qué hace con el peso wᵢ |
|---|---|---|---|
| igual a d | — | 0 | Nada (acertó). |
| −1 | +1 | +2 | **Suma** 2cxᵢ (empuja la suma hacia arriba). |
| +1 | −1 | −2 | **Resta** 2cxᵢ (empuja la suma hacia abajo). |

Ejemplo con números: c = 0.5, x = (1, 1), w = (0, 0), t = 0.5, d = +1. La suma es 0 < 0.5, así que la salida es −1. El error es d − salida = +2, y Δw = 0.5 × 2 × (1, 1) = (1, 1). Ahora la suma es 2 ≥ 0.5 y la salida es +1, como se deseaba.

**Ojo con las letras:** en Luger, **t es el umbral** y **d la respuesta deseada**. En la versión 0/1 de esta página (y del pseudocódigo de abajo), **t es la respuesta correcta** (*target*) y η la tasa. Ver [errata](../study/errata.md).

### 6. Por qué un perceptrón no puede con XOR (s9; Luger p. 459)

Luger lo demuestra con desigualdades. Para que un perceptrón con pesos w₁, w₂ y umbral t calcule XOR, debería cumplir las cuatro filas de la tabla:
- (1, 1) → 0: w₁ + w₂ < t
- (1, 0) → 1: w₁ > t
- (0, 1) → 1: w₂ > t
- (0, 0) → 0: 0 < t, es decir, t es positivo

Si sumas la segunda y la tercera, w₁ + w₂ > 2t, y como t > 0, eso es mayor que t. Esto contradice la primera. **No hay solución**: XOR no es linealmente separable.

**Historia:** Nils Nilsson (1965) y otros analizaron este límite, y Minsky y Papert, en su libro *Perceptrons* (1969), argumentaron que ninguna red de perceptrones lo superaría. La investigación se movió hacia la IA **simbólica**. La respuesta llegó en los años 80 con los **perceptrones multicapa** entrenados con backpropagation.

### 7. Deep learning, visión y lenguaje (s10–s14)

- **Deep learning:** redes con una capa de entrada, **varias capas ocultas** y una de salida; cada capa recibe la salida de la anterior. Necesita **muchos datos** y se entrena minimizando una **función de pérdida** con [descenso de gradiente](gradient-descent.md).
- **¿Por qué "profundo"?** (AIMA Fig. 22.1) Un modelo poco profundo, como la regresión lineal, tiene caminos cortos de la entrada a la salida. Una red profunda tiene **caminos de cómputo largos**, y así cada variable puede interactuar con todas las demás.
- **Una red como grafo de cómputo** (AIMA Fig. 22.3): 2 entradas → 2 neuronas ocultas → 1 salida. Cada neurona multiplica por pesos, suma un sesgo (+1·w₀) y aplica una función de activación g. Backpropagation recorre ese grafo hacia atrás.
- **Visión por computadora:** las **CNN** (redes convolucionales) aprenden jerarquías de características espaciales (bordes → formas → objetos). Sirven para reconocer imágenes, detectar objetos y segmentar.
- **Lenguaje natural:** las **RNN** (redes recurrentes) y los **transformers** tienen los mejores resultados en traducción, sentimiento y voz. El transformer se explica en [Transformer and Attention](transformer-and-attention.md).

### 8. Conexión con la unidad de optimización

Los pesos de una red son simplemente **una lista de números**, así que cualquier optimizador puede buscarlos. Kennedy y Eberhart entrenaron con [PSO](particle-swarm-optimization.md) una red pequeña (2 entradas, 3 neuronas ocultas, 1 salida: 13 pesos) para resolver XOR en unas 31 iteraciones, y redes para el conjunto de flores Iris con resultados parecidos a backpropagation.

El curso hace lo mismo con un **algoritmo genético** ([GA-trained perceptron](../sources/code-class-ga-perceptron.md)): cada individuo es una cadena de 24 bits que codifica w1, w2 y b, y la aptitud es **cuántos puntos clasifica mal**. Como la función escalón no tiene derivada útil, el GA es una alternativa natural: solo necesita **evaluar** cada solución. Para datos con forma de círculo, que ninguna recta separa, el código agrega la característica x1² + x2², y así un plano en 3-D separa lo que una recta en 2-D no podía.

## Pseudocódigo intuitivo (para explicar en el examen)

> **Idea (ES):** Un perceptrón es una "balanza" que suma las entradas, cada una multiplicada por su importancia (peso). Si la suma pasa de cero, dice "sí" (1); si no, dice "no" (0). Cuando se equivoca, ajusta un poco las importancias para no repetir el error.

**Antes de empezar: qué significa cada cosa**

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| x | las entradas del ejemplo (los datos que recibe), p. ej. x = (1, 1) | inputs |
| w | los **pesos**: un número por entrada que dice cuánto importa esa entrada | weights |
| b | el **sesgo**: un número extra que facilita o dificulta decir "sí" | bias |
| w·x | multiplicar cada entrada por su peso y sumar todo: w₁·x₁ + w₂·x₂ | dot product |
| y | la respuesta que da el perceptrón (0 o 1) | output |
| t | la respuesta correcta que debía dar (0 o 1) | target |
| t − y | el error: 0 si acertó, +1 si dijo 0 y era 1, −1 si dijo 1 y era 0 | error |
| η (eta) | la **tasa de aprendizaje**: qué tan grande es cada corrección (p. ej. 0.1 o 1) | learning rate |

**Pasos** — en inglés (como lo escribes en el examen) y debajo en español (para entender):

*Perceptron training*

1. Start with small random weights w and bias b.
   - *ES:* Empieza con pesos y sesgo pequeños al azar (o en cero).
2. Take one training example x with its correct answer t.
   - *ES:* Toma un ejemplo de entrenamiento y su respuesta correcta.
3. Compute the output: y = 1 if w·x + b > 0, otherwise y = 0.
   - *ES:* Suma cada entrada por su peso, más el sesgo. Si da más de 0, responde 1; si no, 0.
4. Update the weights: w ← w + η·(t − y)·x and b ← b + η·(t − y).
   - *ES:* Corrige: peso nuevo = peso viejo + (tasa) × (error) × (entrada). Si acertó, el error es 0 y nada cambia. Si se equivocó, los pesos se mueven hacia la respuesta correcta.
5. Repeat with every example, again and again, until there are no errors.
   - *ES:* Pasa por todos los ejemplos varias veces hasta que no falle ninguno. Esto solo termina si los datos se pueden separar con una línea recta (*linearly separable*).

*Backpropagation (training a network with several layers)*

1. Forward pass: compute the output of each layer, from input to output.
   - *ES:* Pasa los datos por la red, capa por capa, hasta obtener la respuesta.
2. Compute the loss: how wrong the output is.
   - *ES:* Mide el error final (la pérdida, *loss*).
3. Backward pass: use the chain rule to find how much each weight caused the error.
   - *ES:* Recorre la red de atrás hacia adelante calculando cuánta culpa tiene cada peso en el error (eso es el gradiente).
4. Update each weight a little against its gradient: w ← w − η · ∂loss/∂w.
   - *ES:* Mueve cada peso un poquito en la dirección que reduce el error (es descenso de gradiente).

**Ejemplo con números:** pesos w = (0, 0), sesgo b = 0, η = 1. Ejemplo x = (1, 1) con respuesta correcta t = 1.
Suma: 0·1 + 0·1 + 0 = 0 → no es mayor que 0 → y = 0. Se equivocó: error = t − y = 1 − 0 = 1.
Corrección: w = (0, 0) + 1·1·(1, 1) = (1, 1); b = 0 + 1·1 = 1.
Probamos otra vez: 1·1 + 1·1 + 1 = 3 > 0 → y = 1. ¡Ahora acierta!

**Say it in the exam (EN):** "A perceptron multiplies each input by a weight, adds a bias, and outputs 1 if the sum is positive. When it is wrong, it moves the weights toward the correct answer: w ← w + η(t − y)x. A single perceptron can only separate data with a straight line, so it cannot learn XOR. Backpropagation computes, for every weight of a multilayer network, how much it contributed to the error, and gradient descent uses that to update it."

**Dilo así (ES):** "Un perceptrón multiplica cada entrada por un peso, suma un sesgo y responde 1 si la suma es positiva. Cuando falla, mueve los pesos hacia la respuesta correcta. Un solo perceptrón solo separa datos con una línea recta, por eso no aprende XOR. Backpropagation calcula cuánto contribuyó cada peso al error en una red de varias capas, y el descenso de gradiente lo corrige."

## Errores comunes y tips de examen

- Un perceptrón **solo** no puede aprender XOR; hace falta al menos una capa oculta y backpropagation.
- Backpropagation **no** actualiza los pesos por sí solo: solo **calcula** los gradientes. Quien actualiza es el descenso de gradiente.
- Hay **dos convenciones** del perceptrón: salida 0/1 con sesgo (w ← w + η(t − y)x) y salida ±1 con umbral (Δw = c(d − sign(Σxw))x, la de Luger y la slide 8). Di cuál usas. En la de ±1, el error vale 0 o ±2.
- El perceptrón es de **Frank** Rosenblatt (1958). La slide 7 dice "Mark" por error.
- XOR se puede resolver **sin** capas ocultas si cambias las entradas, agregando la característica **x1·x2** (por ejemplo z = x1 + x2 − 2x1x2 − 0.5). Ojo: **x1² + x2² no sirve para XOR**, porque con entradas 0/1 vale lo mismo que x1 + x2 (x² = x) y con ±1 vale siempre 2; esa característica sirve para datos reales con forma de círculo (código GA de clase). Lo que es imposible es resolver XOR con **un** perceptrón y las entradas originales.
- Con una capa oculta de escalones, XOR = **OR y no AND**: h₁ = OR, h₂ = AND, salida = h₁ − 2h₂ − 0.5 > 0.

## Relacionado

- [History of AI](history-of-ai.md)
- [Gradient Descent](gradient-descent.md)
- [Particle Swarm Optimization](particle-swarm-optimization.md)
- [Statistical vs. Causal Models](statistical-vs-causal-models.md)
- [Machine Learning Paradigms](machine-learning-paradigms.md)
- [Genetic Algorithms](genetic-algorithms.md)
- [Transformer and Attention](transformer-and-attention.md)
- [Practice — computing gradients](../study/practice-unit-5-gradients.md) (ejemplo numérico de la neurona sigmoide y de backprop en una red 1-1-1)
- [Practice — non-linear perceptron](../study/practice-unit-5-nonlinear-perceptron.md) (backprop completo en una red 2-2-1, XOR con características y con capa oculta, 2 épocas de una neurona sigmoide)

## Fuentes

- [Slides 01](../sources/slides-01-introduction-to-ai.md), slides 8, 11, 12, 13.
- [Kennedy & Eberhart 1995](../sources/paper-kennedy-eberhart-1995-pso.md), §3.4 y §5.
- [Slides 07](../sources/slides-07-introduction-to-machine-learning.md), slides 7–14 (perceptrón de Luger, XOR, deep learning, CNN, RNN).
- [Luger 6e](../sources/book-luger-ai.md) §11.2.1, pp. 458–459 (regla Δwᵢ = c(d − sign(Σxᵢwᵢ))xᵢ, Tabla 11.2 de XOR, Nilsson 1965, Minsky & Papert 1969).
- [GA-trained perceptron](../sources/code-class-ga-perceptron.md) (código de clase).
- [AIMA 4e](../sources/book-russell-norvig-aima.md) cap. 22 (Figs. 22.1 y 22.3 en las slides 11–12); cap. 19–21 pendientes de ingestar.
