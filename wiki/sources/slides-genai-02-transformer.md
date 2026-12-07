---
title: "IA Generativa · Session 02 — Generative milestones and the transformer"
type: source
tags: [slides, generative-ai, transformer, attention, mmia-6013]
sources: [slides-genai-02-transformer]
updated: 2026-12-07
---
# IA Generativa · Session 02 — Generative milestones and the transformer architecture (Hitos generativos y la arquitectura transformer)

> **Summary (EN):** Session 02 of MMIA 6013 (Sept 15, 2026). It closes the classical models (EM and why the VAE breaks it) and builds the transformer: tokens and BPE, the embedding lookup, blocks and the unembedding layer, and attention as a weighted sum of values, softmax(QKᵀ/√d_k)V, with learned projections W_q, W_k, W_v. It explains the √d_k scaling, the causal mask (−∞ before the softmax), a three-token example worked by hand, multi-head attention, positional signals, and why current LLMs are decoder-only. Self-attention costs O(n²·d) per layer but makes the sequence parallel.

## Ficha

| Campo | Valor |
|---|---|
| Archivo | [raw/slides/ia-generativa/sesion-02.pdf](../../raw/slides/ia-generativa/sesion-02.pdf) |
| Curso | MMIA 6013, semana 1, martes 15 de septiembre de 2026 |
| Tipo | PDF de diapositivas, 24 páginas |
| Lecturas que cita | Vaswani et al. (2017) *Attention Is All You Need*; Kingma & Welling (2014); Bishop (2006) §9.2–9.3; Raschka (2024) caps. 2–4; Huyen (2025) cap. 2; Alammar & Grootendorst (2024) cap. 3 |
| Notebook del día | `s1-mar` (atención en NumPy): ver [notebooks de la semana 1](../assignments/genai-week-1-notebooks.md). Material de apoyo: [notebook de atención de GPT-2](code-ia-generativa-notebooks.md). |

## Resumen por secciones

- **p. 2 — Dónde quedamos.** GMM y Naive Bayes no modelan secuencias. El HMM sí, pero toda la historia tiene que caber en K estados discretos (el límite es la **capacidad**, no el alcance). La salida, ya señalada por Bishop en 2006, era usar una red neuronal para el factor.
- **p. 3 — EM.** Con una latente, maximizar ln p(X|θ) es difícil porque el logaritmo cae sobre una suma. La receta tiene cuatro pasos: inicializar θ; **E**: calcular la posterior de la latente con θ fijo; **M**: re-estimar θ con esa posterior fija; medir la log-verosimilitud y repetir. Cada ciclo sube la log-verosimilitud, pero solo garantiza un máximo **local**. Se suele inicializar con K-means.
- **p. 4 — VAE: cuando el paso E no se puede calcular.** Con una z continua, p_θ(x) = ∫ p(z)p(x|z) dz es intratable, y la posterior también. El paper lo dice textual: "so the EM algorithm cannot be used". La solución es aproximar la posterior con un codificador q_φ(z|x) y maximizar la ELBO, usando el truco de reparametrización.
- **p. 5 — Con y sin latente.** El VAE genera z ∼ N(0, I) y decodifica todo x de una vez. El LLM muestrea un token, lo agrega al contexto y repite. El precio del VAE es la posterior intratable; el del LLM, que el contexto crece y la atención cuesta O(n²).
- **p. 7 — Sin recurrencia.** La naturaleza secuencial de las RNN "impide paralelizar" (Vaswani §1). Comparación de la Tabla 1 de Vaswani: self-attention cuesta **O(n²·d)** por capa y una capa recurrente **O(n·d²)**, pero las operaciones secuenciales bajan de O(n) a **O(1)** y el camino entre dos posiciones también. La atención no elimina el costo: **lo mueve**.
- **p. 8 — Un token no es una palabra.** El flujo es: texto → tokens → IDs → *embeddings* (+ posición). GPT-2/3 tienen 50 257 tokens. **BPE** parte de caracteres y fusiona los pares frecuentes, sin token de "desconocido" ("Akwirw ier" se parte en 6 piezas). El mismo cuento de 20 479 caracteres da 4 690 "tokens" contando palabras y 5 145 con BPE. La capa de embedding es una **búsqueda por ID** en una matriz entrenable.
- **p. 9 — Tokenizador, bloques y unembedding.** Tres piezas: el tokenizador, la pila de bloques (cada bloque = atención + red *feed-forward*) y la capa de **unembedding** (*LM head*) que da los **logits**, que el softmax convierte en distribución. Cada paso de generación es un *forward pass*. La **ventana de contexto** es cuántos tokens caben a la vez (1 024 en GPT-2). **No es memoria**: cada llamada empieza de cero.
- **pp. 11–12 — Atención = suma ponderada.** Una consulta (*query*) se compara con claves (*keys*), y la salida es la suma de los valores (*values*) pesada por esa compatibilidad. En *self-attention* las tres cosas salen de la misma secuencia: qᵢ = xᵢW_q, kᵢ = xᵢW_k, vᵢ = xᵢW_v. Sin proyecciones distintas, el puntaje de un token consigo mismo, ‖xᵢ‖², dominaría la diagonal.
- **p. 13 — Pregunta.** Los pesos de atención **no son parámetros**: se recalculan para cada entrada. Lo que se aprende son W_q, W_k y W_v.
- **p. 14 — La fórmula en cuatro pasos.** Attention(Q,K,V) = softmax(QKᵀ/√d_k)V: (1) QKᵀ da puntajes; (2) se dividen por √d_k; (3) el softmax da pesos ≥ 0 que suman 1 por fila; (4) multiplicar por V combina la información.
- **p. 15 — Por qué √d_k.** Si q y k tienen componentes con media 0 y varianza 1, q·k tiene varianza d_k. Con d_k grande el softmax se satura y sus gradientes se vuelven diminutos. Dividir por √d_k devuelve la varianza a 1.
- **p. 16 — Máscara causal.** Cada posición solo ve las anteriores y a sí misma. Se pone −∞ **antes** del softmax, porque e^(−∞) = 0. Sin la máscara, el modelo vería el token que tiene que predecir. La slide trae el código de `atencion(Q, K, V, causal)` con `np.triu`.
- **p. 17 — Tres tokens a mano.** Q = [[1,0],[0,1],[1,1]], K = [[1,0],[0,1],[1,0]], d_k = 2. Los puntajes son [[1,0,1],[0,1,0],[1,1,1]]. Los pesos causales son: fila 1 = [1, 0, 0]; fila 2 = [0.330, 0.670, 0] (sin escalar sería [0.269, 0.731]); fila 3 = [0.333, 0.333, 0.333]. Con v₁ = [1,0] y v₂ = [0,2], la salida del token 2 es [0.330, 1.340]. Ver el ejemplo completo en [Transformer and Attention](../concepts/transformer-and-attention.md).
- **p. 18 — Multi-head.** Son h atenciones en paralelo con proyecciones distintas, que se concatenan y se proyectan con W^O. Con d_k = d_model/h el costo es parecido al de una sola cabeza. Más cabezas no siempre es mejor: 1 cabeza da 24.9 BLEU, 8 dan 25.8 y 32 dan 25.4 (Vaswani, Tabla 3).
- **p. 19 — Pregunta.** El transformer original tenía 65 M de parámetros, pero **512 era d_model**, no la ventana de contexto.
- **p. 21 — Posición.** La atención no sabe de orden: sin una señal de posición, "el gato muerde al perro" y "el perro muerde al gato" son el mismo conjunto de vectores. Las variantes son sinusoidal fija, aprendida (GPT) y rotatoria (RoPE). Las dos primeras se **suman** al vector del token. En el paper, aprendida y sinusoidal dan casi lo mismo.
- **p. 22 — Encoder, decoder.** **Encoder:** cada posición ve todas (BERT, representación). **Decoder:** ve hasta la actual por la máscara causal (GPT, generación). **Encoder-decoder:** agrega atención cruzada (T5, BART). Los LLM actuales son **solo decoder**: dos subcapas, atención causal y feed-forward.
- **p. 23 — Cómo el transformer implementa P(x_t|x_<t).** La máscara causal respeta la factorización, y el unembedding + softmax da la distribución. El entrenamiento es **auto-supervisado**: pares (prefijo, siguiente token) de una ventana deslizante sobre el corpus.

## Ideas clave

1. La atención es una **suma ponderada de valores**, con pesos = softmax de los puntajes query·key escalados.
2. √d_k evita saturar el softmax, la máscara causal evita "hacer trampa" y la posición evita que el orden se pierda.
3. Cambio de costos: paralelismo O(1) a cambio de cómputo O(n²·d).
4. LLM = transformer **solo decoder**, entrenado para predecir el siguiente token.

## Conceptos que alimenta

- [Transformer and Attention](../concepts/transformer-and-attention.md)
- [Classical Generative Models](../concepts/classical-generative-models.md) (EM, VAE)
- [Neural Networks](../concepts/neural-networks.md)

## Notas y discrepancias

- La p. 15 llama d al d_k del notebook. Es la misma cantidad.
- Los números del ejemplo de la p. 17 se verificaron a mano en esta wiki: e^(1/√2) ≈ 2.028, así que la fila 2 es [1/3.028, 2.028/3.028] = [0.330, 0.670]. Coinciden.
