---
title: Functions of Random Variables and Histogram Equalization
type: concept
tags: [probability, transformations, sampling, image-processing]
sources: [slides-06-probabilistic-reasoning]
updated: 2026-12-07
---
# Functions of Random Variables and Histogram Equalization (Funciones de variables aleatorias y ecualización de histograma)

> **Summary (EN):** If Y = g(X) with g differentiable and monotonic, the density of Y is f_Y(y) = f_X(g⁻¹(y)) / |g′(g⁻¹(y))|: probability mass is conserved while g stretches or squeezes the axis. A key special case is g = F_X, the c.d.f. of X, which turns any continuous variable into a uniform U on (0, 1). This is histogram equalization. The inverse, x = F_X⁻¹(u), turns uniform samples into samples of X (inverse transform sampling; for an exponential, x = −τ ln(1 − u)). Chaining both gives histogram matching: y = F_Y⁻¹(F_X(x)).

> **En palabras simples (ES):** Si transformas un número al azar con una función (por ejemplo, lo duplicas), su "nube" de probabilidad se estira o se encoge, pero la cantidad total de probabilidad no cambia. Hay una transformación especial, la **acumulada** F, que reparte cualquier variable de forma pareja entre 0 y 1. Al revés, con la acumulada inversa conviertes números parejos en números con la forma que quieras. En imágenes, esto sirve para mejorar el contraste. *(Abajo está el pseudocódigo paso a paso, en inglés y en español.)*

## Términos clave

| English | Español | Significado (en simple) |
|---|---|---|
| Function of a r.v., Y = g(X) | Función de una variable aleatoria | Una variable nueva que sale de transformar otra. |
| g′(x) | Derivada de g | Cuánto "estira" (o encoge) g el eje en el punto x. |
| g⁻¹(y) | Función inversa | El x que, al pasar por g, da y. |
| Uniform distribution U(0,1) | Distribución uniforme | Todos los valores entre 0 y 1 son igual de probables. |
| c.d.f. F_X | Distribución acumulada | P(X ≤ x): la probabilidad acumulada hasta x. |
| Inverse c.d.f. F_X⁻¹ | Acumulada inversa (cuantil) | Dado un porcentaje u, el valor x que deja ese porcentaje a su izquierda. |
| Inverse transform sampling | Muestreo por transformada inversa | Generar muestras de X aplicando F_X⁻¹ a números uniformes. |
| Histogram equalization | Ecualización de histograma | Transformar los niveles de gris para que el histograma quede parejo (más contraste). |
| Histogram matching | Correspondencia (especificación) de histograma | Transformar los datos para que su histograma imite uno dado. |

## Explicación

### 1. La idea: la probabilidad se conserva (slides 06, s17)

Si Y = g(X) y g es creciente, todo lo que cae en el intervalo pequeño [x, x + Δx] cae también en [y, y + Δy], con y = g(x). Como es **la misma probabilidad**:

f_Y(y) · Δy ≈ f_X(x) · Δx

Se lee: "densidad nueva × ancho nuevo = densidad vieja × ancho viejo". Si g **estira** el eje (Δy grande), la densidad baja; si lo **encoge**, sube. Como Δy/Δx → g′(x):

**f_Y(y) = f_X(g⁻¹(y)) / |g′(g⁻¹(y))|** (s18–s19)

Se lee: "la densidad de Y en y es la densidad de X en el punto que le corresponde, dividida por cuánto estira g en ese punto". El valor absoluto |g′| hace que la fórmula también sirva para funciones decrecientes (s19).

**Ejemplo lineal (s19):** Y = aX + b. Entonces g⁻¹(y) = (y − b)/a y g′ = a, y queda f_Y(y) = (1/a) f_X((y − b)/a).
Con números (ejemplo propio): si X es uniforme en (0, 1), es decir, f_X = 1, y Y = 2X + 1, entonces Y vive en (1, 3) con f_Y = 1/2. El intervalo se duplicó de ancho, así que la densidad bajó a la mitad, y el área sigue siendo 2 × 1/2 = 1.

### 2. Ecualización: g = F_X vuelve todo uniforme (s20–s21)

¿Existe una g que convierta **cualquier** X en una uniforme U? Se pide f_U(u) = 1 en (0, 1). Con la fórmula anterior, eso exige g′(x) = f_X(x), y al integrar, **g(x) = F_X(x)**: la propia acumulada de X.

Intuición: F_X(x) dice "qué porcentaje de los datos queda por debajo de x". Si a cada dato le asignas su porcentaje, los porcentajes quedan repartidos de forma pareja entre 0 y 1.

**Ejemplo exponencial (s21):** f_X(x) = (1/τ) e^(−x/τ) tiene F_X(x) = 1 − e^(−x/τ), así que u = 1 − e^(−x/τ) es uniforme.

### 3. Al revés: de uniforme a lo que quieras (s22)

Si u = F_X(x), entonces **x = F_X⁻¹(u)**. Para generar números con distribución X, genera u uniformes y aplica la acumulada inversa. Para la exponencial: x = −τ ln(1 − u).
Con números (ejemplo propio): τ = 2 y u = 0.5 dan x = −2 · ln(0.5) = 2 × 0.693 = **1.386**, que es la mediana de esa exponencial.

### 4. Correspondencia de histogramas (s23)

Para que los datos X tengan la distribución de otra variable Y: primero **F_X** los vuelve uniformes y después **F_Y⁻¹** les da la forma de Y.

**y = g(x) = F_Y⁻¹(F_X(x))**

En imágenes se usa, por ejemplo, para que una foto tenga los mismos tonos que otra (complemento: conocimiento general).

## Pseudocódigo intuitivo (para explicar en el examen)

> **Idea (ES):** Para mejorar el contraste de una foto oscura, reemplaza cada tono de gris por "qué porcentaje de píxeles es igual o más oscuro que él". Los tonos que estaban todos amontonados quedan repartidos en toda la escala, de negro a blanco.

**Antes de empezar: qué significa cada cosa**

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| k | un nivel de gris (0 = negro, L − 1 = blanco) | gray level |
| L | cuántos niveles de gris hay (256 en una imagen normal) | number of levels |
| n_k | cuántos píxeles tienen el nivel k | histogram count |
| N | el total de píxeles | number of pixels |
| p(k) = n_k / N | la fracción de píxeles con nivel k | normalized histogram |
| F(k) | la fracción de píxeles con nivel ≤ k (suma acumulada de p) | c.d.f. |
| round | redondear al entero más cercano | round |

**Pasos** — en inglés (como lo escribes en el examen) y debajo en español (para entender):

*Histogram equalization of an image (discrete version of g = F_X)*

1. Count the histogram: n_k = number of pixels with gray level k.
   - *ES:* Cuenta cuántos píxeles hay de cada tono de gris.
2. Normalize: p(k) = n_k / N.
   - *ES:* Divide cada conteo por el total de píxeles, para tener fracciones que suman 1.
3. Accumulate: F(k) = p(0) + p(1) + … + p(k).
   - *ES:* Calcula la suma acumulada: qué fracción de píxeles es igual o más oscura que el nivel k.
4. Map every level: new(k) = round((L − 1) · F(k)).
   - *ES:* El nivel nuevo = (nivel máximo) × (fracción acumulada), redondeado. Así los niveles se reparten en toda la escala.
5. Replace each pixel's level k by new(k).
   - *ES:* Cambia cada píxel por su nivel nuevo.

*Inverse transform sampling (the other direction)*

1. Draw u uniformly in (0, 1).
   - *ES:* Saca un número al azar parejo entre 0 y 1.
2. Return x = F_X⁻¹(u).
   - *ES:* Devuelve el valor que deja exactamente esa fracción u a su izquierda.

**Ejemplo con números:** una imagen de 10 píxeles con L = 4 niveles (0–3). Conteos: n = [6, 2, 1, 1] (casi todo oscuro).
- p = [0.6, 0.2, 0.1, 0.1]; F = [0.6, 0.8, 0.9, 1.0].
- new(k) = round(3 · F): 3 × 0.6 = 1.8 → **2**; 3 × 0.8 = 2.4 → **2**; 3 × 0.9 = 2.7 → **3**; 3 × 1.0 → **3**.
- Los 6 píxeles negros (nivel 0) pasan a nivel 2: la imagen se aclara y usa la parte alta de la escala. En la versión discreta el histograma nuevo **no** queda perfectamente plano (los niveles se juntan); solo en la versión continua de la slide sale exactamente uniforme.
- Muestreo inverso (exponencial, τ = 2): u = 0.5 → x = −2 ln(1 − 0.5) ≈ 1.386.

**Say it in the exam (EN):** "If Y = g(X) with g monotonic, probability is conserved, so f_Y(y) = f_X(g⁻¹(y)) / |g′(g⁻¹(y))|. Choosing g = F_X, the c.d.f. of X, makes Y uniform on (0, 1): that is histogram equalization. In the other direction, x = F_X⁻¹(u) turns uniform samples into samples of X (inverse transform sampling; for the exponential, x = −τ ln(1 − u)). Histogram matching combines both: y = F_Y⁻¹(F_X(x))."

**Dilo así (ES):** "Si Y = g(X) con g monótona, la probabilidad se conserva, y la densidad de Y es la de X en el punto correspondiente dividida por |g′|. Si g es la acumulada de X, Y queda uniforme entre 0 y 1: eso es la ecualización de histograma. Al revés, la acumulada inversa convierte números uniformes en muestras de X. La correspondencia de histogramas combina las dos: y = F_Y⁻¹(F_X(x))."

## Errores comunes y tips de examen

- La fórmula divide por **|g′|**, no multiplica: si g estira el eje, la densidad **baja**.
- Hay que evaluar f_X en **g⁻¹(y)** (el x que corresponde), no en y.
- Ecualizar usa **F_X** (la acumulada), no f_X (la densidad).
- Para la correspondencia de histogramas el orden importa: **primero F_X, después F_Y⁻¹**.

## Relacionado

- [Probability Basics](probability-basics.md) (p.d.f., c.d.f.)
- [Bayes' Theorem](bayes-theorem.md)
- [Classical Generative Models](classical-generative-models.md) (muestrear de una distribución; truco de reparametrización del VAE)
- [Simulated Annealing](simulated-annealing.md) (otro uso de números aleatorios uniformes)

## Fuentes

- [Slides 06](../sources/slides-06-probabilistic-reasoning.md), slides 17–19 (funciones de variables aleatorias), 20–21 (ecualización), 22 (dirección inversa), 23 (correspondencia de histogramas). Las fórmulas se leyeron de las imágenes.
- La versión discreta para imágenes (round((L − 1)·F(k))) es complemento: conocimiento general (Gonzalez & Woods, *Digital Image Processing*). Los ejemplos con números son propios.
