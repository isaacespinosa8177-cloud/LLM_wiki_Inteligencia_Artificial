# Index — Inteligencia Artificial Wiki

Catalog of every page. The LLM reads this first when answering a question and updates it on every ingest. Pages: 93 · Sources ingested: 19 of 22 in full + book chapters (AIMA 2–6, Eiben & Smith 3–5) · Includes the companion course MMIA 6013 (IA Generativa) · Last update: 2026-12-07.

## Start here

- [Overview](overview.md) — course map: how the four units connect.
- [Glossary](glossary.md) — English term → Spanish explanation, alphabetical.
- [People](people.md) — who proposed what, and when.
- [Log](log.md) — history of ingests, queries and lint passes.

## Sources

**Slides (lectures)**
- [Slides 01 — Introduction to AI](sources/slides-01-introduction-to-ai.md) — definitions, timeline from Talos to LLMs, statistical vs. causal models.
- [Slides 02 — Problem Solving](sources/slides-02-problem-solving.md) — formulation, BFS/DFS, greedy, A\*, minimax, alpha–beta, CSP.
- [Slides 03 — Intelligent Agents](sources/slides-03-intelligent-agents.md) — agent function, rationality, PEAS, environments, agent types.
- [Slides 04 — Optimization](sources/slides-04-optimization.md) — evolutionary computation, GA, PSO, ACO, ABC.
- [Slides XX — Logic Programming with Prolog](sources/slides-xx-logic-programming-prolog.md) — Horn clauses to SWI-Prolog, N-Queens, Lab 01.
- [Slides 05 — Knowledge, Reasoning, and Planning](sources/slides-05-knowledge-reasoning-planning.md) — KB with TELL/ASK, models, entailment, inference rules, Prolog refresher (no planning content).
- [Slides 06 — Probabilistic Reasoning](sources/slides-06-probabilistic-reasoning.md) — random variables, joint/marginal/conditional, Bayes, LLN/CLT, histogram equalization (equations read from images).
- [Slides 07 — Introduction to Machine Learning](sources/slides-07-introduction-to-machine-learning.md) — supervised/unsupervised/RL, Luger's perceptron rule, XOR, deep learning, CV and NLP.

**Slides — IA Generativa (MMIA 6013, another course by the same instructor)**
- [Session 01 — Bayes: from discriminative to generative](sources/slides-genai-01-bayes-generative-discriminative.md) — P(X) vs. P(Y|X), Ng & Jordan, Naive Bayes, GMM, HMM, VAE, autoregression.
- [Session 02 — The transformer](sources/slides-genai-02-transformer.md) — EM vs. VAE, tokens/BPE, softmax(QKᵀ/√d_k)V, causal mask, multi-head, decoder-only.
- [Session 03 — Pretraining and alignment](sources/slides-genai-03-pretraining-alignment.md) — cross-entropy, perplexity, SFT, RLHF, DPO, Constitutional AI, GRPO.
- [Session 04 — Inference and prompting](sources/slides-genai-04-inference-prompting.md) — temperature, top-k/top-p, few-shot, CoT, self-consistency, ToT vs. A\*, JSON schemas, cost, reasoning effort.

**Papers**
- [Kennedy & Eberhart 1995 — PSO](sources/paper-kennedy-eberhart-1995-pso.md) — how a flocking simulation became an optimizer.
- [Dorigo, Maniezzo & Colorni 1996 — Ant System](sources/paper-dorigo-1996-ant-system.md) — pheromone-based TSP solver; α=1, β=5, ρ=0.5.
- [Holland 1992 — Genetic Algorithms](sources/paper-holland-1992-genetic-algorithms.md) — crossover, schemata, implicit parallelism.

**Books (chapter maps; AIMA 2–6 and Eiben & Smith 3–5 ingested)**
- [Russell & Norvig — AIMA 4e](sources/book-russell-norvig-aima.md) — main textbook; ch. 2–6 ingested.
- [Luger — AI 6e](sources/book-luger-ai.md) — secondary textbook; Prolog §14.
- [Eiben & Smith — Evolutionary Computing](sources/book-eiben-smith-evolutionary-computing.md) — EA textbook; ch. 3–5 ingested.

**Code**
- [Class optimization scripts](sources/code-class-optimization.md) — gradient descent and simulated annealing (with 2 bugs noted).
- [Prolog examples (01_Code)](sources/code-prolog-examples.md) — family, factorial, fibonacci, lists, BST, queens.
- [GA-trained perceptron](sources/code-class-ga-perceptron.md) — a binary GA finds w1, w2, b by minimizing misclassifications; x1²+x2² feature for non-linear data.
- [IA Generativa notebooks](sources/code-ia-generativa-notebooks.md) — ungraded GPT-2 support notebooks: attention heads (indirect object) and temperature/top-k/top-p.

## Concepts

**Unit 1 — Foundations and agents**
- [What Is AI?](concepts/what-is-ai.md) — definitions of intelligence, Turing Test, Dartmouth, four approaches.
- [History of AI](concepts/history-of-ai.md) — merged timeline of every date in the course.
- [Neural Networks](concepts/neural-networks.md) — perceptron (0/1 and Luger's ±1 rule), XOR proof, backprop, SVM, deep learning, CNN/RNN, GA-trained perceptron.
- [Statistical vs. Causal Models](concepts/statistical-vs-causal-models.md) — formal vs. statistical models; Pearl's causal DAGs.
- [Intelligent Agents](concepts/intelligent-agents.md) — agent function vs. program, rationality, PEAS.
- [Task Environments](concepts/task-environments.md) — six environment dimensions, course problems classified.
- [Agent Types](concepts/agent-types.md) — reflex, model-based, goal-based, utility-based.
- [State Representation](concepts/state-representation.md) — atomic, factored, structured.

**Unit 2 — Search**
- [Problem Formulation](concepts/problem-formulation.md) — five components, state space, frontier and explored set.
- [Uninformed Search](concepts/uninformed-search.md) — BFS, DFS, depth-limited, IDS, UCS/Dijkstra.
- [Heuristics](concepts/heuristics.md) — admissible, consistent, Manhattan, misplaced tiles, h_SLD.
- [Greedy Best-First Search](concepts/greedy-best-first-search.md) — f = h; fast, not optimal.
- [A* Search](concepts/a-star-search.md) — f = g + h; full Romania trace.
- [Adversarial Search and Minimax](concepts/adversarial-search-minimax.md) — MAX/MIN, cutoff, evaluation functions.
- [Alpha–Beta Pruning](concepts/alpha-beta-pruning.md) — same answer, O(b^(m/2)).
- [Search in Complex Environments](concepts/search-in-complex-environments.md) — nondeterminism (AND–OR search), belief states, online search.
- [Monte Carlo Tree Search](concepts/monte-carlo-tree-search.md) — selection/expansion/simulation/back-propagation, UCB1; Go, AlphaGo, Chess vs. Go.
- [Stochastic and Partially Observable Games](concepts/stochastic-and-partially-observable-games.md) — expectiminimax, Kriegspiel, limits of game search.
- [Constraint Satisfaction Problems](concepts/constraint-satisfaction-problems.md) — backtracking, MRV, forward checking, arc consistency.
- [N-Queens](concepts/n-queens.md) — Prolog and Python versions; generate-and-test vs. test-as-you-go.

**Unit 3 — Logic and Prolog**
- [Knowledge-Based Agents and Inference](concepts/knowledge-based-agents-and-inference.md) — KB, TELL/ASK, models, satisfiable/valid, entailment, Modus Ponens/Tollens, truth-table check.
- [Propositional and First-Order Logic](concepts/propositional-and-first-order-logic.md) — syntax, CNF, decidability.
- [Horn Clauses and Backward Chaining](concepts/horn-clauses-and-backward-chaining.md) — rules, facts, goals; Criminal(West).
- [Unification](concepts/unification.md) — substitutions, occurs check.
- [Prolog](concepts/prolog.md) — syntax, SLD resolution, is/2, NAF, cut, debugging.
- [Recursion and Lists in Prolog](concepts/prolog-recursion-and-lists.md) — factorial, Fibonacci, lists, isPerm bug, BST.

**Unit 4 — Optimization**
- [Optimization Basics](concepts/optimization-basics.md) — local vs. global, exploration vs. exploitation, benchmark functions.
- [Local Search and Hill Climbing](concepts/local-search-hill-climbing.md) — hill climbing variants, random restarts, local beam search; 8-queens stats.
- [Gradient Descent](concepts/gradient-descent.md) — w ← w − η∇f; learning-rate behavior.
- [Simulated Annealing](concepts/simulated-annealing.md) — e^(−Δ/T), cooling schedules.
- [Evolutionary Computation](concepts/evolutionary-computation.md) — EP, ES, GA; the generic EA loop.
- [Genetic Algorithms](concepts/genetic-algorithms.md) — encoding, selection, crossover, mutation, schema theorem.
- [EA Representation and Variation](concepts/ea-representation-and-variation.md) — binary/integer/real/permutation operators: bit-flip, uniform, Gaussian, PMX, order crossover.
- [EA Selection and Population Management](concepts/ea-selection-and-population-management.md) — FPS, ranking, tournament, SUS, elitism, (μ+λ)/(μ,λ), takeover time, diversity.
- [Swarm Intelligence](concepts/swarm-intelligence.md) — Millonas' principles, stigmergy.
- [Particle Swarm Optimization](concepts/particle-swarm-optimization.md) — p_best, g_best, inertia.
- [Ant Colony Optimization](concepts/ant-colony-optimization.md) — τ^α η^β, evaporation, TSP.
- [Artificial Bee Colony](concepts/artificial-bee-colony.md) — employed, onlooker and scout bees.

**Unit 5 — Probability and Machine Learning**
- [Probability Basics](concepts/probability-basics.md) — p.m.f./p.d.f./c.d.f., joint, marginal, conditional, independence, E[X], variance, LLN, CLT.
- [Bayes' Theorem](concepts/bayes-theorem.md) — posterior ∝ likelihood × prior; base-rate trap (1% disease → 15%).
- [Functions of Random Variables and Histogram Equalization](concepts/functions-of-random-variables.md) — f_Y = f_X(g⁻¹)/|g′|, g = F_X, inverse transform sampling, histogram matching.
- [Machine Learning Paradigms](concepts/machine-learning-paradigms.md) — supervised, unsupervised, reinforcement, self-supervised; overfitting.

**IA Generativa (MMIA 6013)**
- [Generative vs. Discriminative Models](concepts/generative-vs-discriminative-models.md) — Bishop's three approaches, Ng & Jordan's two regimes, what P(X) buys.
- [Classical Generative Models](concepts/classical-generative-models.md) — Naive Bayes, GMM + EM, bigram/Markov, HMM, VAE, autoregressive LLM.
- [Transformer and Attention](concepts/transformer-and-attention.md) — tokens, Q/K/V, √d_k, causal mask, multi-head, positions, decoder-only; worked 3-token example.
- [LLM Pretraining and Alignment](concepts/llm-pretraining-and-alignment.md) — cross-entropy, perplexity, SFT, RLHF, DPO, Constitutional AI, GRPO.
- [LLM Decoding and Prompting](concepts/llm-decoding-and-prompting.md) — greedy, temperature, top-k/top-p, few-shot, CoT, self-consistency, ToT vs. A\*, JSON, cost.

## Assignments

- [Homework 01 — Search Methods, Games and Heuristics](assignments/deber-1-search-problems.md) — official statement, Chess vs. Go, 6 exercises; Sudoku on official boards (naive 335,637 vs. FC 309 assignments). ⚠️ AI agents forbidden.
- [A* vs. Dijkstra](assignments/astar-vs-dijkstra.md) — Romania map: 5 vs. 9 expansions, cost 418.
- [Tic-tac-toe 4×4 Minimax](assignments/tic-tac-toe-4x4-minimax.md) — depth-4 minimax; win-score bug and fix.
- [Prolog Lab 01 — Family](assignments/prolog-lab-01-family.md) — 24/24 tests pass; review and analysis answers.
- [Genetic algorithm task](assignments/genetic-algorithm-task.md) — 16-bit GA reaches (−2, 2) at epoch 20.
- [PSO task](assignments/pso-task.md) — vectorized PSO reaches (−2, 2), f = 10.
- [IA Generativa — week 1 notebooks](assignments/genai-week-1-notebooks.md) — Naive Bayes/GMM/bigrams, attention in NumPy, temperature/top-p. Statement only. ⚠️ AI policy of MMIA 6013 unknown.

## Study

- [Intuitive pseudocode cheat sheet](study/intuitive-pseudocode.md) — every algorithm as plain-English steps + "say it in the exam" answer (generated).
- [Study plan — second test (2 days)](study/study-plan-test-2.md) — 6 one-chat sessions: gradient descent, non-linear perceptron by hand (announced by the instructor), probability, GA + composite exercises, GenAI express, mock exam.
- [Generative AI — complete theory guide (sessions 01–04)](study/genai-theory-guide.md) — all MMIA 6013 theory in plain Spanish: generative vs. discriminative, classical models, transformer, pretraining/alignment, decoding/prompting; class questions answered, 22 traps.
- [Study plan — test Thu Oct 8](study/study-plan.md) — day-by-day plan with daily routine and priorities.
- [Search algorithms comparison](study/search-algorithms-comparison.md) — Unit 2 cheat sheet with real numbers.
- [Metaheuristics comparison](study/metaheuristics-comparison.md) — Unit 4 cheat sheet.
- Practice problems with worked solutions: [Unit 1 — Agents](study/practice-unit-1-agents.md) · [Unit 2 — Search, games, CSP](study/practice-unit-2-search.md) · [Unit 3 — Logic & Prolog](study/practice-unit-3-logic.md) · [Unit 4 — Optimization](study/practice-unit-4-optimization.md) · [Unit 5 — Computing gradients (sigmoid neuron, 1-1-1 net, x1²+x2² feature)](study/practice-unit-5-gradients.md) · [Unit 5 — Non-linear perceptron by hand (2-2-1 backprop, XOR with features / hidden layer, 2 sigmoid epochs)](study/practice-unit-5-nonlinear-perceptron.md)
- [Review slide decks](study/review-decks.md) — one Marp/PDF deck per unit (13–15 slides, English + "ES:" tips) ending in self-check questions.
- [Interactive tools — Exam Drill & Algorithm Lab](study/interactive-tools.md) — browser quiz (61 MCQs, per-unit score, "only my mistakes") and step-through visualizers for search, alpha–beta and PSO/GA/SA/GD.
- [Quiz bank](study/quiz-bank.md) — the 61 multiple-choice questions behind the quiz and the `quiz` Anki cards (edit here, then rebuild).
- [Flashcards (Anki deck)](study/flashcards.md) — 305 auto-generated cards (glossary, exam questions, practice, pseudocode, quiz) tagged by unit, now including Unit 5 and IA Generativa; how to import.
- [Exam questions](study/exam-questions.md) — 34 self-test questions with hidden answers.
- [Errata](study/errata.md) — source contradictions and code bugs to remember.
