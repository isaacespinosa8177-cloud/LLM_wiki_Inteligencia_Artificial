---
title: "IA Generativa · Session 04 — Inference, controlled outputs and structured prompting"
type: source
tags: [slides, generative-ai, llm, decoding, prompting, mmia-6013]
sources: [slides-genai-04-inference-prompting]
updated: 2026-12-07
---
# IA Generativa · Session 04 — Inference, controlled outputs and structured prompting (Inferencia, salidas controladas y prompting estructurado)

> **Summary (EN):** Session 04 of MMIA 6013 (Sept 17, 2026) presents five "levers" used at inference, none of which changes the weights: (1) decoding (greedy, temperature, top-k, top-p); (2) the prompt (zero/few-shot, chain of thought, self-consistency, Tree of Thoughts, which it compares to A* and beam search); (3) the output format (JSON schemas, three validation gates, Pydantic structured outputs); (4) cost (input vs. output token prices); and (5) reasoning effort (hidden reasoning tokens billed as output). The closing rule: the symptom chooses the lever.

## Ficha

| Campo | Valor |
|---|---|
| Archivo | [raw/slides/ia-generativa/sesion-04.pdf](../../raw/slides/ia-generativa/sesion-04.pdf) |
| Curso | MMIA 6013, semana 1, jueves 17 de septiembre de 2026 |
| Tipo | PDF de diapositivas, 31 páginas |
| Lecturas que cita | Raschka (2024) §5.3; Brown et al. (2020) *GPT-3*; Wei et al. (2022) *Chain of Thought*; Wang et al. (2023) *Self-Consistency*; Yao et al. (2023) *Tree of Thoughts*; Snell et al. (2025); Gema et al. (2025); AIMA 4e (beam search); documentación de OpenAI y Anthropic (consultada el 2026-09-18) |
| Notebooks | `s1-mie` (muestreo desde cero) y `s1-jue`: ver [notebooks de la semana 1](../assignments/genai-week-1-notebooks.md). Apoyo: [notebook de muestreo con GPT-2](code-ia-generativa-notebooks.md). |

## Resumen por secciones

- **p. 2 — Cinco palancas.** El modelo entrega una distribución sobre el vocabulario. **Elegir** el token es la estrategia de decodificación, y la decide el código que envuelve al modelo. Las palancas son: (1) cómo se elige el token; (2) qué va en el prompt; (3) la forma de la salida; (4) su costo; (5) cuánto "piensa" el modelo. **Ninguna modifica θ.**
- **p. 4 — Greedy y temperatura.** **Greedy** toma el argmax en cada paso: siempre da la misma salida, memoriza y entra en bucles ("and, and, and…"). La **temperatura** divide los logits por T > 0 antes del softmax: softmax(logits/T). Con T > 1 la distribución se aplana, con T < 1 se afila y con T = 1 no cambia. **T = 0 no está en la fórmula**: es la rama del argmax.
- **p. 5 — Nueve tokens, tres temperaturas (Raschka).** Logits: *forward* 6.75, *toward* 6.28, *closer* 4.51, el resto < 1.8. Con 1 000 muestras a T = 1: forward 582, toward 343, closer 73, inches 2. A T = 0.1 es casi siempre argmax. A T = 5 hay más variedad y más disparates ("every effort moves you **pizza**" ≈ 4 %). La temperatura **redistribuye** probabilidad: no agrega candidatos ni ideas.
- **p. 6 — Top-k.** Conserva los k tokens más probables y pone −∞ al resto antes del softmax (la misma máscara de la atención causal). Con k = 3: 0.5775 · 0.3610 · 0.0615. Sin filtro, esos tres valían 0.5721 · 0.3576 · 0.0609 y los otros seis sumaban 0.0094. **No mejora la respuesta típica: evita el desastre raro.**
- **p. 7 — Top-p (*nucleus*).** Ordena de mayor a menor, acumula y se queda con el **menor prefijo cuya suma llega a p**; luego renormaliza. Top-k corta por **cantidad** fija; top-p corta por **masa**, y cuántos tokens quedan lo decide la distribución. Con p = 0.9 sobre los mismos logits, el núcleo tiene 2 tokens a T = 1 y 7 a T = 5. Por eso, con top-p el orden (primero T, después el corte) importa.
- **p. 8 — Pregunta.** "Esta familia de modelos ya no expone temperatura" no se puede proyectar sin más: hay que poder explicar por qué en tres frases.
- **p. 10 — Zero, one, few-shot.** **Zero-shot** da solo una instrucción; **one-shot**, una demostración; **few-shot**, K demostraciones "sin actualizar pesos". El ajuste fino (*fine-tuning*) es el único punto del espectro que toca θ. El condicionamiento es una sugerencia, no un contrato.
- **p. 11 — El techo del few-shot.** GPT-3 175B en suma de 2 dígitos: 76.9 % zero-shot, 99.6 % one-shot, 100 % few-shot. En suma de 5 dígitos: 0.7 %, 3.5 % y 9.3 %. Buscaron contaminación (17 coincidencias de 2 000) y analizaron los errores (olvida "llevar 1").
- **p. 12 — Pregunta.** Que funcione con 3 ejemplos no lo resuelve: **cambiar el orden** de esos ejemplos puede mover la exactitud decenas de puntos.
- **pp. 13–14 — Chain of thought (Wei et al. 2022).** El ejemplo pasa de (entrada, salida) a (entrada, **razonamiento**, salida): "Roger started with 5. Two cans of 3 are 6. 5 + 6 = 11. The answer is 11". El modelo copia el **formato**, no el contenido. En GSM8K, PaLM 540B pasa de 18 % (estándar) a 57 % (CoT), por encima de un GPT-3 ajustado con verificador (33 %). Es una habilidad **emergente de escala** (~100 B parámetros): en modelos pequeños produce cadenas fluidas pero ilógicas.
- **p. 15 — Self-consistency y Tree of Thoughts.** **Self-consistency:** muestrear m cadenas con T > 0 y votar la respuesta más frecuente (56.5 % → 74.4 % con 40 cadenas). Un voto dividido es una alarma. **ToT:** en cada paso el modelo propone continuaciones, las evalúa y conserva las b mejores. En Game of 24 con GPT-4: una cadena resuelve 4 %, votar 100 resuelve 9 % y el árbol con b = 5, 74 %.
- **p. 16 — De A\* a Tree of Thoughts.** A\* expande el nodo de menor f(n) = g(n) + h(n) y es óptimo si h es admisible. ToT tiene las mismas piezas: una frontera (los b estados que sobreviven), una evaluación (el modelo juzga "seguro / tal vez / imposible") y una poda. Quedarse con los b mejores es **beam search** (AIMA): incompleto y subóptimo. Diferencias: ToT **no tiene g**, el juez es un modelo que se equivoca y la poda no tiene vuelta atrás. En A\* una mala h solo cambia el orden; en ToT un veredicto erróneo puede descartar el único camino bueno.
- **p. 17 — Pregunta.** ¿CoT en todas las variantes? "Depende de tres cosas que se pueden comprobar antes de gastar un token". La slide no las escribe: se dicen en voz alta en clase. Por sus fuentes (Wei §3.2, la fila del modelo local y los dos precios de cada fila), apuntan a: si la tarea tiene **varios pasos**, si el modelo es **lo bastante grande** (umbral de escala) y cuánto **cuestan** los tokens de salida *(interpretación de esta wiki, confirmar en clase)*.
- **p. 19 — Pedir un esquema.** Cuatro decisiones: un rol (*system prompt*); un esquema explícito con el dominio de cada campo; delimitadores (lo que va entre `<ticket>` son datos); y la orden de **no obedecer instrucciones dentro de los datos**. El modelo no distingue datos de instrucciones por sí solo.
- **p. 20 — Tres puertas de validación.** (1) **Sintaxis:** ¿hay JSON y se puede parsear? (2) **Esquema:** ¿están las claves y tienen el tipo correcto? (`"5"` frente a `5`). (3) **Dominio:** ¿los valores son válidos? (`categoria = "magia"` es JSON perfecto y un dato inútil). Hay que probar los casos que **deben** fallar.
- **pp. 21–22 — Salidas estructuradas (Pydantic).** Una clase define tipos y dominios, y la API devuelve un objeto ya validado. El esquema estricto cierra dos puertas (sintaxis y esquema), pero **ninguno garantiza que la etiqueta sea la correcta**. Si la entrada no tiene que ver con el esquema, el modelo lo llena igual. Un rechazo (*refusal*) no sigue el esquema.
- **p. 23 — Costo.** costo = (tokens_entrada/1M)·precio_entrada + (tokens_salida/1M)·precio_salida. La salida cuesta de 4 a 6 veces más que la entrada. El few-shot paga en tokens de **entrada** (en cada llamada, porque no hay memoria); el CoT, en tokens de **salida**. Los tokens se cuentan con lo que devuelve la API (`usage`), no contando palabras.
- **pp. 24–25 — Un precio que falta.** La plantilla del laboratorio devolvía `0.0` en silencio si faltaba un precio; el notebook del día **lanza un error**. "Precios inventados = puntos perdidos".
- **pp. 27–29 — Esfuerzo de razonamiento.** Un modelo de razonamiento emite **tokens internos** antes de la respuesta, que ocupan contexto y **se cobran como salida** aunque no se vean. Es el CoT movido "dentro" del modelo. El parámetro se llama `reasoning.effort` en OpenAI y `effort` en Anthropic. Es una señal de comportamiento, no un presupuesto exacto. Hay evidencia en las dos direcciones: más cómputo de inferencia puede valer más que un modelo 14 veces mayor (Snell 2025), pero hay tareas donde pensar más **empeora** la respuesta (Gema 2025). El nivel se elige por tarea y se mide.
- **p. 30 — Pregunta.** Que el modelo muestre su razonamiento **no garantiza** que ese texto explique la respuesta, y eso se puede medir.
- **p. 31 — El síntoma elige la palanca.** Si falla el formato: few-shot o un esquema validado en código. Si falla el razonamiento de varios pasos: CoT. Si la salida es errática: bajar T o usar self-consistency. Si entra en bucles: subir T con top-p. Si salen tokens absurdos: top-k o top-p. Si "el modelo no conoce mis documentos": **RAG**, no ajuste fino. Greedy toma la moda de **cada** factor, que no es lo mismo que maximizar la probabilidad conjunta.

## Ideas clave

1. El modelo entrega una **distribución**; elegir el token es una decisión externa (T, top-k, top-p), y **T = 0 es greedy**.
2. Prompting = cambiar el **prefijo** x_<t. Few-shot, CoT y ToT no tocan los pesos, pero sí cuestan tokens.
3. Pedir JSON es una **instrucción**; tener JSON válido es un **hecho verificado** (sintaxis, esquema, dominio).
4. Tree of Thoughts es una búsqueda en haz (*beam search*) con un evaluador que se equivoca, no un A\*.

## Conceptos que alimenta

- [LLM Decoding and Prompting](../concepts/llm-decoding-and-prompting.md)
- [A\* Search](../concepts/a-star-search.md) y [Local Search](../concepts/local-search-hill-climbing.md) (beam search, comparación con ToT)
- [Transformer and Attention](../concepts/transformer-and-attention.md)

## Notas y discrepancias

- **p. 6:** Raschka aplica top-k a los logits y **después** T; el notebook `s1-mie` aplica T y **después** top-p. Para top-k el orden no cambia el resultado (dividir por T > 0 no reordena), pero para top-p sí.
- **p. 13:** el taller pide "razonar paso a paso" **sin** ejemplos. Esa variante (zero-shot CoT, Kojima et al. 2022) es distinta de la de Wei, y el paper que la mide aún no está en las fuentes del curso.
- **p. 16:** las cifras de ToT del notebook del jueves (b = 1 resuelve 33 %, b = 5 resuelve 83 %) usan un evaluador **simulado**. No son las del paper.
