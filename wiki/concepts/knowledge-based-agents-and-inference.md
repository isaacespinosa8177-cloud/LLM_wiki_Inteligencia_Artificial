---
title: Knowledge-Based Agents and Inference
type: concept
tags: [logic, knowledge-representation, inference, agents]
sources: [slides-05-knowledge-reasoning-planning, book-russell-norvig-aima, book-luger-ai]
updated: 2026-12-07
---
# Knowledge-Based Agents and Inference (Agentes basados en conocimiento e inferencia)

> **Summary (EN):** A knowledge-based agent keeps a knowledge base (KB): sentences it believes true, in a formal language. It adds facts with TELL and asks questions with ASK, in a perceive → TELL → ASK → act cycle. A model is one possible world (a true/false value for every symbol). A sentence is satisfiable if some model makes it true, and valid if every model does. The KB entails α (KB ⊨ α) when α is true in every model where the KB is true. Sound inference rules (Modus Ponens, Modus Tollens, And-Elimination) only derive entailed sentences.

> **En palabras simples (ES):** Un agente basado en conocimiento es como un detective con una libreta. Anota lo que sabe (TELL), se hace preguntas (ASK) y saca conclusiones que **tienen que** ser verdad si sus notas lo son. "Entailment" significa que no existe ningún mundo posible donde tus notas sean verdad y la conclusión sea falsa. *(Abajo está el pseudocódigo paso a paso, en inglés y en español.)*

## Términos clave

| English | Español | Significado (en simple) |
|---|---|---|
| Knowledge base (KB) | Base de conocimiento | La "libreta" del agente: frases que cree verdaderas, en un lenguaje formal. |
| TELL / ASK | Decir / preguntar | Agregar una frase a la KB / preguntar si algo se deduce de la KB. |
| Inference | Inferencia | Sacar frases nuevas a partir de las que ya están. |
| Inference rule | Regla de inferencia | Un "molde" de razonamiento que garantiza: premisas verdaderas → conclusión verdadera. |
| Model | Modelo | Un mundo posible: un valor verdadero/falso para **cada** símbolo. |
| Satisfiable | Satisfacible | Verdadera en **al menos un** modelo. |
| Valid / tautology | Válida / tautología | Verdadera en **todos** los modelos (por ejemplo, P ∨ ¬P). |
| Entailment (KB ⊨ α) | Consecuencia lógica | α es verdadera en todos los modelos donde la KB es verdadera. |
| Sound | Correcta (sólida) | Una inferencia que solo deriva cosas que de verdad se deducen. |
| Modus Ponens | Modus Ponens | De "p" y "si p entonces q", se concluye "q". |
| Modus Tollens | Modus Tollens | De "si P entonces Q" y "no Q", se concluye "no P". |
| And-Elimination | Eliminación del "y" | De "p y q", se concluye "p". |
| Semantic network | Red semántica | El conocimiento dibujado como grafo: nodos (cosas) y flechas (relaciones). |

## Explicación

### 1. De buscar a saber (slides 05, s2)

En la Unidad 2, un agente de búsqueda ve cada estado como una **caja negra**: sabe moverse de "Arad" a "Sibiu", pero no **entiende** nada del mundo. Un **agente lógico** guarda conocimiento explícito ("si hay brisa, hay un pozo al lado") y razona con él. La ventaja es que **una regla sirve para infinitos casos**: no hace falta guardar cada situación por separado.

### 2. La base de conocimiento y el ciclo TELL/ASK (s3)

El agente repite cuatro pasos:
1. **Percibir** algo del mundo.
2. **TELL**: anotarlo en la KB ("en la casilla [1,2] hay brisa").
3. **ASK**: preguntar a la KB qué conviene hacer ("¿es seguro avanzar a [2,2]?"). La KB responde con **inferencia**.
4. **Actuar** según la respuesta, y avisar a la KB (TELL) qué hizo.

### 3. Modelos, satisfacible, válido y entailment (s4)

Ejemplo con dos símbolos, **P** = "llueve" y **Q** = "la calle está mojada". Hay 2 × 2 = **4 modelos** (4 mundos posibles):

| Modelo | P | Q | P ⇒ Q |
|---|---|---|---|
| 1 | falso | falso | verdadero |
| 2 | falso | verdadero | verdadero |
| 3 | verdadero | falso | **falso** |
| 4 | verdadero | verdadero | verdadero |

- **P ⇒ Q es satisfacible**: es verdadera en los modelos 1, 2 y 4.
- **P ⇒ Q no es válida**: es falsa en el modelo 3. En cambio, P ∨ ¬P sí es válida (verdadera en los 4).
- **Entailment:** con KB = {P, P ⇒ Q}, la KB solo es verdadera en el modelo 4, y ahí Q es verdadera. Como no hay ningún mundo donde la KB sea verdad y Q falsa, **KB ⊨ Q**.

**Truco para recordarlo:** α ⊨ β significa "los mundos de α están **dentro** de los mundos de β". Cuantas más cosas sabes, menos mundos quedan posibles, y más cosas se deducen.

### 4. La implicación: la trampa de siempre (s6)

**P → Q es falsa solo cuando P es verdadera y Q es falsa.** Si P es falsa, la implicación es verdadera sin importar Q. Ejemplo: "si llueve, llevo paraguas" **no se rompe** en un día sin lluvia, lleves paraguas o no. La tabla completa de los cinco conectivos está en [Propositional and First-Order Logic](propositional-and-first-order-logic.md).

### 5. Tres reglas de inferencia (s8)

Una regla de inferencia es **correcta** (*sound*) si nunca convierte premisas verdaderas en una conclusión falsa.

| Regla | Premisas | Conclusión | Ejemplo |
|---|---|---|---|
| **Modus Ponens** | p, p → q | q | "Llueve" y "si llueve, la calle se moja" → "la calle está mojada". |
| **Modus Tollens** | P → Q, ¬Q | ¬P | "Si llueve, la calle se moja" y "la calle **no** está mojada" → "**no** llueve". |
| **And-Elimination** | p ∧ q | p | "Llueve y hace frío" → "llueve". |

**Dos errores típicos que NO son reglas válidas** (complemento: conocimiento general):
- *Afirmar el consecuente*: de P → Q y Q, **no** se puede concluir P (la calle puede estar mojada porque alguien la lavó).
- *Negar el antecedente*: de P → Q y ¬P, **no** se puede concluir ¬Q.

### 6. Otra forma de guardar conocimiento: la red semántica (s7)

El mismo conocimiento se puede dibujar como un grafo (Luger, Fig. II.4) o escribir como hechos de Prolog:

```prolog
isa(bluebird, bird).          isa(bird, vertebrate).
hascovering(bird, feathers).  hasproperty(bird, flies).
hassize(bluebird, small).     hascolor(bluebird, blue).
```

Las flechas `isa` permiten **heredar**: como `bluebird` es un `bird` y los pájaros vuelan, se deduce que el *bluebird* vuela, aunque no esté escrito.

### 7. ¿Por qué no basta la lógica proposicional? (s9)

Es **decidible** (siempre da respuesta) y tiene semántica clara, pero **no escala**. Para decir "todos los pozos causan brisa" o "John es padre de Mary" necesitas una proposición por cada pozo o cada par de personas: con n objetos, n proposiciones. La solución es la **lógica de primer orden**, que agrega objetos, relaciones y cuantificadores ("para todo x…"). Esa es la base de [Prolog](prolog.md).

## Pseudocódigo intuitivo (para explicar en el examen)

> **Idea (ES):** Para saber si una conclusión se deduce de lo que sabes, revisa **todos los mundos posibles** uno por uno (las filas de la tabla de verdad). Si encuentras un mundo donde todo lo que sabes es verdad pero la conclusión es falsa, la conclusión **no** se deduce. Si no encuentras ninguno, sí se deduce.

**Antes de empezar: qué significa cada cosa**

| Símbolo | Qué es (en simple) | English |
|---|---|---|
| KB | lo que el agente sabe: una lista de frases lógicas | knowledge base |
| α (alfa) | la frase que queremos saber si se deduce | query sentence |
| símbolo | una letra que es verdadera o falsa, como P o Q | propositional symbol |
| n | cuántos símbolos distintos hay | number of symbols |
| modelo | una fila de la tabla de verdad: un valor V/F para cada símbolo | model |
| 2ⁿ | cuántos modelos hay: con 2 símbolos, 4; con 3, 8 | number of models |
| KB ⊨ α | "α se deduce de la KB" | KB entails α |

**Pasos** — en inglés (como lo escribes en el examen) y debajo en español (para entender):

*Truth-table entailment check (model checking)*

1. List all symbols that appear in the KB and in α.
   - *ES:* Haz la lista de todas las letras que aparecen.
2. Go through every model: every true/false combination of those symbols (2ⁿ rows).
   - *ES:* Recorre todas las filas de la tabla de verdad, una por una.
3. In each model, check whether every sentence of the KB is true.
   - *ES:* En cada fila, mira si **todas** las frases de la KB son verdaderas.
4. If the KB is true in that model and α is false, return "not entailed".
   - *ES:* Si encuentras una fila donde la KB es verdad pero α es falsa, ya está: α **no** se deduce (encontraste un contraejemplo).
5. If no such model exists after checking all rows, return "KB ⊨ α".
   - *ES:* Si revisaste todas las filas y no hubo contraejemplo, α **sí** se deduce.

**Ejemplo con números:** KB = {P → Q, ¬Q} (Modus Tollens). ¿Se deduce ¬P?
Símbolos: P, Q → n = 2 → 2² = 4 modelos.
- P = F, Q = F: P → Q es V y ¬Q es V → la KB es **verdadera**. ¿¬P? Sí, es V. Bien.
- P = F, Q = V: ¬Q es F → la KB es falsa. No importa.
- P = V, Q = F: P → Q es F → la KB es falsa. No importa.
- P = V, Q = V: ¬Q es F → la KB es falsa. No importa.
La KB solo es verdadera en el primer modelo, y ahí ¬P es verdadera. No hay contraejemplo, así que **KB ⊨ ¬P**: Modus Tollens es correcto.

**Say it in the exam (EN):** "A knowledge-based agent stores sentences in a knowledge base, adds new facts with TELL and queries it with ASK. The KB entails α if α is true in every model in which the KB is true. I can check it by enumerating all 2ⁿ models of the truth table and looking for a model where the KB is true but α is false. Sound rules like Modus Ponens (p, p → q ⊢ q) and Modus Tollens (p → q, ¬q ⊢ ¬p) only derive entailed sentences."

**Dilo así (ES):** "Un agente basado en conocimiento guarda frases en una base de conocimiento, agrega hechos con TELL y pregunta con ASK. La KB implica α si α es verdadera en todos los modelos donde la KB es verdadera. Se comprueba recorriendo los 2ⁿ modelos de la tabla de verdad y buscando uno donde la KB sea verdad y α falsa. Reglas correctas como Modus Ponens y Modus Tollens solo derivan consecuencias lógicas."

## Errores comunes y tips de examen

- **Satisfacible ≠ válida.** Satisfacible = verdadera en **alguno** de los modelos; válida = en **todos**. Toda frase válida es satisfacible, pero no al revés.
- **⊨ no es ⇒.** "P ⇒ Q" es una frase **dentro** del lenguaje; "KB ⊨ α" es una afirmación **sobre** las frases (en qué modelos son verdaderas). Se relacionan así: KB ⊨ α si y solo si (KB ⇒ α) es válida (complemento: AIMA §7.5).
- La tabla de verdad crece como 2ⁿ: con 30 símbolos son más de mil millones de filas. Por eso se usan reglas de inferencia y resolución en vez de revisar todos los modelos.
- No confundir Modus Tollens con "negar el antecedente": de P → Q y ¬P **no** se concluye nada sobre Q.

## Relacionado

- [Propositional and First-Order Logic](propositional-and-first-order-logic.md)
- [Horn Clauses and Backward Chaining](horn-clauses-and-backward-chaining.md)
- [Prolog](prolog.md)
- [Intelligent Agents](intelligent-agents.md)
- [Agent Types](agent-types.md)

## Fuentes

- [Slides 05](../sources/slides-05-knowledge-reasoning-planning.md), slides 2–4 (KB, TELL/ASK, semántica), 6 (tabla de verdad), 7 (red semántica), 8 (reglas de inferencia), 9 (límites).
- [AIMA 4e](../sources/book-russell-norvig-aima.md) cap. 7: §7.1 (agentes basados en conocimiento), §7.3 (lógica, modelos, entailment), §7.4.4 (TT-ENTAILS), §7.5 (validez y satisfacibilidad). Complemento.
- [Luger 6e](../sources/book-luger-ai.md), Fig. II.4 (red semántica del *bluebird*).
