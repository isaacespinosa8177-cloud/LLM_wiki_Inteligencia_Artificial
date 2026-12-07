---
title: People
type: people
tags: [people, history]
sources: [slides-01-introduction-to-ai, slides-04-optimization, slides-xx-logic-programming-prolog, paper-holland-1992-genetic-algorithms, paper-kennedy-eberhart-1995-pso, paper-dorigo-1996-ant-system, slides-07-introduction-to-machine-learning, slides-genai-01-bayes-generative-discriminative, slides-genai-02-transformer, slides-genai-03-pretraining-alignment, slides-genai-04-inference-prompting]
updated: 2026-12-07
---
# People (Quién es quién)

> **Summary (EN):** Short entries for every person the course sources mention as a contributor, with their contribution, date and the wiki page that covers it. When a person becomes central to several pages, the LLM may split them into their own page.

## Fundamentos e historia

- **Alan Turing** — Test de Turing (1950), definición operacional de inteligencia. → [What Is AI?](concepts/what-is-ai.md)
- **John McCarthy** — Creó LISP (1958); co-organizó Dartmouth (1956), donde nace el término "Artificial Intelligence". → [History](concepts/history-of-ai.md)
- **Marvin Minsky, Nathaniel Rochester, Claude Shannon** — Co-organizadores de Dartmouth (1956). → [History](concepts/history-of-ai.md)
- **Konrad Zuse** — Z1 (1936–38), calculadora binaria programable. → [History](concepts/history-of-ai.md)
- **Wolfgang von Kempelen** — El Turco Mecánico (1770). **Pierre Jaquet-Droz** — autómatas (1768–1774). → [History](concepts/history-of-ai.md)
- **Frank Rosenblatt** — Perceptrón (1958). Las slides 07 lo llaman "Mark" por error. → [Neural Networks](concepts/neural-networks.md)
- **Nils Nilsson** — Analizó los límites del perceptrón (1965): no resuelve problemas que no son linealmente separables. → [Neural Networks](concepts/neural-networks.md)
- **Marvin Minsky & Seymour Papert** — Libro *Perceptrons* (1969): el límite de la separabilidad lineal frenó las redes neuronales durante años. → [Neural Networks](concepts/neural-networks.md)
- **Vladimir Vapnik** — Support Vector Machines (1995, AT&T Bell Labs). → [Neural Networks](concepts/neural-networks.md)
- **Yoshua Bengio, Geoffrey Hinton, Yann LeCun** — Fundamentos del deep learning moderno. → [Neural Networks](concepts/neural-networks.md)
- **Judea Pearl** — Cálculo causal; causalidad con DAGs. → [Statistical vs. Causal](concepts/statistical-vs-causal-models.md)
- **Stuart Russell & Peter Norvig** — Autores de AIMA, el libro principal. → [AIMA](sources/book-russell-norvig-aima.md)
- **George F. Luger** — Autor del libro de IA de apoyo (6.ª ed.). → [Luger](sources/book-luger-ai.md)

## Lógica y Prolog

- **Robert Kowalski** — Teoría de la programación lógica (Edimburgo); "Algorithm = Logic + Control" (1979). → [Prolog](concepts/prolog.md)
- **Alain Colmerauer & Philippe Roussel** — Crearon Prolog en Marsella (1972). → [Prolog](concepts/prolog.md)
- **Dennis Ritchie** — Creador de **C** en Bell Labs; las slides 01 lo confunden con el creador de Prolog. → [Errata](study/errata.md)
- **Ivan Bratko; Leon Sterling & Ehud Shapiro; Markus Triska** — Lecturas recomendadas de Prolog. → [Slides XX](sources/slides-xx-logic-programming-prolog.md)

## Optimización y computación bioinspirada

- **Lawrence J. Fogel** — Programación evolutiva (1960), evolución de máquinas de estados finitos. → [Evolutionary Computation](concepts/evolutionary-computation.md)
- **Ingo Rechenberg & Hans-Paul Schwefel** — Estrategias evolutivas (1970). → [Evolutionary Computation](concepts/evolutionary-computation.md)
- **John H. Holland** (Univ. of Michigan, Santa Fe Institute) — Algoritmos genéticos (1975), classifier systems, teoría de esquemas. → [GA](concepts/genetic-algorithms.md), [paper](sources/paper-holland-1992-genetic-algorithms.md)
- **Hans J. Bremermann** — Añadió una forma de apareamiento a los primeros programas evolutivos (años 60). → [paper Holland](sources/paper-holland-1992-genetic-algorithms.md)
- **Robert Axelrod & Stephanie Forrest** — Evolucionaron estrategias del Dilema del Prisionero con GA (*tit for tat*). → [paper Holland](sources/paper-holland-1992-genetic-algorithms.md)
- **A. E. Eiben & J. E. Smith** — Libro *Introduction to Evolutionary Computing*. → [Eiben & Smith](sources/book-eiben-smith-evolutionary-computing.md)
- **James Kennedy** (psicólogo social) **& Russell Eberhart** (ingeniero eléctrico) — Particle Swarm Optimization (1995). → [PSO](concepts/particle-swarm-optimization.md)
- **Craig Reynolds; Frank Heppner & Ulf Grenander** — Simulaciones de bandadas que inspiraron PSO. → [paper PSO](sources/paper-kennedy-eberhart-1995-pso.md)
- **Mark Millonas** — Cinco principios de la inteligencia de enjambre. → [Swarm Intelligence](concepts/swarm-intelligence.md)
- **Marco Dorigo, Vittorio Maniezzo & Alberto Colorni** — Ant System (1996). → [ACO](concepts/ant-colony-optimization.md)
- **Derviş Karaboga** — Artificial Bee Colony (2007). → [ABC](concepts/artificial-bee-colony.md)

## Probabilidad y aprendizaje automático

- **Thomas Bayes** (s. XVIII; complemento: conocimiento general) — Da nombre al teorema que "da vuelta" una probabilidad condicional. → [Bayes' Theorem](concepts/bayes-theorem.md)
- **Christopher Bishop** — Libro *Pattern Recognition and Machine Learning* (2006), base teórica de la sesión 01 de IA Generativa: tres enfoques de clasificación, EM, cadenas de Markov. → [Generative vs. Discriminative](concepts/generative-vs-discriminative-models.md)
- **Andrew Ng & Michael Jordan** — Generativo frente a discriminativo (2001): Naive Bayes aprende con menos datos y la regresión logística tiene menor error asintótico. → [Generative vs. Discriminative](concepts/generative-vs-discriminative-models.md)

## IA Generativa (curso MMIA 6013)

- **Ashish Vaswani et al.** — *Attention Is All You Need* (2017): el transformer. → [Transformer and Attention](concepts/transformer-and-attention.md)
- **Diederik Kingma & Max Welling** — Autocodificador variacional, VAE (2014). → [Classical Generative Models](concepts/classical-generative-models.md)
- **Tom Brown et al.** — GPT-3 y el aprendizaje *few-shot* (2020). → [LLM Decoding and Prompting](concepts/llm-decoding-and-prompting.md)
- **Long Ouyang et al.** — InstructGPT: SFT + RLHF (2022). → [LLM Pretraining and Alignment](concepts/llm-pretraining-and-alignment.md)
- **Rafael Rafailov et al.** — DPO, optimización directa de preferencias (2023). → [LLM Pretraining and Alignment](concepts/llm-pretraining-and-alignment.md)
- **Yuntao Bai et al.** (Anthropic) — Constitutional AI (2022). → [LLM Pretraining and Alignment](concepts/llm-pretraining-and-alignment.md)
- **DeepSeek-AI** — DeepSeek-R1 y GRPO, recompensas verificables (2025). → [LLM Pretraining and Alignment](concepts/llm-pretraining-and-alignment.md)
- **Jason Wei et al.** — Chain of thought (2022). **Xuezhi Wang et al.** — Self-consistency (2023). **Shunyu Yao et al.** — Tree of Thoughts (2023). → [LLM Decoding and Prompting](concepts/llm-decoding-and-prompting.md)
- **Sebastian Raschka; Jay Alammar & Maarten Grootendorst; Chip Huyen** — Libros de texto del curso: *Build a LLM from Scratch* (2024), *Hands-On LLMs* (2024), *AI Engineering* (2025). → [sesiones de IA Generativa](sources/slides-genai-01-bayes-generative-discriminative.md)
- **Kevin Wang et al.** — Circuito del complemento indirecto en GPT-2 pequeño (2022), usado en el notebook de atención. → [Code — IA Generativa notebooks](sources/code-ia-generativa-notebooks.md)

## Curso

- **Daniel Riofrío** (Daniel Andrés Riofrío Almeida) — Profesor de este curso y de **MMIA 6013 — Generative AI and Agents**; autor de las presentaciones (slides 01 agradece a **Luciana Valdivieso**).
- **Isaac Espinosa** — Estudiante; autor de las tareas en `raw/assignments/`.
