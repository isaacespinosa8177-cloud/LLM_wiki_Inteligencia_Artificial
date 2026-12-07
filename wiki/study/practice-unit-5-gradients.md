---
title: Practice problems — Unit 5 (Computing gradients for the non-linear perceptron)
type: study
tags: [study, practice, gradient-descent, neural-networks, sigmoid, backpropagation, test-2]
sources: [code-class-optimization, code-class-ga-perceptron, slides-07-introduction-to-machine-learning, book-russell-norvig-aima]
updated: 2026-12-07
---
# Practice problems — Unit 5: Computing gradients (Problemas de práctica — calcular gradientes)

> **Summary (EN):** Session S1 of the [second-test study plan](study-plan-test-2.md). Hand-calculation exercises on the chain rule and one gradient-descent step for the three possible meanings of "non-linear perceptron": a single sigmoid neuron, a tiny two-layer network (1-1-1) and a neuron with the non-linear feature x1² + x2². Isaac solved all four correctly on 2026-12-07; every number was checked with code. The full 2-2-1 network with backpropagation is left for session S2.

> **En palabras simples (ES):** Para entrenar una neurona con descenso de gradiente hay que saber cuánto cambia el error si mueves cada peso. Eso se calcula multiplicando las derivadas de cada eslabón de la cadena (regla de la cadena). Con la sigmoide y el error al cuadrado casi todo se reduce a una fórmula: δ = (y − t)·y(1 − y), y el gradiente de cada peso es δ por lo que entra a ese peso.

## Repaso: qué significa cada cosa

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| x | entrada (un número del dato) | input |
| w, b | peso y sesgo | weight, bias |
| z = w·x + b | la suma ponderada antes de la activación | weighted sum (pre-activation) |
| σ(z) = 1/(1 + e^(−z)) | la sigmoide: aplasta z a un número entre 0 y 1 | sigmoid |
| y = σ(z) | la salida de la neurona | output |
| t | la respuesta correcta | target |
| L = ½(y − t)² | el error al cuadrado (el ½ simplifica la derivada) | squared-error loss |
| η (eta) | la tasa de aprendizaje (tamaño del paso) | learning rate |
| δ (delta) | la "señal de error" de una neurona: ∂L/∂z | error signal |

**Las tres derivadas que se multiplican (regla de la cadena):**
- ∂L/∂y = **y − t** (lo que te equivocaste).
- ∂y/∂z = **σ′(z) = y(1 − y)** ("salida por uno menos la salida"; si y = 0.5, vale 0.25).
- ∂z/∂w = **x** (la entrada de ese peso) y ∂z/∂b = **1**.

Juntas: **δ = (y − t)·y(1 − y)**, **∂L/∂w = δ·x**, **∂L/∂b = δ**, y la actualización **w ← w − η·∂L/∂w**.
Con entropía cruzada (L = −[t ln y + (1 − t) ln(1 − y)]) el factor y(1 − y) se cancela y queda **δ = y − t** (complemento: AIMA cap. 21 / conocimiento general).

**Tabla de sigmoides** (para no usar calculadora):

| z | −2 | −1 | −0.5 | 0 | 0.5 | 0.75 | 0.875 | 1 | 2 |
|---|---|---|---|---|---|---|---|---|---|
| σ(z) | 0.1192 | 0.2689 | 0.3775 | 0.5 | 0.6225 | 0.6792 | 0.7058 | 0.7311 | 0.8808 |

## Problem 1 — Chain rule warm-up

f(w) = (3w − 1)². Start at w = 1 with η = 0.05. (a) Compute df/dw with the chain rule. (b) Take one gradient step; give f before and after.

> *En español:* f(w) = (3w − 1)². Empieza en w = 1 con η = 0.05. (a) Calcula df/dw con la regla de la cadena. (b) Da un paso de gradiente y da f antes y después.

<details><summary>Solución</summary>

(a) Llama u = 3w − 1, así f = u². df/dw = df/du · du/dw = 2u · 3 = **6(3w − 1)**.
(b) En w = 1: df/dw = 6·2 = **12**. w nuevo = 1 − 0.05·12 = **0.4**. f(1) = **4**, f(0.4) = (0.2)² = **0.04**. El mínimo está en w = 1/3: se acercó mucho en un solo paso.

**EN:** "By the chain rule, df/dw = 2(3w − 1)·3 = 6(3w − 1), which is 12 at w = 1. The update w ← 1 − 0.05·12 = 0.4 lowers f from 4 to 0.04."
</details>

## Problem 2 — One sigmoid neuron (interpretation 1)

x = (1, 2), w = (0.5, −0.25), b = 0, t = 1, η = 1, L = ½(y − t)². (a) Forward pass: z and y. (b) δ, ∂L/∂w₁, ∂L/∂w₂, ∂L/∂b. (c) Update w and b. (d) New y and L: did the error go down? (Bonus: redo (b) with cross-entropy.)

> *En español:* Una neurona sigmoide con x = (1, 2), w = (0.5, −0.25), b = 0, t = 1, η = 1 y error al cuadrado. (a) Pasada hacia adelante. (b) δ y los tres gradientes. (c) Actualiza. (d) ¿Bajó el error? (Bonus: con entropía cruzada.)

<details><summary>Solución</summary>

(a) z = 0.5·1 + (−0.25)·2 + 0 = **0** → y = σ(0) = **0.5**. L = ½(0.5 − 1)² = **0.125**.
(b) δ = (y − t)·y(1 − y) = (−0.5)(0.25) = **−0.125**. ∂L/∂w₁ = δ·x₁ = **−0.125**; ∂L/∂w₂ = δ·x₂ = **−0.25**; ∂L/∂b = δ = **−0.125**.
(c) w₁ = 0.5 + 0.125 = **0.625**; w₂ = −0.25 + 0.25 = **0**; b = 0 + 0.125 = **0.125**.
(d) z = 0.625 + 0 + 0.125 = **0.75** → y ≈ **0.6792**; L = ½(0.3208)² ≈ **0.0515**. Sí bajó (0.125 → 0.0515). Los gradientes eran negativos, así que los pesos **subieron** y la salida se acercó a t = 1.

**Bonus (entropía cruzada):** δ = y − t = **−0.5** (4 veces más grande, sin el factor 0.25). Gradientes: **−0.5, −1, −0.5**. La entropía cruzada corrige más fuerte cuando la neurona se equivoca, porque no la frena el factor y(1 − y).

**EN:** "Forward: z = 0, y = σ(0) = 0.5. Backward: δ = (y − t)·y(1 − y) = −0.125, so ∂L/∂w = δx = (−0.125, −0.25) and ∂L/∂b = −0.125. With η = 1 the new parameters are w = (0.625, 0), b = 0.125; the output rises to 0.679 and the loss drops from 0.125 to 0.051."
</details>

## Problem 3 — Chain rule in a tiny two-layer network 1-1-1 (interpretation 2)

x = 2 → hidden h = σ(w₁x) with w₁ = 0 (no bias) → output y = σ(w₂h + b₂) with w₂ = 2, b₂ = −1. t = 1, η = 1, L = ½(y − t)². (a) Forward pass. (b) ∂L/∂w₂, ∂L/∂b₂. (c) ∂L/∂w₁ with the full chain. (d) Update all three. Trap: in (c), old or new w₂?

> *En español:* Red de una neurona oculta y una de salida. (a) Pasada hacia adelante. (b) Gradientes de la capa de salida. (c) Gradiente de w₁ con la cadena completa. (d) Actualiza. Trampa: ¿en (c) se usa w₂ viejo o nuevo?

<details><summary>Solución</summary>

(a) z₁ = 0·2 = **0**, h = **0.5**; z₂ = 2·0.5 − 1 = **0**, y = **0.5**.
(b) δ₂ = (y − t)·y(1 − y) = (−0.5)(0.25) = **−0.125**. ∂L/∂w₂ = δ₂·h = **−0.0625**; ∂L/∂b₂ = δ₂ = **−0.125**.
(c) ∂L/∂w₁ = ∂L/∂y · ∂y/∂z₂ · ∂z₂/∂h · ∂h/∂z₁ · ∂z₁/∂w₁ = (−0.5)(0.25) · **w₂** · h(1 − h) · x = (−0.125)(2)(0.25)(2) = **−0.125**.
Se lee: la señal de error de la salida (δ₂) viaja hacia atrás por el peso w₂, se multiplica por la pendiente de la oculta (0.25) y por la entrada (2). El producto δ₁ = δ₂·w₂·h(1 − h) = −0.0625 es la "señal de error" de la neurona oculta.
(d) w₁ = 0 + 0.125 = **0.125**; w₂ = 2 + 0.0625 = **2.0625**; b₂ = −1 + 0.125 = **−0.875**.
**Trampa:** se usa el **w₂ viejo** (= 2). Todos los gradientes se calculan en el mismo punto (los pesos de la pasada hacia adelante) y se actualizan **todos juntos** al final.

**EN:** "The output delta is δ₂ = (y − t)·y(1 − y) = −0.125, so ∂L/∂w₂ = δ₂h = −0.0625. The error flows back through w₂: δ₁ = δ₂·w₂·h(1 − h) = −0.0625 and ∂L/∂w₁ = δ₁x = −0.125. All gradients use the old weights; the updates are applied simultaneously."
</details>

## Problem 4 — Neuron with the feature x₃ = x₁² + x₂² (interpretation 3)

z = w₁x₁ + w₂x₂ + w₃x₃ + b, y = σ(z), with w = (0, 0, −1), b = 2, η = 1. Point (1, 1) with t = 1 (inside the circle). (a) x₃, z, y. (b) Four gradients and the update. (c) New y. (d) With the initial weights, what shape is the decision boundary z = 0 in the (x₁, x₂) plane? Why can't a perceptron with only x₁, x₂ draw it?

> *En español:* La neurona recibe x₁, x₂ y la característica nueva x₃ = x₁² + x₂² (como en el [código GA de clase](../sources/code-class-ga-perceptron.md)). (a)–(c) Un paso de gradiente con el punto (1, 1). (d) ¿Qué figura es la frontera?

<details><summary>Solución</summary>

(a) x₃ = 1 + 1 = **2**; z = 0 + 0 − 2 + 2 = **0**; y = **0.5**.
(b) δ = (0.5 − 1)(0.25) = **−0.125**. Gradientes = δ × (lo que entra a cada peso): ∂L/∂w₁ = **−0.125**, ∂L/∂w₂ = **−0.125**, ∂L/∂w₃ = δ·x₃ = **−0.25**, ∂L/∂b = **−0.125**. Nuevos: w = **(0.125, 0.125, −0.75)**, b = **2.125**.
(c) z = 0.125 + 0.125 − 0.75·2 + 2.125 = **0.875** → y ≈ **0.7058**.
(d) z = 0 ⇔ −(x₁² + x₂²) + 2 = 0 ⇔ **x₁² + x₂² = 2**: un **círculo** de centro (0, 0) y radio √2 ≈ 1.41. Un perceptrón con solo x₁ y x₂ tiene frontera w₁x₁ + w₂x₂ + b = 0, que siempre es una **recta**; "adentro vs. afuera de un círculo" no es linealmente separable.
*Extra:* después de la actualización la frontera sigue siendo un círculo, pero **se movió**: 0.125x₁ + 0.125x₂ − 0.75(x₁² + x₂²) + 2.125 = 0 da centro (1/12, 1/12) ≈ (0.083, 0.083) y radio ≈ 1.69. Creció, así que ahora (1, 1) queda más adentro.

**Clave:** x₃ es un **número fijo** calculado de los datos, no algo que se aprende. Por eso su gradiente es igual de simple, δ·x₃: la característica no lineal no complica la regla de la cadena.

**EN:** "The feature x₃ = x₁² + x₂² is just another input, so ∂L/∂w₃ = δ·x₃. With w = (0, 0, −1) and b = 2 the boundary z = 0 is the circle x₁² + x₂² = 2. In the original 2-D space a plain perceptron can only draw a straight line, so it cannot separate the inside of a circle from the outside; the extra feature makes the problem linearly separable in 3-D."
</details>

## Errores comunes y tips de examen

- **Olvidar el factor y(1 − y)** de la sigmoide (o confundirlo con σ(1 − σ(z))): es salida × (1 − salida).
- **Signo del paso:** w ← w **−** η·gradiente. Si el gradiente es negativo, el peso **sube**.
- **El gradiente de cada peso es δ × lo que entra a ese peso:** x para la primera capa, h para la segunda, x₃ para la característica nueva, 1 para el sesgo.
- **Backprop con pesos viejos:** calcula todos los gradientes primero y después actualiza todo junto.
- **La entrada x en la cadena de w₁:** es fácil olvidar el último factor ∂z₁/∂w₁ = x.
- Escribe siempre qué pérdida usas (½(y − t)² o entropía cruzada): δ cambia.

## Relacionado

- [Gradient Descent](../concepts/gradient-descent.md)
- [Neural Networks](../concepts/neural-networks.md)
- [Study plan — second test](study-plan-test-2.md) (S1; S2 hará la red 2-2-1 completa)
- [Practice problems — Unit 4](practice-unit-4-optimization.md) (descenso de gradiente sobre f(x, y))
- [Errata](errata.md) (convenciones del perceptrón)
