---
title: "Slides 05 — Knowledge, Reasoning, and Planning"
type: source
tags: [slides, logic, knowledge-representation, prolog]
sources: [slides-05-knowledge-reasoning-planning]
updated: 2026-12-07
---
# Slides 05 — Knowledge, Reasoning, and Planning (Conocimiento, razonamiento y planificación)

> **Summary (EN):** A 13-slide lecture that explains why an agent should reason from explicit knowledge instead of treating states as black boxes. It defines a knowledge base with TELL/ASK, inference, models, satisfiability, entailment and validity; reviews propositional logic (truth tables, the implication trap), a semantic network (the bluebird), and three inference rules (Modus Ponens, Modus Tollens, And-Elimination). It ends with the limits of propositional logic and a compact Prolog refresher: facts, rules, queries, syntax, unification and backtracking. Despite the file name, the deck contains no planning algorithms.

## Ficha

| Campo | Valor |
|---|---|
| Archivo | [raw/slides/05_Planning.pptx](../../raw/slides/05_Planning.pptx) |
| Título en la portada | *Knowledge, Reasoning, and Planning* |
| Tipo | Diapositivas de clase, 13 slides, sin notas del orador |
| Unidad | 3: Lógica y programación lógica |
| Contenido en imagen | Tabla de símbolos lógicos (s5), tabla de verdad (s6), red semántica del *bluebird* (s7), reglas de inferencia (s8), código Prolog (s10–11), tabla "Unify?" (s13). Se leyeron renderizando las slides. |
| Lecturas relacionadas | AIMA 4e cap. 7 (agentes lógicos) y §9.2; Luger 6e Fig. II.4 (red semántica) y tabla de símbolos de Prolog/Java |

## Resumen por secciones

- **Slide 2 — ¿Por qué lógica?** Un agente de búsqueda trata los estados como **cajas negras**: no entiende el mundo, solo se mueve en él. Un **agente lógico** representa el conocimiento de forma explícita y razona con él. La ventaja es que el conocimiento se reutiliza: una sola regla sirve para infinitos casos concretos.
- **Slide 3 — Base de conocimiento.** Una KB es un conjunto de oraciones que el agente sabe verdaderas, en un lenguaje formal. Tiene dos operaciones: **TELL** (agregar información) y **ASK** (preguntar si algo se deduce). El ciclo del agente es *percibir → TELL → ASK → actuar*. La inferencia deriva oraciones nuevas, y una regla de inferencia garantiza que la conclusión es verdadera si las premisas lo son.
- **Slide 4 — Semántica.** Un **modelo** es una asignación de verdadero/falso a todos los símbolos, es decir, "una forma posible de ser del mundo". Una oración es **satisfacible** si es verdadera en al menos un modelo. **Entailment** (α ⊨ β) significa que β es verdadera en todos los modelos donde α lo es. Una oración es **válida** (tautología) si es verdadera en todos los modelos. La inferencia correcta solo deriva consecuencias lógicas de la KB.
- **Slide 5 — Lógica proposicional.** Una proposición es verdadera o falsa, y los símbolos representan hechos. La tabla (de Luger) compara los conectivos en cálculo de predicados, Prolog, Java y Python: ∧ = `,` = `&` = `and`; ∨ = `;` = `|` = `or`; ¬ = `\+` = `!` = `not`; ← = `:-` = `if`; ∀ y ∃ quedan implícitos en Prolog y se hacen con bucles en Java y Python.
- **Slide 6 — Tablas de verdad.** La tabla completa de ¬P, P∧Q, P∨Q, P⇒Q y P⇔Q. El caso importante es la implicación: P→Q es falsa **solo** cuando P es verdadera y Q falsa. Si P es falsa, la implicación es verdadera sin importar Q.
- **Slide 7 — Red semántica.** Es la Fig. II.4 de Luger: `isa(bluebird, bird)`, `isa(bird, vertebrate)`, `hascovering(bird, feathers)`, `hasproperty(bird, flies)`, `hassize(bluebird, small)`, `hascolor(bluebird, blue)`. Muestra el mismo conocimiento como grafo y como hechos.
- **Slide 8 — Reglas de inferencia.** **Modus Ponens**: de p y p→q, se concluye q. **Modus Tollens**: de P→Q y ¬Q, se concluye ¬P. **And-Elimination**: de p∧q, se concluye p.
- **Slide 9 — Límites de la lógica proposicional.** Es decidible y tiene semántica clara, pero es poco expresiva. No puede representar objetos y propiedades ("todos los pozos causan brisa"), relaciones ("John es padre de Mary" exige una proposición por cada par) ni cuantificadores. Con n objetos hacen falta n proposiciones, así que no escala. La solución es la lógica de primer orden.
- **Slide 10 — Prolog.** Es un lenguaje declarativo basado en lógica de primer orden: el programador define la KB y Prolog hace la búsqueda. Tiene hechos (`is_animal(dog).`, `parent(john, mary).`), reglas (`grandparent(X,Z) :- parent(X,Y), parent(Y,Z).`, `pet(X) :- is_animal(X).`) y consultas (`?- grandparent(john, Z).` → `Z = anne`; `?- pet(X).` → `dog ; cat`).
- **Slide 11 — Sintaxis.** Átomos en minúscula, variables en mayúscula y `_` como variable anónima. Listas: `[]`, `[dog, cat, fish]`, `[H|T]`, `member(X, List)`. Operadores: `,` AND, `;` OR, `\+` NOT, `\=` distinto, y `>`, `<`, `>=`, `=<`.
- **Slide 12 — Unificación y backtracking.** Unificar es hacer dos términos idénticos sustituyendo variables, por ejemplo {X = john, Y = mary}. El **unificador más general** es la sustitución mínima. En cada consulta, Prolog (1) intenta unificar con la cabeza de cada cláusula de arriba hacia abajo; (2) si lo logra, sustituye y prueba el cuerpo; (3) si el cuerpo falla, deshace la sustitución y prueba la siguiente cláusula; (4) si ninguna unifica, la consulta falla.
- **Slide 13 — Reglas de unificación.** Hay tres casos: misma constante (sustitución vacía {}); una variable (se liga, y si ya tenía valor, ese valor debe unificar); términos compuestos (mismo functor, misma aridad y argumentos que unifican recursivamente). Al lado hay una tabla "Unify?" con 7 pares para practicar, resuelta en [Unification](../concepts/unification.md).

## Ideas clave

1. Buscar **sin entender** frente a razonar **con conocimiento explícito**: es el puente entre la Unidad 2 y la Unidad 3.
2. Hay que distinguir **satisfacible**, **válido** y **entailment**: son tres preguntas distintas sobre los modelos.
3. Las reglas de inferencia conservan la verdad. Las tres de la slide son las más preguntadas.
4. La lógica proposicional no escala, y por eso se pasa a primer orden y a Prolog.

## Conceptos que alimenta

- [Knowledge-Based Agents and Inference](../concepts/knowledge-based-agents-and-inference.md) (página nueva)
- [Propositional and First-Order Logic](../concepts/propositional-and-first-order-logic.md)
- [Unification](../concepts/unification.md)
- [Prolog](../concepts/prolog.md)
- [Intelligent Agents](../concepts/intelligent-agents.md)

## Notas y discrepancias

- **El nombre del archivo no coincide con el contenido.** El archivo se llama `05_Planning.pptx` y la portada dice "Knowledge, Reasoning, and **Planning**", pero ninguna slide trata planificación clásica (STRIPS, PDDL, planificación con búsqueda; AIMA cap. 11). Si el examen incluye planificación, hay que pedir el material al profesor. Está registrado en [errata](../study/errata.md).
- **Slide 10: el ejemplo no da la respuesta que muestra.** Los hechos son `parent(john, mary).` y `parent(charles, anne).`, y la consulta `?- grandparent(john, Z).` muestra `Z = anne`. Con esos hechos Prolog responde `false`, porque falta `parent(mary, anne)`. En [Prolog](../concepts/prolog.md) se usa la versión corregida. Está en [errata](../study/errata.md).
- Las slides 10–13 repiten, más resumido, el contenido de [Slides XX — Prolog](slides-xx-logic-programming-prolog.md). No hay contradicciones entre ambas.
- En la tabla de la slide 5, la columna "Predicate calculus" escribe la implicación como `←` (al estilo de Prolog). En AIMA se escribe `⇒`, de izquierda a derecha.
