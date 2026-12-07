---
title: LLM Pretraining and Alignment
type: concept
tags: [generative-ai, llm, training, alignment, rlhf, mmia-6013]
sources: [slides-genai-03-pretraining-alignment, slides-genai-01-bayes-generative-discriminative]
updated: 2026-12-07
---
# LLM Pretraining and Alignment (Preentrenamiento y alineamiento de LLM)

> **Summary (EN):** A foundation model is built in stages. Pretraining is self-supervised maximum likelihood on a huge unlabeled corpus: the label is the next token, the loss is cross-entropy (−log of the probability given to the correct token), perplexity = exp(loss), and gradient descent updates θ ← θ − η∇L. The resulting base model completes text but does not follow instructions. Alignment first applies supervised fine-tuning (SFT) on demonstrations, then preference tuning: RLHF trains a reward model on human comparisons (Bradley-Terry) and optimizes the policy with PPO plus a KL penalty; DPO removes the reward model and the RL loop (implicit reward β log π_θ/π_ref); Constitutional AI uses written principles and AI feedback. Where answers can be checked, rule-based rewards (GRPO, DeepSeek-R1) replace preferences.

> **En palabras simples (ES):** Primero el modelo **lee muchísimo texto** y aprende a adivinar la siguiente palabra. Así aprende mucho del idioma y del mundo, pero solo sabe "continuar" texto, no "responder". Después se le **enseña a ser un asistente**: con ejemplos de buenas respuestas (SFT) y con personas que dicen cuál de dos respuestas es mejor (preferencias). Es como alguien que leyó toda la biblioteca y luego hace prácticas de atención al cliente. *(Abajo está el pseudocódigo paso a paso, en inglés y en español.)*

## Términos clave

| English | Español | Significado (en simple) |
|---|---|---|
| Pretraining | Preentrenamiento | Aprender a predecir el siguiente token con un corpus enorme, sin etiquetas humanas. |
| Self-supervision | Auto-supervisión | La etiqueta sale del propio texto (el siguiente token). |
| Base / foundation model | Modelo base / fundacional | El resultado del preentrenamiento: completa texto, pero no sigue instrucciones. |
| Cross-entropy loss | Pérdida de entropía cruzada | −log(probabilidad que el modelo dio al token correcto), promediada. |
| Perplexity | Perplejidad | exp(pérdida): "entre cuántos tokens duda" el modelo, en promedio. |
| Learning rate η | Tasa de aprendizaje | Qué tan grande es cada paso de corrección de los pesos. |
| SFT (supervised fine-tuning) | Ajuste fino supervisado | Seguir entrenando con pares (instrucción, buena respuesta). |
| Preference pair (x, y_w, y_l) | Par de preferencia | Un prompt x con una respuesta preferida y_w y una rechazada y_l. |
| Reward model r_φ | Modelo de recompensa | Una red que da un puntaje a una respuesta; imita las preferencias humanas. |
| RLHF | Aprendizaje por refuerzo con retroalimentación humana | Mejorar la política con RL usando el modelo de recompensa. |
| PPO | Optimización de política proximal | El algoritmo de RL que usa RLHF. |
| KL penalty | Penalización KL | Castigo por alejarse demasiado del modelo de referencia. |
| Policy π_θ / reference π_ref | Política / referencia | El modelo que se entrena / una copia congelada para compararse. |
| DPO | Optimización directa de preferencias | Aprende de las preferencias sin modelo de recompensa separado y sin RL. |
| Constitutional AI (RLAIF) | IA constitucional | El modelo se critica a sí mismo con principios escritos; la IA etiqueta la inofensividad. |
| GRPO | Optimización de política relativa al grupo | Compara cada respuesta con las otras del mismo grupo; usa recompensas verificables. |
| Alignment tax | Impuesto de alineamiento | Lo que se pierde en algunos benchmarks por alinear. |

## Explicación

### 1. El ciclo de vida (sesión 03, p. 2)

**Preentrenamiento** → modelo base → **SFT** → **ajuste por preferencias** (RLHF, DPO o Constitutional AI) → **inferencia**. La inferencia **no entrena nada**: es usar el modelo ([LLM Decoding and Prompting](llm-decoding-and-prompting.md)).

### 2. Preentrenamiento: la etiqueta se fabrica sola (pp. 4–6)

- **Auto-supervisión:** se toma el texto y se **desplaza una posición**. Para "el gato come", los pares son ("el" → "gato") y ("el gato" → "come"). No hacen falta anotadores, así que sirven corpus gigantes.
- **Pérdida:** seis pasos: logits → softmax → probabilidad del token correcto → log → promedio → por −1. Eso es la **entropía cruzada**. Minimizarla es **maximizar la verosimilitud** del corpus. "Maximizar la verosimilitud equivale a minimizar el error" (Bishop) es la misma frase que "el objetivo es maximizar la verosimilitud del token correcto" (Raschka).
- **Perplejidad = exp(pérdida).** Si el modelo duda por igual entre 4 tokens, la perplejidad es 4. Sin entrenar da unos 48 725 sobre un vocabulario de 50 257: está casi totalmente perdido. **No mide** si el texto es verdadero o fluido.
- **Paso de gradiente:** θ ← θ − η · ∇_θL. El gradiente dice hacia dónde **sube** la pérdida; por eso se **resta**. En PyTorch son tres líneas: `zero_grad()`, `backward()`, `step()`. Es el [descenso de gradiente](gradient-descent.md) de la Unidad 4, aplicado a miles de millones de pesos.
- **Escala:** GPT-3 tiene 175 mil millones de parámetros y se entrenó con 300 mil millones de tokens, con un costo estimado de unos 4.6 M USD. Llama 2 7B costó unos 690 000 USD en GPU.

### 3. Lo que el preentrenamiento da y lo que no (pp. 8, 10)

- **Sí:** completa texto, aprende un poco de pocos ejemplos y muestra **comportamiento emergente** (traducir sin haber sido entrenado para eso).
- **No:** no "entiende", no sigue bien las instrucciones y no distingue **responder** de **continuar**. Ante "¿Cuál es la capital de Francia?" puede continuar con "¿Cuál es la capital de Italia?", como en una lista de preguntas de internet.
- **¿Por qué?** No le falta información: **le falta el objetivo**. Fue entrenado para predecir texto de internet, no para ayudar.

### 4. SFT: aprender el formato de asistente (pp. 11–12)

Se recogen **demostraciones** (una instrucción y la respuesta deseada), se envuelven en una plantilla y se sigue entrenando **con la misma pérdida**:

```
Below is an instruction that describes a task.
Write a response that appropriately completes the request.
### Instruction:
What is an antonym of 'complicated'?
### Response:
An antonym of 'complicated' is 'simple'.
```

**Cambia la distribución de los datos, no el objetivo.** InstructGPT usó 13 000 prompts. Un InstructGPT de 1.3 B parámetros es **preferido** sobre GPT-3 de 175 B: alinear vale más que multiplicar el tamaño por 100.

### 5. RLHF: tres pasos (pp. 13–16)

1. **SFT** → π^SFT.
2. **Modelo de recompensa:** personas comparan pares de respuestas y una red r_φ aprende a dar más puntaje a la preferida. Usa el modelo de **Bradley-Terry**: P(y_w ≻ y_l) = σ(r(y_w) − r(y_l)), donde σ es la función sigmoide. Solo importan las **diferencias**: un puntaje aislado no significa nada.
3. **PPO:** se ajusta la política para sacar más recompensa, con una **penalización KL** por alejarse de π^SFT, para que no "engañe" al modelo de recompensa (sobre-optimización).

Detalles: los etiquetadores coinciden ~73 % de las veces. El alineamiento cuesta poco cómputo (60 frente a 3 640 petaflops/s-días del preentrenamiento), pero tiene un **impuesto**: empeora algunos benchmarks, y se mitiga mezclando gradientes de preentrenamiento (PPO-ptx).

### 6. DPO y Constitutional AI (pp. 18–22)

| | SFT | RLHF | DPO | Constitutional AI |
|---|---|---|---|---|
| Datos | Demostraciones | Comparaciones humanas | Comparaciones | Principios escritos + comparaciones de utilidad |
| ¿Modelo de recompensa aparte? | No aplica | **Sí** | **No** (implícito) | Sí ("modelo de preferencias") |
| ¿Bucle de RL? | No | **Sí** (PPO) | **No** | Sí |
| ¿Política de referencia? | No aplica | Sí | Sí | Heredada |
| Qué enseña | El formato de asistente | Qué es mejor y peor | Lo mismo, sin RL | Un criterio derivado de reglas explícitas |

- **DPO:** la recompensa "cambió de lugar": está **dentro** del modelo, r̂(x, y) = β · log(π_θ(y | x) / π_ref(y | x)). Si el modelo entrenado da a una respuesta más probabilidad que la referencia, eso cuenta como recompensa alta. Queda "una simple pérdida de clasificación".
- **Constitutional AI:** el modelo **critica y revisa** sus respuestas según principios escritos (16 de inofensividad, elegidos al azar). Nació porque el RLHF humano premiaba respuestas **evasivas** ("una IA que responde 'no sé' a todo sería inofensiva, pero inútil"). **No elimina** el trabajo humano: lo **reubica** en escribir principios y etiquetar utilidad.
- **Pila:** preentrenamiento → SFT → preferencias. RLHF, DPO y CAI son **tres formas de construir el tercer piso**, no un menú de pasos.

### 7. Recompensas verificables (p. 24)

En matemáticas y código, la respuesta **se puede comprobar**. DeepSeek-R1-Zero usa una recompensa por reglas (exactitud + formato `<think>`), sin un modelo de recompensa neuronal que se pueda "engañar". **GRPO** genera G respuestas por pregunta y mide cada una contra su grupo: Aᵢ = (rᵢ − r̄) / s_r. En AIME 2024 pasó de 15.6 % a 77.9 % de aciertos, y las respuestas se alargaron solas. Solo funciona donde hay verificador.

### 8. ¿Alineado a qué? (pp. 23, 25)

Al gusto de **un grupo concreto** de etiquetadores, investigadores y clientes. "Es imposible alinear un sistema con las preferencias de todos a la vez". La honestidad no se mide, y la veracidad se mide con un *proxy* (TruthfulQA). Después de alinear, el modelo **sigue siendo** un modelo generativo autorregresivo; solo cambió **hacia qué distribución** fue empujado.

## Pseudocódigo intuitivo (para explicar en el examen)

> **Idea (ES):** Preentrenar es como tapar la siguiente palabra de un libro, adivinarla y corregirse un poquito cada vez que fallas, millones de veces. Alinear es, después, practicar con un profesor que te muestra buenas respuestas y te dice cuál de dos respuestas tuyas es mejor.

**Antes de empezar: qué significa cada cosa**

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| θ (theta) | todos los pesos del modelo | parameters |
| x_<t | las palabras anteriores (el prefijo) | prefix / context |
| x_t | la palabra correcta que sigue | target token |
| P_θ(x_t \| x_<t) | la probabilidad que el modelo le da a la palabra correcta | predicted probability |
| L | la pérdida: el promedio de −log P_θ(x_t \| x_<t) | cross-entropy loss |
| ∇_θL | el gradiente: hacia dónde sube la pérdida para cada peso | gradient |
| η (eta) | la tasa de aprendizaje: el tamaño del paso | learning rate |
| r_φ | el modelo de recompensa (da puntaje a una respuesta) | reward model |
| y_w, y_l | respuesta preferida (*winner*) y rechazada (*loser*) | chosen / rejected |
| π_ref | copia congelada del modelo, para compararse | reference policy |

**Pasos** — en inglés (como lo escribes en el examen) y debajo en español (para entender):

*Pretraining (one step)*

1. Take a batch of text and shift it by one position: each prefix x_<t gets the next token x_t as its label.
   - *ES:* Toma un pedazo de texto; la etiqueta de cada posición es la palabra que sigue.
2. Forward pass: compute P_θ(x_t | x_<t) for every position.
   - *ES:* Pasa el texto por el modelo y mira qué probabilidad le dio a cada palabra correcta.
3. Loss: L = average of −log P_θ(x_t | x_<t) (cross-entropy).
   - *ES:* Pérdida = promedio de "menos el logaritmo de esa probabilidad". Si el modelo estaba seguro y acertó, es casi 0; si le dio poca probabilidad, es grande.
4. Update: θ ← θ − η·∇_θL (zero_grad, backward, step).
   - *ES:* Peso nuevo = peso viejo − tasa × gradiente. Repite con millones de pedazos de texto.

*Alignment (RLHF)*

1. SFT: fine-tune on (instruction, good answer) demonstrations with the same loss.
   - *ES:* Sigue entrenando con ejemplos de buenas respuestas, con la misma pérdida.
2. Collect comparisons: humans choose the better of two answers, y_w over y_l.
   - *ES:* Personas eligen cuál de dos respuestas es mejor.
3. Train the reward model so that r_φ(x, y_w) > r_φ(x, y_l).
   - *ES:* Entrena una red que dé más puntaje a la respuesta preferida.
4. Optimize the policy with PPO to maximize r_φ minus a KL penalty that keeps it close to π_ref.
   - *ES:* Ajusta el modelo para sacar más puntaje, pero castigando si se aleja mucho de la versión original.
5. (DPO instead of 3–4: train directly on the pairs, using the implicit reward β·log(π_θ/π_ref).)
   - *ES:* DPO se salta el modelo de recompensa y el RL: aprende directamente de los pares.

**Ejemplo con números:**
- **Pérdida:** el vocabulario es {A, B, C} y el modelo da los logits [2, 1, 0]. Softmax: e² = 7.389, e¹ = 2.718, e⁰ = 1, que suman 11.107, así que las probabilidades son **[0.665, 0.245, 0.090]**. Si la palabra correcta es A: pérdida = −ln(0.665) ≈ **0.41**, perplejidad = e^0.41 ≈ **1.5** (casi no duda). Si la correcta era C: pérdida = −ln(0.090) ≈ 2.41, perplejidad ≈ 11.1.
- **Sin entrenar** (todas las palabras iguales, sobre 50 257): pérdida = ln(50 257) ≈ 10.8 y perplejidad = 50 257.
- **Paso de gradiente:** un peso θ = 1.0 con gradiente 0.5 y η = 0.1 pasa a 1.0 − 0.1 × 0.5 = **0.95**.
- **Bradley-Terry:** con r(y_w) = 2 y r(y_l) = 1, P(y_w preferida) = σ(1) = 1/(1 + e⁻¹) ≈ **0.73**. Con 102 y 101 sale lo mismo: solo importa la diferencia.
- **GRPO:** 4 respuestas con recompensas [1, 0, 1, 0]. Media 0.5, desviación 0.5, así que las ventajas son [+1, −1, +1, −1]: se refuerzan las correctas y se desalientan las otras.

**Say it in the exam (EN):** "Pretraining is self-supervised maximum likelihood: the label is the next token, the loss is the cross-entropy −log P_θ(x_t | x_<t) averaged over the corpus, perplexity is exp(loss), and gradient descent updates θ ← θ − η∇L. The base model only continues text, so it is aligned: supervised fine-tuning on demonstrations, then preference tuning. RLHF trains a reward model on human comparisons and optimizes the policy with PPO plus a KL penalty to a reference model; DPO removes the reward model and RL, using the implicit reward β log(π_θ/π_ref); Constitutional AI uses written principles and AI feedback."

**Dilo así (ES):** "Preentrenar es máxima verosimilitud auto-supervisada: la etiqueta es el siguiente token, la pérdida es la entropía cruzada, la perplejidad es exp(pérdida) y el descenso de gradiente actualiza los pesos. El modelo base solo continúa texto, así que se alinea: SFT con demostraciones y después ajuste por preferencias. RLHF entrena un modelo de recompensa con comparaciones humanas y optimiza con PPO más una penalización KL; DPO elimina el modelo de recompensa y el RL; Constitutional AI usa principios escritos y retroalimentación de IA."

## Errores comunes y tips de examen

- **El gradiente no es el error**: es la dirección en que el error **sube**. Por eso se resta.
- **SFT no cambia el objetivo**, solo los datos. RLHF y DPO **sí** cambian el objetivo: ya no es MLE sobre texto, sino una preferencia relativa.
- **Más grande no es más alineado**: el InstructGPT de 1.3 B le gana a GPT-3 de 175 B en preferencia humana.
- "Alineado" **no** significa verdadero ni seguro.
- DPO **no** "elimina la recompensa": la vuelve **implícita**.
- Constitutional AI **no** elimina el trabajo humano: lo reubica.
- La perplejidad mide **incertidumbre**, no calidad ni verdad.

## Relacionado

- [Transformer and Attention](transformer-and-attention.md)
- [LLM Decoding and Prompting](llm-decoding-and-prompting.md)
- [Gradient Descent](gradient-descent.md)
- [Generative vs. Discriminative Models](generative-vs-discriminative-models.md) (MLE, foundation models)
- [Machine Learning Paradigms](machine-learning-paradigms.md) (auto-supervisado, refuerzo)

## Fuentes

- [IA Generativa · sesión 03](../sources/slides-genai-03-pretraining-alignment.md), pp. 2–25 (Ouyang et al. 2022; Rafailov et al. 2023; Bai et al. 2022; DeepSeek-AI 2025; Raschka 2024 caps. 5 y 7; Bishop 2006 p. 23, §5.2.4).
- [IA Generativa · sesión 01](../sources/slides-genai-01-bayes-generative-discriminative.md), p. 11 (entrenar = maximizar P(X | θ)).
- Los ejemplos con números son propios, salvo la perplejidad sin entrenar (48 725, p. 5).
