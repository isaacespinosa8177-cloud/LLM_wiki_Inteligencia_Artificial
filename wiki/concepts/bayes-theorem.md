---
title: Bayes' Theorem
type: concept
tags: [probability, bayes, inference]
sources: [slides-06-probabilistic-reasoning, slides-genai-01-bayes-generative-discriminative, book-russell-norvig-aima]
updated: 2026-12-07
---
# Bayes' Theorem (Teorema de Bayes)

> **Summary (EN):** Bayes' theorem turns a conditional around: P(X | Y) = P(Y | X)·P(X) / P(Y). It lets us go from what is easy to know (how likely the evidence is under each cause) to what we want (how likely each cause is given the evidence). The denominator P(Y) = Σ_x P(Y | x)P(x) only normalizes. Read as posterior ∝ likelihood × prior, the same formula updates beliefs about parameters θ after seeing data D, and it is the bridge between generative models, which learn P(X | class), and classification, which needs P(class | X).

> **En palabras simples (ES):** Bayes sirve para **dar vuelta** una pregunta. Es fácil saber "si estoy enfermo, ¿qué tan probable es que el test salga positivo?", pero lo que importa es "si el test salió positivo, ¿qué tan probable es que esté enfermo?". Bayes responde: multiplica lo que creías antes (prior) por qué tan bien explica cada opción lo que viste (verosimilitud), y divide para que todo sume 1. *(Abajo está el pseudocódigo paso a paso, en inglés y en español.)*

## Términos clave

| English | Español | Significado (en simple) |
|---|---|---|
| Prior P(X) | Probabilidad a priori | Lo que creías **antes** de ver la evidencia. |
| Likelihood P(Y \| X) | Verosimilitud | Qué tan probable es la evidencia **si** X fuera cierto. |
| Posterior P(X \| Y) | Probabilidad a posteriori | Lo que crees **después** de ver la evidencia. |
| Evidence P(Y) | Evidencia | La probabilidad total de la evidencia; solo sirve para normalizar. |
| Normalization | Normalización | Dividir por el total para que las probabilidades sumen 1. |
| Maximum likelihood (MLE) | Máxima verosimilitud | Elegir los parámetros que hacen **más probables** los datos observados. |
| Base rate | Tasa base | Qué tan común es algo en general (el prior); olvidarla es el error clásico. |

## Explicación

### 1. De dónde sale (slides 06, s10–s11)

La regla del producto se puede escribir de dos maneras, porque la conjunta es la misma:

P(X, Y) = P(X | Y)·P(Y) = P(Y | X)·P(X)

Si se despeja P(X | Y), sale **Bayes**:

**P(X | Y) = P(Y | X) · P(X) / P(Y)**

Se lee: "la probabilidad de X sabiendo Y es igual a la probabilidad de Y sabiendo X, por la probabilidad de X, dividido por la probabilidad de Y". En la notación de las slides, p_{X|Y}(xᵢ | yⱼ) = p_{Y|X}(yⱼ | xᵢ) p_X(xᵢ) / p_Y(yⱼ).

El denominador se calcula sumando todas las causas posibles: P(Y) = Σₓ P(Y | x)·P(x). Esa suma es la marginal de [Probability Basics](probability-basics.md).

### 2. La versión del curso de IA Generativa (sesión 01, pp. 10–11)

**posterior ∝ verosimilitud × prior** (∝ significa "es proporcional a"):

p(θ | D) = p(D | θ) · p(θ) / p(D)

Aquí θ son los **parámetros** del modelo (por ejemplo, los pesos de una red) y D son los **datos**. La misma fórmula se usa en dos niveles, y hay que decir siempre **sobre qué** es la posterior:
- **Nivel de parámetros:** ¿qué θ es creíble después de ver los datos?
- **Nivel de clase o latente:** ¿de qué clase C_k es este x? p(C_k | x) ∝ p(x | C_k) p(C_k). Así clasifica un modelo **generativo** como [Naive Bayes](classical-generative-models.md).

**Máxima verosimilitud:** si se ignora el prior, se elige el θ que maximiza p(D | θ). Su −log es la "función de pérdida" del ML. Entrenar un LLM es exactamente eso ([preentrenamiento](llm-pretraining-and-alignment.md)).

### 3. Por qué la intuición falla: la tasa base

Ejemplo propio. Una enfermedad afecta al **1 %** de la gente. Un test detecta al 90 % de los enfermos, pero da positivo al 5 % de los sanos. Si sales positivo, ¿qué tan probable es que estés enfermo? Mucha gente dice "90 %", pero la respuesta (calculada abajo) es **cerca de 15 %**. Como la enfermedad es rara, la mayoría de los positivos vienen de los muchos sanos que dan falso positivo.

## Pseudocódigo intuitivo (para explicar en el examen)

> **Idea (ES):** Es como un detective con varios sospechosos. Empieza con qué tan sospechoso era cada uno antes (prior), multiplica por qué tan bien encaja cada uno con la pista encontrada (verosimilitud), y al final reparte el 100 % de forma proporcional a esos productos.

**Antes de empezar: qué significa cada cosa**

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| X | la causa que queremos averiguar (por ejemplo, "enfermo" o "sano") | hypothesis / cause |
| Y | la evidencia que observamos (por ejemplo, "test positivo") | evidence |
| P(X) | qué tan probable era cada causa **antes** de ver Y | prior |
| P(Y \| X) | qué tan probable es ver Y **si** la causa es X | likelihood |
| P(Y) | probabilidad total de ver Y, sumando todas las causas | evidence |
| P(X \| Y) | qué tan probable es la causa **después** de ver Y | posterior |

**Pasos** — en inglés (como lo escribes en el examen) y debajo en español (para entender):

1. Write the prior P(x) for every possible cause x.
   - *ES:* Anota qué tan probable era cada causa antes de la evidencia.
2. Write the likelihood P(y | x) of the observed evidence y under every cause.
   - *ES:* Anota qué tan probable es la evidencia si cada causa fuera la verdadera.
3. Multiply: score(x) = P(y | x)·P(x) for every cause.
   - *ES:* Multiplica, para cada causa: verosimilitud × prior.
4. Normalize: P(y) = Σ score(x), then P(x | y) = score(x) / P(y).
   - *ES:* Suma todos los productos (eso es P(y)) y divide cada producto por esa suma. Ahora las probabilidades suman 1.
5. Pick the cause with the highest posterior if a decision is needed.
   - *ES:* Si hay que decidir, elige la causa con la posterior más alta.

**Ejemplo con números:** P(enfermo) = 0.01, P(sano) = 0.99; P(+ | enfermo) = 0.9, P(+ | sano) = 0.05.
- Paso 3: score(enfermo) = 0.9 × 0.01 = **0.009**; score(sano) = 0.05 × 0.99 = **0.0495**.
- Paso 4: P(+) = 0.009 + 0.0495 = 0.0585.
  P(enfermo | +) = 0.009 / 0.0585 ≈ **0.154** (15.4 %); P(sano | +) = 0.0495 / 0.0585 ≈ 0.846.
- Paso 5: aun con el test positivo, lo más probable es estar **sano**. Habría que repetir el test.

**Say it in the exam (EN):** "Bayes' theorem reverses a conditional: P(X | Y) = P(Y | X)P(X) / P(Y), that is, posterior = likelihood × prior / evidence, where the evidence P(Y) = Σ_x P(Y | x)P(x) only normalizes. I multiply each prior by its likelihood and divide by the sum. With a 1% prior, 90% sensitivity and a 5% false-positive rate, a positive test gives only about a 15% posterior, because the prior is so low."

**Dilo así (ES):** "El teorema de Bayes da vuelta una condicional: posterior = verosimilitud × prior / evidencia, donde la evidencia es la suma de verosimilitud × prior sobre todas las causas y solo normaliza. Multiplico cada prior por su verosimilitud y divido por la suma. Con una enfermedad del 1 %, un test del 90 % y 5 % de falsos positivos, un positivo da solo cerca de 15 %, porque el prior es muy bajo."

## Errores comunes y tips de examen

- **Confundir P(Y | X) con P(X | Y)** es el error más común (la "falacia del fiscal"). Un test bueno (P(+ | enfermo) alta) no implica P(enfermo | +) alta.
- **Olvidar el prior** (la tasa base): si la causa es rara, la posterior queda baja aunque la verosimilitud sea alta.
- El denominador P(Y) **no** es "1 − algo": se calcula sumando verosimilitud × prior de **todas** las causas.
- Si solo hay que **comparar** causas (cuál es más probable), se puede saltar la división: basta comparar los productos verosimilitud × prior.

## Relacionado

- [Probability Basics](probability-basics.md)
- [Generative vs. Discriminative Models](generative-vs-discriminative-models.md)
- [Classical Generative Models](classical-generative-models.md) (Naive Bayes, responsabilidades del GMM)
- [LLM Pretraining and Alignment](llm-pretraining-and-alignment.md) (máxima verosimilitud)

## Fuentes

- [Slides 06](../sources/slides-06-probabilistic-reasoning.md), slides 10–12 (condicional, Bayes, independencia).
- [IA Generativa · sesión 01](../sources/slides-genai-01-bayes-generative-discriminative.md), pp. 10–11 (posterior ∝ verosimilitud × prior; Bishop §1.2.3, eqs. 1.43–1.45).
- [AIMA 4e](../sources/book-russell-norvig-aima.md) §12.5 (regla de Bayes), complemento. El ejemplo del test médico es propio.
