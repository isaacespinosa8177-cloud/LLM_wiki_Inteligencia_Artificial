---
title: Study plan — second test (2 days)
type: study
tags: [study, plan, test-2]
sources: [slides-05-knowledge-reasoning-planning, slides-06-probabilistic-reasoning, slides-07-introduction-to-machine-learning, slides-xx-logic-programming-prolog]
updated: 2026-12-07
---
# Study plan — second test (Plan de estudio — segunda prueba)

> **Summary (EN):** A two-day plan for the second test (cumulative, focused on the new topics). It is split into 7 sessions, each meant to be its own chat. Every session first reviews the topic conceptually and then practices it at the level of the first test. Topics from the first test appear only when they connect directly to the new ones.

## Qué entra y qué no

**Temas nuevos (el foco):**
- Slides 05: agentes lógicos y lógica proposicional, más el repaso de Prolog.
- Slides 06: probabilidad, Bayes y transformación de variables.
- Slides 07: aprendizaje automático, el perceptrón y deep learning.

**De la primera prueba, solo lo que se conecta directamente:**

| Tema anterior | Por qué entra |
|---|---|
| Lógica proposicional / primer orden, CNF, cláusulas de Horn | Las slides 05 se basan en ellos |
| Unificación, Prolog, backtracking (SLD) | Las slides 05 los repiten (s10–s13) |
| Agentes inteligentes | El agente lógico (TELL/ASK) y el agente de refuerzo (RL) son tipos de agente |
| Descenso de gradiente | Es cómo se entrena el deep learning (slides 07, s10) |
| Algoritmos genéticos | El perceptrón entrenado con GA (código de clase) |
| Perceptrón, XOR, backprop (Unidad 1) | Las slides 07 los profundizan |

**Fuera, salvo que sobre tiempo:** BFS/DFS/A\*, minimax y alfa–beta, CSP, PSO/ACO/ABC, recocido simulado.

**IA Generativa (MMIA 6013):** no sabemos si entra. Queda como sesión opcional (S6). Pregúntale al profesor si cubre transformers o LLM.

## El plan

Abre **una conversación nueva por sesión** y pega el mensaje de inicio. Cada sesión tiene dos partes: primero el **repaso conceptual** (qué es, para qué sirve y qué trampas tiene) y después la **práctica operativa** (ejercicios con números o código, al nivel de la primera prueba).

### Día 1 (hoy): lógica y probabilidad

| # | Sesión | Páginas de la wiki | Práctica |
|---|---|---|---|
| S1 | **Agentes lógicos y lógica proposicional**: KB, TELL/ASK, modelos, satisfacible/válido, entailment (⊨), tablas de verdad, Modus Ponens/Tollens. Conecta con FOL, CNF y Horn. | [KB Agents](../concepts/knowledge-based-agents-and-inference.md), [Logic](../concepts/propositional-and-first-order-logic.md), [Horn](../concepts/horn-clauses-and-backward-chaining.md) | Comprobar entailment con tablas de verdad, pasar fórmulas a CNF, clasificar fórmulas en satisfacibles o válidas |
| S2 | **Prolog: unificación y backtracking.** La tabla "Unify?", el ciclo de unificación y backtracking, hechos, reglas y consultas. | [Unification](../concepts/unification.md), [Prolog](../concepts/prolog.md), [Recursion & lists](../concepts/prolog-recursion-and-lists.md) | Unificar pares, trazar consultas sobre `family.pl`, predecir las respuestas de Prolog |
| S3 | **Fundamentos de probabilidad**: p.m.f./p.d.f./c.d.f., conjunta, marginal, condicional, independencia, valor esperado, varianza, LLN y TLC. | [Probability Basics](../concepts/probability-basics.md) | Tablas conjuntas: marginales, condicionales, prueba de independencia, E[X] y Var |
| S4 | **Bayes y funciones de variables aleatorias**: posterior ∝ verosimilitud × prior; f_Y = f_X(g⁻¹)/\|g′\|; ecualización y correspondencia de histogramas; c.d.f. inversa. | [Bayes](../concepts/bayes-theorem.md), [Functions of r.v.](../concepts/functions-of-random-variables.md) | Problemas de Bayes (test médico), Y = aX + b, ecualizar un histograma pequeño, muestreo inverso de la exponencial |

### Día 2 (mañana): aprendizaje automático y simulacro

| # | Sesión | Páginas de la wiki | Práctica |
|---|---|---|---|
| S5 | **Aprendizaje automático y el perceptrón**: supervisado, no supervisado y por refuerzo; regla 0/1 y regla ±1 de Luger; prueba de XOR; MLP y deep learning; CNN y RNN. Conecta con el descenso de gradiente y los GA. | [ML Paradigms](../concepts/machine-learning-paradigms.md), [Neural Networks](../concepts/neural-networks.md), [Gradient Descent](../concepts/gradient-descent.md), [GA perceptron](../sources/code-class-ga-perceptron.md) | Entrenar un perceptrón a mano varias épocas (AND/OR), demostrar XOR, clasificar problemas por tipo de ML, un paso de gradiente |
| S6 | *(Opcional)* **IA Generativa en una hora**: modelos generativos y discriminativos, atención, temperatura y top-p. | [Gen. vs. Disc.](../concepts/generative-vs-discriminative-models.md), [Transformer](../concepts/transformer-and-attention.md), [Decoding](../concepts/llm-decoding-and-prompting.md) | Softmax con temperatura y el ejemplo de atención de 3 tokens |
| S7 | **Simulacro de examen** mezclado (60–90 min), con corrección y repaso de errores | [Errata](errata.md), [Intuitive pseudocode](intuitive-pseudocode.md) | Preguntas al estilo de la primera prueba, respondidas en inglés |

**Noche del día 2:** 20 minutos de Anki (etiquetas `unit3-logic` y `unit5-probability-ml`) y leer la [errata](errata.md) (#10–#15).
**Mañana del examen:** solo la hoja de [pseudocódigo intuitivo](intuitive-pseudocode.md) de las secciones de las Unidades 3 y 5, y las frases "Say it in the exam". Nada nuevo.

## Mensajes para iniciar cada conversación

Copia y pega el que toque en una conversación nueva:

- **S1:** "Sesión S1 del plan de la segunda prueba (wiki/study/study-plan-test-2.md): agentes lógicos y lógica proposicional. Primero el repaso conceptual, después la práctica al nivel de la primera prueba."
- **S2:** "Sesión S2 del plan de la segunda prueba: unificación y backtracking en Prolog. Repaso conceptual y después práctica."
- **S3:** "Sesión S3 del plan de la segunda prueba: fundamentos de probabilidad. Repaso conceptual y después práctica con tablas."
- **S4:** "Sesión S4 del plan de la segunda prueba: Bayes y funciones de variables aleatorias (ecualización de histograma). Repaso y práctica."
- **S5:** "Sesión S5 del plan de la segunda prueba: aprendizaje automático y el perceptrón. Repaso y práctica (entrenar a mano, XOR)."
- **S6:** "Sesión S6 (opcional) del plan de la segunda prueba: IA Generativa en una hora."
- **S7:** "Sesión S7 del plan de la segunda prueba: simulacro de examen mezclado, con corrección."

Los ejercicios que valgan la pena de cada sesión se guardan en `wiki/study/` para repasarlos después.

## Errores que hay que tener presentes

- La implicación P → Q solo es falsa con P verdadera y Q falsa.
- Satisfacible ≠ válida, y ⊨ ≠ ⇒.
- P(A\|B) ≠ P(B\|A). No olvidar el prior.
- La densidad no es una probabilidad; P(X = a) = 0 en el caso continuo.
- Dos convenciones del perceptrón (0/1 y ±1): decir cuál se usa.
- Es **Frank** Rosenblatt; las slides 05 no traen planificación (ver [errata](errata.md)).
