---
title: "IA Generativa · Session 01 — Bayes: from discriminative to generative"
type: source
tags: [slides, generative-ai, probability, mmia-6013]
sources: [slides-genai-01-bayes-generative-discriminative]
updated: 2026-12-07
---
# IA Generativa · Session 01 — Bayes: the transition between discriminative and generative (Bayes: de lo discriminativo a lo generativo)

> **Summary (EN):** First session of MMIA 6013 *Generative AI and Agents* (Riofrío, Sept 14, 2026). It retells AI history as "what was written by hand kept moving up a level" (rules → features → representations), separates generative models P(X) from discriminative ones P(Y|X) using Bishop's three approaches and Ng & Jordan's result that the two "regimes" cross with data size, and introduces Bayes' theorem at the parameter and the latent level. It then shows four ways to factorize P(X) (Naive Bayes, GMM, Markov chain/HMM, VAE) leading to the autoregressive LLM, P(X) = ∏ P(x_t | x_<t).

## Ficha

| Campo | Valor |
|---|---|
| Archivo | [raw/slides/ia-generativa/sesion-01.pdf](../../raw/slides/ia-generativa/sesion-01.pdf) |
| Curso | **MMIA 6013: Generative AI and Agents** (otro curso, mismo profesor: Daniel Andrés Riofrío Almeida). Semana 1, lunes 14 de septiembre de 2026. |
| Tipo | PDF de diapositivas, 21 páginas, en inglés. Cada slide cita su fuente exacta. |
| Lecturas que cita | Bishop (2006) *PRML* §1.2.3, §1.5.4, §9.2, §13.1; Ng & Jordan (2001); Huyen (2025) *AI Engineering* cap. 1; Alammar & Grootendorst (2024) cap. 1; Raschka (2024) cap. 1 |
| Notebook del día | `s1-lun` (Naive Bayes al revés, GMM, bigramas): ver [notebooks de la semana 1](../assignments/genai-week-1-notebooks.md) |

## Resumen por secciones

- **p. 3 — Lo que se escribía a mano subió de nivel.** IA simbólica (1950s–80s, MYCIN con unas 600 reglas si-entonces): mantener reglas a mano no escala. ML estadístico (1990s–2000s: HMM, SVM, redes bayesianas): aprende de datos, pero con características diseñadas a mano. Deep learning (2012–2016: AlexNet, RNN/LSTM, word2vec): también las representaciones se aprenden. En texto, el cuello de botella era que la RNN resumía toda la frase en **un solo vector**. La atención (2014) lo abrió, el transformer (2017) eliminó la recurrencia y GPT-3 (2020) mostró qué pasa al escalarlo.
- **p. 4 — Lo que sobrevivió del curso anterior.** Cinco técnicas de la IA clásica emparejadas con su análogo con LLM: Tree of Thoughts, DSPy, OPRO, EvoPrompt y GraphRAG. La tabla queda abierta "para llenar el último día". Es la conexión explícita con **este** curso: búsqueda (A\*/beam) → Tree of Thoughts; algoritmos evolutivos → EvoPrompt; etc.
- **p. 6 — Bishop parte el problema en tres.** (a) **Generativo:** modelar p(x|C_k) y p(C_k) y llegar a p(C_k|x) por Bayes, lo que equivale a modelar la conjunta p(x, C_k). (b) **Discriminativo:** modelar directamente p(C_k|x). (c) **Función discriminante:** aprender f(x) → etiqueta, sin probabilidades. Hay dos definiciones de "generativo": la de Bishop (modela P(X) y puede muestrear entradas nuevas) y la de Huyen (produce salidas abiertas). Generativos: Naive Bayes, GMM, HMM, VAE, GPT. Discriminativos: regresión logística, SVM.
- **p. 7 — Pregunta.** Un BERT ajustado para clasificar sentimiento es **discriminativo**: aprende P(etiqueta | texto) y no genera texto, aunque su arquitectura sea de la familia de GPT.
- **p. 8 — No hay ganador, hay dos regímenes (Ng & Jordan 2001).** Con infinitos datos, el error del discriminativo es ≤ que el del generativo. Pero Naive Bayes llega a su asíntota con m = Ω(log n) ejemplos y la regresión logística necesita m = Ω(n), donde n es la dimensión de la entrada. **Con pocos datos gana el generativo; con muchos, el discriminativo lo alcanza y lo supera.** Lo que P(X) sí compra: muestrear, detectar valores atípicos y entrenar sin etiquetas, que es lo que hace un *foundation model*.
- **pp. 10–11 — El puente bayesiano.** posterior ∝ verosimilitud × prior: p(θ|D) = p(D|θ)·p(θ)/p(D). Se usa en dos niveles: el de **parámetros** (θ) y el de **clase o variable latente** (p(C_k|x) o la responsabilidad γ(z_k)). Regla de higiene: decir siempre **sobre qué** es la posterior. **Máxima verosimilitud:** elegir θ donde p(D|θ) es máxima. Su −log es la "función de error" del ML. Entrenar un LLM es exactamente eso (preentrenamiento). El paso E de EM es Bayes aplicado a la latente.
- **p. 13 — Naive Bayes.** P(X, Y) = P(Y)·P(x₁|Y)···P(x_n|Y). Genera muestreando primero la clase y luego cada característica por separado. Se estima **contando** (frecuencias con suavizado de Laplace). Su gemelo discriminativo es la regresión logística. Su límite es que la independencia condicional casi nunca se cumple en texto.
- **p. 14 — GMM.** p(x) = Σ_k π_k N(x | μ_k, Σ_k), con una latente z que **nunca se observa**. Genera por muestreo ancestral: primero z, luego x dado z (`gmm.sample()`). EM alterna el paso E (responsabilidades) y el paso M (re-estimar μ, Σ, π). Puede quedar en máximos locales, y cada punto es independiente (no hay secuencia).
- **p. 15 — De la identidad al modelo.** P(x₁…x_n) = ∏ P(x_t | x₁…x_{t−1}) es **exacta** (regla del producto). El modelo aparece al decidir qué hacer con cada factor: depender solo del anterior es una **cadena de Markov de orden 1** (el bigrama); de los M anteriores, una cadena de orden M; intercalar latentes discretas, un **HMM**; aprender el factor con una red que ve todo el prefijo, un modelo **autorregresivo** (el LLM).
- **p. 16 — Pregunta.** "Un HMM solo recuerda el paso anterior" es **falso**: p(x_{n+1} | x₁…x_n) depende de **todas** las observaciones previas, porque la latente las resume.
- **p. 17 — Contar no escala.** Una tabla de orden M sobre K símbolos necesita K^M (K−1) parámetros, que crecen **exponencialmente** con M. Bishop (2006) ya proponía usar un modelo paramétrico, "como una red neuronal", cuyo tamaño crece linealmente: ese es el camino al LLM.
- **p. 18 — VAE.** Un codificador q_φ(z|x) da μ y σ² de una latente continua, y un decodificador p_θ(x|z) reconstruye. Se maximiza la **ELBO**: reconstrucción − KL hacia N(0, I). El truco de reparametrización z = μ + σ·ε permite derivar a través del muestreo. Genera todo x de una vez. En texto falla, porque la latente continua encaja mal con unidades discretas.
- **p. 19 — Tabla resumen.** Naive Bayes (sin latente, Y observada), GMM (latente discreta, sin secuencia), HMM (secuencial, K estados), VAE (latente continua) y LLM (P(x_t|x_<t), sin latente explícita, autorregresivo). Lo que cambia es **cómo se factoriza P(X)** y a qué escala se aprende.
- **pp. 20–21 — Actividad y advertencia.** El notebook llama "tokens" al resultado de `texto.split()`, pero un token es una unidad del vocabulario del modelo, no una palabra. En chino no hay espacios y las API cobran por token.

## Ideas clave

1. **Generativo = modela P(X)** (o la conjunta). **Discriminativo = modela P(Y|X)**. Ninguno gana siempre: depende de cuántos datos hay.
2. Bayes conecta prior, verosimilitud y posterior, y **maximizar la verosimilitud = minimizar el error**.
3. Todos los modelos generativos del curso son **formas distintas de factorizar P(X)**. El LLM usa la regla del producto con una red que ve todo el prefijo.

## Conceptos que alimenta

- [Generative vs. Discriminative Models](../concepts/generative-vs-discriminative-models.md)
- [Classical Generative Models](../concepts/classical-generative-models.md)
- [Bayes' Theorem](../concepts/bayes-theorem.md)
- [Probability Basics](../concepts/probability-basics.md)
- [History of AI](../concepts/history-of-ai.md)

## Notas y discrepancias

- **p. 17:** la slide corrige a Bishop. La página 609 imprime K^{M−1}(K−1) parámetros, pero lo correcto es **K^M (K−1)**, el único conteo compatible con el K(K−1) que el propio libro da para M = 1. Está en [errata](../study/errata.md).
- **p. 19:** la slide corrige sus notas teóricas, que ponían "Clase Y" como variable latente de Naive Bayes. Y **no es latente**, porque se observa en el entrenamiento.
- **p. 6:** en clase se agrupan (b) y (c) bajo "discriminativo" siguiendo a Ng & Jordan. Estrictamente, una SVM es del tipo (c).
