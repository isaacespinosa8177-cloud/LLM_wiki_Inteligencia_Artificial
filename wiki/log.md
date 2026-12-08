# Log

Append-only record of wiki activity. Newest entries at the bottom.
Recent activity: `grep "^## \[" wiki/log.md | tail -5`

## [2026-10-01] setup | Wiki created from Karpathy's LLM Wiki pattern

- Downloaded the pattern (gist `karpathy/442a6bf555914893e9891c11519de94f`) to `docs/llm-wiki-pattern.md`.
- Decisions with Isaac: bilingual pages (English key terms, code and summaries; Spanish explanations); sources moved into `raw/` by type; standard markdown links (GitHub viewing, not Obsidian); first pass = slides + papers + code, books as chapter maps.
- Moved course files into `raw/{slides,papers,books,code/class,code/prolog_examples,assignments}`. Unzipped `01_Code (1).zip` into `raw/code/prolog_examples/` (dropped macOS metadata); removed `Espinosa_Isaac_lab01 (1).zip` (byte-identical to the `.pl`).
- Wrote schema `CLAUDE.md` (+ `AGENTS.md` pointer), `README.md`, `tools/extract_text.py`, `tools/lint_wiki.py`.

## [2026-10-01] ingest | Slides 01–04 and XX (5 lecture decks)

- Created sources: slides-01-introduction-to-ai, slides-02-problem-solving, slides-03-intelligent-agents, slides-04-optimization, slides-xx-logic-programming-prolog.
- Created concepts: what-is-ai, history-of-ai, neural-networks, statistical-vs-causal-models, intelligent-agents, task-environments, agent-types, state-representation, problem-formulation, uninformed-search, heuristics, greedy-best-first-search, a-star-search, adversarial-search-minimax, alpha-beta-pruning, constraint-satisfaction-problems, n-queens, propositional-and-first-order-logic, horn-clauses-and-backward-chaining, unification, prolog, prolog-recursion-and-lists, optimization-basics, evolutionary-computation, genetic-algorithms, swarm-intelligence, particle-swarm-optimization, ant-colony-optimization, artificial-bee-colony.
- Flagged: Prolog attributed to Dennis Ritchie (slides 01 s9); GA dated 1992 (slides 04 s5). See study/errata.

## [2026-10-01] ingest | Papers: Kennedy & Eberhart 1995, Dorigo et al. 1996, Holland 1992

- Created sources: paper-kennedy-eberhart-1995-pso, paper-dorigo-1996-ant-system, paper-holland-1992-genetic-algorithms.
- Filled update equations missing from slides (images) in PSO, ACO pages; added schema theory to GA page.

## [2026-10-01] ingest | Code: class optimization scripts and Prolog examples

- Created sources: code-class-optimization, code-prolog-examples; concepts gradient-descent, simulated-annealing.
- Bugs recorded: gd_steroids surface (y+1 vs y+2); sa_functions cooling 0.8 too fast.

## [2026-10-01] ingest | Assignments (6) — code executed to record real results

- Created assignments: deber-1-search-problems, astar-vs-dijkstra, tic-tac-toe-4x4-minimax, prolog-lab-01-family, genetic-algorithm-task, pso-task.
- Ran: A\* (5 exp.) vs Dijkstra (9 exp.), cost 418; 8-puzzle BFS/DFS/greedy; farmer (7) and missionaries (11); Sudoku naive/MRV/FC on a sample board; GA (seed 0, optimum at epoch 20); PSO (seed 0, f = 10.0); Prolog lab in SWI-Prolog 9.0.4 (24/24 pass, 15 choicepoint warnings).
- Bugs recorded: tic-tac-toe win score ±1 < heuristic (2/54 positions miss an immediate win); lab spouse/2 asymmetry; DFS depth-limit + global visited.

## [2026-10-01] ingest | Books as chapter maps (not yet ingested in depth)

- Created sources: book-russell-norvig-aima, book-luger-ai, book-eiben-smith-evolutionary-computing, each mapping chapters to wiki pages.

## [2026-10-01] setup | Hub pages

- Created overview, glossary (≈75 terms), people, index; study pages search-algorithms-comparison, metaheuristics-comparison, exam-questions (34), errata.

## [2026-10-01] lint | First pass

- `python3 tools/lint_wiki.py`: 0 broken links, 0 orphans, all frontmatter present.
- Suggested next ingests: AIMA ch. 3–6 (deepen search pages), Eiben & Smith ch. 3–5 (selection methods), Karaboga 2007 ABC paper (not in raw/), the Deber 1 statement and Sudoku boards (missing from raw/).

## [2026-10-01] ingest | HW01 statement (Search Methods, Games and Heuristics)

- Merged Isaac's upload from `main`; moved `001-HW01 (1) (1).pdf` to `raw/assignments/`.
- Found the AI policy: generative AI only in chat mode with transcript; **AI agents forbidden (grade 0)**. Asked Isaac: HW01 is already graded → reviews kept as study material.
- Rewrote assignments/deber-1-search-problems (official statement, coverage table, Sudoku on official boards: board 2 naive 335,637 / MRV 4,036 / FC 309 assignments; 1 solution each; 9^51 and 9^59 brute-force counts; Chess vs. Go concept summary).
- Added `⚠️ Política de IA` row to every assignment page; added the AI-policy rule to CLAUDE.md §5.

## [2026-10-01] setup | Study plan for the test on Thu Oct 8

- Created study/study-plan.md (7 days, daily routine, priorities). Isaac's preferences recorded: exams answered in English with Spanish explanations; wants intuitive pseudocode, Anki flashcards, interactive quiz, visualizers, diagrams, practice problems, search tool, Marp decks, textbook chapters (AIMA 2–6, Eiben & Smith 3–5).

## [2026-10-01] ingest | AIMA 4e chapters 2–6

- Updated: intelligent-agents (4 factors of rationality, omniscience, information gathering), task-environments (known/unknown, Fig. 2.6), agent-types (learning agents), problem-formulation (BEST-FIRST-SEARCH, node structure, redundant paths, graph vs. tree-like), uninformed-search (UCS example, IDS numbers, bidirectional, Fig. 3.15), heuristics (b*, Fig. 3.26, dominance, relaxed problems, pattern DBs, landmarks), a-star-search (optimality proof, contours, weighted A*, IDA*, RBFS, SMA*), greedy-best-first-search, simulated-annealing (AIMA version, sign convention), genetic-algorithms (EA design, 8-queens GA, schema), gradient-descent (continuous local search, Newton–Raphson), optimization-basics, constraint-satisfaction-problems (rewritten: AC-3, k-consistency, MRV/degree/LCV, FC vs. MAC, backjumping, min-conflicts, tree CSPs), adversarial-search-minimax (game definition, Fig. 6.2, H-MINIMAX, evaluation, quiescence, horizon effect), alpha-beta-pruning (Fig. 6.5, move ordering, transposition tables).
- Created: local-search-hill-climbing, search-in-complex-environments, monte-carlo-tree-search (UCB1 example verified), stochastic-and-partially-observable-games.
- Refined: admissible vs. consistent heuristics for A* optimality (errata #4, slides-02 note). Added errata #8 (AIMA AlphaGo date, 181,400 typo).

## [2026-10-01] ingest | Eiben & Smith chapters 3–5

- Created: ea-representation-and-variation (ch. 4), ea-selection-and-population-management (ch. 5 + §3.1–3.2).
- Updated: genetic-algorithms (x² cycle by hand, EA behaviour, No Free Lunch, 8-queens EA), evolutionary-computation (components, natural vs. artificial evolution).
- Found an error in Eiben & Smith Table 3.3 (mutants decoded wrongly) → errata #9, verified against the PDF page.

## [2026-10-01] update | Intuitive pseudocode, diagrams, practice problems

- Added a "Pseudocódigo intuitivo" section (ES idea + EN steps + EN exam answer) to 32 concept pages; `tools/build_study.py` generates study/intuitive-pseudocode.md. Convention added to CLAUDE.md §3.
- Added 17 Mermaid diagrams (agent loop and architectures, graph search, BFS/DFS order, Romania A*, minimax and alpha–beta trees, MCTS cycle, Australia constraint graph, Criminal(West) proof tree, SLD flow, SA/GA/PSO/ACO/EA loops, course map); all validated with mermaid-cli.
- Created practice problem pages for units 1–4 with worked solutions; every numeric answer verified with Python and every Prolog answer with SWI-Prolog.

## [2026-10-01] update | Interactive quiz and Algorithm Lab visualizers
- Created `study-tools/web/visualizer.html` (Algorithm Lab): BFS/DFS/UCS/greedy/A\* on the Romania map with frontier table; minimax and alpha–beta on AIMA Fig. 6.2 and practice problems 5–6; PSO, binary GA, SA and GD on the course function, Rastrigin and Ackley. Verified in headless Chromium: A\* and UCS give 418 km, greedy and BFS 450 km; A\* expands 5 nodes; pruned leaves match practice solutions.
- Published: quiz https://claude.ai/artifact/9hSKYonRePXtWC6XArdtQU · visualizer https://claude.ai/artifact/UGK26c8fFaBuEY4ADznnvC.
- Created [study/interactive-tools.md](study/interactive-tools.md); linked it and the (previously orphaned) [quiz bank](study/quiz-bank.md) from `index.md`.
- Updated `study/study-plan.md` (daily quiz round, Lab exercises on Sat/Mon/Tue), `study/flashcards.md` (`quiz` tag; 239 cards), `CLAUDE.md` §7 and `README.md`.

## [2026-10-01] update | Review slide decks per unit
- Created Marp decks `study-tools/slides/unit-1-agents.md` (13 slides), `unit-2-search.md` (15), `unit-3-logic.md` (13), `unit-4-optimization.md` (13) with theme `ia-review.css`; rendered PDFs to `study-tools/slides/pdf/`. Checked every slide for overflow in headless Chromium.
- Created [study/review-decks.md](study/review-decks.md); linked from `index.md`, `study/study-plan.md` (night-before review, Wed mock exam), `CLAUDE.md` §1 and §7, `README.md`.
- Added the full-map UCS/A\*/greedy node counts to [study/search-algorithms-comparison.md](study/search-algorithms-comparison.md) (UCS expands 12 on 20 cities vs. 9 on the assignment's 10-city subgraph).

## [2026-10-07] update | Plain-language rewrite of all pseudocode (EN + ES)
- Isaac found the pseudocode hard to follow (symbols and formulas appeared without definitions) and asked for simpler explanations with a Spanish version beside the English.
- Rewrote the `Pseudocódigo intuitivo` section of all 32 algorithm pages: everyday-analogy idea, a table defining every symbol, each step in English with its Spanish version below, a worked numeric example from the course, and the exam answer in English and Spanish.
- Added a `> **En palabras simples (ES):**` callout under the Summary of all 37 concept pages (hand-written for the 5 pages without pseudocode).
- Updated `tools/build_study.py` (new cheat-sheet intro; Anki pseudocode cards now carry the bilingual steps), `CLAUDE.md` §2 (plain-language rule) and §3 (new pseudocode format), `study/flashcards.md`.
- Regenerated `study/intuitive-pseudocode.md` and the Anki deck.

## [2026-10-07] update | Plain-language rewrite of the whole wiki
- Isaac asked for everything to be rewritten in simple language, with Spanish beside the English, assuming no prior knowledge.
- Rewrote the Summary, key-terms table, explanation and exam-tips sections of all 37 concept pages: every symbol defined before use, everyday analogies, formulas read out in words, small numeric examples, advanced AIMA material marked *(extra)*. All facts, numbers, code, diagrams, links and citations kept.
- `glossary.md` (plain explanations for all terms) and `overview.md` (plain summary and cross-unit threads) rewritten.
- `study/practice-unit-1..4`: Spanish version under every English problem statement (36).
- `study/exam-questions.md`: English question and model English answer added to all 34 questions; fixed the vacuum PEAS answer (rewarded "dirt vacuumed", which contradicted *you get what you ask for*).
- `study/quiz-bank.md`: `> ES:` explanation for all 61 questions; `tools/build_study.py` and `quiz.template.html` show it in the quiz and the Anki cards; quiz republished to the same URL.
- `study/search-algorithms-comparison.md`, `study/metaheuristics-comparison.md`: "how to read the table" guides.
- Review decks: Spanish note on every content slide; PDFs re-rendered, overflow-checked.

## [2026-12-07] ingest | Slides 05–07, GA perceptron code, IA Generativa sessions 01–04 and notebooks
- Isaac uploaded new files to GitHub (`git pull`): slides 05 (*Knowledge, Reasoning, and Planning*), 06 (*Probabilistic Reasoning*), 07 (*Introduction to Machine Learning*), `raw/code/class/ga_perceptron*.py`, and the companion course MMIA 6013 *Generative AI and Agents*: `raw/slides/ia-generativa/sesion-01..04.pdf` and `raw/code/ia-generativa/*.py`.
- Slides 06 hold almost all content as equation images and slides 05/07 hold tables, rules and figures as images: rendered every slide with LibreOffice and transcribed the formulas. Slides 07 slides 7–9 traced to Luger §11.2.1 (pp. 458–459), slides 11–12 to AIMA Figs. 22.1 and 22.3.
- Created source pages: [slides-05](sources/slides-05-knowledge-reasoning-planning.md), [slides-06](sources/slides-06-probabilistic-reasoning.md), [slides-07](sources/slides-07-introduction-to-machine-learning.md), [code-class-ga-perceptron](sources/code-class-ga-perceptron.md), [genai-01](sources/slides-genai-01-bayes-generative-discriminative.md), [genai-02](sources/slides-genai-02-transformer.md), [genai-03](sources/slides-genai-03-pretraining-alignment.md), [genai-04](sources/slides-genai-04-inference-prompting.md), [code-ia-generativa-notebooks](sources/code-ia-generativa-notebooks.md).
- Created concept pages (all with plain-language callout and bilingual intuitive pseudocode where they describe a procedure): [Knowledge-Based Agents and Inference](concepts/knowledge-based-agents-and-inference.md) (Unit 3); new **Unit 5**: [Probability Basics](concepts/probability-basics.md), [Bayes' Theorem](concepts/bayes-theorem.md), [Functions of Random Variables](concepts/functions-of-random-variables.md), [Machine Learning Paradigms](concepts/machine-learning-paradigms.md); new **IA Generativa (MMIA 6013)** group: [Generative vs. Discriminative](concepts/generative-vs-discriminative-models.md), [Classical Generative Models](concepts/classical-generative-models.md), [Transformer and Attention](concepts/transformer-and-attention.md), [LLM Pretraining and Alignment](concepts/llm-pretraining-and-alignment.md), [LLM Decoding and Prompting](concepts/llm-decoding-and-prompting.md). Every numeric example checked in Python.
- Updated: [Neural Networks](concepts/neural-networks.md) (Luger's ±1 rule, XOR inequality proof, Nilsson/Minsky–Papert, deep learning, CNN/RNN, GA-trained perceptron), [Unification](concepts/unification.md) (solved "Unify?" table), [Propositional and First-Order Logic](concepts/propositional-and-first-order-logic.md) (limits, connective table), [Prolog](concepts/prolog.md) (slides 05 example, corrected), [History of AI](concepts/history-of-ai.md) (1965, 1969, 2001–2025 rows), cross-links in A\*, local search, SA, GD, GA, intelligent agents.
- Assignment page [IA Generativa — week 1 notebooks](assignments/genai-week-1-notebooks.md): **statement and concepts only**. The AI-use policy of MMIA 6013 is not in the uploaded material and the slides say the Monday answer is "collected tomorrow", so per CLAUDE.md §5 Isaac's solutions were not reviewed, run or answered. The two GPT-2 notebooks say they are ungraded support material and were summarized (not run: they need torch + a 500 MB download).
- Errata #10–#15: slides 05 has no planning content despite its title; slides 05 s10 `grandparent` example cannot produce `Z = anne`; slides 06 s16 labels the CLT as LLN; slides 07 "Mark" Rosenblatt; two perceptron conventions (0/1 vs. ±1, letter t); Bishop p. 609 parameter count (corrected by the slide itself).
- Updated `glossary.md` (+58 terms, 134 total), `people.md` (new sections: probability/ML and MMIA 6013), `overview.md` (Unit 5, companion course, two new cross-unit threads), `index.md`, `study/flashcards.md`, `CLAUDE.md` §1 (new raw folders); `tools/build_study.py` tags `unit5-probability-ml` and `genai`. Regenerated cheat sheet (40 algorithms) and Anki deck (301 cards). Quiz unchanged (no republish needed). Lint: 95 pages, 0 problems.

## [2026-12-07] setup | Study plan for the second test
- Isaac's second test is in 2 days (cumulative, focused on the new topics). IA Generativa may or may not be included.
- Created [study/study-plan-test-2.md](study/study-plan-test-2.md): 7 sessions, one chat each (S1 KB agents and propositional logic, S2 Prolog unification, S3 probability, S4 Bayes and functions of r.v., S5 ML and perceptron, S6 optional GenAI, S7 mock exam). Lists the first-test topics that connect directly to the new ones and the ones left out. Includes chat starter prompts.
- Linked from `index.md`.

## [2026-12-07] update | Study plan for the second test revised
- Revised with Isaac: logic and Prolog dropped (already tested); a short search and bio-inspired recap linked to the new topics added; probability and Bayes applied inside ML and GenAI instead of studied on their own; practice at the level of the first test (practice-unit-2/4 format). Slides-06 express session kept as a recommendation (new material).

## [2026-12-07] update | Study plan for the second test — instructor hint
- The instructor said the test will include a hand-solved **non-linear perceptron**. Plan reordered: S1 gradient descent and computing gradients, S2 non-linear perceptron (sigmoid neuron, 2-2-1 backprop, non-linear features), S3 probability, S4 GA + composite exercises, S5 GenAI express (optional), S6 mock exam.

## [2026-12-07] query | S1 — computing gradients (second-test plan)
- Study session S1 with Isaac: review of the chain rule, σ′ = y(1 − y), δ = (y − t)·y(1 − y), then four hand exercises covering the three meanings of "non-linear perceptron". Isaac solved all four correctly (answers given in Spanish; English model answers added).
- Created [study/practice-unit-5-gradients.md](study/practice-unit-5-gradients.md): chain-rule warm-up, sigmoid neuron step (+ cross-entropy bonus), 1-1-1 network chain rule (old vs. new weights trap), neuron with x₃ = x1² + x2² (circular decision boundary). Numbers verified with code. The wiki's first numeric sigmoid-neuron example.
- Updated: `index.md` (Study), Anki deck 305 cards, [Gradient Descent](concepts/gradient-descent.md) and [Neural Networks](concepts/neural-networks.md) (Relacionado), [study plan](study/study-plan-test-2.md) note; `tools/build_study.py` now turns the Unit 5 practice page into `unit5-probability-ml practice` Anki cards.

## [2026-12-07] query | S2 — non-linear perceptron by hand (second-test plan)
- Study session S2 with Isaac, in Spanish: classic vs. sigmoid perceptron, why XOR needs a hidden layer or a feature, backpropagation in a 2-2-1 network. Isaac solved Problems 1–4 correctly; Problem 5 (Luger ±1) solved in the correction. Numbers verified with code.
- Created [study/practice-unit-5-nonlinear-perceptron.md](study/practice-unit-5-nonlinear-perceptron.md): same point with step vs. sigmoid neuron; **full forward pass + one backprop step in a 2-2-1 network** (the wiki's first complete numeric backprop example); XOR with x1·x2, the x1² + x2² trap (equals x1 + x2 on 0/1 inputs, constant 2 on ±1) and a step hidden layer (OR and NOT AND); two online epochs of a sigmoid neuron; Luger's ±1 rule.
- Updated: [Neural Networks](concepts/neural-networks.md) (2-2-1 backprop recipe + numeric example in §2; **fixed** the tip that said x1² + x2² solves XOR; OR/AND tip; Relacionado), [Gradient Descent](concepts/gradient-descent.md) (Relacionado), [study plan](study/study-plan-test-2.md) (S2 done), `index.md` (Study); `tools/build_study.py` now turns the new practice page into `unit5-probability-ml practice` Anki cards (deck: 310 cards). Lint: 98 pages, 0 problems. Quiz unchanged.

## [2026-12-08] query | S4 — GA for the perceptron and composite exercises (second-test plan)
- Study session S4, in Spanish. No S3 practice page existed on `main` or in an open branch, so the probability part uses [Probability Basics](concepts/probability-basics.md), [Bayes' Theorem](concepts/bayes-theorem.md) and S1's cross-entropy note.
- Created [study/practice-unit-5-ga-perceptron-composite.md](study/practice-unit-5-ga-perceptron-composite.md) (7 problems, solutions folded): encode/decode the class code's 24-bit sign-magnitude chromosome (÷3); fitness = misclassified points (z = 0 → class 1); one generation by hand (truncation K = 2 + elitism, one-point crossover at bit 16, mutation of bits 16 and 21, 24·0.08 = 1.92 expected flips); why the error count has zero/undefined gradient and a GA-vs-gradient table; 32-bit GA with x3 = x1² + x2² (circle of radius √5, convex-hull argument why no line works); sigmoid neuron with cross-entropy read as P(class 1 | x), δ = y − t, CE = −log-likelihood; the sigmoid as a two-class Bayes posterior (log-odds). All numbers verified with Python. Isaac has not attempted them yet.
- Updated: `index.md` (Study), [study plan](study/study-plan-test-2.md) (S4 note), [Genetic Algorithms](concepts/genetic-algorithms.md) (Relacionado), [GA perceptron source](sources/code-class-ga-perceptron.md) (Conceptos que alimenta); `tools/build_study.py` turns the new page into `unit5-probability-ml practice` Anki cards (deck: 317 cards). Lint: 99 pages, 0 problems. Quiz unchanged.
