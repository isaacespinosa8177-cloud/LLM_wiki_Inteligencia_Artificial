---
title: Classical Generative Models
type: concept
tags: [generative-ai, probability, naive-bayes, gmm, hmm, vae, mmia-6013]
sources: [slides-genai-01-bayes-generative-discriminative, slides-genai-02-transformer]
updated: 2026-12-07
---
# Classical Generative Models (Modelos generativos clásicos: de Naive Bayes al LLM)

> **Summary (EN):** Every generative model defines P(X); they differ in how they factorize it. Naive Bayes: P(X, Y) = P(Y)∏P(xᵢ | Y), estimated by counting, with no latent variable. Gaussian mixture (GMM): p(x) = Σ_k π_k N(x | μ_k, Σ_k), with an unobserved discrete latent fitted by EM. Markov chain / bigram: P(x_t | x_{t−1}); an order-M table needs K^M(K−1) parameters. HMM: a chain of discrete latent states. VAE: a continuous latent, with an encoder, a decoder and the ELBO. The autoregressive LLM keeps the exact product rule P(X) = ∏P(x_t | x_<t) and learns each factor with a network that sees the whole prefix.

> **En palabras simples (ES):** Un modelo generativo es una "receta" para inventar datos nuevos que se parezcan a los reales. Todas las recetas del curso descomponen la probabilidad de los datos en pasos más simples. Por ejemplo: "primero elige si es spam, después elige cada palabra" (Naive Bayes), o "elige la siguiente palabra mirando solo la anterior" (bigrama). El LLM hace lo mismo que el bigrama, pero mira **todas** las palabras anteriores con una red neuronal. *(Abajo está el pseudocódigo paso a paso, en inglés y en español.)*

## Términos clave

| English | Español | Significado (en simple) |
|---|---|---|
| Factorization | Factorización | Escribir una probabilidad grande como producto de probabilidades más simples. |
| Product (chain) rule | Regla del producto (de la cadena) | P(x₁…x_n) = P(x₁)·P(x₂ \| x₁)·P(x₃ \| x₁,x₂)···: siempre es exacta. |
| Naive Bayes | Bayes ingenuo | Supone que, sabiendo la clase, cada característica es independiente de las demás. |
| Laplace smoothing | Suavizado de Laplace | Sumar 1 a cada conteo para que nada tenga probabilidad 0. |
| Latent variable | Variable latente | Una variable que existe en el modelo pero **nunca se observa** (por ejemplo, de qué grupo salió un punto). |
| Gaussian mixture (GMM) | Mezcla de gaussianas | Varios "montículos" (campanas) mezclados con pesos π_k. |
| Ancestral sampling | Muestreo ancestral | Generar en orden: primero la latente, después el dato dado la latente. |
| EM (expectation–maximization) | Esperanza–maximización | Alterna "adivinar las latentes" (E) y "reajustar los parámetros" (M). |
| Responsibility γ(z_k) | Responsabilidad | La probabilidad de que un punto venga del grupo k (Bayes aplicado a la latente). |
| Markov chain / bigram | Cadena de Markov / bigrama | El siguiente símbolo depende solo del anterior. |
| HMM | Modelo oculto de Markov | Una cadena de estados ocultos, y cada estado "emite" lo que se observa. |
| VAE / ELBO | Autocodificador variacional / cota inferior | Comprime x a una latente continua z y la reconstruye; se entrena maximizando la ELBO. |
| Autoregressive | Autorregresivo | Cada salida se vuelve parte de la entrada para predecir la siguiente. |

## Explicación

### 1. La identidad que todos comparten (sesión 01, p. 15)

Para cualquier secuencia, la regla del producto es **exacta**:

P(x₁, …, x_n) = ∏ₜ P(x_t | x₁, …, x_{t−1})

Se lee: "la probabilidad de toda la frase es la probabilidad de la primera palabra, por la de la segunda sabiendo la primera, por la de la tercera sabiendo las dos primeras…". Esto todavía **no** es un modelo. El modelo aparece cuando decides **qué hacer con cada factor**:

| Decisión sobre P(x_t \| pasado) | Modelo |
|---|---|
| Depende solo del token anterior | Cadena de Markov de orden 1 (**bigrama**) |
| Depende de los M anteriores | Cadena de orden M |
| Se intercala una cadena de latentes discretas | **HMM** |
| Una red neuronal ve **todo** el prefijo | Modelo **autorregresivo** (el LLM) |

### 2. Naive Bayes, el generativo mínimo (p. 13)

P(X, Y) = P(Y) · P(x₁ | Y) ··· P(x_n | Y)

- **Para generar:** primero se sortea la clase Y y después **cada palabra por separado**, dada Y.
- **Para estimar:** **se cuenta**. P(spam) es la fracción de correos que son spam, y P("oferta" | spam) es la frecuencia de "oferta" dentro del spam, con suavizado de Laplace.
- **Para clasificar:** se usa Bayes, P(Y | X) ∝ P(Y)∏P(xᵢ | Y) ([Bayes' Theorem](bayes-theorem.md)).
- **Su límite:** supone que las palabras son independientes dada la clase, y en el texto real eso casi nunca pasa ("Nueva" y "York" van juntas).

### 3. GMM: la latente que nunca se ve (p. 14; sesión 02, p. 3)

p(x) = Σ_k π_k N(x | μ_k, Σ_k)

Se lee: "la densidad de x es la suma de K campanas de Gauss; la campana k está centrada en μ_k, tiene forma Σ_k y pesa π_k" (los π_k están entre 0 y 1 y suman 1).
- **Generar (muestreo ancestral):** primero se elige el grupo z con probabilidades π, y después se saca x de la campana de ese grupo. Eso hace `gmm.sample()`.
- **Ajustar con EM:** como no se sabe de qué grupo viene cada punto, se alterna entre el **paso E** (con los parámetros actuales, calcular la **responsabilidad** γ(z_k) = p(grupo k | x), que es Bayes aplicado a la latente) y el **paso M** (re-estimar μ_k, Σ_k y π_k usando esas responsabilidades como pesos). Cada ciclo sube la log-verosimilitud, pero puede quedar en un **máximo local**. Se suele inicializar con K-means.
- **Su límite:** cada punto es independiente; no hay secuencia.

### 4. Cadenas de Markov y HMM (pp. 15–17)

- **Bigrama:** P(x_t | x_{t−1}) se estima contando qué palabra sigue a cuál. Es "un GPT de contexto 1".
- **Contar no escala:** una tabla de orden M sobre K símbolos necesita **K^M (K − 1)** números. Con K = 50 000 palabras y M = 2, son 50 000² × 49 999 ≈ 1.25 × 10¹⁴. La salida, que Bishop ya proponía en 2006, es usar **una red neuronal** cuyo tamaño crece linealmente con M.
- **HMM:** una cadena de **estados ocultos** z₁, z₂, …, con una matriz de transición A, un estado inicial π y probabilidades de emisión p(x_n | z_n). **Trampa:** un HMM **no** "solo recuerda el paso anterior". La predicción p(x_{n+1} | x₁…x_n) depende de **todas** las observaciones, porque el estado oculto las resume. Su límite es la **capacidad**: toda la historia tiene que caber en K estados.

### 5. VAE: una latente continua (p. 18; sesión 02, pp. 4–5)

- Un **codificador** q_φ(z | x) da la media μ y la varianza σ² de una latente continua z, y un **decodificador** p_θ(x | z) reconstruye x.
- Como la integral p(x) = ∫ p(z)p(x | z) dz es intratable, **EM no se puede usar**. En su lugar se maximiza la **ELBO** = reconstrucción − KL(q ‖ N(0, I)).
- **Truco de reparametrización:** z = μ + σ·ε con ε ∼ N(0, I). Así el azar queda en ε y se puede derivar respecto de μ y σ.
- Genera **todo x de una vez**. En texto falla: una latente continua encaja mal con palabras discretas y salen frases incoherentes. Deja la idea de **codificador-decodificador** y de **espacio latente**.

### 6. Tabla resumen (sesión 01, p. 19)

| Modelo | Cómo factoriza P(X) | Latente | Límite |
|---|---|---|---|
| Naive Bayes | P(Y)∏P(xᵢ \| Y) | Ninguna (Y se observa al entrenar) | Independencia condicional |
| GMM | Σ_k π_k N(x \| μ_k, Σ_k) | Discreta z | Sin secuencia |
| HMM | Cadena de latentes + emisiones | Discreta z_n | Toda la historia en K estados |
| VAE | ∫ p(z)p(x \| z) dz | Continua z | Muestras incoherentes en texto |
| LLM | ∏ P(x_t \| x_<t) | Ninguna explícita | Costo O(n²) de la atención |

## Pseudocódigo intuitivo (para explicar en el examen)

> **Idea (ES):** Para inventar una frase con un bigrama, haz como si tuvieras una bolsa de papelitos por cada palabra: en la bolsa de "el" están escritas todas las palabras que en el texto aparecieron después de "el", tantas veces como aparecieron. Saca un papelito, esa es la siguiente palabra, y repite con la bolsa de esa palabra.

**Antes de empezar: qué significa cada cosa**

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| corpus | el texto de entrenamiento, partido en tokens | training text |
| count(a, b) | cuántas veces la palabra b aparece justo después de a | bigram count |
| P(b \| a) | probabilidad de que después de a venga b = count(a, b) / (total después de a) | transition probability |
| x_t | la palabra en la posición t | token at step t |
| π_k, μ_k | peso y centro del grupo k de un GMM | mixture weight, mean |
| γ_k(x) | probabilidad de que el punto x venga del grupo k | responsibility |

**Pasos** — en inglés (como lo escribes en el examen) y debajo en español (para entender):

*Generating text with a bigram model*

1. Count every pair of consecutive tokens in the corpus: count(a, b).
   - *ES:* Recorre el texto y cuenta cuántas veces cada palabra b sigue a cada palabra a.
2. Turn counts into probabilities: P(b | a) = count(a, b) / Σ_b′ count(a, b′).
   - *ES:* Divide cada conteo por el total de lo que siguió a "a". Así cada "bolsa" suma 1.
3. Start from a word x₁.
   - *ES:* Elige la palabra inicial.
4. Repeat: sample x_{t+1} from P(· | x_t) and append it.
   - *ES:* Saca la siguiente palabra al azar de la bolsa de la palabra actual, agrégala y repite. Así funciona un modelo **autorregresivo**: lo generado vuelve a entrar.

*Fitting a GMM with EM*

1. Initialize π_k, μ_k, Σ_k (for example, with K-means).
   - *ES:* Pon valores iniciales a los grupos (por ejemplo, los de K-means).
2. E step: for every point, γ_k(x) = π_k N(x | μ_k, Σ_k) / Σ_j π_j N(x | μ_j, Σ_j).
   - *ES:* Para cada punto, calcula qué tan probable es que venga de cada grupo (Bayes: prior π × verosimilitud N, normalizado).
3. M step: re-estimate μ_k, Σ_k, π_k as averages weighted by γ_k.
   - *ES:* Recalcula el centro, la forma y el peso de cada grupo, contando cada punto según su responsabilidad.
4. Compute the log-likelihood and repeat until it stops improving.
   - *ES:* Mide qué tan bien explica el modelo los datos y repite hasta que deje de mejorar (puede ser un máximo local).

**Ejemplo con números** (corpus propio): "el gato come . el gato duerme . el perro come ."
- Conteos después de "el": gato 2, perro 1 → P(gato | el) = 2/3, P(perro | el) = 1/3.
- Después de "gato": come 1, duerme 1 → 1/2 cada una. Después de "perro": come 1 → P = 1.
- Generación desde "el": se sortea "gato" (prob. 2/3), luego "duerme" (prob. 1/2), luego "." → "el gato duerme .". La probabilidad de esa frase, dada la palabra inicial "el", es 2/3 × 1/2 × 1 = **1/3**.
- Problema: "el perro duerme" tiene probabilidad **0**, porque el par (perro, duerme) nunca apareció. La tabla **no generaliza** a pares no vistos.

**Say it in the exam (EN):** "Every generative model defines P(X) and differs in how it factorizes it. The chain rule P(x₁…x_n) = ∏ P(x_t | x_<t) is exact; a bigram model truncates each factor to P(x_t | x_{t−1}), estimated by counting, and generates by sampling the next token and feeding it back. Naive Bayes uses P(Y)∏P(x_i | Y); a GMM uses a hidden discrete latent and is fitted with EM; a VAE uses a continuous latent and maximizes the ELBO. An LLM keeps the exact factorization and learns each factor with a transformer that sees the whole prefix."

**Dilo así (ES):** "Todo modelo generativo define P(X) y se diferencia en cómo la factoriza. La regla del producto es exacta; el bigrama trunca cada factor a la palabra anterior, lo estima contando y genera muestreando la siguiente palabra y realimentándola. Naive Bayes usa P(Y)∏P(xᵢ | Y); el GMM usa una latente discreta oculta y se ajusta con EM; el VAE usa una latente continua y maximiza la ELBO. El LLM mantiene la factorización exacta y aprende cada factor con un transformer que ve todo el prefijo."

## Errores comunes y tips de examen

- En Naive Bayes la clase Y **no es latente**: se observa al entrenar. Las latentes de verdad son la z del GMM, del HMM y del VAE.
- "Un HMM solo recuerda un paso" es **falso**: la predicción depende de toda la historia a través del estado oculto.
- EM **no** garantiza el máximo global: solo que la verosimilitud nunca baja.
- La regla del producto **no** es una suposición: siempre es exacta. Las suposiciones (Markov, independencia) aparecen al **truncar** los factores.
- El conteo correcto para una cadena de orden M es **K^M (K − 1)**. La p. 609 de Bishop imprime K^(M−1)(K − 1), una errata (ver [errata](../study/errata.md)).

## Relacionado

- [Generative vs. Discriminative Models](generative-vs-discriminative-models.md)
- [Bayes' Theorem](bayes-theorem.md)
- [Transformer and Attention](transformer-and-attention.md)
- [Probability Basics](probability-basics.md)
- [LLM Decoding and Prompting](llm-decoding-and-prompting.md) (cómo se muestrea el siguiente token)

## Fuentes

- [IA Generativa · sesión 01](../sources/slides-genai-01-bayes-generative-discriminative.md), pp. 13–19 (Bishop §9.2, §13.1–13.2; Ng & Jordan 2001).
- [IA Generativa · sesión 02](../sources/slides-genai-02-transformer.md), pp. 2–5 (EM, VAE; Kingma & Welling 2014).
- El corpus del ejemplo es propio (no es el del notebook `s1-lun`).
