---
title: Practice problems — Unit 5 (GA for the perceptron and composite exercises)
type: study
tags: [study, practice, genetic-algorithms, neural-networks, perceptron, gradient-descent, cross-entropy, probability, test-2]
sources: [code-class-ga-perceptron, slides-07-introduction-to-machine-learning, slides-04-optimization, slides-genai-01-bayes-generative-discriminative, book-russell-norvig-aima]
updated: 2026-12-08
---
# Practice problems — Unit 5: GA for the perceptron and composite exercises (Problemas de práctica — GA para el perceptrón y ejercicios compuestos)

> **Summary (EN):** Session S4 of the [second-test study plan](study-plan-test-2.md). It uses the class code that trains a perceptron with a genetic algorithm ([GA perceptron](../sources/code-class-ga-perceptron.md)): 24-bit chromosomes for (w1, w2, b), sign-magnitude genes divided by 3, fitness = number of misclassified points, truncation selection with elitism, one-point crossover and bit-flip mutation. Seven hand exercises: encode/decode, fitness, one full generation, why the error count has no useful gradient, a 32-bit GA with the feature x1² + x2² (circular boundary), a sigmoid neuron with cross-entropy read as a probability, and the sigmoid as a Bayes posterior. Every number was checked with code.

> **En palabras simples (ES):** El GA no necesita derivadas: solo prueba muchos juegos de pesos, se queda con los que se equivocan menos y los mezcla. Para eso cada juego de pesos se escribe como una tira de bits (cromosoma). El descenso de gradiente, en cambio, necesita una función suave; por eso cambia el escalón por la sigmoide y "contar errores" por la entropía cruzada, y entonces la salida se puede leer como una probabilidad.

## Repaso: qué significa cada cosa

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| cromosoma / individuo | una tira de bits que guarda un juego completo de pesos | chromosome / individual |
| gen | 8 bits seguidos que guardan **un** número (w1, w2 o b) | gene |
| bit de signo | el primer bit del gen: 1 = negativo, 0 = positivo | sign bit |
| magnitud | los otros 7 bits leídos como número binario (0 a 127) | magnitude |
| SCALE = 3 | se divide la magnitud entre 3, así los pesos van de −42.33 a +42.33 en pasos de 1/3 | scale |
| z = w1·x1 + w2·x2 + b | la suma ponderada del perceptrón | weighted sum |
| predecir | responde **1 si z ≥ 0** y 0 si no (¡ojo: ≥, no >!) | step prediction |
| aptitud (fitness) | **número de puntos mal clasificados**; se **minimiza** | fitness (to minimize) |
| K | cuántos de los mejores sobreviven (en clase K = 20 de 100) | truncation size |
| p_m | probabilidad de voltear cada bit (en clase 0.08) | mutation rate |

**Cómo se lee un gen** (signo y magnitud, igual que en la tarea GA de la Unidad 4):

```
gen = s m6 m5 m4 m3 m2 m1 m0      (m = bits de magnitud, de 64 a 1)
valor = (−1 si s = 1, +1 si s = 0) × (64·m6 + 32·m5 + 16·m4 + 8·m3 + 4·m2 + 2·m1 + 1·m0) / 3
```

Ejemplo: `1 0000110` → signo −, magnitud 4 + 2 = 6 → valor = −6/3 = **−2**.

**El bucle del GA de clase** (una generación = una época):
1. Calcular la aptitud (errores) de cada individuo.
2. Ordenar y quedarse con los **K mejores** (selección por truncamiento).
3. Esos K pasan **intactos** (elitismo).
4. Rellenar: dos padres al azar entre los K → **cruce de un punto** → **mutación bit a bit** de cada hijo.

## Datos del ejercicio (se usan en los problemas 1–4)

Seis puntos, clase 1 = "arriba", clase 0 = "abajo":

| Punto | x1 | x2 | clase t |
|---|---|---|---|
| P1 | 1 | 1 | 0 |
| P2 | 2 | 1 | 0 |
| P3 | 1 | 3 | 1 |
| P4 | 3 | 3 | 1 |
| P5 | 3 | 1 | 0 |
| P6 | 2 | 2 | 1 |

## Problem 1 — Encode and decode a 24-bit chromosome

Class code: 3 genes of 8 bits (w1, w2, b), sign-magnitude, divided by SCALE = 3. (a) Encode (w1, w2, b) = (0, 1, −2). (b) Decode B = `00000011 00000011 10000110`. (c) Can the GA represent w = 0.5? How many different values can one gene take, and why is that one fewer than 2⁸ = 256?

> *En español:* (a) Codifica (0, 1, −2) en 24 bits. (b) Decodifica B. (c) ¿Puede el GA representar w = 0.5? ¿Cuántos valores distintos puede tomar un gen y por qué no son 256?

<details><summary>Solución</summary>

(a) Para codificar se multiplica por 3 y se escribe la magnitud en 7 bits:
- w1 = 0 → magnitud 0 → `0 0000000`
- w2 = 1 → magnitud 3 = 2 + 1 → `0 0000011`
- b = −2 → magnitud 6 = 4 + 2, signo − → `1 0000110`

Cromosoma: **`00000000 00000011 10000110`**.

(b) `0 0000011` → +3/3 = **w1 = 1**; `0 0000011` → **w2 = 1**; `1 0000110` → −6/3 = **b = −2**. B = **(1, 1, −2)**: la recta x1 + x2 = 2.

(c) **No.** Solo existen múltiplos de 1/3 (…, 0.33, 0.67, 1, …): 0.5 = 1.5/3 no tiene magnitud entera. El GA tendría que conformarse con 0.33 o 0.67. Un gen tiene 256 tiras distintas pero **255 valores**, porque `0 0000000` y `1 0000000` valen los dos 0 (dos ceros: +0 y −0).

**EN:** "Each gene is sign-magnitude: the first bit is the sign and the other 7 bits are a binary number from 0 to 127, divided by 3. So (0, 1, −2) is 00000000 00000011 10000110. Only multiples of 1/3 between −42.33 and 42.33 can be represented, so 0.5 cannot."
</details>

## Problem 2 — Fitness: count the misclassified points

Population of four 24-bit individuals. Decode each one and compute its fitness (errors on the six points; predict 1 if z ≥ 0).

| Individual | Chromosome |
|---|---|
| A | `00000000 00000011 00000011` |
| B | `00000011 00000011 10000110` |
| C | `00000000 10000011 00000110` |
| D | `00000000 10000011 00000011` |

> *En español:* Decodifica los cuatro individuos y cuenta cuántos de los seis puntos clasifica mal cada uno. Cuidado con z = 0.

<details><summary>Solución</summary>

Decodificados: A = (0, 1, 1), B = (1, 1, −2), C = (0, −1, 2), D = (0, −1, 1).

| Punto (t) | z_A = x2 + 1 | z_B = x1 + x2 − 2 | z_C = −x2 + 2 | z_D = −x2 + 1 |
|---|---|---|---|---|
| P1 (0) | 2 → 1 ✗ | **0 → 1 ✗** | 1 → 1 ✗ | 0 → 1 ✗ |
| P2 (0) | 2 → 1 ✗ | 1 → 1 ✗ | 1 → 1 ✗ | 0 → 1 ✗ |
| P3 (1) | 4 → 1 ✓ | 2 → 1 ✓ | −1 → 0 ✗ | −2 → 0 ✗ |
| P4 (1) | 4 → 1 ✓ | 4 → 1 ✓ | −1 → 0 ✗ | −2 → 0 ✗ |
| P5 (0) | 2 → 1 ✗ | 2 → 1 ✗ | 1 → 1 ✗ | 0 → 1 ✗ |
| P6 (1) | 3 → 1 ✓ | 2 → 1 ✓ | 0 → 1 ✓ | −1 → 0 ✗ |
| **Aptitud (errores)** | **3** | **3** | **5** | **6** |

A dice "1" a todo (z siempre positivo): acierta los tres de clase 1 y falla los tres de clase 0. En B, P1 da **z = 0**, y como la regla es z ≥ 0 la respuesta es 1: error. D está "al revés": su recta tiene la dirección contraria y falla los seis.

**EN:** "Fitness is the number of misclassified points, so lower is better. Decoding gives A = (0, 1, 1), B = (1, 1, −2), C = (0, −1, 2), D = (0, −1, 1), with 3, 3, 5 and 6 errors. Points with z = 0 are predicted as class 1."
</details>

## Problem 3 — One generation by hand

Same population, but with K = 2 (instead of 20) and a new population of 4. (a) Which individuals survive by truncation + elitism? (b) Cross A × B with one-point crossover at point 16 (after the second gene): write both children and decode them. (c) Mutation flips bits 16 and 21 of child 2 (bits are numbered 0–23). Write the mutated child, decode it and compute its fitness. (d) Write the new population with its fitness. How did the best error and the average error change? (e) With 24 bits and p_m = 0.08, how many bits flip per child on average? What is the probability that a child has no mutation at all?

> *En español:* Una generación completa con K = 2. (a) ¿Quiénes sobreviven? (b) Cruce de un punto en el punto 16. (c) Mutación de los bits 16 y 21 del hijo 2. (d) Población nueva: ¿mejoró? (e) ¿Cuántos bits cambian en promedio por hijo?

<details><summary>Solución</summary>

(a) Se ordena por errores: A (3), B (3), C (5), D (6). Con K = 2 sobreviven **A y B** y pasan intactos a la nueva generación (elitismo). C y D desaparecen.

(b) El punto 16 corta justo antes del gen de b:

```
A = 00000000 00000011 | 00000011        B = 00000011 00000011 | 10000110
hijo 1 = A[:16] + B[16:] = 00000000 00000011 10000110  → (0, 1, −2)
hijo 2 = B[:16] + A[16:] = 00000011 00000011 00000011  → (1, 1, 1)
```

El hijo 1 tomó **w1 = 0 de A** y **b = −2 de B**: la recta x2 = 2, que clasifica bien **los seis** puntos (**0 errores**). El hijo 2 tomó lo peor de cada uno: z = x1 + x2 + 1 siempre positivo → dice 1 a todo → **3 errores**.

(c) Hijo 2 = `00000011 00000011 00000011`. El bit 16 es el **signo** de b (0 → 1) y el bit 21 es el bit que vale **4** dentro del gen de b (0 → 1):

```
gen de b antes:   0 0000011  → +3/3 = +1
gen de b después: 1 0000111  → −7/3 = −2.33
hijo 2 mutado = 00000011 00000011 10000111 → (1, 1, −2.33)
```

z = x1 + x2 − 2.33: P1 = −0.33 → 0 ✓, P2 = 0.67 → 1 ✗, P3 = 1.67 ✓, P4 = 3.67 ✓, P5 = 1.67 → 1 ✗, P6 = 1.67 ✓ → **2 errores**. La mutación lo mejoró (3 → 2): bajar b de −2 a −2.33 dejó P1 de su lado correcto.

(d)

| Nueva población | Pesos | Errores |
|---|---|---|
| A (élite) | (0, 1, 1) | 3 |
| B (élite) | (1, 1, −2) | 3 |
| hijo 1 | (0, 1, −2) | **0** |
| hijo 2 mutado | (1, 1, −2.33) | 2 |

Mejor error: **3 → 0**. Promedio: (3 + 3 + 5 + 6)/4 = **4.25 → 2.0** (8/4). Gracias al elitismo el mejor error **nunca puede subir** de una generación a la siguiente.

(e) Bits que cambian en promedio = L·p_m = 24 · 0.08 = **1.92** (por eso aquí mutaron 2). Probabilidad de que no cambie ninguno = (1 − 0.08)²⁴ = 0.92²⁴ ≈ **0.135** (13.5 %).

**EN:** "Truncation with K = 2 keeps A and B unchanged (elitism). One-point crossover at bit 16 swaps the bias genes: child 1 = (0, 1, −2), which classifies all six points correctly, and child 2 = (1, 1, 1). Flipping bits 16 and 21 of child 2 turns its bias gene into 1 0000111 = −7/3, giving 2 errors. The best error drops from 3 to 0 and, thanks to elitism, it can never increase. On average 24 · 0.08 = 1.92 bits flip per child."
</details>

## Problem 4 — GA vs. gradient descent: why counting errors has no useful gradient

Fix w1 = w2 = 1 and vary only b. The number of errors E(b) on the six points is:

| b | −1.5 | −1.9 | −2 | −2.1 | −2.5 | −3 | −3.4 | −4 | −4.1 |
|---|---|---|---|---|---|---|---|---|---|
| E(b) | 3 | 3 | 3 | 2 | 2 | 2 | 1 | 1 | 2 |

(a) What is dE/db at b = −2.5? And at b = −2 → −2.1? What would gradient descent do starting from b = −2.5? (b) Why does the GA not care? (c) What must change in the perceptron so that gradient descent can train it? (d) For each case say GA or gradient descent: (i) a 2-2-1 sigmoid network with squared error; (ii) a perceptron with step output and fitness = errors; (iii) choosing which 10 of 50 features to use; (iv) a function with many local minima and no formula for its derivative.

> *En español:* La función "número de errores" contra b. (a) ¿Cuánto vale su derivada? ¿Qué haría el descenso de gradiente? (b) ¿Por qué al GA no le importa? (c) ¿Qué hay que cambiar para usar gradiente? (d) ¿GA o gradiente en cada caso?

<details><summary>Solución</summary>

(a) E(b) es una **escalera**: plana entre saltos. En b = −2.5, mover b un poquito no cambia ningún error → **dE/db = 0**. Entre −2 y −2.1 hay un **salto** (3 → 2): ahí la derivada **no existe**. El descenso de gradiente hace b ← b − η·0 = b: **se queda quieto para siempre**, aunque b = −3.4 sea mejor. La derivada no dice "hacia dónde mejora".

(b) El GA solo **evalúa** E (cuenta errores) y compara: "¿este individuo tiene menos errores que aquel?". No necesita pendientes, así que una función escalera, con saltos o con muchos mínimos locales no le molesta.

(c) Cambiar el **escalón por la sigmoide** (salida suave entre 0 y 1) y "contar errores" por una **pérdida suave**: error al cuadrado o, mejor, **entropía cruzada**. Así cada pequeño cambio en w mueve un poco la pérdida y la derivada dice hacia dónde ir (Problema 6). Eso es la regresión logística / la neurona sigmoide de S1 y S2.

(d) (i) **Gradiente** (backprop): es derivable y tiene muchos pesos; el gradiente es mucho más rápido. (ii) **GA** (o la regla clásica del perceptrón): el escalón no es derivable. (iii) **GA**: es una elección discreta (un bit por característica: usar / no usar), no hay derivada. (iv) **GA** (o PSO / SA): sin derivada y con muchos mínimos locales, la población explora varias zonas a la vez.

| | Descenso de gradiente | GA |
|---|---|---|
| Necesita | función **derivable** | solo poder **evaluar** la aptitud |
| Usa | la pendiente en un punto | una población que se selecciona, cruza y muta |
| Rapidez | muy rápido si hay gradiente | lento: muchas evaluaciones por generación |
| Mínimos locales | se puede quedar atrapado | explora varias zonas a la vez |
| Ejemplo del curso | f(x, y) = (x+2)² + (y−2)² + 10, backprop | perceptrón de clase, tarea GA |

**EN:** "The error count is a step function of the weights: it is flat almost everywhere, so its gradient is zero, and it jumps where a point changes side, so there the gradient does not exist. Gradient descent would never move. A GA only needs to evaluate and compare fitness values, so it works with non-differentiable, discrete or multimodal objectives. To use gradient descent we replace the step with a sigmoid and the error count with a smooth loss such as cross-entropy."
</details>

## Problem 5 — Composite: GA + non-linear perceptron (feature x1² + x2²)

Part 2 of `ga_perceptron2d.py`: x3 = x1² + x2², 4 genes = **32 bits** (w1, w2, w3, b), z = w1x1 + w2x2 + w3x3 + b, predict 1 if z ≥ 0. Data: class 1 = (0,0), (1,1), (2,0), (0,−1), (2,−1); class 0 = (2,2), (−3,0), (0,3), (0,−3), (3,−1).
Parents: P = `00000000 00000000 10000011 00001100`, Q = `00001001 00000000 10000011 00001111`.
(a) Decode P and Q. (b) Compute x3 for each point and the fitness of P and Q. (c) Cross at point 24 (before the b gene): decode child 1 = P[:24] + Q[24:] and compute its fitness. What shape is its decision boundary in the (x1, x2) plane? (d) Why can no 24-bit chromosome (a straight line, without x3) reach 0 errors here?

> *En español:* El GA de clase con la característica x3 = x1² + x2² (32 bits). (a) Decodifica. (b) Calcula x3 y los errores de P y Q. (c) Cruza en el punto 24 y evalúa al hijo: ¿qué figura es su frontera? (d) ¿Por qué ninguna recta llega a 0 errores?

<details><summary>Solución</summary>

(a) P: `00000000` = 0, `00000000` = 0, `1 0000011` = −1, `0 0001100` = 12/3 = 4 → **P = (0, 0, −1, 4)**, z = 4 − x3.
Q: `0 0001001` = 9/3 = 3, 0, −1, `0 0001111` = 15/3 = 5 → **Q = (3, 0, −1, 5)**, z = 3x1 − x3 + 5.

(b)

| Punto (t) | x3 | z_P = 4 − x3 | z_Q = 3x1 − x3 + 5 |
|---|---|---|---|
| (0, 0) (1) | 0 | 4 ✓ | 5 ✓ |
| (1, 1) (1) | 2 | 2 ✓ | 6 ✓ |
| (2, 0) (1) | 4 | **0 → 1** ✓ | 7 ✓ |
| (0, −1) (1) | 1 | 3 ✓ | 4 ✓ |
| (2, −1) (1) | 5 | −1 → 0 ✗ | 6 ✓ |
| (2, 2) (0) | 8 | −4 ✓ | 3 → 1 ✗ |
| (−3, 0) (0) | 9 | −5 ✓ | −13 ✓ |
| (0, 3) (0) | 9 | −5 ✓ | −4 ✓ |
| (0, −3) (0) | 9 | −5 ✓ | −4 ✓ |
| (3, −1) (0) | 10 | −6 ✓ | 4 → 1 ✗ |
| **Errores** | | **1** | **2** |

(c) Hijo 1 = genes w1, w2, w3 de P + gen b de Q = **(0, 0, −1, 5)**, z = 5 − (x1² + x2²). Los de clase 1 tienen x3 ≤ 5 → z ≥ 0 → 1 ✓ (el punto (2, −1) da **z = 0 → 1**, justo en el borde); los de clase 0 tienen x3 ≥ 8 → z < 0 → 0 ✓. **0 errores.**
Frontera: z = 0 ⇔ x1² + x2² = 5, un **círculo** de centro (0, 0) y radio √5 ≈ 2.24. Adentro (y en el borde) = clase 1; afuera = clase 0. P tenía el círculo de radio 2 (√4), un poco chico, y por eso dejaba afuera a (2, −1).

(d) Los cinco puntos de clase 0 rodean a los de clase 1: los de clase 1 quedan **dentro** del polígono que forman los de clase 0. Cualquier recta que deje un punto de clase 1 de su lado "1" deja también de ese lado al menos una esquina del polígono (un punto de clase 0). Así que una recta comete **al menos 1 error** (una búsqueda por computadora con pesos entre −10 y 10, en pasos de 1/3, no bajó de 2 errores). Con x3 el problema se vuelve separable por un **plano** en 3-D, que en 2-D es un **círculo**.

**EN:** "With the feature x3 = x1² + x2², each chromosome has 4 genes (32 bits). Child 1 = (0, 0, −1, 5) gives z = 5 − (x1² + x2²), a circular boundary of radius √5 that classifies all ten points correctly. The class-1 points lie inside the polygon of the class-0 points, so no straight line (24-bit chromosome) can separate them; the extra feature makes the data linearly separable in 3-D."
</details>

## Problem 6 — Composite: gradient + probability (sigmoid neuron with cross-entropy)

Sigmoid neuron y = σ(w1x1 + w2x2 + b), read as **y = P(class 1 | x)**. Loss = cross-entropy L = −[t ln y + (1 − t) ln(1 − y)]. Start w = (1, −1), b = 0, η = 1. Point x = (2, 1) with t = 0.
(a) z, y. What does y mean in words? Which class would the step perceptron predict? (b) L. (c) δ = y − t, the three gradients and the update. (d) New y and new L. (e) Compare δ with the squared-error δ = (y − t)·y(1 − y). (f) Two points: the model gives y = 0.9 to a point with t = 1 and y = 0.4 to a point with t = 0. Compute the probability that the model gives to both correct labels, and check that −ln of it equals the sum of the two cross-entropies.
(σ(1) = 0.7311, σ(−3.386) = 0.0327; ln 0.2689 = −1.3133, ln 0.9 = −0.1054, ln 0.6 = −0.5108.)

> *En español:* Neurona sigmoide con entropía cruzada, leyendo la salida como probabilidad. (a) Pasada hacia adelante y qué significa y. (b) La pérdida. (c) Gradientes y actualización. (d) ¿Bajó? (e) Compárala con el error al cuadrado. (f) Probabilidad de dos etiquetas correctas.

<details><summary>Solución</summary>

(a) z = 1·2 + (−1)·1 + 0 = **1** → y = σ(1) = **0.7311**. Significa: "el modelo cree que hay un **73 % de probabilidad** de que este punto sea de clase 1" (y 27 % de que sea de clase 0). El perceptrón escalón diría **1** (z = 1 ≥ 0): σ(z) ≥ 0.5 ⇔ z ≥ 0, así que la sigmoide decide igual que el escalón, pero además dice **qué tan seguro** está. Aquí se equivoca (t = 0).

(b) Como t = 0, solo queda el segundo término: L = −ln(1 − y) = −ln(0.2689) = **1.3133**. Se lee: "menos el logaritmo de la probabilidad que el modelo le dio a la respuesta correcta" (0.2689).

(c) Con entropía cruzada, el factor y(1 − y) de la sigmoide se cancela: δ = y − t = **0.7311**.
∂L/∂w1 = δ·x1 = 0.7311·2 = **1.4621**; ∂L/∂w2 = δ·x2 = **0.7311**; ∂L/∂b = δ = **0.7311**.
Nuevos (peso nuevo = peso viejo − 1·gradiente): w1 = 1 − 1.4621 = **−0.4621**; w2 = −1 − 0.7311 = **−1.7311**; b = 0 − 0.7311 = **−0.7311**.

(d) z = −0.4621·2 − 1.7311·1 − 0.7311 = **−3.386** → y = **0.0327** (ahora cree 97 % que es clase 0, correcto). L = −ln(0.9673) = **0.0333**. La pérdida bajó de 1.313 a 0.033.

(e) Con error al cuadrado: δ = 0.7311 · 0.7311 · 0.2689 = **0.1437**, unas 5 veces más chico. Peor aún: si la neurona estuviera muy segura y equivocada (y = 0.99, t = 0), con error al cuadrado δ = 0.99·0.99·0.01 ≈ **0.0098** (casi no aprende, la sigmoide está "saturada"), mientras que con entropía cruzada δ = **0.99** y L = −ln(0.01) = **4.6**. La entropía cruzada castiga fuerte al que está seguro y se equivoca.

(f) Probabilidad de las dos etiquetas correctas (los puntos son independientes, se multiplica): P = 0.9 · (1 − 0.4) = 0.9 · 0.6 = **0.54**. −ln(0.54) = **0.6162**. Suma de entropías cruzadas: −ln 0.9 − ln 0.6 = 0.1054 + 0.5108 = **0.6162**. Iguales: **minimizar la entropía cruzada = maximizar la probabilidad de los datos** (máxima verosimilitud), porque el logaritmo convierte el producto en suma.

**EN:** "The sigmoid output is read as P(class 1 | x): here z = 1, so y = 0.731, a 73 % belief in class 1, but the true class is 0. The cross-entropy is −ln(1 − y) = 1.313. With cross-entropy the sigmoid slope cancels and δ = y − t = 0.731, so ∂L/∂w = δx = (1.462, 0.731) and ∂L/∂b = 0.731. After one step y = 0.033 and the loss is 0.033. Minimizing the summed cross-entropy is the same as maximizing the probability of the data, because −ln of a product is a sum of −ln terms."
</details>

## Problem 7 — Bonus: the sigmoid is Bayes' theorem in disguise

An e-mail filter: P(spam) = 0.2; the word "gratis" appears in 60 % of spam and in 10 % of normal e-mail. (a) Use Bayes to compute P(spam | "gratis"). (b) Compute the log-odds z = ln[P(gratis | spam)·P(spam) / (P(gratis | no spam)·P(no spam))] and σ(z). (c) What does this say about the z of a sigmoid neuron? (ln 1.5 = 0.405, σ(0.405) = 0.6.)

> *En español:* (a) Bayes para P(spam | "gratis"). (b) El logaritmo de la razón de probabilidades y su sigmoide. (c) ¿Qué significa z en una neurona sigmoide?

<details><summary>Solución</summary>

(a) Numerador: P(gratis | spam)·P(spam) = 0.6 · 0.2 = **0.12**. El otro caso: P(gratis | no spam)·P(no spam) = 0.1 · 0.8 = **0.08**. P(spam | gratis) = 0.12 / (0.12 + 0.08) = **0.6**.

(b) z = ln(0.12 / 0.08) = ln 1.5 = **0.405**; σ(0.405) = **0.6**. Da **lo mismo** que Bayes.

(c) σ(z) = 1/(1 + e^(−z)) con z = ln(a/b) da a/(a + b), que es justo la fórmula de Bayes con dos clases. Entonces la z de una neurona sigmoide es el **log-odds** (logaritmo de "cuántas veces más probable es la clase 1 que la 0") y σ lo convierte en la probabilidad posterior. Por eso la regresión logística es el "gemelo discriminativo" de Naive Bayes: aprende z directamente en vez de contar P(x | clase) (complemento: Bishop §4.2 / conocimiento general; ver [Generative vs. Discriminative](../concepts/generative-vs-discriminative-models.md)).

**EN:** "By Bayes, P(spam | word) = 0.12 / (0.12 + 0.08) = 0.6. The log-odds are ln(0.12/0.08) = 0.405 and σ(0.405) = 0.6, the same number. For two classes the posterior is the sigmoid of the log-odds, so the weighted sum z of a sigmoid neuron can be read as log-odds, and its output as a posterior probability."
</details>

## Errores comunes y tips de examen

- **Signo-magnitud, no complemento a dos:** el primer bit es solo el signo; la magnitud son los 7 bits restantes. Y **no olvides dividir entre 3**.
- **z = 0 cuenta como clase 1** en el código de clase (`if z >= 0`). Revisa siempre los empates.
- **La aptitud se minimiza** (errores). Si te piden ruleta, primero hay que convertirla en algo que se maximiza, por ejemplo N − errores o 1/(1 + errores).
- **El cruce en el límite de un gen** (punto 8, 16 o 24) intercambia pesos enteros; en otro punto parte un número en dos y crea valores nuevos.
- **Elitismo:** el mejor error nunca sube. Sin elitismo sí podría subir.
- **Contar errores no tiene gradiente útil:** es una escalera (derivada 0 o no existe). Por eso el GA, o escalón → sigmoide + entropía cruzada.
- **Con entropía cruzada δ = y − t** (sin y(1 − y)); con error al cuadrado δ = (y − t)·y(1 − y). Di siempre qué pérdida usas.
- **y de la sigmoide = P(clase 1 | x)**; z = log-odds; y ≥ 0.5 ⇔ z ≥ 0 (misma decisión que el escalón).
- **x1² + x2² sirve para datos reales en círculo**, no para XOR con 0/1 (ver [S2](practice-unit-5-nonlinear-perceptron.md)).

## Relacionado

- [GA-trained perceptron (código de clase)](../sources/code-class-ga-perceptron.md)
- [Genetic Algorithms](../concepts/genetic-algorithms.md) · [EA Selection](../concepts/ea-selection-and-population-management.md) · [EA Representation](../concepts/ea-representation-and-variation.md)
- [Neural Networks](../concepts/neural-networks.md) · [Gradient Descent](../concepts/gradient-descent.md)
- [Probability Basics](../concepts/probability-basics.md) · [Bayes' Theorem](../concepts/bayes-theorem.md) · [Generative vs. Discriminative](../concepts/generative-vs-discriminative-models.md)
- [Practice — computing gradients (S1)](practice-unit-5-gradients.md) · [Practice — non-linear perceptron (S2)](practice-unit-5-nonlinear-perceptron.md) · [Practice — Unit 4 (GA de la primera prueba)](practice-unit-4-optimization.md)
- [Study plan — second test](study-plan-test-2.md)

## Fuentes

- [GA-trained perceptron](../sources/code-class-ga-perceptron.md): `ga_perceptron.py` (24 bits, `bits_to_number`, `decode`, `predecir` con z ≥ 0, `fitness` = errores, truncamiento K = 20, elitismo, cruce de un punto, mutación 0.08) y `ga_perceptron2d.py` parte 2 (x3 = x1² + x2², 32 bits). Los datos de los ejercicios son inventados (los CSV de clase no están en el repositorio).
- [Slides 04](../sources/slides-04-optimization.md) (GA y descenso de gradiente) y [Practice — Unit 4](practice-unit-4-optimization.md), problemas 4–6 y 9 (mismo nivel).
- [Slides 07](../sources/slides-07-introduction-to-machine-learning.md) (perceptrón).
- [Slides GenAI 01](../sources/slides-genai-01-bayes-generative-discriminative.md), pp. 6–13 (Bayes, generativo vs. discriminativo, −log de la probabilidad como pérdida).
- Entropía cruzada, δ = y − t y sigmoide = posterior de Bayes: complemento, [AIMA 4e](../sources/book-russell-norvig-aima.md) cap. 21 / Bishop §4.2 / conocimiento general.
