---
title: Probability Basics
type: concept
tags: [probability, statistics, uncertainty]
sources: [slides-06-probabilistic-reasoning, slides-genai-01-bayes-generative-discriminative, book-russell-norvig-aima]
updated: 2026-12-07
---
# Probability Basics (Fundamentos de probabilidad)

> **Summary (EN):** A random variable assigns a number to each outcome of an experiment. Discrete variables have a probability mass function (p.m.f.) whose values sum to 1. Continuous variables have a probability density function (p.d.f.) that integrates to 1; probabilities come from areas, so P(X = a) = 0. The c.d.f. F_X(a) = P(X ≤ a) accumulates probability. With two variables, the joint distribution gives marginals (sum or integrate out the other variable) and conditionals (joint ÷ marginal). X and Y are independent when p_XY = p_X·p_Y. The expected value is the probability-weighted average and the variance its expected squared deviation. The law of large numbers and the central limit theorem describe averages and sums of many i.i.d. samples.

> **En palabras simples (ES):** La probabilidad mide qué tan seguido pasa algo, entre 0 (nunca) y 1 (siempre). Una **variable aleatoria** es "el número que sale" de un experimento, como el resultado de un dado. Con una tabla que diga qué tan probable es cada combinación de dos cosas (la **conjunta**), puedes sacar todo lo demás: la probabilidad de una sola cosa (**marginal**, sumando una fila) y la de una cosa sabiendo la otra (**condicional**, dividiendo). *(Abajo está el pseudocódigo paso a paso, en inglés y en español.)*

## Términos clave

| English | Español | Significado (en simple) |
|---|---|---|
| Random variable (r.v.) | Variable aleatoria | Un número que depende del azar: lo que sale al tirar un dado. |
| Discrete / continuous | Discreta / continua | Toma valores sueltos (1, 2, 3…) / cualquier valor en un rango (1.73…). |
| p.m.f. p_X(x) | Función de masa | Para una discreta: la probabilidad de cada valor. Suma 1. |
| p.d.f. f_X(x) | Función de densidad | Para una continua: qué tan "concentrada" está la probabilidad en cada zona. Su **área** total es 1. |
| c.d.f. F_X(a) | Función de distribución acumulada | La probabilidad de sacar **a o menos**: P(X ≤ a). Va de 0 a 1. |
| Joint probability | Probabilidad conjunta | Probabilidad de que pasen **dos cosas a la vez**: P(X = x, Y = y). |
| Marginal probability | Probabilidad marginal | La probabilidad de **una sola** variable, sumando la otra. |
| Conditional probability | Probabilidad condicional | La probabilidad de X **sabiendo** el valor de Y: P(X \| Y). |
| Independence | Independencia | Saber Y no cambia nada sobre X: P(X, Y) = P(X)·P(Y). |
| Expected value ⟨X⟩, μ, E[X] | Valor esperado | El promedio "a la larga", pesado por las probabilidades. |
| Variance σ² | Varianza | Qué tan lejos del promedio suelen caer los valores (al cuadrado). |
| i.i.d. | Independientes e idénticamente distribuidas | Muestras que no se influyen entre sí y salen de la misma distribución. |
| Law of large numbers | Ley de los grandes números | El promedio de muchas muestras se acerca al valor esperado. |
| Central limit theorem | Teorema del límite central | La suma (normalizada) de muchas muestras se parece a una campana de Gauss. |

## Explicación

### 1. Variable aleatoria (slides 06, s2)

Es una función que convierte el resultado de un experimento en un número. Al lanzar una moneda, X = 1 si sale cara y X = 0 si sale sello. Si la moneda es justa, **P(X = 1) = 1/2**.

### 2. Discreta: la tabla de probabilidades (s8)

Si X toma valores sueltos x₁, x₂, …, x_n, su **p.m.f.** p_X(xᵢ) = P(X = xᵢ) cumple dos reglas: cada valor es ≥ 0 y **todos suman 1**. Para un dado justo, p_X(k) = 1/6 para k = 1…6.

### 3. Continua: áreas, no puntos (s3–s4)

Si X puede tomar cualquier valor (una estatura, un tiempo), se usa una **densidad** f_X(x). La probabilidad de caer en un intervalo es el **área** bajo la curva:

P(a ≤ X ≤ b) = ∫ₐᵇ f_X(x) dx

Se lee: "la probabilidad de que X esté entre a y b es el área de la densidad entre a y b". Tres consecuencias:
- El área total es 1: ∫₋∞^∞ f_X(x) dx = 1.
- La probabilidad de un valor **exacto** es 0 (un intervalo de ancho cero no tiene área). Por eso **f_X(a) no es una probabilidad**: es una densidad, y puede ser mayor que 1.
- Para un ancho pequeño ε: P(cerca de a) ≈ ε · f_X(a), es decir, densidad × ancho ≈ probabilidad.

La **c.d.f.** F_X(a) = P(X ≤ a) acumula el área desde −∞ hasta a. Empieza en 0, termina en 1, y P(a ≤ X ≤ b) = F_X(b) − F_X(a).

### 4. Dos variables: conjunta, marginal y condicional (s5–s6, s9–s10, s14)

Ejemplo propio. X = clima (sol o lluvia), Y = ¿llevo paraguas? (sí o no). La **tabla conjunta** p_XY:

| | Y = sí | Y = no | **Marginal p_X** |
|---|---|---|---|
| **X = sol** | 0.1 | 0.5 | 0.6 |
| **X = lluvia** | 0.3 | 0.1 | 0.4 |
| **Marginal p_Y** | 0.4 | 0.6 | 1.0 |

- **Marginal** (sumar la variable que sobra): p_X(lluvia) = 0.3 + 0.1 = **0.4**. En fórmula, p_X(xᵢ) = Σⱼ p_XY(xᵢ, yⱼ). En el caso continuo, en vez de sumar se integra: f_X(x) = ∫ f_XY(x, y) dy.
- **Condicional** (conjunta ÷ marginal): P(lluvia | sí) = p_XY(lluvia, sí) / p_Y(sí) = 0.3 / 0.4 = **0.75**. Si veo a alguien con paraguas, la probabilidad de lluvia sube de 0.4 a 0.75.
- **Regla del producto** (la misma fórmula dada vuelta): p_XY = p_{X|Y} · p_Y. Con ella y la marginal se llega al [teorema de Bayes](bayes-theorem.md).

### 5. Independencia (s12)

X e Y son **independientes** si saber Y no cambia nada sobre X: p_{X|Y}(x | y) = p_X(x). Eso equivale a **p_XY(x, y) = p_X(x) · p_Y(y)** para todas las casillas.

En el ejemplo: p_X(lluvia) · p_Y(sí) = 0.4 × 0.4 = 0.16, pero la tabla dice 0.3. Como 0.16 ≠ 0.3, el clima y el paraguas **no** son independientes (como era de esperar).

### 6. Valor esperado y varianza (s7, s13)

- **Valor esperado:** ⟨X⟩ = μ = Σ p_X(xᵢ) · xᵢ (cada valor por su probabilidad, todo sumado). En el caso continuo, ∫ x f_X(x) dx. Las slides escriben ⟨X⟩; AIMA y la mayoría de libros escriben E[X].
- **Varianza:** σ² = Σ p_X(xᵢ) · (xᵢ − μ)² (el promedio de "qué tan lejos cae, al cuadrado").

Dado justo: μ = (1+2+3+4+5+6)/6 = **3.5**. Varianza: las distancias al cuadrado son 6.25, 2.25, 0.25, 0.25, 2.25, 6.25; su promedio es 17.5/6 ≈ **2.92**.

### 7. Suma de variables: convolución (s15)

Si Z = X + Y, la probabilidad de que Z = k suma todas las formas de llegar a k: p_Z(k) = Σᵢ p_XY(i, k − i). Si X e Y son independientes, eso es la **convolución** p_Z = p_X ∗ p_Y.

Dos dados: P(suma = 7) = las parejas (1,6), (2,5), (3,4), (4,3), (5,2), (6,1), cada una con probabilidad 1/36, así que P = **6/36 = 1/6**.

### 8. Muchas muestras: ley de grandes números y límite central (s16)

- **Ley de los grandes números:** si tiras el dado N veces y promedias, el promedio se acerca a 3.5 cuando N crece: (X₁ + … + X_N)/N → μ.
- **Teorema del límite central:** la suma de muchas variables i.i.d., **centrada y dividida por σ√N**, se distribuye casi como una **campana de Gauss** estándar, sin importar la forma de la distribución original. Por eso aparecen gaussianas en todas partes. (La slide pone este resultado bajo el título "Law of Large Numbers": ver [errata](../study/errata.md).)

## Pseudocódigo intuitivo (para explicar en el examen)

> **Idea (ES):** Con la tabla conjunta (qué tan probable es cada pareja de valores) puedes contestar casi cualquier pregunta. Para la probabilidad de **una** cosa, suma su fila o su columna. Para la probabilidad de algo **sabiendo** otra cosa, divide la casilla por el total de lo que sabes.

**Antes de empezar: qué significa cada cosa**

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| X, Y | dos variables aleatorias (por ejemplo, clima y paraguas) | random variables |
| p_XY(x, y) | la casilla de la tabla: probabilidad de que X = x **y** Y = y a la vez | joint p.m.f. |
| p_X(x) | probabilidad de X = x sola (total de la fila) | marginal |
| p_{X\|Y}(x \| y) | probabilidad de X = x **sabiendo** que Y = y | conditional |
| Σ | "suma todos" | sum |
| μ | el valor esperado (promedio pesado) | expected value |

**Pasos** — en inglés (como lo escribes en el examen) y debajo en español (para entender):

*Answering questions from a joint table*

1. Check the table: every entry is ≥ 0 and all entries add up to 1.
   - *ES:* Revisa que ninguna casilla sea negativa y que todas sumen 1.
2. Marginal: p_X(x) = Σ over y of p_XY(x, y).
   - *ES:* Para la probabilidad de X sola, suma su fila (todas las y).
3. Conditional: p_{X|Y}(x | y) = p_XY(x, y) / p_Y(y).
   - *ES:* Para "X sabiendo Y", divide la casilla por el total de la columna de Y.
4. Independence test: X and Y are independent if p_XY(x, y) = p_X(x)·p_Y(y) for every cell.
   - *ES:* Son independientes si **cada** casilla es igual a (total de su fila) × (total de su columna). Basta una casilla que falle para decir que no.
5. Expected value: μ = Σ p_X(x)·x; variance: σ² = Σ p_X(x)·(x − μ)².
   - *ES:* Promedio = cada valor por su probabilidad, sumado. Varianza = cada distancia al promedio, al cuadrado, por su probabilidad, sumado.

**Ejemplo con números:** con la tabla de clima y paraguas de arriba:
- Paso 1: 0.1 + 0.5 + 0.3 + 0.1 = 1.0. La tabla es válida.
- Paso 2: p_X(lluvia) = 0.3 + 0.1 = 0.4; p_Y(sí) = 0.1 + 0.3 = 0.4.
- Paso 3: P(lluvia | sí) = 0.3 / 0.4 = 0.75.
- Paso 4: 0.4 × 0.4 = 0.16 ≠ 0.3, así que **no** son independientes.
- Paso 5 (con X = 1 si llueve, 0 si hay sol): μ = 0.6·0 + 0.4·1 = 0.4; σ² = 0.6·(0 − 0.4)² + 0.4·(1 − 0.4)² = 0.096 + 0.144 = 0.24.

**Say it in the exam (EN):** "From the joint distribution I get a marginal by summing out the other variable, p_X(x) = Σ_y p_XY(x, y), and a conditional by dividing the joint by the marginal, p(x | y) = p(x, y)/p(y). X and Y are independent if p(x, y) = p(x)p(y) for every pair. The expected value is Σ p(x)·x and the variance Σ p(x)(x − μ)². For continuous variables the sums become integrals of the density, and P(X = a) = 0."

**Dilo así (ES):** "De la distribución conjunta saco la marginal sumando la otra variable, y la condicional dividiendo la conjunta por la marginal. Son independientes si cada casilla es igual al producto de sus marginales. El valor esperado es la suma de cada valor por su probabilidad, y la varianza el promedio de las distancias al cuadrado. En el caso continuo las sumas se vuelven integrales y la probabilidad de un punto exacto es cero."

## Errores comunes y tips de examen

- **La densidad no es una probabilidad.** f_X(a) puede valer 3, pero P(X = a) = 0. La probabilidad es un **área**.
- **P(A | B) ≠ P(B | A).** P(paraguas | lluvia) no es lo mismo que P(lluvia | paraguas). Para pasar de una a la otra se usa [Bayes](bayes-theorem.md).
- **Marginal = sumar**, no multiplicar. Multiplicar marginales solo da la conjunta si las variables son **independientes**.
- Varianza en unidades al cuadrado: la desviación estándar σ = √(σ²) vuelve a las unidades originales (dado: σ ≈ 1.71).
- Ley de los grandes números (el **promedio** → μ) ≠ límite central (la **forma** de la suma normalizada → campana de Gauss).

## Relacionado

- [Bayes' Theorem](bayes-theorem.md)
- [Functions of Random Variables and Histogram Equalization](functions-of-random-variables.md)
- [Generative vs. Discriminative Models](generative-vs-discriminative-models.md)
- [Machine Learning Paradigms](machine-learning-paradigms.md)
- [Statistical vs. Causal Models](statistical-vs-causal-models.md)

## Fuentes

- [Slides 06](../sources/slides-06-probabilistic-reasoning.md), slides 2–16 (fórmulas leídas de las imágenes).
- [IA Generativa · sesión 01](../sources/slides-genai-01-bayes-generative-discriminative.md), pp. 10–11 (regla del producto y Bayes en dos niveles).
- [AIMA 4e](../sources/book-russell-norvig-aima.md) cap. 12 (*Quantifying Uncertainty*), complemento. Los ejemplos con números (clima/paraguas, dado) son propios.
