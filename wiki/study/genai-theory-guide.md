---
title: Generative AI — complete theory guide (sessions 01–04)
type: study
tags: [study, generative-ai, theory, test-2, mmia-6013]
sources: [slides-genai-01-bayes-generative-discriminative, slides-genai-02-transformer, slides-genai-03-pretraining-alignment, slides-genai-04-inference-prompting]
updated: 2026-12-08
---
# Generative AI — complete theory guide (Guía teórica completa de IA Generativa, sesiones 01–04)

> **Summary (EN):** A single plain-language walk through all the theory of MMIA 6013 sessions 01–04, written for session S5 of the [second-test plan](study-plan-test-2.md) at Isaac's request: theory first, check questions next, exercises last. It follows the course's single thread, the exact identity P(x₁…x_n) = ∏ P(x_t | x_<t). Session 01 asks what a generative model is and how classical models factorize P(X). Session 02 shows how a transformer learns each factor (tokens, attention, causal mask, decoder-only). Session 03 covers how it is trained: pretraining as maximum likelihood, then SFT and preference tuning (RLHF, DPO, Constitutional AI, GRPO). Session 04 covers how it is used without touching the weights: decoding (greedy, temperature, top-k, top-p), prompting (few-shot, CoT, self-consistency, ToT vs. A\*), structured outputs, cost and reasoning effort. Every slide's content is covered, including the in-class questions and their answers.

> **En palabras simples (ES):** Un LLM es una máquina que, dado un texto, dice **qué tan probable es cada posible pieza siguiente**. La sesión 01 explica la idea de "modelo que aprende cómo son los datos". La 02 explica **la máquina por dentro** (el transformer). La 03 explica **cómo se entrena**: primero leyendo internet para adivinar la siguiente pieza, y después enseñándole a ser un buen asistente. La 04 explica **cómo se usa** sin cambiarla: cómo se elige la palabra, qué se le escribe y cuánto cuesta.

**Cómo leer esta guía.** Está en el orden de las clases. Cada parte empieza con "la idea en una frase", y las preguntas que el profesor hizo en clase aparecen como **❓ Pregunta de clase** con su respuesta. Lo que no viene de las slides está marcado *(complemento: …)*. Las páginas de concepto tienen más detalle: [Generative vs. Discriminative](../concepts/generative-vs-discriminative-models.md) · [Classical Generative Models](../concepts/classical-generative-models.md) · [Transformer and Attention](../concepts/transformer-and-attention.md) · [LLM Pretraining and Alignment](../concepts/llm-pretraining-and-alignment.md) · [LLM Decoding and Prompting](../concepts/llm-decoding-and-prompting.md).

---

## 0. El hilo que une las cuatro clases

Hay **una sola fórmula** que aparece en las cuatro sesiones (sesión 01 p. 15, sesión 02 p. 23, sesión 03 p. 25 y sesión 04 p. 31):

**P(x₁, x₂, …, x_n) = P(x₁) · P(x₂ | x₁) · P(x₃ | x₁, x₂) ··· P(x_n | x₁, …, x_{n−1})**

**Qué significa cada cosa:**

| Símbolo | Qué es (en simple) |
|---|---|
| x₁, x₂, …, x_n | las piezas de un texto, en orden (por ejemplo, palabras) |
| P(x₁, …, x_n) | la probabilidad de **todo** el texto |
| P(x_t \| x₁, …, x_{t−1}) | la probabilidad de la pieza t **sabiendo** todas las anteriores; se abrevia P(x_t \| x_<t) |
| ∏ | "multiplica todos" (como Σ, pero multiplicando) |

**En palabras:** "la probabilidad de la frase *el gato duerme* = P(*el*) × P(*gato* sabiendo *el*) × P(*duerme* sabiendo *el gato*)".

Esta fórmula es la **regla del producto** y siempre es **exacta**. Todavía no es un modelo: es solo una forma de descomponer. Cada clase responde una pregunta distinta sobre ella:

| Sesión | Pregunta | Respuesta en una línea |
|---|---|---|
| 01 | ¿Qué es un modelo generativo y cómo se aproxima cada factor? | Un modelo de P(X). Hay varias "recetas" clásicas: Naive Bayes, GMM, bigramas, HMM y VAE. |
| 02 | ¿Qué máquina aprende bien cada factor P(x_t \| x_<t)? | El **transformer** con atención y máscara causal. |
| 03 | ¿Cómo se entrena esa máquina? | Preentrenamiento (adivinar la siguiente pieza) y después alineación (SFT, RLHF, DPO, CAI, GRPO). |
| 04 | ¿Cómo se usa sin cambiarla? | Eligiendo el token (temperatura, top-k, top-p), escribiendo el prompt y controlando la forma, el costo y el razonamiento. |

---

## Parte 1 — Sesión 01: Bayes, el puente entre discriminativo y generativo

### 1.1 La historia en cuatro escalones (p. 3)

La idea en una frase: **lo que se escribía a mano fue subiendo de nivel**, hasta que también la "representación" del significado se aprendió de los datos.

1. **IA simbólica (1950–80).** Expertos escribían reglas "si… entonces…" a mano. Por ejemplo, MYCIN tenía unas 600. *Lección:* mantener reglas a mano **no escala**.
2. **ML estadístico (1990–2000).** HMM, SVM y redes bayesianas **aprenden de datos**, pero las **características** (qué mirar) las diseñaba una persona.
3. **Deep learning (2012–2016).** AlexNet, RNN/LSTM y **word2vec** (2013). word2vec aprende qué significa una palabra mirando **las palabras que aparecen a su lado**. *Lección:* las representaciones también se aprenden.
4. **Atención y transformer.** En texto, el problema no era la potencia de cómputo:
   - la red recurrente (RNN) resumía **toda la frase en un solo vector**, y con frases largas se atascaba (un **cuello de botella**). La **atención** (2014) abrió ese cuello.
   - La recurrencia obligaba a procesar **palabra por palabra**, así que el entrenamiento no se podía paralelizar. El **transformer** (2017) la eliminó, y **GPT-3** (2020) mostró qué pasa cuando se escala.

**Lo que sobrevive del curso anterior (p. 4).** El profesor emparejó cinco técnicas de la IA clásica con cinco técnicas que hoy hacen "el mismo trabajo" usando un LLM: **Tree of Thoughts**, **DSPy**, **OPRO**, **EvoPrompt** y **GraphRAG**. El emparejamiento más claro es búsqueda (A\*) ↔ Tree of Thoughts, que se ve en la sesión 04. Los demás pares no están escritos en la slide; por los nombres, apuntan a algoritmos genéticos ↔ EvoPrompt y a lógica o grafos de conocimiento ↔ GraphRAG *(interpretación de esta guía)*. El profesor pidió explicar **qué problema comparten** las dos técnicas de cada par, no en qué se parecen sus nombres. Son "promesas del curso, no hechos": se revisan el último día.

### 1.2 P(X) frente a P(Y | X): las tres formas de Bishop (pp. 6–7)

La idea en una frase: **un modelo generativo aprende cómo son los datos; un discriminativo solo aprende a separarlos.**

**Qué significa cada cosa:**

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| X (o x) | la entrada: un correo, una foto | input |
| Y, C_k | la etiqueta o clase: spam/no spam; C_k es "la clase número k" | label / class |
| P(X) | qué tan probable es ver esa entrada en el mundo | data distribution |
| P(X, Y) | qué tan probable es la **pareja** (entrada, etiqueta) | joint |
| P(Y \| X) | probabilidad de la etiqueta **sabiendo** la entrada | posterior |
| P(X \| Y) | qué tan típica es esa entrada **dentro** de una clase | class-conditional likelihood |
| P(Y) | qué tan común es la clase antes de mirar la entrada | prior |

**Analogía.** Quieres distinguir gatos de perros.
- El **generativo** aprende **cómo es un gato** y **cómo es un perro**, tan bien que podría **dibujar uno nuevo**. Para clasificar una foto pregunta: "¿a cuál se parece más?".
- El **discriminativo** solo aprende **la frontera**: "si la oreja es así, es gato". No sabe dibujar nada.

**Las tres formas de Bishop:**

| | Qué aprende | Cómo clasifica | Ejemplos |
|---|---|---|---|
| (a) **Generativo** | p(x \| C_k) y p(C_k), que juntos dan la conjunta p(x, C_k) | Con Bayes: p(C_k \| x) = p(x \| C_k)·p(C_k) / p(x) | Naive Bayes, GMM, HMM, VAE, **GPT** |
| (b) **Discriminativo** | p(C_k \| x) directamente | Elige la clase más probable | Regresión logística |
| (c) **Función discriminante** | Una regla f(x) → clase, **sin probabilidades** | Aplica f | SVM, perceptrón |

En clase, (b) y (c) se agrupan como "discriminativos", siguiendo a Ng y Jordan.

**Bayes leído en palabras:** "probabilidad de la clase dada la entrada = qué tan típica es la entrada en esa clase × qué tan común es la clase ÷ qué tan común es la entrada en general". *Ejemplo:* si el 40 % de los correos son spam, el 60 % del spam contiene "gratis" y el 30 % de todos los correos contiene "gratis", entonces P(spam | gratis) = 0.6 × 0.4 / 0.3 = **0.8**.

**Dos definiciones de "generativo".**
- **Bishop:** solo (a) puede **muestrear entradas nuevas**, porque modela P(X). Es la definición del curso.
- **Huyen (2025):** "generativo" es lo que produce **salidas abiertas** (texto libre, imágenes). Clasifica por el **tipo de salida** y no dice qué distribución se modela.

> ❓ **Pregunta de clase (p. 7):** un BERT ajustado para clasificar sentimiento, ¿es generativo o discriminativo?
> **Respuesta: discriminativo.** Aprende P(etiqueta | texto) y **no puede producir texto nuevo**, aunque por dentro sea de la misma familia de arquitecturas que GPT. Lo que decide es **qué distribución modela**, no la arquitectura ni el tamaño.

### 1.3 No hay ganador: dos regímenes (Ng y Jordan 2001, p. 8)

La idea en una frase: **con pocos datos gana el generativo; con muchos, el discriminativo.**

- **La creencia popular** (Vapnik, compartida por Bishop): si solo quieres clasificar, estimar la conjunta P(X, Y) es gastar datos y cómputo, porque aprendes cosas que no necesitas.
- **Proposición 1 de Ng y Jordan:** con **infinitos datos**, el error del discriminativo es **menor o igual** que el del generativo. La creencia no es falsa: está **incompleta**.
- **Lo que falta:** la **velocidad** de aprendizaje. Si n es el número de características de la entrada:
  - Naive Bayes se acerca a su error final con unos **log n** ejemplos (del orden de);
  - la regresión logística necesita unos **n**.
  - *Ejemplo:* con n = 1 000 características, log n ≈ 7 frente a 1 000. Son órdenes de magnitud, no cifras exactas.
- **Conclusión:** las curvas de error **se cruzan**. Con pocos datos gana el generativo aunque su error final sea peor; con muchos, el discriminativo lo alcanza y lo supera. (Lo comprobaron en 15 conjuntos de datos.)

**Lo que P(X) "compra"** (lo que un discriminativo no puede hacer):
1. **Muestrear** datos nuevos. Eso es, literalmente, la IA generativa.
2. **Detectar valores atípicos** (*outliers*): si P(x) es muy baja, x es raro.
3. **Entrenar sin etiquetas.** Un **foundation model** (modelo fundacional) es un modelo preentrenado con un corpus enorme **sin etiquetas** que sirve de base para muchas tareas.

### 1.4 El puente bayesiano: el mismo teorema en dos niveles (pp. 10–11)

La idea en una frase: **Bayes sirve para tres cosas distintas, así que siempre di "posterior sobre qué".**

**A nivel de parámetros.** θ (theta) son los parámetros del modelo, por ejemplo los pesos de una red, y D son los datos.

**p(θ | D) = p(D | θ) · p(θ) / p(D)**   ("posterior ∝ verosimilitud × prior")

| Pieza | Nombre | Qué es (en simple) |
|---|---|---|
| p(θ) | prior | lo que suponemos de los parámetros **antes** de ver datos |
| p(D \| θ) | verosimilitud (*likelihood*) | qué tan probables son **los datos que vimos** si los parámetros fueran θ; se lee como función de θ |
| p(θ \| D) | posterior | lo que creemos de θ **después** de ver los datos |
| p(D) | evidencia | el número que hace que todo sume 1 (constante de normalización) |

**A nivel de clase o de latente.** El mismo teorema con otras piezas:
- prior = p(C_k) (o π_k en un GMM);
- verosimilitud = p(x | C_k);
- posterior = p(C_k | x) (o γ(z_k) en un GMM, la "responsabilidad").

**Regla de higiene:** di siempre **sobre qué** es la posterior: sobre θ, sobre la clase o sobre la latente.

**Máxima verosimilitud (MLE, *maximum likelihood estimation*).** Elegir el θ que hace **más probables los datos observados**, es decir, el que maximiza p(D | θ).
- Su **−log** es lo que el machine learning llama **función de error** o pérdida. Maximizar la verosimilitud = minimizar el error.
- **Entrenar un LLM es exactamente eso:** θ son los pesos, X es el corpus y se maximiza P(X | θ). En la sesión 03 esto se llama **preentrenamiento**.
- El **paso E** del algoritmo EM (abajo) es este teorema aplicado a la latente. Por eso Bayes "no es un preámbulo: es el motor".

### 1.5 Cuatro formas de factorizar P(X) (pp. 13–19)

La idea en una frase: **todos los modelos generativos definen P(X); lo que cambia es cómo la parten en pedazos fáciles.**

Antes, una palabra clave: **variable latente** = una variable que existe dentro del modelo pero **nunca se observa**. Por ejemplo, "de cuál grupo salió este punto".

#### Naive Bayes: el generativo mínimo (p. 13)

**P(X, Y) = P(Y) · P(x₁ | Y) · P(x₂ | Y) ··· P(x_n | Y)**

- **En palabras:** "primero se sortea la clase (spam o no); después, **cada palabra por separado**, sabiendo la clase".
- **Se estima contando:** P(spam) = fracción de correos que son spam; P("oferta" | spam) = frecuencia de "oferta" dentro del spam. Se usa el **suavizado de Laplace**, que suma 1 a cada conteo para que ninguna probabilidad quede en 0. Sin él, una sola palabra nunca vista en spam haría P(correo | spam) = 0.
- **No tiene latente:** la clase Y **sí se observa** al entrenar (las etiquetas están). Solo se sortea al generar.
- **Su par discriminativo** es la regresión logística: "la misma familia, con dos objetivos de ajuste distintos".
- **Su límite:** supone que las palabras son **independientes** dada la clase, y en el texto real eso casi nunca pasa ("Nueva" y "York" van juntas).

#### GMM: la latente que nunca se ve (p. 14; sesión 02, p. 3)

**p(x) = Σ_k π_k · N(x | μ_k, Σ_k)**

| Símbolo | Qué es (en simple) |
|---|---|
| K | cuántos grupos ("montículos") hay |
| π_k | el peso del grupo k: qué fracción de los datos viene de él; están entre 0 y 1 y suman 1 |
| N(x \| μ_k, Σ_k) | una campana de Gauss centrada en μ_k con forma (dispersión) Σ_k |
| z | la latente: **de qué grupo salió** el punto; nunca se observa |

- **En palabras:** "la densidad de x es una suma de K campanas; cada una pesa π_k".
- **Generar (muestreo ancestral):** primero se sortea el grupo z con probabilidades π; después se saca x de la campana de ese grupo. Eso hace `gmm.sample()`.
- **Responsabilidad γ(z_k) = p(z_k = 1 | x):** la probabilidad de que el punto x venga del grupo k. Es **Bayes aplicado a la latente**: γ_k = π_k·N(x | μ_k, Σ_k) / Σ_j π_j·N(x | μ_j, Σ_j).
- **EM (*expectation–maximization*), en cuatro pasos:** (1) inicializar los parámetros (a menudo con **K-means**, que converge en menos iteraciones y más baratas); (2) **paso E:** con los parámetros fijos, calcular las responsabilidades; (3) **paso M:** con las responsabilidades fijas, re-estimar μ_k, Σ_k y π_k como **promedios ponderados** por ellas; (4) medir la log-verosimilitud y repetir.
  - *Analogía:* no sabes de qué grupo es cada alumno. Adivinas (E: "este parece 70 % del grupo A"), recalculas el centro de cada grupo con esas adivinanzas (M) y repites.
  - *Por qué hace falta:* con una latente, el logaritmo cae sobre una **suma** (log Σ…) y no se puede despejar. EM trabaja con el log de la **conjunta** p(X, Z | θ), que sí es manejable.
  - **Garantía:** cada ciclo **sube** la log-verosimilitud (o la deja igual en un máximo local). **No** garantiza el máximo global: hay **máximos locales** y **singularidades** (una campana que se encoge sobre un solo punto).
- **Su límite:** cada punto es independiente; no modela **secuencias**.

#### Cadenas de Markov, bigramas y HMM (pp. 15–17)

Volvemos a la regla del producto. El modelo aparece cuando decides **qué hacer con cada factor** P(x_t | pasado):

| Decisión sobre el factor | Modelo |
|---|---|
| Depende solo de la pieza **anterior** | Cadena de Markov de orden 1 = **bigrama** ("un GPT de contexto 1") |
| Depende de las **M** anteriores | Cadena de orden M (más memoria, más parámetros) |
| Se intercala una cadena de **latentes discretas** | **HMM** (modelo de espacio de estados) |
| Una **red neuronal** que ve **todo** el prefijo aprende el factor | Modelo **autorregresivo**: el camino del LLM |

- **Bigrama:** P(x_t | x_{t−1}) se estima **contando** qué palabra sigue a cuál. *Ejemplo:* en "el gato come . el gato duerme", después de "gato" viene "come" 1 vez y "duerme" 1 vez, así que P(come | gato) = 0.5.
- **HMM:** una cadena de **estados ocultos** z₁, z₂, … Sus piezas son la matriz de transición **A** (cómo se pasa de un estado oculto al siguiente), el estado inicial **π** y las **emisiones** p(x_n | z_n) (qué observación produce cada estado). *Analogía:* no ves el clima (oculto), solo si la gente lleva paraguas (observado).

> ❓ **Pregunta de clase (p. 16):** "Un HMM solo recuerda el paso anterior". ¿Verdadero o falso?
> **Respuesta: falso.** La predicción p(x_{n+1} | x₁, …, x_n) depende de **todas** las observaciones anteriores, porque el estado oculto las va resumiendo. Lo que está limitado es la **capacidad**, no el alcance: toda la historia tiene que caber en **K estados discretos**.

**Contar no escala; compartir parámetros sí (p. 17).**
- Una tabla de conteos de orden M sobre K símbolos necesita **K^M · (K − 1)** números. *En palabras:* hay K^M historias posibles, y para cada una hay que dar K probabilidades que suman 1, o sea K − 1 libres. Crece **exponencialmente** con M.
- *Ejemplo:* con K = 50 000 palabras y M = 2, son 50 000² × 49 999 ≈ 1.25 × 10¹⁴ números. Imposible.
- **La salida, ya escrita por Bishop en 2006:** usar un modelo con parámetros, "como una red neuronal", para p(x_n | x_{n−M}, …, x_{n−1}). Así los parámetros crecen **linealmente** con M.
- Además, una tabla **no generaliza** a parejas que nunca vio; una red sí.

#### VAE: comprimir X en una latente continua (p. 18)

- Un **codificador** q_φ(z | x) recibe x y da la media μ y la varianza σ² de una latente **continua** z (un vector de números reales). Un **decodificador** p_θ(x | z) reconstruye x a partir de z.
- **Objetivo (ELBO):** reconstrucción − KL, donde la KL (divergencia de Kullback–Leibler) es un castigo que empuja la latente hacia una normal estándar N(0, I).
- **Truco de reparametrización:** z = μ + σ·ε con ε ∼ N(0, I). El azar queda en ε, así que se puede derivar respecto de μ y σ.
- **Genera** sacando z ∼ N(0, I) y decodificando: produce **todo x de una vez**, no pieza por pieza.
- **En texto falla:** una latente continua encaja mal con unidades discretas (palabras) y las muestras salen incoherentes.
- **Lo que deja:** la idea de **codificador-decodificador** y de **espacio latente**.

#### Tabla resumen: todo modelo generativo define P(X) (p. 19)

| Modelo | Cómo factoriza | Latente | Límite |
|---|---|---|---|
| Naive Bayes | P(Y)·∏P(xᵢ \| Y) | **Ninguna** (Y se observa al entrenar) | Independencia condicional |
| GMM | Σ_k π_k N(x \| μ_k, Σ_k) | Discreta z | Sin secuencia |
| HMM | Secuencial, con cadena de estados | Discreta z_n | Toda la historia en K estados |
| VAE | ∫ p(z) p(x \| z) dz, con codificador | **Continua** z | Muestras incoherentes en texto |
| LLM | ∏ P(x_t \| x_<t) | **Ninguna explícita** | Cómputo que crece más rápido que el largo del texto |

**Autorregresivo** = sus propias salidas anteriores son la entrada de la siguiente predicción.

### 1.6 Advertencia de vocabulario: un token no es una palabra (p. 20)

El notebook del lunes llama "tokens" al resultado de `texto.split()` (cortar por espacios). Eso fue durante décadas la tokenización más común, la de la "bolsa de palabras". Pero **un token es una unidad del vocabulario del modelo, no una palabra**: en chino no hay espacios, y las APIs **cobran por token**. La tokenización real llega en la sesión 02.

---

## Parte 2 — Sesión 02: hitos generativos y la arquitectura transformer

### 2.1 Del EM al VAE, y del VAE al LLM (pp. 2–5)

La idea en una frase: **el VAE rompe EM, y el LLM evita el problema quitando la latente.**

- **Por qué EM deja de funcionar en el VAE:** p_θ(x) = ∫ p_θ(z)·p_θ(x | z) dz es una integral **intratable** (no se puede calcular), y con ella la posterior verdadera p_θ(z | x). En el GMM el paso E era Bayes exacto, con una fórmula cerrada. En el VAE no: "so the EM algorithm cannot be used" (Kingma y Welling).
- **La salida:** **aproximar** esa posterior con una segunda red, el codificador q_φ(z | x), y maximizar una **cota inferior** (la ELBO).

| | VAE | LLM autorregresivo |
|---|---|---|
| P(X) | ∫ p(z) p(x \| z) dz (integra una latente continua) | ∏ P(x_t \| x_<t) (regla del producto, sin latente) |
| Cómo genera | Saca z ∼ N(0, I) y decodifica **todo x de una vez** | Saca **un token**, lo pega al contexto y repite |
| Su precio | Posterior intratable | El contexto crece y la atención cuesta **cuadrático** |

Lo que el VAE hereda al futuro: la idea de **comprimir y descomprimir** y el nombre **encoder-decoder**.

### 2.2 Por qué quitar la recurrencia (p. 7)

- Una **RNN** lee palabra por palabra; su naturaleza secuencial "impide la paralelización" dentro de cada ejemplo.
- Su estado oculto de **tamaño fijo** es el mismo cuello de botella que el del HMM, con otro nombre.
- La atención existía desde 2014, pero **junto con** recurrencia. Lo nuevo de 2017 fue **usar solo atención**.
- **El intercambio (Tabla 1 de Vaswani).** Sean n = número de tokens y d = tamaño de cada vector.

| | Auto-atención | Capa recurrente |
|---|---|---|
| Cómputo por capa | **O(n²·d)** | O(n·d²) |
| Operaciones secuenciales | **O(1)** (todo en paralelo) | O(n) |
| Camino entre dos posiciones | **O(1)** (se miran directamente) | O(n) |

- *En palabras:* cada token se compara con **todos** los demás, así que hay n × n parejas. Si duplicas el texto, el trabajo de atención se **cuadruplica** (1 000 tokens → 1 millón de parejas; 2 000 → 4 millones). A cambio, todo se hace en paralelo.
- **La atención no elimina el costo: lo mueve.** Cambia profundidad secuencial por cómputo cuadrático.

### 2.3 Tokens y BPE (p. 8)

La idea en una frase: **el texto se corta en piezas del vocabulario, cada pieza se vuelve un número y cada número se vuelve un vector aprendido.**

**El camino de entrada:** texto → **tokens** → **IDs** (números enteros) → **embeddings** (vectores) + **señal de posición**.

- **BPE (*byte pair encoding*):** empieza con **caracteres** y, una y otra vez, **une el par más frecuente** en una pieza nueva. *Ejemplo (complemento: conocimiento general):* si "e"+"r" aparece mucho, crea "er"; después quizá "er"+"o" → "ero". Las palabras comunes terminan siendo un solo token y las raras se parten.
- El vocabulario de GPT-2 y GPT-3 tiene **50 257 tokens**.
- **BPE no necesita un token de "desconocido":** una palabra rara como "Akwirw ier" se parte en **seis pedazos** conocidos.
- **El mismo cuento** de 20 479 caracteres da **4 690** piezas contando palabras y puntuación, y **5 145** con BPE. El número depende del tokenizador, y **es exactamente lo que te cobran**.
- **La capa de embedding** es una **búsqueda por ID** en una matriz de pesos **entrenable**, no una tabla fija. (Cómo se aprende ese espacio es la sesión 06.)

### 2.4 Las tres piezas del modelo (p. 9)

1. **Tokenizador** (texto → IDs).
2. **Pila de bloques transformer.** Cada bloque tiene:
   - una capa de **atención**, que trae información **de otras posiciones**;
   - una **red feed-forward** (una red neuronal normal aplicada a cada posición), donde vive casi todo lo **memorizado**.
3. **Capa de unembedding** (*LM head*): proyecta el vector final sobre el vocabulario y da los **logits** (un puntaje por token). El **softmax** los convierte en probabilidades.

**Recordatorio de softmax** (ya visto en S1–S2): softmax(z)ᵢ = e^{zᵢ} / Σⱼ e^{zⱼ}. *En palabras:* "exponencia cada puntaje y divide para la suma, así todo queda positivo y suma 1". *Ejemplo:* logits [2, 1, 0] → [0.665, 0.245, 0.090].

- **Un paso de generación = una pasada hacia adelante (*forward pass*):** sale un token, se pega a la entrada y todo vuelve a entrar. **Eso es ser autorregresivo.**
- Cada token tiene su **"carril" de cómputo** (*stream*). Los carriles **solo se comunican en la atención**, y al generar **solo el último** alimenta al unembedding.
- **Ventana de contexto:** cuántos carriles caben a la vez; lo que sobra se trunca. Dato histórico: **1 024 tokens en GPT-2**.
- **La ventana no es memoria:** cada llamada empieza de cero.

### 2.5 Atención: query, key, value (pp. 11–13)

La idea en una frase: **cada token pregunta "¿quién de los demás me importa?" y arma su nuevo vector como un promedio ponderado de los demás.**

**Definición (Vaswani §3.2):** la atención toma una **query** y un conjunto de parejas **key–value** (todos vectores) y devuelve una **suma ponderada de los values**. El peso de cada value sale de **qué tan compatibles** son la query y su key.

**Analogía de biblioteca (complemento):**
- **Query (Q)** = lo que buscas: "libros de cocina".
- **Key (K)** = la etiqueta del lomo de cada libro.
- **Value (V)** = el contenido del libro.
- Comparas tu búsqueda con cada etiqueta (Q·K), das más peso a los que coinciden (softmax) y te llevas **una mezcla** de sus contenidos (· V).

Raschka (una base de datos) y Huyen (un libro) usan analogías parecidas. Son analogías **sobre el vocabulario**, no sobre lo que el modelo "entiende".

**Auto-atención (*self-attention*):** Q, K y V salen **de la misma secuencia**, no de dos secuencias distintas.

**De dónde salen Q, K y V.** De **tres matrices entrenables**, W_q, W_k y W_v:

qᵢ = xᵢ·W_q,   kᵢ = xᵢ·W_k,   vᵢ = xᵢ·W_v

- *En palabras:* el mismo token xᵢ se proyecta a **tres espacios distintos**, uno para cada papel.
- **Tamaños:** W_q y W_k miden d_model × d_k, y W_v mide d_model × d_v. **d_model** es el tamaño común de los vectores del modelo.
- Sin proyecciones distintas, el puntaje de un token consigo mismo (‖xᵢ‖²) tiende a **dominar**: la diagonal se enciende por el **tamaño** del vector, no por el significado.

> ❓ **Pregunta de clase (p. 13):** los pesos de atención de esta frase, ¿son parámetros del modelo?
> **Respuesta: no.** Se **recalculan para cada entrada**. Lo que se aprende y se guarda son W_q, W_k y W_v. (Trampa: la opción A dice "se aprendieron y se guardaron con el resto de los pesos".)

### 2.6 La fórmula en cuatro pasos y por qué √d_k (pp. 14–15)

**Attention(Q, K, V) = softmax( Q·Kᵀ / √d_k ) · V**

| Símbolo | Qué es (en simple) |
|---|---|
| Q, K, V | matrices con una fila por token: queries, keys y values |
| Kᵀ | K transpuesta (filas ↔ columnas), para poder multiplicar cada query por cada key |
| d_k | cuántos números tiene cada query o key |
| √d_k | su raíz cuadrada |

**Los cuatro pasos:**
1. **Q·Kᵀ** → **puntajes** sin normalizar: el producto punto de cada query con cada key ("¿qué tanto se parecen?").
2. **÷ √d_k** → puntajes **escalados**, para no saturar el softmax.
3. **softmax** por fila → **pesos de atención**: no negativos y cada fila suma 1.
4. **· V** → el **vector de contexto**: la mezcla de values.

Los pasos 1–3 **puntúan la relevancia**; el paso 4 **combina la información**. Se eligió el producto punto (frente a la atención "aditiva") por **velocidad**: es una multiplicación de matrices muy optimizada.

**Por qué dividir por √d_k.**
- Si los componentes de q y k son independientes, con media 0 y varianza 1, su producto punto tiene media 0 y **varianza d_k**.
- Con d_k grande, los puntajes salen **enormes** y empujan el softmax a una zona donde casi todo el peso va a un solo token (un **escalón**) y sus **gradientes son casi cero**: el modelo aprende muy lento o no aprende.
- Dividir por √d_k devuelve la varianza a **1**.
- *Ejemplo:* con d_k = 64, la desviación típica de los puntajes es √64 = 8. Dividiendo por 8 queda en 1.
- El notebook lo comprueba sin escalar, con d_k = 4, 64 y 256: con 256, el softmax colapsa casi a *one-hot* (un 1 y el resto 0).

### 2.7 Máscara causal (p. 16)

La idea en una frase: **al predecir, un token no puede mirar el futuro.**

- Restringe cada posición a **las anteriores y a sí misma**, y así respeta la propiedad autorregresiva.
- **Cómo:** antes del softmax, los puntajes "prohibidos" (arriba de la diagonal) se ponen en **−∞**. Como e^{−∞} = 0, su peso queda en **0 exacto**.
- Enmascarar **después** del softmax y renormalizar da lo mismo, pero cuesta más.
- **Sin máscara**, el modelo vería el token que tiene que predecir y la factorización ∏P(x_t | x_<t) sería **falsa** (sería como hacer trampa en un examen viendo la respuesta).

### 2.8 El ejemplo de clase con tres tokens (p. 17)

Q = [[1,0],[0,1],[1,1]], K = [[1,0],[0,1],[1,0]], d_k = 2, así que √2 ≈ 1.414.

1. **Puntajes Q·Kᵀ:** fila 1 = [1, 0, 1]; fila 2 = [0, 1, 0]; fila 3 = [1, 1, 1].
2. **Con máscara causal y escalados:**
   - Fila 1: solo se ve a sí misma → **[1, 0, 0]**.
   - Fila 2 ("gato"): puntajes [0, 1/√2] = [0, 0.707] → softmax **[0.330, 0.670, 0]**. Sin escalar habría sido [0.269, 0.731]: **ahí se ve lo que hace el √2** (suaviza).
   - Fila 3 ("duerme"): puntajes [1, 1, 1] → **[0.333, 0.333, 0.333]**, con o sin escalar (todos iguales dan uniforme).
3. **Salida del token 2** con v₁ = [1, 0] y v₂ = [0, 2]: 0.330·[1, 0] + 0.670·[0, 2] = **[0.330, 1.340]**. Es una **suma ponderada, no una elección**.

### 2.9 Multi-head (pp. 18–19)

- En lugar de una atención de tamaño d_model, se hacen **h atenciones en paralelo**, cada una con sus propias proyecciones aprendidas. Las salidas se **concatenan** y se proyectan una vez más con **W^O**.
- **Por qué (según el paper):** para atender a información de **distintos subespacios** en distintas posiciones. Con una sola cabeza, el promedio lo impide.
- **Mismo costo:** cada cabeza usa d_k = d_v = d_model / h, así que el total cuesta casi lo mismo que una cabeza grande. *Ejemplo:* d_model = 512 y h = 8 dan d_k = 64.
- **Más no es mejor:** con cómputo constante, 1 cabeza da 24.9 BLEU (una métrica de calidad de traducción), 8 dan 25.8 y 32 bajan a 25.4.
- "Cada cabeza aprende sintaxis": el paper dice que muchas "**parecen** mostrar" ese comportamiento. Es **observado, no programado**.

> ❓ **Pregunta de clase (p. 19):** "El transformer original tenía 65 M de parámetros y un contexto de 512".
> **Respuesta: los 65 M son correctos, pero 512 es d_model** (el tamaño de los vectores), **no la ventana de contexto**.

### 2.10 Posición, encoder y decoder (pp. 21–22)

**La atención no sabe de posiciones.**
- No hay recurrencia ni convolución, y el embedding da **el mismo vector** al mismo ID esté donde esté.
- Sin señal de posición, "el gato muerde al perro" y "el perro muerde al gato" serían **el mismo conjunto de vectores**.
- **Soluciones:**
  - **absolutas**, que se **suman** al vector del token (por eso tienen el mismo tamaño d_model): la **sinusoidal fija** del paper y la **aprendida** de GPT;
  - **RoPE** (rotatoria), que **rota** las queries y las keys justo antes de puntuar, en vez de sumarse a la entrada.
- En el paper, la aprendida y la sinusoidal dan **casi lo mismo**: lo que importa es que la señal **esté**.

**Encoder, decoder y por qué los LLM son decoder-only.**

| Tipo | Qué mira cada posición | Para qué sirve | Ejemplo |
|---|---|---|---|
| **Encoder** | A **todas** las posiciones (sin máscara) | Representar y clasificar | BERT |
| **Decoder** | Solo hasta la actual (**máscara causal**) | Generar | GPT |
| **Encoder-decoder** | Agrega una subcapa: queries del decoder; keys y values de la salida del encoder (*cross-attention*) | Traducir, resumir | T5, BART |

- En el modelado de lenguaje puro **no hay una secuencia de entrada separada**: el texto de entrada es el **prefijo** de la misma secuencia. Por eso se quita el encoder, desaparece la subcapa cruzada y quedan dos: **auto-atención causal + feed-forward**. Esa es la arquitectura de los modelos generativos actuales.
- **Misma palabra, distinto objeto:** el "encoder" del VAE es probabilístico sobre una latente continua; el del transformer es una pila de capas sobre tokens.

### 2.11 Cómo el transformer implementa P(x_t | x_<t) (p. 23)

- El bigrama **trunca** el factor a un paso; el HMM pone una latente discreta; el VAE, una continua.
- El transformer **aprende el factor con una red que ve todo el prefijo**: la alternativa que Bishop señaló en 2006.
- La **máscara causal** obliga a respetar la factorización; el **unembedding** proyecta el vector del último carril sobre el vocabulario y el **softmax** da la distribución.
- **El entrenamiento es auto-supervisado:** parejas (prefijo, siguiente token) sacadas con una **ventana deslizante** sobre el corpus.
- **Lo que le falta:** una latente explícita. **Todo el contexto** hace de estado, y eso se paga con **O(n²·d)**.

---

## Parte 3 — Sesión 03: preentrenamiento y alineación

### 3.1 El ciclo de vida de un modelo fundacional (p. 2)

1. **Preentrenamiento** con un corpus enorme sin etiquetas → **modelo base** (fundacional), que "en general **no sigue instrucciones**".
2. **Ajuste fino supervisado (SFT)** con demostraciones.
3. **Ajuste por preferencias** de tres formas: **RLHF**, **DPO** y **Constitutional AI**.
4. **Inferencia** (sesión 04): **no entrena nada**. Es la última caja del ciclo, no un tercer paso de entrenamiento.

### 3.2 Preentrenamiento: la etiqueta se hace sola (pp. 4–5)

La idea en una frase: **el texto se corrige a sí mismo, porque la etiqueta de cada posición es la palabra que de verdad viene después.**

- **Auto-supervisión:** el modelo "genera sus propias etiquetas a partir de los datos". El corpus **desplazado una posición** es la etiqueta. *Ejemplo:* en "el gato duerme", la entrada "el" tiene etiqueta "gato" y la entrada "el gato" tiene etiqueta "duerme".
- **Consecuencia:** se pueden usar corpus **gigantes sin etiquetar**, porque las etiquetas se crean al vuelo.
- Raschka escribe "siguiente palabra"; en clase se dice **siguiente token**.

**La pérdida en seis pasos** (ya vista en la clase del lunes):
1. **Logits** (un puntaje por token del vocabulario).
2. **Softmax** → probabilidades.
3. Tomar la **probabilidad del token correcto**.
4. Sacarle el **logaritmo**.
5. **Promediar** sobre todas las posiciones.
6. **Multiplicar por −1.**

Eso es la **entropía cruzada** (*cross-entropy*), lo mismo que "**−log-probabilidad promedio**". En palabras: "**castiga** al modelo según qué tan **poca** probabilidad le dio a la respuesta correcta".
- *Ejemplo:* si al token correcto le dio 0.665, la pérdida es −ln(0.665) ≈ **0.41** (poca). Si le dio 0.09, es −ln(0.09) ≈ **2.41** (mucha).
- **Preentrenar = máxima verosimilitud (MLE)** sobre P(x₁, …, x_n) factorizada. Raschka: "maximizar la verosimilitud del token correcto"; Bishop: "maximizar la verosimilitud equivale a minimizar el error". Es la misma frase, dicha con 18 años de diferencia. **No hace falta una fórmula nueva.**

**Perplejidad = exp(pérdida).**
- *En palabras:* "el tamaño efectivo del vocabulario entre el que el modelo **duda**".
- *Ejemplo:* si el modelo siempre le da 1/4 al token correcto, la pérdida es ln 4 ≈ 1.386 y la perplejidad es e^{1.386} = **4**: es como dudar entre 4 opciones.
- Un modelo **sin entrenar** da unos **48 725** sobre un vocabulario de 50 257: está casi totalmente perdido.
- **No mide** si el texto es correcto, verdadero o fluido; solo mide **incertidumbre**.

### 3.3 Del error al peso: un paso de descenso de gradiente (p. 6)

Es lo mismo que practicaste en S1 y S2:

**θ ← θ − η · ∇_θ L(θ)**

| Símbolo | Qué es (en simple) |
|---|---|
| θ | todos los pesos del modelo |
| L(θ) | la pérdida del lote (la entropía cruzada promediada), vista como función de los pesos |
| ∇_θ L | el gradiente: para **cada** peso, en qué dirección **sube** la pérdida |
| η | la tasa de aprendizaje (qué tan largo es el paso) |

- **El gradiente no es el error:** dice hacia dónde sube la pérdida. Por eso el paso **resta**.
- **En código son tres líneas por lote:** `zero_grad()` borra los gradientes del lote anterior, `backward()` calcula los nuevos (backpropagation) y `step()` mueve los pesos. El optimizador del libro es **AdamW**.

### 3.4 La escala, con cifras históricas (p. 7)

- **GPT-3 (2020):** 96 capas y **175 000 millones** de parámetros. Su corpus documentado suma 499 000 millones de tokens, pero se entrenó con 300 000 millones, y "los autores no especificaron por qué".
- **Llama 2 7B:** 184 320 horas de GPU A100 y 2 × 10¹² tokens, unos **690 000 USD**. GPT-3 costó unos **4.6 millones de USD** en créditos de nube.
- Son cifras de 2020–2023: no dicen nada del mercado de 2026.

### 3.5 Lo que el preentrenamiento produce y lo que no (pp. 8–10)

**Sí produce:**
- un modelo que **completa texto** según P_θ(x_t | x_<t), con capacidad limitada de aprender de pocos ejemplos;
- **comportamiento emergente**: hace tareas para las que no se entrenó explícitamente, como traducir. Raschka lo atribuye a la **exposición a enormes cantidades de datos multilingües**, no a comprensión. Los libros dicen que eso "**se parece**" a razonar y lo atribuyen a memorización y patrones.

**No produce:**
- un modelo que siga **instrucciones específicas**;
- la distinción entre **responder** y **continuar** texto;
- una noción de respuesta **mejor o peor**.

> ❓ **Pregunta de clase (p. 10):** si el modelo base ya "sabe" la respuesta, ¿por qué no la da?
> **Respuesta: porque no optimiza dar la respuesta, sino predecir el siguiente token de una página de internet.** No le falta información: **le falta el objetivo**. *Ejemplo:* a "¿Cuál es la capital de Francia?" un modelo base puede responder con más preguntas ("¿Cuál es la capital de Alemania?…"), porque así continúan muchas páginas de exámenes.

**Modelo base frente a modelo alineado (p. 11):**

| | Base | Alineado |
|---|---|---|
| Qué optimiza | P_θ(x_t \| x_<t) sobre el corpus | Parecerse a demostraciones o preferencias elegidas |
| Qué señal usa | Los mismos tokens, desplazados | Demostraciones humanas, comparaciones humanas o etiquetas de IA |

- **No es cuestión de tamaño:** el **InstructGPT de 1 300 millones** de parámetros es **preferido** al **GPT-3 de 175 000 millones** (más de 100 veces más grande). Misma arquitectura y mismo preentrenamiento; solo difieren en el ajuste con datos humanos.
- **Alineado no significa verdadero ni seguro:** "nuestros modelos no están ni totalmente alineados ni totalmente seguros".

### 3.6 SFT: enseñar el formato de asistente (p. 12)

- **Paso 1 de InstructGPT:** reunir **demostraciones** del comportamiento deseado (una persona escribe la respuesta ideal) y entrenar una política supervisada, **π^SFT**. ("Política" = el modelo visto como "quien elige qué decir".)
- Raschka lo llama *instruction fine-tuning*; Huyen prefiere "SFT".
- **La pareja (instrucción, respuesta) se envuelve en una plantilla** (estilo Alpaca: `### Instruction: … ### Response: …`; Phi-3 usa marcadores de rol).
- **El modelo sigue haciendo predicción del siguiente token. El objetivo no cambió: cambió la distribución de los datos.**
- La señal es **cara**: 13 000 prompts de demostración y unos 40 contratistas elegidos con una prueba.

### 3.7 RLHF: tres pasos, un bucle y un castigo (pp. 13–15)

La idea en una frase: **personas comparan respuestas, un "juez" aprende sus gustos y el modelo se entrena para agradar al juez sin alejarse demasiado de sí mismo.**

**Actividad de clase (p. 13): "tú eres el modelo de recompensa".** Ordenar una pareja de respuestas y escribir el **criterio** ("suena mejor" no cuenta). Lección: una **pareja de preferencia** es el mismo prompt, dos respuestas y un criterio declarado que las ordena. Lo común **no** es buena frente a mala, sino **las dos buenas y una mejor**. Los etiquetadores de InstructGPT anotaban **doce** criterios, no uno.

**Los tres pasos:**
1. **SFT** con demostraciones → π^SFT.
2. **Comparaciones humanas** entre salidas del modelo → se entrena un **modelo de recompensa r_φ** (*reward model*), que da un **número** (la recompensa).
3. **Optimizar la política** contra r_φ con **PPO** (*proximal policy optimization*, un algoritmo de aprendizaje por refuerzo).
- Los pasos 2 y 3 **se repiten**: más comparaciones sobre la mejor política actual, nuevo r_φ, nueva política.
- **Penalización KL por token** respecto de π^SFT, "para mitigar la sobreoptimización del modelo de recompensa". *En palabras:* "no te alejes demasiado de cómo hablabas después del SFT", para que el modelo no aprenda a **engañar al juez** con textos raros que el juez puntúa alto.
- **Cada actualización, en una frase:** si r_φ puntúa alto, ese tipo de generación se **refuerza**; si puntúa bajo, se **desalienta**.

**El modelo de recompensa es un sustituto, y solo importan las diferencias (p. 15).**
- Se construye **desde el modelo SFT**: se quita el unembedding (el que proyecta al vocabulario) y se pone una "cabeza" que devuelve **un solo número**.
- Se entrena como **clasificación binaria**: empujar r_φ(x, y_w) **por encima** de r_φ(x, y_l), donde y_w es la respuesta ganadora (*winner*) y y_l la perdedora (*loser*).
- **Modelo de Bradley–Terry:** la probabilidad de preferir una respuesta depende **solo de la diferencia** de recompensas: P(y_w ≻ y_l) = σ(r_w − r_l), con σ la sigmoide. *Ejemplo (complemento):* r_w = 2 y r_l = 1 dan σ(1) ≈ 0.73; r_w = 102 y r_l = 101 dan **lo mismo**. Por eso un número de recompensa **aislado no significa nada**, y el modelo hay que **normalizarlo**.
- **No aprende la verdad:** aprende la preferencia de **un grupo concreto**, con su ruido. El acuerdo entre etiquetadores fue de **72.6 ± 1.5 %**.
- Más grande no fue mejor: usaron un modelo de recompensa de **6 B** porque el de 175 B era **inestable**.

**Lo que cuesta alinear (p. 16).**
- **Impuesto de alineación** (*alignment tax*): con RLHF, el modelo empeoró frente a GPT-3 en pruebas públicas de NLP (SQuAD, DROP, HellaSwag, traducción francés–inglés).
- **Mitigación (PPO-ptx):** mezclar actualizaciones PPO con actualizaciones que suben la verosimilitud del corpus de preentrenamiento.
- **En cómputo, alinear es barato:** 60 petaflops/s-día para el PPO-ptx de 175 B frente a 3 640 para preentrenar GPT-3; el SFT de 175 B costó 4.9. Es la palanca **más barata** del ciclo, y mejora la utilidad percibida "más que multiplicar el tamaño por 100".

> ❓ **Pregunta de clase (p. 17):** la toxicidad bajó 25 % y el sesgo no mejoró. ¿Qué se reporta?
> **Respuesta: las dos cosas**, y además que la mejora en toxicidad es **condicional a pedirle al modelo que sea respetuoso**. No se esconden los resultados negativos.

### 3.8 DPO: el mismo objetivo sin RL (pp. 18–19)

La idea en una frase: **DPO aprende directamente de las parejas "esta es mejor que esta", sin entrenar un juez aparte ni hacer aprendizaje por refuerzo.**

- **Usa los mismos datos que RLHF:** parejas (x, y_w, y_l). Parte de un SFT previo.
- **Quita:** el modelo de recompensa separado, el bucle de RL y el muestreo del modelo durante el entrenamiento. Queda "una simple pérdida de clasificación".
- **Mantiene:** una **política de referencia π_ref** (una **copia congelada** del propio modelo), la restricción **KL** (ahora metida dentro de la fórmula) y el mismo modelo de **Bradley–Terry**.
- Validado hasta 6 000 millones de parámetros; escalar más es "trabajo futuro" según el propio paper.

> ❓ **Pregunta de clase (p. 19):** si DPO no entrena un modelo de recompensa, ¿de dónde sale la recompensa?
> **Respuesta: está dentro del modelo, como recompensa implícita:** r̂_θ(x, y) = β · log( π_θ(y | x) / π_ref(y | x) ).
> *En palabras:* "la recompensa de una respuesta es cuánto **más probable** la hace el modelo actual que la copia congelada", multiplicado por β (un número que controla qué tanto puede alejarse). **La recompensa no desapareció: cambió de lugar.**

### 3.9 Constitutional AI (pp. 20–21)

- **Motivación 1:** en el RLHF humano, los anotadores **premiaban la evasividad**. Bai et al.: "un asistente que responde 'no sé' a todo sería inofensivo, pero completamente inútil".
- **Motivación 2:** escalar la supervisión, pasando de decenas de miles de etiquetas a "**del orden de diez principios simples**".
- **Etapa supervisada:** el modelo **critica su propia respuesta** según un principio escrito y la **revisa**; después se ajusta con las respuestas revisadas. Los principios se sortean al azar en cada revisión (16 de "inocuidad" en el estudio).
- La pareja (respuesta original, respuesta revisada) es **literalmente una pareja de preferencia** (y_l, y_w).
- Después viene una etapa de RL con retroalimentación de IA (**RLAIF**).

> ❓ **Pregunta de clase (p. 21):** ¿Constitutional AI elimina el trabajo humano?
> **Respuesta: no, lo reubica.** Los humanos **escriben los principios** y siguen etiquetando la **utilidad** (*helpfulness*); la IA etiqueta la **inocuidad** (*harmlessness*). Los dos conjuntos se mezclan en un solo modelo de preferencias.

### 3.10 Los cuatro métodos en una tabla (p. 22)

| | SFT | RLHF | DPO | Constitutional AI |
|---|---|---|---|---|
| **Datos** | Demostraciones | Comparaciones | Comparaciones | Principios escritos + comparaciones humanas de utilidad |
| **¿Modelo de recompensa aparte?** | No aplica | **Sí** | **No** (implícito) | Sí (lo llama modelo de preferencias) |
| **¿Bucle de RL?** | No | **Sí** (PPO) | **No** | Sí |
| **¿Política de referencia?** | No aplica | Sí | Sí | Heredada del esquema RLHF (Bai no la menciona) |
| **Qué enseña** | El **formato** de asistente | El criterio de **mejor y peor** | El mismo criterio **sin RL** | El criterio **derivado de reglas explícitas** |

**No es un menú:** la pila es **preentrenamiento → SFT → ajuste por preferencias**, y RLHF, DPO y CAI son **tres maneras de construir el tercer piso**.

### 3.11 ¿Alineado a qué y a quién? (p. 23)

- "Hemos alineado a las preferencias de un conjunto de etiquetadores", más las de los investigadores (que escriben las instrucciones), los clientes de la API y la lista de espera.
- Los etiquetadores discrepan mucho (~73 % de acuerdo): "es imposible entrenar un sistema alineado a las preferencias de **todos** a la vez".
- Del marco *helpful, honest, harmless* (útil, honesto, inofensivo), **la honestidad no se mide**: el modelo es una caja negra y no se pueden inferir sus "creencias". La veracidad se mide con un sustituto declarado (alucinación y TruthfulQA), que "solo captura una pequeña parte".

### 3.12 Cuando la recompensa se verifica: GRPO (p. 24)

La idea en una frase: **en matemáticas y código no hace falta preguntar a nadie qué respuesta prefiere: se comprueba si está bien.**

- **DeepSeek-R1-Zero** usa una **recompensa por reglas**: **exactitud** (¿la respuesta es correcta?, ¿pasan los tests?) + **formato** (¿razonó entre `<think>` y `</think>`?).
- **Sin modelo de recompensa neuronal**, porque a gran escala la política aprende a **explotarlo** (a engañarlo).
- **GRPO:** para cada pregunta se generan **G respuestas**, y cada una se compara **con su propio grupo** mediante la **ventaja**:

  **Aᵢ = (rᵢ − r̄) / s_r**

  | Símbolo | Qué es |
  |---|---|
  | rᵢ | la recompensa de la respuesta i |
  | r̄ | el promedio de las recompensas del grupo |
  | s_r | la desviación estándar del grupo |
  | Aᵢ | la ventaja: "qué tanto mejor que el promedio de su grupo" |

  *Ejemplo (complemento):* 4 respuestas con recompensas [1, 0, 1, 0]. El promedio es 0.5 y la desviación (poblacional) es 0.5, así que A = [+1, −1, +1, −1]: se refuerzan las correctas y se desalientan las incorrectas. Si las 4 aciertan, todas tienen A = 0 y no hay nada que aprender de esa pregunta.
- Mantiene una penalización **KL** respecto de π_ref, que aquí parte del modelo base y **se renueva** con la política más reciente cada 400 pasos.
- **Resultado:** en AIME 2024, el pass@1 promedio sube de **15.6 % a 77.9 %**, y las respuestas **se alargan solas** (el modelo aprende a razonar más). Así nacen los **modelos de razonamiento**.
- **Límite declarado:** solo sirve **donde hay un verificador**. DeepSeek-R1 vuelve a usar preferencias para las tareas abiertas.

### 3.13 Dónde queda P(X) después de alinear (p. 25)

- **Preentrenamiento:** MLE sobre P(x₁…x_n) factorizada.
- **SFT:** **sigue siendo MLE**; no cambia el objetivo, cambia el **corpus** (ahora tiene forma de instrucción respondida).
- **RLHF y DPO:** **ya no son MLE sobre texto**; optimizan una **preferencia relativa** entre respuestas al mismo prompt, con una restricción para no alejarse de π_ref. Es **otro objetivo**.
- **Lo que no cambia:** en inferencia, el modelo sigue dando **una distribución sobre el vocabulario en cada paso**. El modelo alineado **sigue siendo un modelo generativo autorregresivo**; solo cambió **hacia qué distribución** se lo empujó.

---

## Parte 4 — Sesión 04: inferencia, salidas controladas y prompting

### 4.1 Cinco palancas, y ninguna toca los pesos (p. 2)

El modelo termina su trabajo al dar **la distribución** (unembedding + softmax). Todo lo de esta clase es **el código que lo envuelve**:

1. **Cómo se elige el token:** greedy, temperatura, top-k, top-p.
2. **Qué va en el prompt:** zero-shot, few-shot, cadena de pensamiento.
3. **Qué forma tiene la salida:** JSON, esquemas.
4. **Cuánto cuesta.**
5. **Cuánto "piensa"** el modelo antes de responder.

**Ninguna modifica θ.** Son gratis en pesos, pero no en tokens.

### 4.2 Palanca 1: del vector de logits al token (pp. 4–7)

La idea en una frase: **el modelo no elige el token; alguien saca uno de la urna, y tú decides cómo está armada la urna.**

**Greedy (voraz).** Tomar el **argmax** (el más probable) en cada paso.
- Siempre da **la misma salida** para el mismo inicio.
- Raschka muestra sus dos problemas: **memoriza** (encontró la frase generada copiada tal cual del texto de entrenamiento) y **entra en bucles** ("and, and, and…").

**Temperatura.**

**softmax(logits / T)ᵢ = exp(logitᵢ / T) / Σⱼ exp(logitⱼ / T),  con T > 0**

- *En palabras:* "divide todos los puntajes entre T y después aplica softmax".
- **T < 1 afila** (el favorito gana más), **T > 1 aplana** (los raros suben), **T = 1 no cambia nada**.
- **T = 0 no está en la fórmula** (no se divide entre cero): es la **rama del argmax**, es decir, **greedy**. No promete reproducibilidad exacta: solo significa "toma el máximo".
- *Ejemplo (complemento),* logits [2, 1, 0]:

  | T | Probabilidades |
  |---|---|
  | 0.5 | [0.867, 0.117, 0.016] (muy afilada) |
  | 1 | [0.665, 0.245, 0.090] |
  | 2 | [0.506, 0.307, 0.186] |
  | 5 | [0.402, 0.329, 0.269] (casi plana) |

- **Ejemplo de clase (Raschka, nueve tokens).** Logits: *forward* 6.75, *toward* 6.28, *closer* 4.51 y el resto por debajo de 1.8. Con 1 000 muestras a T = 1: forward 582, toward 343, closer 73, inches 2. A T = 0.1 casi siempre sale el favorito; a T = 5 hay más variedad **y más disparates**: "every effort moves you **pizza**" sale ~4 % de las veces.
- **La temperatura redistribuye; no agrega candidatos ni ideas.** Los nueve tokens siguen ahí. Decir "sube la temperatura para que sea más creativo" no explica nada: hay que decir qué le hace a la distribución (**"sube la probabilidad de los tokens menos probables"**).

**Top-k.** Se quedan los **k** tokens más probables; a los demás se les pone **−∞** antes del softmax (la **misma máscara** de la atención causal, aplicada a otra cosa).
- Con k = 3 en el ejemplo de Raschka: 0.5775 · 0.3610 · 0.0615 y los otros seis en 0. Sin filtro, esos tres valían 0.5721 · 0.3576 · 0.0609 y los otros seis sumaban 0.0094.
- El filtro movió al ganador solo 0.0054 y **borró toda la cola** (0.94 %). **No mejora la respuesta típica: evita el desastre raro.**
- Huyen lo motiva también por **cómputo**: calcular el softmax solo sobre los k mayores (k entre 50 y 500) ahorra pasadas sobre todo el vocabulario.

**Top-p (*nucleus*).** Ordena de mayor a menor, **acumula** y se queda con el **grupo más pequeño cuya suma llega a p**; el resto va a 0 y se **renormaliza** (se divide para que vuelva a sumar 1).
- *Ejemplo (complemento),* p = 0.9 con los logits [2, 1, 0]:
  - a T = 1: 0.665 → 0.665 + 0.245 = 0.910 ≥ 0.9, así que quedan **2 tokens**, renormalizados a [0.731, 0.269];
  - a T = 2: 0.506 → 0.813 → 1.0, así que quedan **3 tokens**.
- **La diferencia:** top-k corta por **cantidad fija**; top-p corta por **masa**, y cuántos tokens quedan lo decide la distribución (si el modelo está seguro quedan pocos; si duda, muchos). En el ejemplo de clase, con p = 0.9 el núcleo tiene 2 tokens a T = 1 y 7 a T = 5.
- **El orden importa con top-p y no con top-k:** dividir por T > 0 **no reordena** los logits (así que top-k da los mismos tokens), pero **sí cambia las probabilidades** con las que se define el núcleo.

> ❓ **Pregunta de clase (p. 8):** "Esta familia de modelos ya no expone temperatura". ¿Se puede proyectar esa nota?
> **Respuesta del profesor: no, y hay que poder decir por qué en tres frases.** La slide no escribe las tres frases. Una forma de decirlo *(interpretación de esta guía)*: (1) la mecánica sigue siendo la misma, porque el modelo sigue dando una distribución y **alguien** la muestrea; (2) que un proveedor no deje **ajustar** el parámetro no significa que el mecanismo haya desaparecido; (3) una nota de producción sin fuente ni fecha verificada no se puede presentar como hecho.

### 4.3 Palanca 2: qué va en el prompt (pp. 10–17)

La idea en una frase: **el prompt solo cambia el texto inicial (el prefijo x_<t) que el modelo continúa; no le enseña nada de forma permanente.**

**Zero-, one- y few-shot (Brown et al. 2020, GPT-3).**
- **Zero-shot:** solo una instrucción, sin ejemplos.
- **One-shot:** instrucción + 1 demostración.
- **Few-shot:** K demostraciones en el prompt como condicionamiento, "**sin actualizar pesos**". K iba de 10 a 100 porque eso cabía en la ventana de 2 048 tokens de GPT-3.
- **Fine-tuning** es el cuarto punto del espectro y **el único que toca θ**: necesita de miles a cientos de miles de ejemplos etiquetados.
- **El condicionamiento es una sugerencia, no un contrato:** por el muestreo, el modelo puede "elegir" ignorar los ejemplos. La palanca 1 sigue actuando encima de la 2.
- El paper evita la palabra "aprender": hay demostraciones en inferencia, pero **no se aprende nada desde cero**.

**El techo del few-shot (p. 11).** GPT-3 175 B:

| Tarea | Zero-shot | One-shot | Few-shot |
|---|---|---|---|
| Suma de 2 dígitos | 76.9 % | 99.6 % | 100 % |
| Suma de 5 dígitos | 0.7 % | 3.5 % | 9.3 % |

- El condicionamiento hace algo grande, pero hay tareas donde **no alcanza**. Ese hueco es el que ataca la cadena de pensamiento.
- El paper se defendió de "lo memorizó": buscó los problemas de prueba en el corpus (17 coincidencias de 2 000) y miró los errores: el modelo **olvida "llevar 1"**, lo que sugiere que **intenta calcular**, no recitar una tabla.

> ❓ **Pregunta de clase (p. 12):** probaron few-shot con tres ejemplos y funcionó. ¿Está resuelto?
> **Respuesta: no.** **Cambiar el orden** de esos mismos tres ejemplos puede mover la exactitud **decenas de puntos**. Hay que probar la variante en serio antes de reportarla como la mejor.

**Cadena de pensamiento (*chain of thought*, CoT; Wei et al. 2022, pp. 13–14).**
- **Lo que cambia es el ejemplo:** el prompt estándar da parejas (entrada, salida); CoT da **tríos** (entrada, **razonamiento**, salida).
  - Estándar: "A: The answer is 11".
  - Con cadena: "Roger started with 5. Two cans of 3 are 6. 5 + 6 = 11. The answer is 11".
- El ejemplo no le da la respuesta a la pregunta nueva: le da **la forma de resolverla**. El modelo **copia el formato, no el contenido**.
- En Wei, CoT es **una variante del few-shot**, no una técnica paralela.
- **Resultado:** en GSM8K (problemas de matemáticas con texto), PaLM 540 B pasa de **18 % a 57 %** sin tocar un peso. Un GPT-3 175 B **ajustado** con verificador daba 33 %: **un mejor prompt le ganó al fine-tuning**. Los ocho ejemplos se escribieron a mano, sin "ingeniería de prompts".
- **Es una habilidad emergente de escala:** no ayuda a modelos pequeños; las mejoras aparecen alrededor de **100 000 millones** de parámetros. Por debajo produce "cadenas **fluidas pero ilógicas**" y rinde **peor** que el prompt estándar.
- El resultado principal se obtuvo con **greedy**: el muestreo no era la palanca.
- **Ojo:** el taller pide "razonar paso a paso" **sin ejemplos**. Esa es otra variante (*zero-shot CoT*), y el paper que la mide no está en las fuentes del curso.

**Self-consistency (Wang et al. 2023, p. 15).**
- Se muestrean **m cadenas con T > 0** y se queda **la respuesta más frecuente** (voto). Con T = 0 todas las cadenas salen iguales y **no hay nada que votar**.
- Solo se vota **la respuesta final**, no el razonamiento.
- PaLM 540 B en GSM8K: de **56.5 %** con una cadena greedy a **74.4 %** votando 40.
- **El acuerdo también informa:** la fracción de cadenas que coincide con la ganadora se correlaciona mucho con la exactitud. **Un voto dividido es una alarma.**

**Tree of Thoughts (ToT; Yao et al. 2023, p. 15).**
- En cada paso, el modelo **propone** varias continuaciones ("pensamientos"), las **evalúa** y se queda con las **b mejores**.
- *Game of 24* con GPT-4: una cadena resuelve el **4 %**, votar 100 cadenas el **9 %** y el árbol con b = 5 el **74 %**. Cerca del 60 % de las cadenas ya fallaban **en el primer paso**, y el árbol permite descartar esos comienzos malos.
- **Las dos técnicas pagan en la palanca 4:** m cadenas son m veces los tokens de salida, y el árbol llama al modelo para proponer **y** para evaluar cada estado.

**De A\* a Tree of Thoughts (p. 16).** Recuerda A\* de la Unidad 2: expande el nodo de la frontera con menor **f(n) = g(n) + h(n)**, donde g(n) es el costo ya recorrido y h(n) la estimación de lo que falta. Si h **nunca sobreestima** (es **admisible**), la solución es **óptima**.

| | A\* | Tree of Thoughts |
|---|---|---|
| Frontera | Todos los nodos abiertos (cola de prioridad) | Solo los **b** estados que sobreviven |
| Evaluación | f = g + h | El **modelo juzga** "seguro / tal vez / imposible" |
| ¿Tiene g? | Sí | **No**: el juez solo dice si se puede llegar a la meta |
| Evaluador | Una h fija; si es admisible, nunca sobreestima | Un modelo que **se equivoca** |
| Poda | No poda: un nodo malo solo queda **más atrás** en la cola | Conserva las b mejores y **no hay vuelta atrás** |
| Tipo de búsqueda | Completa y óptima (con h admisible) | Yao la llama "breadth-first"; quedarse con las b mejores es **beam search** (AIMA): **incompleta y subóptima** |

- **La diferencia clave:** en A\* una mala heurística solo cambia el **orden** en que se exploran los nodos; en ToT un veredicto equivocado puede **descartar el único camino bueno**.
- A\* queda en el paper como **trabajo futuro**.
- **Costo:** cada estado evaluado cuesta al menos una llamada al modelo (tres en el paper). En el notebook del jueves (evaluador **simulado**, 30 juegos), b = 1 resuelve 33 % con 60 nodos por juego y b = 5 resuelve 83 % con 156. No son las cifras del paper.

> ❓ **Pregunta de clase (p. 17):** CoT triplicó GSM8K. ¿Lo pones en las cuatro variantes del taller del sábado?
> **Respuesta: depende de tres cosas que se pueden comprobar antes de gastar un token.** La slide no las escribe. Por las fuentes, apuntan a *(interpretación de esta wiki)*: (1) si la tarea tiene **varios pasos**; (2) si el modelo es **lo bastante grande** (el umbral de escala); y (3) cuánto **cuestan** los tokens de salida, porque CoT paga en salida.

### 4.4 Palancas 3 y 4: la forma de la salida y su costo (pp. 19–25)

**Pedir un esquema: cuatro decisiones en un prompt (p. 19).**
1. Un **rol** (*system prompt*), que separa las reglas del sistema de la entrada del usuario.
2. Un **esquema explícito** con el dominio de cada campo. No "devuelve JSON", sino qué campos, de qué tipo y con qué valores permitidos (por ejemplo, `categoria: facturacion|tecnico|ventas|otro`, `urgencia: 1-5`).
3. **Delimitadores:** lo que va entre `<ticket>` y `</ticket>` son **datos**, y todo lo demás es **instrucción**.
4. **La orden de no obedecer los datos.** El modelo **no distingue por sí solo** datos de instrucciones, y esa es la raíz del problema (la inyección de prompts).

Los libros listan siete componentes de un prompt: persona, instrucción, contexto, **formato**, audiencia, tono y datos.

**Pedir JSON es una instrucción; tener JSON es un hecho verificado (p. 20).** Tres puertas, de tres tipos distintos, y **ninguna implica la siguiente**:
1. **Sintaxis:** ¿hay JSON y se puede parsear? "Aquí está tu JSON: {…}" rompe un `json.loads` directo.
2. **Esquema:** ¿están las claves y tienen el tipo correcto? `urgencia` puede llegar como `"5"` (texto) en vez de 5 (número).
3. **Dominio:** ¿los valores son válidos? `categoria = "magia"` es un JSON perfecto y un dato inútil.

Hay que probar **los casos que deben fallar**, no solo el camino feliz. Otra alternativa es una **gramática** que restringe qué token se puede elegir en cada paso: es la palanca 1 otra vez, con otra máscara.

**Salidas estructuradas con Pydantic (pp. 21–22).**
- Una clase de Python declara cada campo con su tipo y su dominio (por ejemplo, `etiqueta: Literal["positivo", "negativo", "neutro"]`), y de ella se deriva el esquema JSON. La API devuelve un **objeto ya validado**, y **la misma clase** sirve para validar después.
- **Modo JSON** garantiza que parsea; el **esquema estricto** garantiza además que cumple el esquema.
- **Lo que ningún esquema garantiza:** que la etiqueta sea la **correcta** ("Structured Outputs can still contain mistakes"). Si la entrada no tiene nada que ver con el esquema, el modelo **lo llena igual**: **un esquema fuerza una respuesta, no la respuesta correcta**.
- **Restricciones:** todos los campos son obligatorios (lo opcional se emula con una unión con `null`), `additionalProperties: false`, la raíz tiene que ser un objeto y solo se admite un subconjunto de JSON Schema.
- **Un rechazo del modelo NO sigue el esquema:** llega en un campo `refusal` que hay que revisar aparte.
- Por eso el validador del notebook **cambia de trabajo**: deja de revisar la forma y pasa a revisar la **corrección**.

**Costo (p. 23).**

**costo = (tokens_entrada / 1 000 000) × precio_entrada + (tokens_salida / 1 000 000) × precio_salida**

- La **salida** cuesta de **4 a 6 veces** más que la entrada, según el proveedor (tabla de modelos del semestre).
- *Ejemplo con precios inventados (solo para practicar la fórmula):* entrada a 1 USD por millón y salida a 5 USD por millón; 1 000 tokens de entrada y 500 de salida cuestan 0.001 + 0.0025 = **0.0035 USD**.
- **Few-shot** paga en tokens de **entrada** (los baratos), pero **en cada llamada**, porque el modelo no tiene memoria entre llamadas.
- **CoT** paga en tokens de **salida** (los caros): 200 tokens de cadena cuestan lo mismo que 800, 1 000 o 1 200 de entrada, según la proporción 4×, 5× o 6×.
- Un **esquema** cuesta unos pocos tokens de entrada y **ahorra** salida, porque acota la respuesta.
- **Los tokens no se cuentan por palabras:** la API los devuelve en `usage`. Contar palabras sirve para comparar variantes antes de gastar, no para el informe.

> ❓ **Pregunta de clase (p. 24):** la tabla de un compañero dice $0.000000 para uno de los modelos. ¿Está bien?
> **Respuesta: no necesariamente.** En esa tabla hay **dos ceros que no significan lo mismo**: un costo realmente diminuto, o un precio que **falta**. La plantilla del laboratorio devolvía `0.0` **en silencio** si faltaba el precio ("miente en silencio"); el notebook del día **lanza un error** que dice qué archivo actualizar. "Precios inventados = puntos perdidos." Cambiar de modelo fue la mitigación; **verificar el precio** fue la solución.

### 4.5 Palanca 5: cuánto piensa el modelo (pp. 27–30)

- Un **modelo de razonamiento** emite, antes de la respuesta visible, una serie de **tokens internos** (*reasoning tokens* o *thinking tokens*). Ocupan ventana de contexto y **se cobran como tokens de salida**, aunque la API no los devuelva en crudo.
- **No es una palanca de otra especie:** es **la cadena de pensamiento de la palanca 2, movida dentro del modelo**. Antes se pedía en el prompt; ahora el modelo la produce solo (gracias a entrenamientos como el GRPO de la sesión 03) y la cobra.
- La fórmula de costo **no cambia ni un símbolo**: lo que cambia es cuántos tokens hay en el término de salida, que es el caro. Los contadores tienen nombre (`reasoning_tokens`, `thinking_tokens`).
- **El "dial" de esfuerzo:** OpenAI lo llama `reasoning.effort` (none, minimal, low, medium, high, xhigh, max) y Anthropic lo llama `effort` (low, medium, high —el predeterminado—, xhigh, max). **Ninguno se llama "temperatura".** No todos los modelos aceptan todos los niveles (pedir uno no aceptado da error 400). Es una **señal de comportamiento, no un presupuesto exacto**: en nivel bajo el modelo igual piensa ante problemas difíciles, solo que menos.
- **Evidencia en las dos direcciones:**
  - *A favor:* Snell et al. (2025), repartir bien el cómputo de inferencia es más de 4 veces más eficiente que best-of-N y puede ganarle a un modelo **14 veces más grande**. s1 (2025): agregar "Wait" cuando el modelo quiere parar, sin tocar pesos, sube AIME24 de 50 % a 57 %.
  - *En contra:* Gema et al. (2025), hay tareas donde **razonar más largo baja la exactitud**.
  - **Conclusión:** "más esfuerzo = mejor respuesta" es falso en general. **El nivel se elige por tarea y se mide.**

> ❓ **Pregunta de clase (p. 30):** el modelo te muestra su razonamiento. ¿Eso explica la respuesta?
> **Respuesta: no necesariamente, y no es una sospecha: se puede medir.** Que el texto del razonamiento sea legible no garantiza que sea la causa real de la respuesta (que sea **fiel**). *(Complemento: conocimiento general.)* Una forma de medirlo es alterar o truncar el razonamiento y ver si la respuesta cambia.

### 4.6 El síntoma elige la palanca (p. 31)

| Síntoma | Palanca |
|---|---|
| (Empieza siempre por **zero-shot**) | — |
| Falla el **formato** | Few-shot, o un **esquema validado en código** |
| Falla el **razonamiento de varios pasos** | **CoT** (no si es un solo paso o un modelo pequeño) |
| Salida **errática** | **Bajar T**, o votar m corridas con **self-consistency** (multiplica la salida por m) |
| Se **repite en bucle** | **Subir T** con **top-p** |
| Tokens **absurdos** | **Top-k** o **top-p** |
| Tarea difícil con modelo de razonamiento | Subir el **esfuerzo** y **contar** sus tokens; el resultado negativo también se reporta |
| "El modelo no conoce mis documentos" | **RAG** (semana 2). **No** es fine-tuning |

**Dos cierres conceptuales:**
- La identidad de la sesión 01 sigue siendo exacta, y el modelo entrega **el factor, no el token**. Con T ≠ 1 o con truncamiento (top-k/top-p), la elección se hace sobre una versión **deliberadamente deformada** de la distribución.
- **Greedy toma la moda de cada factor, y eso NO es lo mismo que maximizar la probabilidad conjunta** de toda la frase. *Ejemplo (complemento):* si P(A) = 0.6 y P(B) = 0.4, pero después de A lo mejor tiene 0.5 y después de B hay una opción de 0.9, entonces greedy da A·(0.5) = 0.30, mientras que B·(0.9) = 0.36 era mejor.
- **El prompt solo cambia el prefijo x_<t.** Ninguna de las cinco palancas tocó θ.

---

## 5. Las trampas típicas, todas juntas

1. "Generativo" **no** significa "red neuronal grande": Naive Bayes es generativo. Y un transformer **puede ser discriminativo** (BERT clasificador).
2. "El discriminativo siempre es mejor" es falso: depende de **cuántos datos** hay, porque las curvas se cruzan.
3. Naive Bayes **no tiene latente**: Y se observa al entrenar.
4. Un HMM **no** "solo recuerda el paso anterior": su límite es de **capacidad** (K estados), no de alcance.
5. EM **no** garantiza el máximo global, solo que la verosimilitud nunca baja.
6. Un token **no es una palabra**, y el costo se cobra en tokens.
7. Los **pesos de atención no son parámetros**: se recalculan en cada entrada. Los parámetros son W_q, W_k y W_v.
8. Se divide por **√d_k**, no por d_k, para que la varianza de los puntajes vuelva a 1.
9. La máscara causal pone **−∞ antes** del softmax, no 0 después.
10. En el transformer original, **512 es d_model**, no la ventana de contexto.
11. La **ventana de contexto no es memoria**: cada llamada empieza de cero.
12. La **perplejidad mide incertidumbre**, no verdad ni fluidez.
13. **SFT sigue siendo MLE**; RLHF y DPO **no**.
14. DPO **sí tiene recompensa**, pero **implícita**. CAI **no elimina** el trabajo humano: lo **reubica**.
15. **Alineado ≠ verdadero o seguro**, y el tamaño no reemplaza la alineación (1.3 B alineado > 175 B base).
16. GRPO **solo sirve donde hay un verificador**.
17. **T = 0 es greedy**, no una fórmula. La temperatura **redistribuye**; no agrega ideas.
18. Top-k **no mejora la respuesta típica**: evita el desastre raro. Con top-p, **el orden** (primero T, después el corte) importa.
19. Few-shot y CoT **no tocan los pesos**. CoT **no ayuda** a modelos pequeños.
20. Self-consistency necesita **T > 0**. ToT es **beam search** (incompleto), **no** A\*.
21. Un esquema garantiza la **forma**, no que la respuesta sea **correcta**.
22. Greedy ≠ maximizar la probabilidad **conjunta**.

## 6. Frases para el examen (EN)

- **Generative vs. discriminative:** "A generative model learns P(X) or P(X, Y) and classifies through Bayes; it can sample new data. A discriminative model learns only P(Y | X). Ng & Jordan: the discriminative has lower asymptotic error, but Naive Bayes reaches its asymptote with about log n examples instead of n, so with little data the generative wins."
- **Classical models:** "Every generative model defines P(X) and differs in how it factorizes it: Naive Bayes P(Y)∏P(xᵢ | Y); a GMM with a discrete latent fitted by EM; a bigram truncating the chain rule to one step; an HMM with hidden states; a VAE with a continuous latent and the ELBO; an LLM keeps the exact chain rule and learns each factor with a transformer."
- **Attention:** "Attention(Q, K, V) = softmax(QKᵀ/√d_k)V: score each query against each key, scale by √d_k so the softmax does not saturate, normalize each row, and take a weighted sum of the values. A causal mask sets future scores to −∞ so each token only sees the past."
- **Pretraining and alignment:** "Pretraining is self-supervised maximum likelihood: the next token is the label, the loss is cross-entropy, and perplexity is exp(loss). Alignment then adds SFT on demonstrations and preference tuning: RLHF trains a reward model and optimizes with PPO plus a KL penalty, DPO removes the reward model and the RL loop with an implicit reward, Constitutional AI uses written principles and AI feedback, and GRPO uses verifiable rewards with group-relative advantages."
- **Decoding and prompting:** "The model outputs a distribution; decoding picks the token. Temperature divides logits by T, top-k keeps the k most likely tokens, top-p keeps the smallest set reaching mass p. Prompting only changes the prefix: few-shot gives examples, chain of thought adds the reasoning, self-consistency votes over sampled chains, and Tree of Thoughts is a beam search with a fallible evaluator, unlike A\*. None of these changes the weights."

## Relacionado

- [Study plan — second test](study-plan-test-2.md) (sesión S5)
- [Generative vs. Discriminative Models](../concepts/generative-vs-discriminative-models.md) · [Classical Generative Models](../concepts/classical-generative-models.md) · [Transformer and Attention](../concepts/transformer-and-attention.md) · [LLM Pretraining and Alignment](../concepts/llm-pretraining-and-alignment.md) · [LLM Decoding and Prompting](../concepts/llm-decoding-and-prompting.md)
- [Bayes' Theorem](../concepts/bayes-theorem.md) · [Gradient Descent](../concepts/gradient-descent.md) · [A\* Search](../concepts/a-star-search.md)
- [Practice — computing gradients](practice-unit-5-gradients.md) (softmax, sigmoide y entropía cruzada)

## Fuentes

- [IA Generativa · sesión 01](../sources/slides-genai-01-bayes-generative-discriminative.md), pp. 3–20.
- [IA Generativa · sesión 02](../sources/slides-genai-02-transformer.md), pp. 2–23.
- [IA Generativa · sesión 03](../sources/slides-genai-03-pretraining-alignment.md), pp. 2–25.
- [IA Generativa · sesión 04](../sources/slides-genai-04-inference-prompting.md), pp. 2–31.
- Los ejemplos numéricos marcados *(complemento)* son propios y se verificaron con código. Las respuestas a las preguntas de las pp. 8, 17 y 30 de la sesión 04 que la slide no escribe están marcadas como interpretación.
