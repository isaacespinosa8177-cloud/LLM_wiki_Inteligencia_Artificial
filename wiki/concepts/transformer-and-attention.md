---
title: Transformer and Attention
type: concept
tags: [generative-ai, transformer, attention, neural-networks, mmia-6013]
sources: [slides-genai-02-transformer, code-ia-generativa-notebooks, slides-07-introduction-to-machine-learning]
updated: 2026-12-07
---
# Transformer and Attention (El transformer y el mecanismo de atención)

> **Summary (EN):** The transformer (Vaswani et al., 2017) drops recurrence and relies on attention. Text is split into tokens (BPE), each token ID is looked up in an embedding matrix and a position signal is added. Each block applies self-attention, softmax(QKᵀ/√d_k)V, where queries, keys and values come from learned matrices W_q, W_k, W_v, followed by a feed-forward network. Dividing by √d_k keeps the softmax from saturating, a causal mask (−∞ above the diagonal) stops a position from seeing the future, and several heads attend in parallel. LLMs are decoder-only transformers: the unembedding layer and a softmax give P(x_t | x_<t). Attention costs O(n²·d) per layer but runs the sequence in parallel.

> **En palabras simples (ES):** Para entender una palabra, el transformer mira las otras palabras de la frase y decide **a cuáles prestarles atención**. Cada palabra hace una "pregunta" (query); las demás muestran una "etiqueta" (key) y guardan un "contenido" (value). Cuanto mejor encaja la pregunta con una etiqueta, más contenido de esa palabra se mezcla en la respuesta. El resultado es un **promedio ponderado**, no una elección de una sola palabra. *(Abajo está el pseudocódigo paso a paso, en inglés y en español.)*

## Términos clave

| English | Español | Significado (en simple) |
|---|---|---|
| Token | Token | Un pedazo de texto del vocabulario del modelo; puede ser una palabra, parte de una palabra o un signo. |
| BPE (byte pair encoding) | Codificación por pares de bytes | Construye el vocabulario uniendo los pares de caracteres más frecuentes. |
| Embedding | Incrustación (vector) | El vector de números que representa a cada token; se busca por su ID en una matriz entrenable. |
| Query / Key / Value (Q, K, V) | Consulta / clave / valor | La "pregunta" de cada token / la "etiqueta" con que se compara / el "contenido" que aporta. |
| W_q, W_k, W_v | Matrices de proyección | Pesos **aprendidos** que convierten cada embedding en su q, k y v. |
| d_k | Dimensión de las claves | Cuántos números tiene cada vector q y k. |
| Softmax | Softmax | Convierte una lista de números en probabilidades positivas que suman 1. |
| Self-attention | Autoatención | Atención donde Q, K y V salen de la misma secuencia. |
| Causal mask | Máscara causal | Impide que una posición mire a las **siguientes** (el futuro). |
| Multi-head attention | Atención multicabeza | Varias atenciones en paralelo, cada una con sus propias proyecciones. |
| Positional encoding | Codificación posicional | Una señal que dice **en qué posición** está cada token. |
| Logits / unembedding | Logits / capa de salida | Puntajes para cada token del vocabulario; el softmax los vuelve probabilidades. |
| Context window | Ventana de contexto | Cuántos tokens caben a la vez (1 024 en GPT-2). No es memoria. |
| Encoder / decoder | Codificador / decodificador | Ve toda la frase (BERT, para representar) / solo ve hasta la posición actual (GPT, para generar). |

## Explicación

### 1. Por qué hacía falta (sesión 02, p. 7; sesión 01, p. 3)

Las redes recurrentes (RNN) leen **una palabra por vez** y resumen todo en **un vector de tamaño fijo**. Eso tiene dos problemas: en frases largas el vector se satura, y el entrenamiento **no se puede paralelizar**. La atención (2014) resolvió el primero, y el transformer (2017) eliminó la recurrencia para resolver el segundo.

**El cambio de costos** (Vaswani, Tabla 1), con n tokens y vectores de tamaño d:

| | Costo por capa | Pasos secuenciales | Camino entre dos posiciones |
|---|---|---|---|
| Recurrente | O(n · d²) | O(n) | O(n) |
| Self-attention | **O(n² · d)** | **O(1)** | **O(1)** |

La atención no elimina el costo: **lo mueve**. Cambia profundidad secuencial por cómputo cuadrático en la longitud n.

### 2. De texto a vectores (p. 8)

texto → **tokens** → IDs → **embeddings** (+ señal de posición)

- **Un token no es una palabra.** GPT-2/3 tienen un vocabulario de 50 257 tokens. BPE parte de caracteres y une los pares frecuentes, así que una palabra rara se parte en varios pedazos y nunca hace falta un token de "desconocido".
- El mismo cuento de 20 479 caracteres son 4 690 "palabras" y **5 145 tokens BPE**. Importa porque las API **cobran por token**.
- El **embedding** es una búsqueda por ID en una matriz de pesos **entrenable**.

### 3. Atención = suma ponderada (pp. 11–12)

Cada token x se proyecta en tres vectores con matrices **aprendidas**: q = x·W_q (su pregunta), k = x·W_k (su etiqueta) y v = x·W_v (su contenido). La salida de un token es:

**salida = Σⱼ pesoⱼ · vⱼ**, con los pesos dados por qué tan compatible es su q con cada kⱼ.

Una analogía (de Raschka): es como una **base de datos difusa**. La consulta se compara con todas las claves, y en vez de devolver solo un registro, devuelve una **mezcla** de todos los valores, pesada por el parecido.

**Ojo:** los **pesos de atención no son parámetros** del modelo. Se recalculan para cada frase. Lo que se aprende son W_q, W_k y W_v (pregunta de la p. 13).

### 4. La fórmula en cuatro pasos (p. 14)

**Attention(Q, K, V) = softmax(Q Kᵀ / √d_k) · V**

1. **Q Kᵀ**: el producto punto de cada query con cada key da los **puntajes** de relevancia.
2. **÷ √d_k**: se escalan para que el softmax no se sature.
3. **softmax** por fila: los **pesos**, positivos y que suman 1.
4. **· V**: mezcla los valores con esos pesos y da el **vector de contexto**.

Los pasos 1–3 deciden **a quién** mirar; el paso 4 **combina** la información.

### 5. ¿Por qué dividir por √d_k? (p. 15)

Si los números de q y k tienen media 0 y varianza 1, su producto punto (una suma de d_k productos) tiene **varianza d_k**. Con d_k = 256, los puntajes son enormes, el softmax da casi todo el peso a uno solo ("one-hot") y sus gradientes se vuelven casi 0: la red **deja de aprender**. Dividir por √d_k devuelve la varianza a 1.

### 6. Máscara causal (p. 16)

Para generar texto, la posición t **no puede ver** las posiciones t+1, t+2, …, porque estaría viendo la respuesta. Se pone **−∞** en esos puntajes **antes** del softmax, y como e^(−∞) = 0, su peso queda exactamente en 0. Código de la slide:

```python
def atencion(Q, K, V, causal=False):
    d_k = K.shape[-1]
    scores = Q @ K.T / np.sqrt(d_k)
    if causal:
        n = scores.shape[0]
        mascara = np.triu(np.ones((n, n), dtype=bool), k=1)   # True above the diagonal
        scores = np.where(mascara, -np.inf, scores)
    pesos = softmax(scores, axis=-1)
    return pesos @ V, pesos
```

### 7. Multi-head, posición y arquitectura (pp. 9, 18, 21–23)

- **Multi-head:** h atenciones en paralelo, cada una con sus propias W, de tamaño d_model/h, que se concatenan y se proyectan con W^O. El costo total es parecido al de una sola cabeza. Cada cabeza puede fijarse en algo distinto (el token anterior, el primero, una palabra repetida…), y eso **se observa**, no se programa. Más no siempre es mejor: 1 cabeza da 24.9 BLEU, 8 dan 25.8 y 32 dan 25.4.
- **Posición:** la atención **no sabe de orden**: "el gato muerde al perro" y "el perro muerde al gato" serían el mismo conjunto de vectores. Por eso se **suma** una señal de posición (sinusoidal o aprendida) o se rotan q y k (RoPE).
- **Un bloque** = atención (trae información de otras posiciones) + red feed-forward (donde se guarda casi todo lo memorizado). Arriba de la pila, el **unembedding** da los logits y el softmax da P(siguiente token).
- **Encoder, decoder:** el encoder ve toda la frase (BERT, para clasificar o representar); el decoder solo ve hasta la posición actual (GPT, para generar); el encoder-decoder agrega atención cruzada (T5, traducción). **Los LLM actuales son solo decoder.**
- **Entrenamiento:** auto-supervisado, con pares (prefijo → siguiente token) de una ventana deslizante sobre el texto ([LLM Pretraining and Alignment](llm-pretraining-and-alignment.md)).

### 8. Verlo en un modelo real (notebook de GPT-2)

El notebook de apoyo del curso ([GPT-2 attention](../sources/code-ia-generativa-notebooks.md)) reconstruye la fórmula a mano y la compara con la de GPT-2 (124 M parámetros, 12 capas × 12 cabezas). En *"When Tom and Anna went to the park, Tom gave a ball to ___"* encuentra, midiendo, las cabezas que llevan "Anna" hasta la última posición. Lección: **atención no es comprensión**. Que una cabeza mire a "Anna" significa que transporta esa información, no que el modelo "sepa" quién es Anna.

## Pseudocódigo intuitivo (para explicar en el examen)

> **Idea (ES):** Cada palabra pregunta "¿quién me ayuda a entenderme?". Compara su pregunta con la etiqueta de cada palabra anterior, convierte esas comparaciones en porcentajes que suman 100 %, y arma su nuevo significado mezclando el contenido de las otras palabras según esos porcentajes.

**Antes de empezar: qué significa cada cosa**

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| n | cuántos tokens tiene la frase | sequence length |
| X | la tabla de embeddings: una fila por token | input embeddings |
| W_q, W_k, W_v | tres matrices de pesos aprendidas en el entrenamiento | projection matrices |
| Q, K, V | las preguntas, etiquetas y contenidos de todos los tokens (una fila cada uno) | queries, keys, values |
| d_k | cuántos números tiene cada fila de Q y K | key dimension |
| Kᵀ | K "acostada" (filas ↔ columnas), para poder multiplicar | transpose |
| softmax | convierte números en porcentajes positivos que suman 1: e^(sᵢ) / Σⱼ e^(sⱼ) | softmax |
| −∞ | "menos infinito": tras el softmax, su peso es exactamente 0 | minus infinity |

**Pasos** — en inglés (como lo escribes en el examen) y debajo en español (para entender):

*Scaled dot-product self-attention (with causal mask)*

1. Project the inputs: Q = X·W_q, K = X·W_k, V = X·W_v.
   - *ES:* Calcula para cada token su pregunta, su etiqueta y su contenido, multiplicando su vector por las tres matrices aprendidas.
2. Score every pair: S = Q·Kᵀ / √d_k.
   - *ES:* Puntaje de la palabra i con la palabra j = (pregunta de i · etiqueta de j), dividido por la raíz de d_k para que no sea gigante.
3. Causal mask: set S[i][j] = −∞ for every j > i.
   - *ES:* Tapa el futuro: la palabra i no puede mirar a las que vienen después.
4. Weights: apply softmax to each row of S.
   - *ES:* Convierte cada fila de puntajes en porcentajes que suman 1 (las casillas tapadas quedan en 0).
5. Output: Z = weights · V.
   - *ES:* El nuevo vector de cada palabra = mezcla de los contenidos, cada uno multiplicado por su porcentaje.
6. Multi-head: repeat steps 1–5 with h different sets of W, concatenate the results and multiply by W^O.
   - *ES:* Haz lo mismo con varias "cabezas" a la vez, pega los resultados y proyecta una vez más.

**Ejemplo con números** (el ejemplo hecho a mano en clase, sesión 02, p. 17). Tres tokens, d_k = 2:
Q = [[1,0],[0,1],[1,1]], K = [[1,0],[0,1],[1,0]].
- Paso 2 (puntajes sin dividir): fila 1 = [1, 0, 1]; fila 2 = [0, 1, 0]; fila 3 = [1, 1, 1]. Divididos por √2 ≈ 1.414.
- Paso 3: la fila 1 solo ve el token 1; la fila 2 ve los tokens 1 y 2.
- Paso 4, fila 2: puntajes [0, 1/√2] = [0, 0.707]. e⁰ = 1 y e^0.707 ≈ 2.028, así que los pesos son [1/3.028, 2.028/3.028] = **[0.330, 0.670, 0]**. Sin dividir por √2 habrían sido [0.269, 0.731]: escalar suaviza.
- Fila 1 = [1, 0, 0] (solo se ve a sí mismo). Fila 3: puntajes iguales [1, 1, 1], así que los pesos son **[0.333, 0.333, 0.333]**, con o sin escalar.
- Paso 5, con v₁ = [1, 0] y v₂ = [0, 2]: salida del token 2 = 0.330·[1, 0] + 0.670·[0, 2] = **[0.330, 1.340]**. Es una **mezcla**, no una elección.

**Say it in the exam (EN):** "Self-attention projects each token into a query, a key and a value with learned matrices W_q, W_k, W_v. It scores every query against every key with a dot product divided by √d_k, applies a softmax per row to get weights that sum to one, and outputs the weighted sum of the values: softmax(QKᵀ/√d_k)V. The √d_k keeps the softmax from saturating. In a decoder, a causal mask sets future scores to −∞ so each token only sees itself and the past. Multi-head attention runs several of these in parallel. It costs O(n²d) per layer but has O(1) sequential steps, so it parallelizes, unlike an RNN."

**Dilo así (ES):** "La autoatención proyecta cada token en una consulta, una clave y un valor con matrices aprendidas. Compara cada consulta con cada clave con un producto punto dividido por la raíz de d_k, aplica softmax por fila para tener pesos que suman uno, y devuelve la suma de los valores pesada por esos pesos. Dividir por √d_k evita saturar el softmax. En un decodificador, la máscara causal pone −∞ en el futuro. Cuesta O(n²d) por capa, pero se paraleliza, a diferencia de una RNN."

## Errores comunes y tips de examen

- **Los pesos de atención no se aprenden**: se calculan para cada entrada. Lo aprendido son W_q, W_k, W_v (y W^O).
- La máscara va **antes** del softmax (−∞), no después. Ponerla después y renormalizar da lo mismo, pero cuesta más.
- √d_k se aplica a los **puntajes**, no a los valores.
- Sin señal de posición, el transformer no distingue el orden de las palabras.
- En el transformer original, **512 es d_model** (el tamaño de los vectores), no la ventana de contexto.
- La ventana de contexto **no es memoria**: cada llamada a la API empieza de cero.

## Relacionado

- [Classical Generative Models](classical-generative-models.md) (lo que el transformer reemplaza)
- [LLM Pretraining and Alignment](llm-pretraining-and-alignment.md)
- [LLM Decoding and Prompting](llm-decoding-and-prompting.md)
- [Neural Networks](neural-networks.md)
- [Gradient Descent](gradient-descent.md)

## Fuentes

- [IA Generativa · sesión 02](../sources/slides-genai-02-transformer.md), pp. 7–9 (motivación, tokens, bloques), 11–18 (atención, √d_k, máscara, ejemplo, multi-head), 21–23 (posición, encoder/decoder). Vaswani et al. (2017) §3.2, Tabla 1, Tabla 3; Raschka (2024) caps. 2–3.
- [Notebook de atención de GPT-2](../sources/code-ia-generativa-notebooks.md) (material de apoyo, no calificado).
- [Slides 07](../sources/slides-07-introduction-to-machine-learning.md), slide 14 (RNN y transformers en PLN).
