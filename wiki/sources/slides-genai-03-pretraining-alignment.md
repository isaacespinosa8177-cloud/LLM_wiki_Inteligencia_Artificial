---
title: "IA Generativa · Session 03 — Pretraining and alignment"
type: source
tags: [slides, generative-ai, llm, alignment, mmia-6013]
sources: [slides-genai-03-pretraining-alignment]
updated: 2026-12-07
---
# IA Generativa · Session 03 — Pretraining and alignment (Preentrenamiento y alineamiento)

> **Summary (EN):** Session 03 of MMIA 6013 (Sept 16, 2026) follows the lifecycle of a foundation model. Pretraining is self-supervised maximum likelihood: the next token is the label, the loss is cross-entropy, perplexity = exp(loss), and gradient descent updates θ ← θ − η∇L. A base model completes text but does not follow instructions. Alignment adds supervised fine-tuning on demonstrations, then preference tuning: RLHF (reward model + PPO with a KL penalty), DPO (no separate reward model, implicit reward β log π_θ/π_ref) and Constitutional AI (written principles, AI feedback). Verifiable rewards (DeepSeek-R1, GRPO) work where answers can be checked.

## Ficha

| Campo | Valor |
|---|---|
| Archivo | [raw/slides/ia-generativa/sesion-03.pdf](../../raw/slides/ia-generativa/sesion-03.pdf) |
| Curso | MMIA 6013, semana 1, miércoles 16 de septiembre de 2026 |
| Tipo | PDF de diapositivas, 25 páginas |
| Lecturas que cita | Ouyang et al. (2022) *InstructGPT*; Rafailov et al. (2023) *DPO*; Bai et al. (2022) *Constitutional AI*; DeepSeek-AI (2025) *R1*; Raschka (2024) caps. 5 y 7; Alammar & Grootendorst (2024) cap. 12; Huyen (2025) cap. 2; Bishop (2006) §1.2, §5.2.4 |

## Resumen por secciones

- **p. 2 — Ciclo de vida.** (1) **Preentrenamiento** con un corpus enorme sin etiquetas → modelo base o *foundation model*, que "generalmente no sigue instrucciones". (2) **Ajuste fino**: SFT con demostraciones y después ajuste por preferencias (RLHF, DPO o Constitutional AI). (3) **Inferencia**: no entrena nada (sesión 04).
- **p. 4 — La etiqueta se fabrica sola.** Es auto-supervisión: el corpus **desplazado una posición**. El siguiente token del texto es la etiqueta. Por eso se pueden usar corpus gigantes sin anotadores.
- **p. 5 — La pérdida.** Seis pasos: logits → softmax → probabilidad del token correcto → log → promedio → por −1. Eso es la **entropía cruzada** (*cross-entropy*) = log-probabilidad promedio negativa. Preentrenar es **MLE** sobre P(x₁…x_n). **Perplejidad = exp(pérdida)**: el "tamaño efectivo del vocabulario" entre el que el modelo duda. Sin entrenar da 48 725 de 50 257. No mide si el texto es correcto ni fluido.
- **p. 6 — Un paso de descenso de gradiente.** L(θ) es la pérdida del lote vista como función de los pesos. ∇_θL dice hacia dónde sube la pérdida para cada peso, por eso se **resta**: θ ← θ − η∇_θL. En código son tres líneas: `zero_grad()`, `backward()`, `step()`. El optimizador del libro es AdamW.
- **p. 7 — Escala (cifras históricas).** GPT-3 (2020): 96 capas, 175 mil millones de parámetros, entrenado con 300 mil millones de tokens (de 499 documentados, sin explicación). Llama 2 7B: 184 320 horas de GPU A100, unos 690 000 USD. GPT-3: unos 4.6 millones de USD.
- **p. 8 — Qué produce el preentrenamiento.** Sí: completa texto, aprende un poco de pocos ejemplos y muestra **comportamiento emergente** (traducir sin haber sido entrenado para eso). No: no es comprensión, no sigue bien instrucciones y no distingue responder de continuar.
- **p. 10 — Pregunta.** Si el modelo base "sabe", ¿por qué no responde? Porque **no optimiza dar la respuesta**, sino predecir el siguiente token de una página de internet. No le falta información: le falta el **objetivo**.
- **p. 11 — Base frente a alineado.** Un InstructGPT de 1.3 B es preferido sobre GPT-3 de 175 B, con más de 100 veces menos parámetros. Tienen la misma arquitectura y el mismo preentrenamiento, y solo difieren en el ajuste con datos humanos. Que esté alineado **no significa** que sea verdadero o seguro.
- **p. 12 — SFT.** Paso 1 de InstructGPT: se recogen demostraciones y se entrena la política π^SFT. El par instrucción/respuesta se envuelve en una **plantilla** (estilo Alpaca). El modelo sigue haciendo predicción del siguiente token: **cambia la distribución de los datos, no el objetivo**. Usaron 13 000 prompts y unos 40 contratistas.
- **p. 13 — Juego de rol.** Ordenar un par de respuestas y justificar el criterio. El caso común no es "buena frente a mala", sino "las dos buenas y una mejor". Los etiquetadores de InstructGPT anotaban 12 criterios.
- **p. 14 — RLHF.** (1) SFT → π^SFT. (2) Comparaciones humanas → se entrena un **modelo de recompensa** r_φ. (3) Se optimiza la política contra r_φ con **PPO**, con una penalización KL por token respecto de π^SFT para evitar la sobre-optimización. Los pasos 2 y 3 se repiten.
- **p. 15 — El modelo de recompensa.** Es el modelo SFT sin la capa de vocabulario, con una cabeza que da un escalar. Se entrena como clasificación binaria: r_φ(x, y_w) > r_φ(x, y_l). Usa el modelo de **Bradley-Terry**: solo importan las **diferencias** de recompensa, así que un número aislado no significa nada. Acuerdo entre etiquetadores: 72.6 ± 1.5 %. Usaron un modelo de recompensa de 6 B porque el de 175 B era inestable.
- **p. 16 — Costo de alinear.** El *alignment tax* son regresiones en benchmarks (SQuAD, DROP, HellaSwag, WMT). Se mitiga mezclando gradientes de preentrenamiento (PPO-ptx). En cómputo es barato: 60 petaflops/s-días frente a 3 640 de GPT-3.
- **p. 17 — Pregunta.** La toxicidad bajó 25 % y el sesgo no mejoró: hay que reportar **ambas cosas**, y aclarar que la mejora de toxicidad depende de pedirle al modelo que sea respetuoso.
- **pp. 18–19 — DPO.** Usa los mismos pares (x, y_w, y_l). **Quita** el modelo de recompensa separado y el bucle de RL (queda "una simple pérdida de clasificación"). **Mantiene** la política de referencia π_ref (copia congelada), la restricción KL y Bradley-Terry. La recompensa no desaparece: es **implícita**, r̂_θ(x,y) = β log(π_θ(y|x)/π_ref(y|x)). Validado hasta 6 B parámetros.
- **pp. 20–21 — Constitutional AI.** Su motivación es que el RLHF humano premiaba la evasión ("una IA que responde 'no sé' a todo sería inofensiva pero inútil"). El modelo critica y revisa su propia respuesta según un **principio escrito** (16 de inofensividad, elegidos al azar), y se ajusta con las respuestas revisadas. El par (original, revisada) es un par de preferencias. **No elimina el trabajo humano, lo reubica**: los humanos escriben los principios y siguen etiquetando la utilidad.
- **p. 22 — Tabla de los cuatro métodos.** Ver [LLM Pretraining and Alignment](../concepts/llm-pretraining-and-alignment.md). La pila es preentrenamiento → SFT → ajuste por preferencias, y RLHF, DPO y CAI son **tres formas de construir el tercer piso**.
- **p. 23 — ¿Alineado a qué y a quién?** A las preferencias de un grupo concreto de etiquetadores (que coinciden ~73 %). "Es imposible entrenar un sistema alineado con las preferencias de todos a la vez". La honestidad no se mide; la veracidad se mide con un *proxy* (TruthfulQA).
- **p. 24 — Recompensa verificable.** DeepSeek-R1-Zero usa una recompensa por reglas: exactitud (respuesta o tests) + formato (razonamiento entre `<think>`). **GRPO** muestrea G respuestas por pregunta y calcula la ventaja Aᵢ = (rᵢ − r̄)/s_r. AIME 2024 pasó de 15.6 % a 77.9 %. Solo funciona donde hay un verificador.
- **p. 25 — Dónde queda P(X).** El preentrenamiento y el SFT son MLE. RLHF y DPO ya **no** son MLE sobre texto: optimizan una preferencia relativa con una restricción KL. El modelo alineado sigue siendo un modelo generativo autorregresivo.

## Ideas clave

1. **Preentrenar = MLE con auto-supervisión**: la pérdida es la entropía cruzada del siguiente token.
2. El modelo base no falla por falta de información, sino de **objetivo**. El alineamiento cambia el objetivo o los datos, no la arquitectura.
3. RLHF (recompensa explícita + PPO), DPO (recompensa implícita, sin RL) y CAI (principios escritos + retroalimentación de IA) son tres maneras de hacer el ajuste por preferencias.

## Conceptos que alimenta

- [LLM Pretraining and Alignment](../concepts/llm-pretraining-and-alignment.md)
- [Gradient Descent](../concepts/gradient-descent.md)
- [Generative vs. Discriminative Models](../concepts/generative-vs-discriminative-models.md) (MLE)
- [Machine Learning Paradigms](../concepts/machine-learning-paradigms.md) (RL, auto-supervisión)

## Notas y discrepancias

- **p. 4:** Raschka escribe "next word" en todo el cap. 1. En clase se dice **next token**, y la diferencia importa (ver sesión 02, p. 8).
- **p. 12:** Raschka lo llama *instruction fine-tuning*; Huyen evita ese nombre y dice SFT.
- Todas las cifras de escala son de 2020–2023, con su página. La slide aclara que no describen el mercado de 2026.
