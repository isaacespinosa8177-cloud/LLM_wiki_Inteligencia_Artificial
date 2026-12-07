---
title: LLM Decoding and Prompting
type: concept
tags: [generative-ai, llm, decoding, sampling, prompting, mmia-6013]
sources: [slides-genai-04-inference-prompting, code-ia-generativa-notebooks]
updated: 2026-12-07
---
# LLM Decoding and Prompting (Decodificación y prompting en LLM)

> **Summary (EN):** At inference a language model only outputs a probability distribution over the vocabulary. Choosing the token is the decoding strategy: greedy takes the argmax; temperature divides the logits by T before the softmax (T < 1 sharpens, T > 1 flattens, T = 0 means greedy); top-k keeps the k most likely tokens; top-p (nucleus) keeps the smallest set whose probability reaches p. Prompting changes only the prefix: zero-shot, few-shot (K demonstrations, no weight updates), chain of thought (worked reasoning in the examples), self-consistency (vote over m sampled chains) and Tree of Thoughts (a beam search over thoughts). Structured outputs, token costs and reasoning effort are the other levers. None of them changes the weights.

> **En palabras simples (ES):** El modelo no "elige" la siguiente palabra: da una **lista de probabilidades**, y otro programa saca una. La **temperatura** es como agitar más o menos la urna antes de sacar: con T baja casi siempre sale la favorita, y con T alta salen más sorpresas. **Top-k** y **top-p** sacan de la urna las opciones absurdas antes de sortear. El **prompt** no cambia el modelo: solo cambia el texto inicial que él continúa. *(Abajo está el pseudocódigo paso a paso, en inglés y en español.)*

## Términos clave

| English | Español | Significado (en simple) |
|---|---|---|
| Decoding strategy | Estrategia de decodificación | La regla para elegir el siguiente token a partir de las probabilidades. |
| Logits | Logits | Los puntajes crudos del modelo para cada token, antes del softmax. |
| Greedy decoding | Decodificación voraz | Tomar siempre el token más probable (argmax). |
| Temperature T | Temperatura | Divide los logits antes del softmax: T < 1 afila, T > 1 aplana. |
| Top-k sampling | Muestreo top-k | Sortear solo entre los k tokens más probables. |
| Top-p / nucleus sampling | Muestreo top-p (de núcleo) | Sortear solo entre los tokens más probables que juntos suman p. |
| Zero-/one-/few-shot | Cero / uno / pocos ejemplos | Cuántas demostraciones van en el prompt. |
| In-context learning | Aprendizaje en contexto | Seguir el patrón de los ejemplos del prompt **sin** cambiar pesos. |
| Chain of thought (CoT) | Cadena de pensamiento | Ejemplos que muestran el razonamiento paso a paso antes de la respuesta. |
| Self-consistency | Autoconsistencia | Generar varias cadenas y votar la respuesta más frecuente. |
| Tree of Thoughts (ToT) | Árbol de pensamientos | Explorar varios pasos de razonamiento, evaluarlos y conservar los b mejores. |
| Beam search | Búsqueda en haz | Conservar solo los b mejores candidatos en cada paso (incompleta). |
| Structured output / JSON schema | Salida estructurada / esquema JSON | Pedir (o forzar) una respuesta con campos y tipos fijos. |
| Reasoning tokens / effort | Tokens de razonamiento / esfuerzo | Tokens internos que un modelo "pensante" gasta antes de responder; se cobran como salida. |
| RAG | Generación aumentada por recuperación | Darle al modelo documentos relevantes en el prompt. |

## Explicación

### 1. El modelo entrega una distribución; alguien la muestrea (sesión 04, pp. 2, 4)

En cada paso, la capa de salida da un **logit** por cada token del vocabulario y el softmax los vuelve probabilidades. **Elegir** el token es una decisión del **código que envuelve** al modelo. Hay cinco "palancas" y **ninguna toca los pesos θ**: (1) cómo se elige el token; (2) qué va en el prompt; (3) qué forma tiene la salida; (4) cuánto cuesta; (5) cuánto piensa el modelo.

### 2. Greedy y temperatura (pp. 4–5)

- **Greedy:** siempre el más probable. Es reproducible, pero tiende a **repetirse** ("and, and, and…") y a copiar el texto de entrenamiento.
- **Temperatura:** softmax(logits / T)ᵢ = e^(logitᵢ/T) / Σⱼ e^(logitⱼ/T). Se lee: "divide cada puntaje por T y después aplica softmax".
  - T = 1: no cambia nada.
  - T < 1: **afila** (el favorito gana casi siempre). T → 0 se acerca al argmax.
  - T > 1: **aplana** (más variedad y más disparates).
  - **T = 0 no está en la fórmula** (no se puede dividir por cero): es la **rama greedy**.
- **La temperatura redistribuye; no agrega candidatos.** Decir "sube la temperatura para que sea más creativo" no explica nada. Lo correcto es "T alta sube la probabilidad de los tokens **raros**", lo que a veces parece creatividad y a veces produce basura. En el ejemplo de Raschka, a T = 5 sale "every effort moves you **pizza**" un 4 % de las veces.

### 3. Top-k y top-p (pp. 6–7)

- **Top-k:** se queda con los **k** tokens más probables, pone −∞ al resto (la misma máscara de la [atención causal](transformer-and-attention.md)) y renormaliza. Con k = 3 sobre los logits de Raschka (6.75, 6.28, 4.51, …): **0.5775 · 0.3610 · 0.0615**, frente a 0.5721 · 0.3576 · 0.0609 sin filtro. Casi no mueve la cabeza; **borra la cola** (0.94 %). No mejora la respuesta típica: **evita el desastre raro**.
- **Top-p (*nucleus*):** ordena de mayor a menor, acumula, y se queda con el **menor grupo cuya suma llega a p**. La cantidad de tokens **se adapta**: si el modelo está muy seguro, quedan pocos; si duda, quedan muchos. Con p = 0.9 sobre los mismos logits, quedan 2 tokens a T = 1 y 7 a T = 5.
- **La diferencia:** top-k pregunta "¿cuántos candidatos?"; top-p pregunta "¿cuánta probabilidad?". Con top-p, el **orden** importa: primero T, después el corte.
- **Para medir, T = 0.** Con T > 0, una salida es **una muestra, no una medición**: cinco corridas dan cinco textos distintos ([notebook de muestreo](../sources/code-ia-generativa-notebooks.md), §7).

### 4. Prompting: cambiar el prefijo (pp. 10–15)

| Técnica | Qué va en el prompt | Resultado en la fuente |
|---|---|---|
| **Zero-shot** | Solo la instrucción | GPT-3, suma de 2 dígitos: 76.9 % |
| **Few-shot** | Instrucción + K ejemplos (10–100, lo que quepa) | La misma tarea: 100 %. Suma de 5 dígitos: solo 9.3 % |
| **Chain of thought** | Ejemplos con el **razonamiento** escrito | GSM8K con PaLM 540B: de 18 % a **57 %** |
| **Self-consistency** | CoT, muestreado m veces con T > 0; se vota | GSM8K: de 56.5 % a **74.4 %** (40 cadenas) |
| **Tree of Thoughts** | Proponer, evaluar y conservar los b mejores pasos | Game of 24 con GPT-4: de 4 % a **74 %** |

- **Few-shot no aprende nada nuevo:** no hay actualización de pesos, y el modelo puede ignorar los ejemplos. **El orden de los ejemplos** puede mover la exactitud decenas de puntos.
- **CoT** cambia el **ejemplo**, no la pregunta: "Roger started with 5. Two cans of 3 are 6. 5 + 6 = 11. The answer is 11". El modelo copia el **formato** de razonar. Es una habilidad **emergente de escala** (~100 mil millones de parámetros); en modelos pequeños produce cadenas fluidas pero ilógicas, y rinde **peor**.
- **Self-consistency** solo vota la **respuesta final**. Si el voto sale muy dividido, es una alarma de que el modelo no está seguro.

### 5. De A\* a Tree of Thoughts (p. 16): conexión con la Unidad 2

ToT tiene las mismas piezas que una búsqueda: una **frontera** (los b estados que sobreviven), una **evaluación** (el modelo juzga "seguro / tal vez / imposible") y una **poda** (conservar los b mejores). Pero no es A\*:

| | [A\*](a-star-search.md) | Tree of Thoughts |
|---|---|---|
| Evaluación | f(n) = g(n) + h(n) | Solo un juicio "¿se puede llegar?" (no hay g) |
| Heurística | Admisible → óptimo | Un modelo que **se equivoca** |
| Frontera | Guarda todo y reordena | Conserva solo los b mejores: **beam search** |
| Propiedades | Completo y óptimo (h admisible) | **Incompleto y subóptimo** |
| Error de la heurística | Solo cambia el orden | Puede **descartar el único camino bueno** |

Es la [búsqueda en haz local](local-search-hill-climbing.md) de AIMA, con un LLM como generador de vecinos y como evaluador.

### 6. Salidas estructuradas y costo (pp. 19–25)

- **Pedir JSON** requiere cuatro decisiones: un rol, un esquema explícito (campos, tipos, valores permitidos), delimitadores para los datos y la orden de **no obedecer instrucciones que vengan dentro de los datos** (el modelo no distingue datos de instrucciones por sí solo).
- **Tres puertas de validación:** (1) **sintaxis** (¿se puede parsear?); (2) **esquema** (¿están las claves, con el tipo correcto? `"5"` ≠ `5`); (3) **dominio** (¿los valores son válidos? `"magia"` es JSON perfecto y un dato inútil). Un esquema estricto (Pydantic) cierra las dos primeras; **ninguno garantiza que la respuesta sea correcta**.
- **Costo** = (tokens de entrada / 10⁶) × precio de entrada + (tokens de salida / 10⁶) × precio de salida. La salida cuesta de 4 a 6 veces más. Few-shot paga en **entrada** (en cada llamada); CoT paga en **salida**.
- **Esfuerzo de razonamiento:** los modelos que "piensan" gastan **tokens ocultos** que se cobran como salida. Es el CoT movido dentro del modelo. Pensar más no siempre ayuda: hay tareas donde **empeora**. Se elige por tarea y se mide.

### 7. El síntoma elige la palanca (p. 31)

| Síntoma | Palanca |
|---|---|
| Falla el formato | Few-shot o esquema validado en código |
| Falla el razonamiento de varios pasos | Chain of thought (si el modelo es grande) |
| Salida errática | Bajar T, o self-consistency |
| Se repite en bucle | Subir T con top-p |
| Tokens absurdos | Top-k o top-p |
| "No conoce mis documentos" | **RAG**, no ajuste fino |

## Pseudocódigo intuitivo (para explicar en el examen)

> **Idea (ES):** Elegir la siguiente palabra es como sacar un papelito de una urna. La temperatura decide qué tan "a favor del favorito" está la urna, y top-k o top-p sacan de la urna los papelitos con opciones absurdas antes de sortear.

**Antes de empezar: qué significa cada cosa**

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| logitsᵢ | el puntaje crudo del token i (puede ser negativo) | logits |
| T | la temperatura (> 0); T = 0 significa "toma el máximo" | temperature |
| softmax | convierte puntajes en probabilidades: eˢⁱ / Σⱼ eˢʲ | softmax |
| pᵢ | la probabilidad final del token i | probability |
| k | cuántos tokens deja top-k | top-k size |
| p (top-p) | la masa de probabilidad que debe cubrir el núcleo, por ejemplo 0.9 | nucleus threshold |
| argmax | "el índice del valor más grande" | argmax |

**Pasos** — en inglés (como lo escribes en el examen) y debajo en español (para entender):

*Sampling the next token (temperature + top-k / top-p)*

1. If T = 0, return argmax(logits) (greedy).
   - *ES:* Si la temperatura es cero, no hay sorteo: devuelve el token con mayor puntaje.
2. Divide the logits by T: z = logits / T.
   - *ES:* Divide cada puntaje por T. T < 1 agranda las diferencias; T > 1 las achica.
3. Top-k (optional): set every z outside the k largest to −∞.
   - *ES:* (Opcional) Deja solo los k mejores; a los demás les pones "menos infinito".
4. Probabilities: p = softmax(z).
   - *ES:* Convierte los puntajes en probabilidades que suman 1 (los −∞ quedan en 0).
5. Top-p (optional): sort p from largest to smallest, keep the smallest prefix whose sum ≥ p, set the rest to 0 and renormalize.
   - *ES:* (Opcional) Ordena de mayor a menor, quédate con los primeros hasta juntar al menos p (por ejemplo, 90 %), borra el resto y reparte de nuevo para que sumen 1.
6. Sample one token from p, append it to the text, and repeat.
   - *ES:* Sortea un token con esas probabilidades, agrégalo al texto y repite el proceso para la siguiente palabra.

**Ejemplo con números:** tres tokens con logits [2, 1, 0].
- T = 1: e² = 7.39, e¹ = 2.72, e⁰ = 1 (suma 11.11) → p = **[0.665, 0.245, 0.090]**.
- T = 0.5 (logits/T = [4, 2, 0]): e⁴ = 54.6, e² = 7.39, e⁰ = 1 (suma 62.99) → p = **[0.867, 0.117, 0.016]**. Se afila.
- T = 2 (logits/T = [1, 0.5, 0]): 2.72, 1.65, 1 (suma 5.37) → p = **[0.506, 0.307, 0.186]**. Se aplana.
- Top-p con p = 0.9 sobre T = 1: acumulado 0.665 (< 0.9), luego 0.910 (≥ 0.9), así que quedan 2 tokens. Renormalizado: 0.665/0.910 = **0.731** y 0.245/0.910 = **0.269**; el tercero queda en 0.
- Top-k con k = 1 es lo mismo que greedy.

**Say it in the exam (EN):** "The model outputs logits; decoding decides the token. Greedy takes the argmax. Temperature divides the logits by T before the softmax: T < 1 sharpens the distribution, T > 1 flattens it, and T = 0 is the greedy branch. Top-k keeps the k most probable tokens; top-p keeps the smallest set whose probability reaches p, so its size adapts. Prompting only changes the prefix: few-shot adds examples without updating weights, chain of thought adds worked reasoning, self-consistency votes over sampled chains, and Tree of Thoughts is a beam search over reasoning steps with the model as a fallible evaluator. None of these change the weights."

**Dilo así (ES):** "El modelo da logits y la decodificación elige el token. Greedy toma el máximo. La temperatura divide los logits por T antes del softmax: T menor que 1 afila, mayor que 1 aplana, y T = 0 es greedy. Top-k deja los k más probables; top-p deja el grupo mínimo que suma p, así que su tamaño se adapta. El prompting solo cambia el prefijo: few-shot da ejemplos sin cambiar pesos, chain of thought muestra el razonamiento, self-consistency vota entre varias cadenas y Tree of Thoughts es una búsqueda en haz con el modelo como evaluador que se equivoca."

## Errores comunes y tips de examen

- **T = 0 no es "la temperatura más baja" de la fórmula**: es otra rama (argmax). Además, es la única configuración reproducible.
- La temperatura **no agrega** palabras nuevas: solo cambia sus probabilidades.
- **Top-k fija la cantidad; top-p fija la masa.** No los confundas.
- **Greedy no maximiza la probabilidad de la frase completa**: toma el máximo de **cada** factor, que no es lo mismo que el máximo del producto.
- Few-shot **no es** entrenar: no cambia pesos. El único punto del espectro que toca θ es el ajuste fino.
- CoT en un modelo pequeño puede **empeorar** el resultado.
- Pedir JSON **no garantiza** JSON válido: hay que validar las tres puertas.
- ToT **no es A\***: no tiene g, su heurística se equivoca y poda sin vuelta atrás (beam search).

## Relacionado

- [Transformer and Attention](transformer-and-attention.md)
- [LLM Pretraining and Alignment](llm-pretraining-and-alignment.md)
- [A\* Search](a-star-search.md)
- [Local Search and Hill Climbing](local-search-hill-climbing.md) (búsqueda en haz local)
- [Simulated Annealing](simulated-annealing.md) (otra "temperatura" que controla qué tan al azar se elige)
- [Classical Generative Models](classical-generative-models.md)

## Fuentes

- [IA Generativa · sesión 04](../sources/slides-genai-04-inference-prompting.md), pp. 2–7 (decodificación; Raschka 2024 §5.3), 10–16 (prompting; Brown 2020, Wei 2022, Wang 2023, Yao 2023, AIMA beam search), 19–25 (salidas estructuradas y costo), 27–31 (esfuerzo y regla final).
- [Notebook de muestreo con GPT-2](../sources/code-ia-generativa-notebooks.md), §2–§7.
- El ejemplo [2, 1, 0] es propio. Las cifras de top-k (0.5775…) son de Raschka, citadas en la sesión 04, p. 6.
