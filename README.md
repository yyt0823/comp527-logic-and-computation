# COMP 527 — Logic and Computation

Assignments and exam work for COMP 527 (Logic and Computation) using the [Beluga](http://complogic.cs.mcgill.ca/beluga/) proof assistant. All proofs are written in Beluga's LF (Logical Framework) meta-language.

## Course Topics

This course covers formal logic, natural deduction, proof theory, and the Curry-Howard correspondence, with proofs mechanized in Beluga.

---

## Repository Structure

```
.
├── hw1.bel              # Assignment 1
├── A2/
│   ├── hw2-part1.bel    # Assignment 2 – Part 1
│   ├── hw2-part2.bel    # Assignment 2 – Part 2
│   └── hw2-part3.bel    # Assignment 2 – Part 3
├── A3/
│   ├── equiv.bel        # Assignment 3 – nd/alt to nd equivalence
│   ├── equiv-let.bel    # Assignment 3 – proof terms with let
│   └── normal-nd-extended.bel  # Assignment 3 – extended ND with ⊥
└── midterm/
    └── final.bel        # Final exam – first-order logic
```

---

## File Descriptions

### `hw1.bel` — Natural Deduction: Propositional Logic
Defines propositional logic connectives (∧, ∨, ⊃, ⊤) and a natural deduction judgment `nd`. Proves propositional tautologies and distribution laws. Also introduces an alternative conjunction elimination rule (`nd/alt`) and proves local soundness and completeness (reduction/expansion relations) for both systems.

### `A2/hw2-part1.bel` — Natural Deduction with Negation
Extends the propositional system with negation (¬). Implements both intuitionistic natural deduction (`nd`) and classical natural deduction (`cnd`) with the `byContra` (proof by contradiction) rule. Proves classical tautologies like De Morgan's laws and triple negation elimination.

### `A2/hw2-part2.bel` — First-Order Logic
Extends the formula type with universal (∀) and existential (∃) quantifiers over a type of individuals `i`. Defines natural deduction rules for first-order logic and proves theorems involving quantifiers and negation.

### `A2/hw2-part3.bel` — NAND Connective
Adds the NAND connective (⊼) to the propositional system. Extends the natural deduction judgment with introduction and elimination rules for ⊼, and fills in local soundness and completeness cases for the new connective.

### `A3/equiv.bel` — Soundness of Alternative Natural Deduction
Defines a translation from the alternative natural deduction system (`nd/alt`) to the standard system (`nd`). Uses a context relation `Rel` to track corresponding assumptions across both contexts, and proves the main soundness theorem via structural recursion on derivations.

### `A3/equiv-let.bel` — Proof Terms and Let-Expressions
Explores the Curry-Howard correspondence by defining proof terms (`tm`) for ∧, ⊃, and ⊤. Introduces `let`-expressions and proves equivalences between proof term representations (e.g., between `let pair` and direct `fst`/`snd` projections).

### `A3/normal-nd-extended.bel` — Normal Natural Deduction with Falsity
Extends natural deduction with falsity (⊥) and derived negation. Defines a notion of normal derivations (no detours) and proves normalization — that any derivation can be reduced to a normal form — via a logical relations argument.

### `midterm/final.bel` — Final Exam: First-Order Logic
Proves theorems in first-order intuitionistic natural deduction involving ∀, ∃, ¬, ∧, ∨, and ⊃. Uses both standard and classical ND rules.

---

## Running the Proofs

Install Beluga from [complogic.cs.mcgill.ca/beluga](http://complogic.cs.mcgill.ca/beluga/), then check any file with:

```bash
beluga hw1.bel
```

Or use the interactive mode:

```bash
beluga -I hw1.bel
```
