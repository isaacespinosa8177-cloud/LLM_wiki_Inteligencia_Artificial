---
title: Practice problems — Unit 5 (Non-linear perceptron by hand: sigmoid, 2-2-1 backprop, XOR with features)
type: study
tags: [study, practice, neural-networks, backpropagation, sigmoid, xor, perceptron, test-2]
sources: [slides-07-introduction-to-machine-learning, code-class-ga-perceptron, book-luger-ai, book-russell-norvig-aima]
updated: 2026-12-07
---
# Practice problems — Unit 5: Non-linear perceptron by hand (Problemas de práctica — perceptrón no lineal a mano)

> **Summary (EN):** Session S2 of the [second-test study plan](study-plan-test-2.md). It builds on [S1 (computing gradients)](practice-unit-5-gradients.md) with the same notation. The page has five hand exercises: the classic perceptron and a sigmoid neuron updated on the same point; **a full forward pass and one backpropagation step in a 2-2-1 network** (the wiki's first complete numeric backprop example); XOR solved with features (x1·x2 works, while x1² + x2² does nothing on 0/1 inputs) and with a step-function hidden layer (OR and NOT AND); two training epochs of a sigmoid neuron; and Luger's ±1 rule. Isaac solved Problems 1–4 correctly on 2026-12-07. Every number was checked with code.

> **En palabras simples (ES):** Un "perceptrón no lineal" puede ser tres cosas: una neurona con sigmoide, una red con una capa oculta o un perceptrón con entradas inventadas (características). En una red, backpropagation calcula primero el error de la salida (δ) y después lo manda hacia atrás por cada peso para obtener el δ de cada neurona oculta. El gradiente de cada peso siempre es "δ de la neurona a la que llega × lo que entra por ese peso".

## Repaso: qué significa cada cosa

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| x₁, x₂ | las entradas (los números del dato) | inputs |
| wⱼ₁, wⱼ₂, bⱼ | pesos y sesgo de la neurona oculta j (wⱼ₁ viene de x₁) | hidden weights, bias |
| zⱼ, hⱼ = σ(zⱼ) | suma ponderada y salida de la neurona oculta j | hidden pre-activation, activation |
| v₁, v₂, c | pesos y sesgo de la neurona de salida (reciben h₁ y h₂) | output weights, bias |
| zₒ, y = σ(zₒ) | suma y salida final de la red | output |
| t | la respuesta correcta | target |
| L = ½(y − t)² | el error al cuadrado | squared-error loss |
| δₒ, δⱼ | "señal de error" (∂L/∂z) de la salida y de la oculta j | error signals (deltas) |
| η (eta) | la tasa de aprendizaje | learning rate |

**Perceptrón clásico frente a neurona sigmoide.** Los dos calculan z = w·x + b. El clásico responde 1 si z > 0 y 0 si no (un **interruptor**); aprende con w ← w + η(t − y)x y **solo cuando se equivoca**. La sigmoide responde y = σ(z) entre 0 y 1 (un **regulador de luz**); tiene pendiente y(1 − y), así que aprende con descenso de gradiente y **siempre**, más o menos según cuánto se equivoque.

**Por qué XOR necesita algo más.** Una neurona traza **una recta**, y en XOR ninguna recta separa {(0,1), (1,0)} de {(0,0), (1,1)}. Hay dos salidas: (1) una **capa oculta**, donde cada neurona traza una recta y la salida las combina; (2) una **característica nueva** que vuelva el problema separable en más dimensiones.

**Backpropagation en una red 2-2-1:**
1. Hacia adelante: zⱼ = wⱼ₁x₁ + wⱼ₂x₂ + bⱼ, hⱼ = σ(zⱼ); zₒ = v₁h₁ + v₂h₂ + c, y = σ(zₒ).
2. δₒ = (y − t)·y(1 − y).
3. δⱼ = δₒ·vⱼ·hⱼ(1 − hⱼ) ("el error de la salida vuelve por el peso vⱼ y se multiplica por la pendiente de la oculta").
4. Gradiente de cada peso = δ de la neurona a la que llega × lo que entra por ese peso: ∂L/∂vⱼ = δₒhⱼ, ∂L/∂c = δₒ, ∂L/∂wⱼᵢ = δⱼxᵢ, ∂L/∂bⱼ = δⱼ. Se actualiza todo junto, con los pesos viejos: p ← p − η·∂L/∂p.

(Complemento: AIMA 4e cap. 21–22 / conocimiento general; las slides 07 y 12 solo muestran la red 2-2-1 como grafo.)

## Problem 1 — The same point with a classic perceptron and a sigmoid neuron

x = (1, 0), t = 1, w = (−1, 1), b = 0.5, η = 1. (a) Classic 0/1 perceptron: z, output, update. (b) Sigmoid neuron with L = ½(y − t)²: y, δ, gradients, update (σ(−0.5) = 0.3775). (c) Compare the directions of the updates; why does w₂ not change? (d) If z were 5, which neuron updates?

> *En español:* El mismo punto con las dos neuronas. (a) Perceptrón clásico. (b) Neurona sigmoide. (c) ¿En qué dirección se mueven los pesos? ¿Por qué no cambia w₂? (d) Si z = 5, ¿cuál actualiza?

<details><summary>Solución</summary>

(a) z = −1·1 + 1·0 + 0.5 = **−0.5** → y = **0**. Se equivocó (t = 1), error t − y = **1**. w = (−1, 1) + 1·1·(1, 0) = **(0, 1)**; b = 0.5 + 1 = **1.5**.
(b) y = σ(−0.5) = **0.3775**; y(1 − y) = 0.3775·0.6225 = **0.2350**; δ = (0.3775 − 1)·0.2350 = **−0.14628**. Gradientes: ∂L/∂w₁ = δ·1 = **−0.14628**, ∂L/∂w₂ = δ·0 = **0**, ∂L/∂b = **−0.14628**. Nuevos: w = **(−0.85372, 1)**, b = **0.64628**.
(c) Los dos empujan en la **misma dirección**, (t − y)·x: w₁ y b suben. Cambia el tamaño: el perceptrón da un paso de 1 (su error vale 1); la sigmoide, 0.146 (error 0.6225 × pendiente 0.2350). w₂ no cambia porque multiplica a **x₂ = 0**: un peso cuya entrada es 0 no tuvo culpa del error.
(d) Con z = 5 y t = 1, el clásico responde 1, acierta y **no actualiza** (t − y = 0). La sigmoide **sí actualiza, pero casi nada**: σ(5) ≈ 0.9933, así que δ ≈ −0.0067·0.0067 ≈ −0.00004.

**EN:** "Both rules push the weights in the direction (t − y)·x. The step perceptron updates only when it is wrong and by the full error; the sigmoid neuron always updates, scaled by the slope y(1 − y). A weight whose input is 0 gets no update."
</details>

## Problem 2 — Forward pass and one backpropagation step in a 2-2-1 network

XOR point x = (1, 0), t = 1, η = 1, L = ½(y − t)². Hidden h₁: w₁₁ = 1, w₁₂ = −1, b₁ = −1. Hidden h₂: w₂₁ = −1, w₂₂ = 2, b₂ = 1. Output: v₁ = 2, v₂ = −1, c = −0.5. (a) Forward pass and L. (b) δₒ and the gradients of v₁, v₂, c. (c) δ₁ and δ₂ (watch the sign of δ₂). (d) The six hidden-layer gradients; which are 0 and why? (e) All nine new parameters.

> *En español:* La red 2-2-1 completa. (a) Hacia adelante. (b) Capa de salida. (c) Deltas ocultos. (d) Gradientes de la capa oculta. (e) Los 9 parámetros nuevos.

<details><summary>Solución</summary>

(a) z₁ = 1·1 + (−1)·0 − 1 = **0** → h₁ = **0.5**. z₂ = −1·1 + 2·0 + 1 = **0** → h₂ = **0.5**. zₒ = 2·0.5 − 1·0.5 − 0.5 = **0** → y = **0.5**. L = ½(0.5 − 1)² = **0.125**.
(b) δₒ = (0.5 − 1)·0.25 = **−0.125**. ∂L/∂v₁ = δₒh₁ = **−0.0625**; ∂L/∂v₂ = δₒh₂ = **−0.0625**; ∂L/∂c = **−0.125**.
(c) δ₁ = δₒ·v₁·h₁(1 − h₁) = −0.125·2·0.25 = **−0.0625**. δ₂ = δₒ·v₂·h₂(1 − h₂) = −0.125·(−1)·0.25 = **+0.03125**.
Por qué δ₂ es positivo: v₂ = −1 significa que h₂ **le resta** a la salida. La red quiere subir y (tiene 0.5, quiere 1), así que conviene que h₂ **baje**: sus pesos bajan.
(d) h₁: ∂L/∂w₁₁ = δ₁x₁ = **−0.0625**, ∂L/∂w₁₂ = δ₁x₂ = **0**, ∂L/∂b₁ = **−0.0625**. h₂: ∂L/∂w₂₁ = **+0.03125**, ∂L/∂w₂₂ = **0**, ∂L/∂b₂ = **+0.03125**. Salen 0 los pesos que vienen de **x₂ = 0**.
(e)

| Parámetro | Viejo | Gradiente | Nuevo (= viejo − 1·gradiente) |
|---|---|---|---|
| v₁ | 2 | −0.0625 | **2.0625** |
| v₂ | −1 | −0.0625 | **−0.9375** |
| c | −0.5 | −0.125 | **−0.375** |
| w₁₁ | 1 | −0.0625 | **1.0625** |
| w₁₂ | −1 | 0 | **−1** |
| b₁ | −1 | −0.0625 | **−0.9375** |
| w₂₁ | −1 | +0.03125 | **−1.03125** |
| w₂₂ | 2 | 0 | **2** |
| b₂ | 1 | +0.03125 | **0.96875** |

**Comprobación:** con los pesos nuevos, z₁ = 0.125 → h₁ = 0.531; z₂ = −0.0625 → h₂ = 0.484; zₒ = 0.267 → **y = 0.566**. El error baja de **0.125 a 0.094**.

**EN:** "Forward: both hidden units and the output have z = 0, so h₁ = h₂ = y = 0.5 and L = 0.125. Backward: δₒ = (y − t)·y(1 − y) = −0.125. Each hidden delta is δⱼ = δₒ·vⱼ·hⱼ(1 − hⱼ), giving δ₁ = −0.0625 and δ₂ = +0.03125 (positive because v₂ is negative). Each gradient is the delta times the input on that weight, so the weights on x₂ = 0 get zero gradient. All updates use the old weights; after the step the output rises to 0.566 and the loss drops to 0.094."
</details>

## Problem 3 — XOR with features and with a step-function hidden layer

Classic 0/1 perceptron (output 1 if z > 0). XOR: (0,0)→0, (0,1)→1, (1,0)→1, (1,1)→0. (a) Feature x₃ = x₁x₂ with w = (1, 1, −2), b = −0.5: table of x₃, z, output. (b) Feature x₃ = x₁² + x₂²: compare it with x₁ + x₂. Can it solve XOR? Why did it work for the circle in the class code? (c) With Luger's ±1 inputs (XOR = +1 when the inputs differ): what is x₁² + x₂²? Find one feature and one weight that solve XOR with b = 0. (d) Step network h₁: w = (1, 1), b = −0.5; h₂: w = (1, 1), b = −1.5; output v = (1, −2), c = −0.5. Table of h₁, h₂, y; which logic functions are h₁ and h₂?

> *En español:* XOR sin capa oculta (con características) y con una capa oculta de escalones.

<details><summary>Solución</summary>

(a)

| (x₁, x₂) | x₃ = x₁x₂ | z = x₁ + x₂ − 2x₃ − 0.5 | y |
|---|---|---|---|
| (0, 0) | 0 | −0.5 | 0 |
| (0, 1) | 0 | 0.5 | 1 |
| (1, 0) | 0 | 0.5 | 1 |
| (1, 1) | 1 | −0.5 | 0 |

Sí, resuelve XOR. El término −2x₁x₂ "castiga" solo el caso en que las dos entradas valen 1.

(b) x₃ = 0, 1, 1, 2, **exactamente x₁ + x₂**, porque con entradas 0/1 se cumple x² = x. Entonces z = w₁x₁ + w₂x₂ + w₃(x₁ + x₂) + b = (w₁ + w₃)x₁ + (w₂ + w₃)x₂ + b sigue siendo una **recta** en el plano: **no resuelve XOR con ningún peso**. En el código de clase sí funcionó porque x₁ y x₂ eran **números reales** (x² ≠ x), y el cuadrado sí dobla el espacio (frontera circular, ver [S1, Problem 4](practice-unit-5-gradients.md)).

(c) Con ±1, x₁² + x₂² = **2 en los 4 puntos**: una constante que no distingue nada. La característica útil es **x₃ = x₁x₂** (+1 si son iguales, −1 si son distintas) con peso **w₃ = −1** (o cualquier negativo): z = −x₁x₂ da +1 cuando son distintas y −1 cuando son iguales.

(d)

| (x₁, x₂) | z₁ | h₁ | z₂ | h₂ | zₒ = h₁ − 2h₂ − 0.5 | y |
|---|---|---|---|---|---|---|
| (0, 0) | −0.5 | 0 | −1.5 | 0 | −0.5 | 0 |
| (0, 1) | 0.5 | 1 | −0.5 | 0 | 0.5 | 1 |
| (1, 0) | 0.5 | 1 | −0.5 | 0 | 0.5 | 1 |
| (1, 1) | 1.5 | 1 | 0.5 | 1 | −1.5 | 0 |

h₁ = **OR**, h₂ = **AND**, y = **"OR pero no AND"** = XOR. Cada neurona oculta traza una recta (x₁ + x₂ = 0.5 y x₁ + x₂ = 1.5); la salida se queda con la franja entre las dos.

**EN:** "XOR is not linearly separable in (x₁, x₂). Adding the product feature x₁x₂ makes it separable: z = x₁ + x₂ − 2x₁x₂ − 0.5. The feature x₁² + x₂² does not help on binary inputs, because x² = x there, so it is a linear combination of the inputs. Alternatively, a hidden layer computes OR and AND, and the output computes OR AND NOT AND, which is XOR."
</details>

## Problem 4 — Two training epochs of a sigmoid neuron

One input x, weight w, bias b; start w = 0, b = 0, η = 2, L = ½(y − t)². Data: P1: x = 1, t = 1; P2: x = −1, t = 0. One epoch = P1 then P2, updating after each point. Fill the table for two epochs; give the loss of each point and explain what happens to b. (σ(0.5) = 0.6225, σ(−0.5) = 0.3775.)

> *En español:* Entrenar una neurona sigmoide dos épocas, actualizando después de cada punto.

<details><summary>Solución</summary>

| Época | Punto | z = wx + b | y | δ = (y − t)y(1 − y) | w nuevo = w − 2δx | b nuevo = b − 2δ |
|---|---|---|---|---|---|---|
| 1 | P1 (1, 1) | 0 | 0.5 | −0.125 | 0.25 | 0.25 |
| 1 | P2 (−1, 0) | 0 | 0.5 | +0.125 | 0.5 | 0 |
| 2 | P1 (1, 1) | 0.5 | 0.6225 | −0.0887 | 0.6774 | 0.1774 |
| 2 | P2 (−1, 0) | −0.5 | 0.3775 | +0.0887 | 0.8549 | 0 |

(En P2, x = −1: w − 2·(0.125)·(−1) = w + 0.25. Con redondeo a 4 decimales en cada paso sale 0.8548; el valor exacto es 0.8549.)

**Error:** en la época 1 cada punto tenía L = 0.125; durante la época 2 (antes de actualizar), L = ½(0.3775)² ≈ **0.0713** para cada uno. Con los pesos **finales** (w ≈ 0.855, b = 0): y(P1) = σ(0.855) ≈ 0.7016 y y(P2) ≈ 0.2984, así que L ≈ **0.0445** para cada punto. El error baja en cada época.

**b vuelve a 0 al final de cada época:** los datos son simétricos respecto a x = 0 y la sigmoide también (σ(−z) = 1 − σ(z)). Por eso δ(P2) = −δ(P1): las correcciones de b se cancelan, mientras que las de w se suman (porque x cambia de signo). La frontera y = 0.5 se queda en x = 0, justo entre los dos puntos.

**EN:** "With online updates, each point gives δ = (y − t)·y(1 − y) and the update w ← w − ηδx, b ← b − ηδ. After two epochs w ≈ 0.855 and b = 0: the two points are symmetric about 0, so their bias updates cancel while their weight updates add up. The loss of each point falls from 0.125 to about 0.045."
</details>

## Problem 5 — Luger's ±1 rule for comparison

c = 0.5, threshold t = 0.5, w = (1, 1). Point x = (1, −1) with desired output d = +1. Compute Σxᵢwᵢ, the output (±1), d − output and Δw = c(d − output)x. What would the error be with the 0/1 convention?

> *En español:* La regla de Luger con salidas ±1 y umbral t (¡aquí t es el umbral, no la respuesta correcta!).

<details><summary>Solución</summary>

Σxᵢwᵢ = 1·1 + (−1)·1 = **0** < 0.5 → salida **−1**. Error d − salida = 1 − (−1) = **2**. Δw = 0.5·2·(1, −1) = **(1, −1)** → w = **(2, 0)**. Comprobación: Σ = 2 ≥ 0.5 → **+1**, ahora acierta.
Con la convención 0/1 el error valdría **1**, no 2: con la misma tasa, la regla ±1 da **el doble de paso**. Siempre di qué convención usas ([errata](errata.md) #14).

**EN:** "In Luger's version outputs are ±1, so the error d − sign(Σxw) is 0 or ±2. Here the output is −1 but d = +1, so Δw = c·2·x = (1, −1) and w becomes (2, 0)."
</details>

## Errores comunes y tips de examen

- **δ de la oculta lleva el peso de salida:** δⱼ = δₒ·**vⱼ**·hⱼ(1 − hⱼ). Si vⱼ es negativo, el signo de δⱼ se invierte.
- **Gradiente = δ × lo que entra a ese peso:** xᵢ para la capa oculta, hⱼ para la de salida, 1 para los sesgos. Si la entrada es 0, el gradiente es 0.
- **Pesos viejos:** δⱼ se calcula con el vⱼ **viejo**; todo se actualiza junto al final.
- **x₁² + x₂² no sirve para XOR con entradas 0/1** (x² = x) ni con ±1 (vale siempre 2). La característica de XOR es **x₁x₂**. x₁² + x₂² sirve para datos reales con forma de círculo.
- **XOR con capa oculta = OR y no AND.** Es una forma rápida de dar pesos que funcionan si te piden "diseña una red que calcule XOR".
- **Clásico vs. sigmoide:** el clásico solo aprende cuando falla; la sigmoide siempre, escalada por y(1 − y).
- **Luger:** t es el umbral, d la salida deseada, y el error vale 0 o ±2.

## Relacionado

- [Practice — computing gradients (S1)](practice-unit-5-gradients.md)
- [Neural Networks](../concepts/neural-networks.md)
- [Gradient Descent](../concepts/gradient-descent.md)
- [GA-trained perceptron](../sources/code-class-ga-perceptron.md) (la característica x1² + x2² con datos reales)
- [Study plan — second test](study-plan-test-2.md)
- [Errata](errata.md) (convenciones 0/1 y ±1)

## Fuentes

- [Slides 07](../sources/slides-07-introduction-to-machine-learning.md), slides 7–9 (perceptrón, regla de Luger, XOR) y 11–12 (red 2-2-1 como grafo, AIMA Fig. 22.3).
- [Luger 6e](../sources/book-luger-ai.md) §11.2.1, pp. 458–459.
- [GA-trained perceptron](../sources/code-class-ga-perceptron.md) (`ga_perceptron2d.py`).
- [AIMA 4e](../sources/book-russell-norvig-aima.md) cap. 21–22 (backpropagation; complemento, capítulos aún no ingestados).
