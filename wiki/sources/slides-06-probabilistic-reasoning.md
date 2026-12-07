---
title: "Slides 06 — Probabilistic Reasoning"
type: source
tags: [slides, probability, statistics]
sources: [slides-06-probabilistic-reasoning]
updated: 2026-12-07
---
# Slides 06 — Probabilistic Reasoning (Razonamiento probabilístico)

> **Summary (EN):** A 23-slide probability refresher written almost entirely as equation images. It defines random variables (continuous with a p.d.f. and c.d.f., discrete with a p.m.f.), joint, marginal and conditional probability, expected value and variance, Bayes' rule, statistical independence, the distribution of a sum (discrete convolution), the law of large numbers and the central limit theorem. It ends with functions of random variables, f_Y(y) = f_X(g⁻¹(y)) / |g′(g⁻¹(y))|, and two applications: histogram equalization (g = F_X makes any variable uniform) and histogram matching (y = F_Y⁻¹(F_X(x))).

## Ficha

| Campo | Valor |
|---|---|
| Archivo | [raw/slides/06_Probabilistic Reasoning.pptx](../../raw/slides/06_Probabilistic%20Reasoning.pptx) |
| Tipo | Diapositivas de clase, 23 slides, sin notas del orador |
| Unidad | 5: Probabilidad y aprendizaje automático (unidad nueva) |
| Contenido en imagen | **Casi todo.** El texto extraíble son solo los títulos (217 palabras). Las fórmulas se leyeron renderizando cada slide; las de esta página están transcritas de esas imágenes. |
| Estilo | Notación de física/procesamiento de imágenes: ⟨X⟩ para el valor esperado, "p.d.f.", "c.d.f.", "r.v.". La fuente original no se indica. |
| Lecturas relacionadas | AIMA 4e cap. 12 (*Quantifying Uncertainty*): probabilidad, independencia y Bayes |

## Resumen por secciones

- **Slide 2 — Variable aleatoria.** Es una función medible que asigna un valor al resultado de un experimento. En una moneda, X = 0 para sello y X = 1 para cara, y si la moneda es justa, P(X = 1) = 1/2.
- **Slide 3 — Variable continua.** La probabilidad de un intervalo es una integral: P(a ≤ X ≤ b) = ∫ₐᵇ f_X(x) dx. La p.d.f. integra a 1. La probabilidad de un valor exacto es **0**, así que P(X = a) ≠ f_X(a).
- **Slide 4 — Densidad "escalada" y c.d.f.** ε·f_X(a) ≈ P(a − ε/2 ≤ X ≤ a + ε/2): la densidad por un ancho pequeño aproxima la probabilidad de esa franja. La c.d.f. es F_X(a) = P(X ≤ a) = ∫₋∞ᵃ f_X(x) dx, con F_X(−∞) = 0 y F_X(∞) = 1, y P(a ≤ X ≤ b) = F_X(b) − F_X(a).
- **Slides 5–7 — Dos variables continuas.** La densidad conjunta f_XY integra a 1 sobre el plano. Las marginales se obtienen integrando la otra variable: f_X(x) = ∫ f_XY(x,y) dy. La condicional es f_{X|Y}(x|y) = f_XY(x,y) / f_Y(y). El valor esperado es ⟨X⟩ = μ = ∫ x f_X(x) dx, y la varianza σ² = ∫ (x − ⟨X⟩)² f_X(x) dx.
- **Slides 8–10 — Caso discreto.** La p.m.f. cumple p_X(xᵢ) ≥ 0 y Σ p_X(xᵢ) = 1. La p.m.f. conjunta p_XY(xᵢ, yⱼ) suma 1 sobre toda la tabla. Las marginales salen **sumando filas o columnas** de esa tabla. La condicional es p_{X|Y}(xᵢ|yⱼ) = p_XY(xᵢ,yⱼ) / p_Y(yⱼ), y la regla del producto p_XY = p_{X|Y}·p_Y.
- **Slide 11 — Teorema de Bayes.** Si sabemos p_{Y|X} y queremos p_{X|Y}: p_{X|Y}(xᵢ|yⱼ) = p_{Y|X}(yⱼ|xᵢ) p_X(xᵢ) / p_Y(yⱼ).
- **Slide 12 — Independencia.** Si conocer Y no informa nada sobre X, entonces p_{X|Y}(xᵢ|yⱼ) = p_X(xᵢ), y por lo tanto p_XY = p_X · p_Y. La relación vale en las dos direcciones.
- **Slides 13–14 — Valor esperado discreto y marginal.** ⟨X⟩ = Σ p_X(xᵢ) xᵢ y σ² = Σ p_X(xᵢ)(xᵢ − ⟨X⟩)². Para obtener p_X(k) se suma p_XY(k, j) sobre todas las j.
- **Slide 15 — Suma de variables discretas.** Si Z = X + Y, entonces p_Z(k) = Σᵢ p_XY(i, k − i). Si X e Y son independientes, p_Z = p_X ∗ p_Y, la **convolución discreta**: {f∗g}(k) = Σᵢ f(i) g(k − i).
- **Slide 16 — Ley de los grandes números (y TLC).** Para muestras i.i.d., (X₁ + … + X_N)/N → μ = ⟨X⟩ cuando N → ∞. El segundo recuadro es en realidad el **teorema del límite central**: P(Σ(Xᵢ − μ)/(σ√N) ≤ a) → ∫₋∞ᵃ (1/√(2π)) e^(−x²/2) dx. Es decir, la suma normalizada tiende a una gaussiana.
- **Slides 17–19 — Funciones de variables aleatorias.** Si Y = g(X) con g diferenciable y creciente, f_Y(y)Δy ≈ f_X(x)Δx, y por lo tanto f_Y(y) = f_X(g⁻¹(y)) / g′(g⁻¹(y)). Ejemplo: Y = aX + b da f_Y(y) = (1/a) f_X((y − b)/a). Si g es decreciente aparece un signo menos, y la fórmula general usa |g′|. Con una gaussiana: f_Y(y) = 1/(a√(2π)) · e^(−((y−b)/a − μ)²/2).
- **Slides 20–21 — Ecualización de histograma.** Se busca la g que convierte X en una variable **uniforme** U en (0, 1). Igualando f_Y con f_U = 1 sale g′ = f_X, y al integrar, **g(x) = F_X(x)**: la c.d.f. de X. Ejemplo con la exponencial f_X(x) = (1/τ)e^(−x/τ): F_X(x) = 1 − e^(−x/τ), y u = 1 − e^(−x/τ) es uniforme.
- **Slide 22 — En la otra dirección.** Para convertir una uniforme U en X se usa x = F_X⁻¹(u), la **c.d.f. inversa**. Para la exponencial, x = −τ ln(1 − u).
- **Slide 23 — Correspondencia de histogramas.** Para que las muestras de X tengan la distribución de Y, primero F_X lleva X a uniforme y después F_Y⁻¹ lleva la uniforme a Y: **y = F_Y⁻¹(F_X(x))**.

## Ideas clave

1. Continuo frente a discreto: **integral y densidad** frente a **suma y masa**. La probabilidad de un punto exacto en el caso continuo es 0.
2. Las marginales se obtienen **sumando o integrando la variable que sobra**.
3. Bayes "da vuelta" una condicional: de P(efecto | causa) a P(causa | efecto).
4. La **c.d.f. es la transformación que vuelve uniforme** cualquier variable continua, y su inversa hace lo contrario. Es la base del muestreo por transformada inversa y de la ecualización de imágenes.

## Conceptos que alimenta

- [Probability Basics](../concepts/probability-basics.md) (página nueva)
- [Bayes' Theorem](../concepts/bayes-theorem.md) (página nueva)
- [Functions of Random Variables and Histogram Equalization](../concepts/functions-of-random-variables.md) (página nueva)
- [Generative vs. Discriminative Models](../concepts/generative-vs-discriminative-models.md) (Bayes como puente, en el curso de IA Generativa)

## Notas y discrepancias

- **Slide 16:** el título dice "Law of Large Numbers", pero el segundo recuadro (la suma normalizada converge a una gaussiana) es el **teorema del límite central**. Son dos resultados distintos. Está en [errata](../study/errata.md).
- **Slide 16, TLC:** el texto dice "the sum of an infinite number of i.i.d. random variables is a random variable with Gaussian density". Es una simplificación: lo que tiende a una gaussiana **estándar** es la suma **centrada y dividida por σ√N**, como muestra la fórmula (complemento: conocimiento general).
- **Slide 2:** "P(X = heads/1) = 1/2" mezcla la etiqueta del resultado con el valor de X. Lo correcto es P(X = 1) = 1/2.
- Las slides no tienen ejemplos numéricos de Bayes ni de valor esperado. Los ejemplos con números de las páginas de concepto son propios y están marcados así.
