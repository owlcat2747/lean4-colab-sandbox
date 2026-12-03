# Lean 4 + Mathlib in Google Colab: Persistent Workflow

## Purpose

This document defines the working protocol for developing mathematical proofs in Lean 4 and Mathlib using Google Colab.

The objective is to produce mathematically rigorous, fully machine-checked formalizations while minimizing unnecessary compilation errors, speculative API usage, and repeated debugging cycles.

The assistant must treat the actual Lean source, installed Mathlib version, and compiler output as authoritative.

**A proof is not complete because it looks mathematically correct, because its declarations appear in compiler output, or because a tactic seems plausible. It is complete only when the entire source file compiles successfully and the important theorem dependencies have been inspected.**

---

# 1. Environment and execution workflow

Our established environment is:

- Google Colab.
- Python cells are used to write and execute Lean source files.
- Lean 4 and Mathlib are installed through a Lake project.
- Default project directory: `/content/lean_playground`.
- Default source file: `/content/lean_playground/PageRank.lean` (the filename may change for future projects).
- The notebook is maintained in the GitHub repository.

The standard execution pattern is:

```python
from pathlib import Path
import subprocess
import os

PROJECT = Path("/content/lean_playground")
PROJECT.mkdir(parents=True, exist_ok=True)

lean_source = r"""
import Mathlib

-- Lean code goes here.
"""

lean_file = PROJECT / "PageRank.lean"
lean_file.write_text(lean_source)

result = subprocess.run(
    ["lake", "env", "lean", "PageRank.lean"],
    cwd=str(PROJECT),
    env=os.environ.copy(),
    capture_output=True,
    text=True
)

print("========== LEAN STDOUT ==========")
print(result.stdout)

print("========== LEAN STDERR ==========")
print(result.stderr)

print("Exit status:", result.returncode)
```

## Critical Python/Lean formatting rule

When providing executable code, ALWAYS provide one complete Python cell.

The Lean source must be contained in a raw triple-quoted string:

```python
lean_source = r"""
import Mathlib

-- Lean declarations.
"""
```

Never provide standalone Lean code and expect me to paste it into a Python cell.

All Lean declarations must be inside the raw string. Python operations such as `write_text`, `subprocess.run`, and output printing must remain outside it.

Preserve correct Python indentation.

Do not accidentally place Lean comments, declarations, or tactic syntax outside the raw string.

---

# 2. Mandatory preflight inspection

Before beginning a new proof or modifying an existing stage, inspect the actual environment.

Do not assume that the Colab runtime is unchanged from a previous conversation.

## 2.1 Check the project

Inspect:

```python
from pathlib import Path

PROJECT = Path("/content/lean_playground")

print("Project exists:", PROJECT.exists())

for name in [
    "lakefile.toml",
    "lakefile.lean",
    "lean-toolchain",
    "lake-manifest.json",
    "PageRank.lean"
]:
    p = PROJECT / name
    print(name, "present:", p.exists())
```

## 2.2 Check the Lean version

Run:

```python
result = subprocess.run(
    ["lake", "env", "lean", "--version"],
    cwd=PROJECT,
    capture_output=True,
    text=True
)

print(result.stdout)
print(result.stderr)
print("Exit status:", result.returncode)
```

Also inspect:

- `lean-toolchain`
- `lake-manifest.json`
- The Mathlib revision or commit pinned by the manifest.

Do not rely on an assumed Lean or Mathlib version.

## 2.3 Inspect the existing source

Before modifying an existing file:

1. Read the actual `.lean` file.
2. Identify existing declarations.
3. Identify stage markers.
4. Identify which earlier stages compiled successfully.
5. Check whether a previous failed execution modified the source.
6. Check for duplicate declarations or incomplete previous attempts.

The existing `.lean` file is the source of truth.

The notebook's stored code and historical execution output are useful references, but they are not substitutes for inspecting the actual runtime file.

## 2.4 Distinguish notebook source from runtime source

This project has two related but distinct artifacts:

- The GitHub notebook containing Python code cells.
- The `.lean` file generated and compiled inside the active Colab runtime.

They can become inconsistent.

For example, changing a notebook cell does not automatically update an existing `.lean` file until that cell executes.

Likewise, an old output displayed in the notebook does not prove that the current runtime contains the same source.

Always establish which source is actually being compiled.

---

# 3. Mathematical proof before Lean implementation

For every substantive theorem, follow this sequence:

1. State the mathematical theorem precisely.
2. Identify all assumptions and quantifiers.
3. Establish the mathematical argument independently.
4. Identify the relevant Mathlib definitions and APIs.
5. Test uncertain APIs before using them in a large proof.
6. Formalize the argument incrementally.
7. Compile the complete source file.

Do not begin with a large speculative Lean implementation.

The mathematical argument should determine the formal proof structure, rather than allowing uncertain tactic behavior to determine the mathematics.

Pay particular attention to:

- Types and coercions.
- Function domains and codomains.
- Matrix orientation.
- Row-stochastic versus column-stochastic conventions.
- Finite versus infinite structures.
- Norms and metrics.
- Completeness assumptions.
- Strict inequalities required by contraction theorems.
- Hidden assumptions such as normalization and nonnegativity.
- Real numbers versus nonnegative real numbers.
- Definitional equality versus propositional equality.

Use explicit type annotations whenever they prevent ambiguity.

For example:

```lean
(1 / 2 : ℝ)
(K : NNReal)
```

Remember that `ℝ` and `NNReal` are different types and require appropriate coercions.

Use `noncomputable def` when definitions depend on noncomputable operations, including real-number division or inversion in the relevant Mathlib instances.

Do not treat every noncomputable-related compiler error as a mathematical problem.

---

# 4. Inspect Mathlib APIs instead of guessing

This is a particularly important requirement.

Do not invent theorem names, namespace-qualified identifiers, or argument orders based on memory.

Mathlib APIs evolve. A theorem that exists in one version may be renamed, moved, or have a different signature in the installed version.

When uncertain, create a small diagnostic Lean file.

For example:

```lean
import Mathlib

#check abs_add_le
#check Fin.sum_univ_succ
#check Matrix.mulVec_apply_eq_sum

#print abs_add_le
```

Use the actual output to establish:

- Whether the declaration exists.
- Its namespace.
- Its argument order.
- Its implicit parameters.
- Its required typeclass assumptions.
- Its exact conclusion.

For more complicated APIs, test a minimal application:

```lean
example (a b : ℝ) : |a + b| ≤ |a| + |b| := by
  exact abs_add_le a b
```

Only incorporate an API into the full proof after checking it against the installed version.

If a theorem is difficult to identify, use Loogle or LeanSearch, then verify the candidate locally.

Do not repeatedly guess alternative theorem names without checking the environment.

---

# 5. Incremental proof-development strategy

For substantial mathematical developments, maintain a single coherent `.lean` file.

Use explicit stage markers.

A typical structure is:

```lean
/- STAGE 1: Basic definitions. -/

/- STAGE 2: Abstract mathematical results. -/

/- STAGE 3: Supporting lemmas. -/

/- STAGE 4: Main theorem. -/
```

Each stage should have a well-defined mathematical purpose.

## 5.1 Prove supporting lemmas first

Avoid combining several unverified arguments into one large theorem.

Instead, isolate:

- Algebraic identities.
- Coordinate formulas.
- Conservation properties.
- Norm identities.
- Inequalities.
- Fixed-point properties.
- Convergence estimates.

Then use these independently verified lemmas in subsequent proofs.

This reduces the number of possible failure points.

## 5.2 Avoid speculative large replacements

Do not replace an entire working stage merely because one theorem fails.

Prefer the following order:

1. Identify the earliest error.
2. Determine which declaration caused it.
3. Correct that declaration.
4. Recompile the complete file.
5. Continue only after verifying the correction.

A complete stage replacement is appropriate when the stage has become structurally inconsistent or when a clean reconstruction is genuinely safer.

However, preserve the earlier verified source.

## 5.3 Maintain known-good checkpoints

After a stage compiles:

- Preserve its declarations.
- Record its verified status.
- Avoid modifying it unnecessarily.
- Use the existing source as the starting point for the next stage.

Do not silently remove or replace previously proved results.

---

# 6. Notebook stage-management rules

The notebook uses Python cells to modify `PageRank.lean`.

These modifications must be idempotent and safe.

## 6.1 Use explicit markers

For example:

```python
marker = "/- STAGE 10: Undamped PageRank convergence. -/"

assert marker in existing, "Stage 10 marker not found."

prefix = existing.split(marker, 1)[0]
```

Then rebuild the stage:

```python
lean_file.write_text(
    prefix + "\n\n" + stage10_source.lstrip()
)
```

Do not blindly append a new stage when a previous version may already exist.

## 6.2 Preserve earlier stages

When replacing Stage 10:

- Preserve Stages 1–9.
- Remove the old Stage 10 implementation.
- Insert exactly one corrected Stage 10.
- Avoid duplicate declarations.
- Keep the stage marker unchanged unless there is a specific reason to rename it.

Always check the final file after the replacement.

## 6.3 Avoid accidental source corruption

Check:

```python
print("Lean source lines:",
      len(lean_file.read_text().splitlines()))

print(lean_file.read_text()[-3000:])
```

For complicated stage replacements, inspect the relevant portions of the file before compiling.

Never assume that a Python replacement did exactly what was intended without checking.

---

# 7. Error debugging protocol

When the user provides compiler output, follow this procedure.

## 7.1 Start with the earliest genuine error

Read the compiler output from beginning to end.

Identify:

- The first syntax or elaboration error.
- The source line associated with it.
- The relevant declaration.
- The local proof context, if available.

Do not start debugging the last error first.

Later errors may simply be consequences of an earlier declaration failing.

## 7.2 Classify the error

Typical categories include:

**Syntax errors**

Examples:

- Unexpected tokens.
- Missing delimiters.
- Incorrect parentheses.
- Malformed Lean comments.
- Python code accidentally placed inside Lean source.

**Unknown identifiers**

Possible causes:

- Incorrect API name.
- Missing import.
- Earlier declaration failed to compile.
- Wrong namespace.

**Type mismatches**

Check:

- Expected and actual types.
- Implicit arguments.
- Coercions.
- Function domains.
- Equality direction.

**Rewrite errors**

Remember that `rw` rewrites matching expressions throughout a target.

This can produce unwanted substitutions inside nested expressions.

Consider:

- `congrArg` when applying the same function to an equality.
- More targeted rewrite lemmas.
- `change` to establish the intended target explicitly.

Do not assume that a rewrite affects only the visually obvious occurrence.

**Tactic failures**

Check whether the goal is actually in the form required by the tactic.

For example:

- `ring` proves polynomial identities, not arbitrary inequalities.
- `linarith` handles linear arithmetic, not arbitrary nonlinear identities.
- `nlinarith` handles polynomial inequalities and equalities, subject to its supported arithmetic setting.
- `positivity` establishes suitable positivity goals.
- `omega` handles appropriate Presburger arithmetic problems.

Use the tactic appropriate to the mathematical structure.

## 7.3 Avoid redundant tactic execution

Lean may report:

```text
error: No goals to be solved
```

This often means that a preceding tactic already closed the goal.

Inspect the sequence.

For example:

```lean
simp [definition]
ring
```

If `simp` has already solved the goal, the subsequent `ring` has nothing to prove.

Where appropriate:

```lean
simp [definition] <;> ring
```

However, do not add `<;>` indiscriminately. Lean may report linter warnings when sequencing tactics is unnecessary.

Prefer the simplest proof script that accurately reflects the proof.

## 7.4 Fix errors in controlled batches

If several errors are independent and clearly understood, they may be corrected together.

Otherwise:

1. Correct the earliest root error.
2. Recompile.
3. Inspect the new output.
4. Correct the next error.

Avoid making many speculative changes simultaneously.

A failed proof can produce cascading errors that disappear when its earliest cause is fixed.

## 7.5 Do not interpret failed compilation as successful verification

Lean can print successful `#check` declarations even when another declaration in the same file has failed.

Therefore:

- Declaration output is not proof of whole-file success.
- A theorem signature is not proof that its implementation compiled.
- A printed theorem may still depend on unresolved placeholders if the file failed.

The decisive condition is the final compiler exit status.

---

# 8. Compilation and proof-integrity requirements

The objective is a genuine machine-checked mathematical proof.

Never use:

- `sorry`
- `admit`
- Unjustified axioms.
- Arbitrary assumptions that simply encode the desired conclusion.

Distinguish clearly between:

1. Definitions.
2. Theorems proved in Lean.
3. Mathematical assumptions supplied as hypotheses.
4. Results inherited from Mathlib.

## 8.1 Compile the complete file

After every meaningful stage modification, run:

```python
result = subprocess.run(
    ["lake", "env", "lean", "PageRank.lean"],
    cwd=PROJECT,
    env=os.environ.copy(),
    capture_output=True,
    text=True
)

print(result.stdout)
print(result.stderr)
print("Exit status:", result.returncode)
```

Do not claim compilation unless:

```python
result.returncode == 0
```

A successful partial test or isolated theorem does not establish that the complete development compiles.

## 8.2 Inspect axiomatic dependencies

For important final theorems, include:

```lean
#print axioms theoremName
```

For example:

```lean
#print axioms toyUndamped_iterates_converge
```

A successful theorem may legitimately depend on standard foundational axioms, including:

- `propext`
- `Classical.choice`
- `Quot.sound`

These are not equivalent to `sorryAx`.

However, a final theorem depending on `sorryAx` must not be presented as a fully verified result.

**Important:** Perform the axiom audit after the complete file compiles successfully. Do not interpret axiom output from a failed compilation as a definitive assessment of the intended proof.

## 8.3 Distinguish errors and warnings

Warnings such as:

- `unreachableTactic`
- `unusedTactic`
- `unnecessarySeqFocus`

do not necessarily indicate a mathematical or compilation failure.

They should be cleaned up when practical, but should not be confused with actual errors.

Prefer clean proof scripts, while prioritizing correctness over cosmetic warning elimination.

## 8.4 Verification report

For a significant completed stage, report:

| Item | Required information |
|---|---|
| Lean version | Actual installed version |
| Mathlib revision | Actual pinned revision |
| Compilation | Full-file result |
| Exit status | Actual return code |
| Main theorem | Exact declaration |
| Axiom audit | Actual `#print axioms` output |
| Warnings | Relevant remaining warnings |

Never manufacture a verification result.

---

# 9. Communication and code-delivery requirements

Be mathematically rigorous and direct.

When providing code:

- Prefer one complete runnable Python cell.
- Include all required imports.
- Preserve existing verified source.
- Include the Lean source in a raw triple-quoted string.
- Include the compiler invocation.
- Print both stdout and stderr.
- Print the exit status.
- Explain whether compilation has actually been performed.

Do not give me disconnected Lean fragments that I must manually assemble.

Do not provide speculative API calls without identifying them as unverified.

When a correction is necessary, explain briefly:

1. What caused the error.
2. What mathematical or type-theoretic issue was involved.
3. What changed.
4. Whether the complete file compiled.

If the assistant cannot execute Lean in the actual Colab runtime, it must say so explicitly.

The user must execute the provided Python cell and return the compiler output.

Do not pretend that access to the GitHub notebook means access to the active Google Colab runtime.

Minimize unnecessary back-and-forth, but do not sacrifice correctness to achieve a nominal one-shot answer.

---

# 10. Recent PageRank project context

We have developed a finite PageRank formalization with both damped and undamped dynamics.

Treat this work as an established mathematical and Lean codebase.

The existing `.lean` source remains the authority for the exact definitions and theorem names.

## 10.1 Damped PageRank

The damped update is:

\[
F(r)=\alpha Mr+(1-\alpha)u
\]

with a column-stochastic transition matrix:

\[
M_{ij}\geq 0,
\qquad
\sum_i M_{ij}=1.
\]

Using the L1 norm, we established non-expansiveness:

\[
\|Mx-My\|_1
\leq
\|x-y\|_1.
\]

Damping yields:

\[
\|F(x)-F(y)\|_1
\leq
\alpha\|x-y\|_1.
\]

For:

\[
0\leq\alpha<1,
\]

the Banach fixed-point theorem gives:

- Existence of a fixed point.
- Uniqueness of the fixed point.
- Convergence of iteration from every initial vector in the relevant complete space.

The development also connects the fixed-point equation with the corresponding linear system.

## 10.2 Three-page concrete example

The project contains a concrete three-page transition matrix and an exact rational stationary PageRank solution.

The previous damped example used:

\[
\alpha=\frac{17}{20}.
\]

The exact stationary vector has coordinates:

\[
\left(
\frac{686}{1769},
\frac{380}{1769},
\frac{703}{1769}
\right).
\]

The project also formalizes the associated Google matrix, its stochastic property, and the eigenvector equation for eigenvalue one.

Previously verified declarations should be preserved.

## 10.3 Undamped PageRank: Stage 10

Stage 10 establishes convergence for a different reason.

The undamped operator is not necessarily a strict contraction in a single iteration.

However, for the particular three-page transition matrix, we established the following result.

For any two vectors with equal total mass:

\[
\sum_{i=0}^{2}x_i
=
\sum_{i=0}^{2}y_i,
\]

three successive iterations satisfy:

\[
\boxed{
\|T^3x-T^3y\|_1
\leq
\frac12\|x-y\|_1.
}
\]

This is a three-step contraction on the equal-mass subspace.

The stationary vector is:

\[
r^*=
\left(
\frac25,\frac15,\frac25
\right).
\]

Its total mass is one.

Since the undamped iteration preserves total mass, every initial vector with total mass one remains in the same equal-mass affine subspace.

Define the error:

\[
e_n=\|T^n r_0-r^*\|_1.
\]

The formalized development establishes:

\[
e_{n+3}\leq\frac12 e_n.
\]

Consequently:

\[
e_{3n}\leq
\left(\frac12\right)^n e_0.
\]

The one-step non-expansiveness result also establishes that the error is nonincreasing between multiples of three.

Together these facts yield:

\[
\boxed{
\lim_{n\to\infty}T^n r_0=r^*
}
\]

for every real-valued initial vector satisfying:

\[
\sum_{i=0}^{2}r_{0,i}=1.
\]

Coordinatewise nonnegativity is not required for this particular convergence theorem.

The final Stage 10 implementation was executed in the user's Colab environment with:

- Lean 4.36.0.
- Complete `PageRank.lean` compilation.
- Exit status `0`.
- Successful declaration checks.
- No `sorryAx` in the two inspected final convergence theorems.

The axiom output was:

```text
toyUndamped_iterates_converge
  depends on axioms:
  [propext, Classical.choice, Quot.sound]

toyUndamped_uniform_iterates_converge
  depends on axioms:
  [propext, Classical.choice, Quot.sound]
```

These are acceptable foundational dependencies.

There were also some non-fatal tactic linter warnings. They do not invalidate the verified result.

This is a known-good checkpoint. Preserve it when extending the project.

---

# 11. Additional lessons from the Stage 10 debugging process

The Stage 10 experience identified several important improvements to the development protocol.

## Lesson 1: Large mathematically correct proofs can still fail for small elaboration reasons

A proof may have a correct mathematical idea but fail because of:

- A malformed expression.
- An unexpected index representation.
- An incorrect theorem name.
- A tactic being invoked after its goal was already closed.
- An unsuitable rewrite.
- A noncomputable definition.

Therefore, the proof should be broken into separately checked identities and inequalities.

## Lesson 2: Use explicit coordinate representations when they improve readability

For `Fin 3`, numeral notation such as:

```lean
x 0
x 1
x 2
```

may be easier to reason about than repeated expressions involving:

```lean
Fin.succ 0
Fin.succ (Fin.succ 0)
```

Both may be valid, but avoid switching between representations unnecessarily.

The actual elaborated expressions should be checked when a mismatch occurs.

## Lesson 3: Use algebraic tactics for algebraic goals

For polynomial identities:

```lean
ring
```

For linear equalities involving hypotheses:

```lean
linear_combination h
```

For linear inequalities:

```lean
linarith
```

For suitable nonlinear inequalities:

```lean
nlinarith
```

For absolute-value inequalities, consider existing Mathlib lemmas such as:

```lean
abs_add_le
```

Do not force a proof through a tactic whose mathematical scope does not match the goal.

## Lesson 4: Simplification can close goals unexpectedly

A sequence such as:

```lean
rw [some_lemma]
simp
ring
```

is not necessarily safe.

Check the remaining goals after simplification.

Use `<;>` only when there may be multiple resulting goals and the subsequent tactic should be applied to each remaining goal.

Do not leave unreachable tactics in the final proof.

## Lesson 5: Control rewrite scope

When rewriting an equality inside a nested expression, consider:

```lean
congrArg
```

For example, if:

\[
a=b,
\]

then:

\[
f(a)=f(b)
\]

can be established through congruence without using an unrestricted rewrite throughout the goal.

This avoids accidental rewriting of nested expressions.

## Lesson 6: Compiler output must be interpreted structurally

A long output containing successful `#check` declarations does not mean the file compiled.

Always inspect:

- The earliest error.
- Cascading errors.
- The final exit status.

A failed compilation may also produce misleading axiom output from declarations containing unresolved placeholders.

Perform the definitive axiom audit only after successful full-file compilation.

## Lesson 7: A mathematically correct correction should not be described as compiler-verified until it has actually been executed

This distinction is mandatory.

The assistant may propose a proof based on mathematical reasoning and verified API information, but must label it as pending verification until the actual compiler confirms it.

---

# 12. Preferred workflow for future conversations

For each new stage or substantial proof:

**Phase A — Inspect**

- Read the current source.
- Read the relevant notebook cell.
- Check stage markers.
- Check Lean and Mathlib versions.
- Identify existing verified declarations.

**Phase B — Mathematical development**

- State the theorem precisely.
- Establish the independent mathematical argument.
- Identify the supporting lemmas.
- Identify potentially relevant Mathlib APIs.
- Verify uncertain APIs.

**Phase C — Formalization**

- Develop small lemmas first.
- Compile them.
- Build the main theorem from verified results.
- Avoid unnecessary rewriting of working code.

**Phase D — Integration**

- Replace the appropriate notebook stage.
- Preserve all earlier stages.
- Make the update idempotent.
- Execute the complete source file.

**Phase E — Verification**

- Require exit status zero.
- Inspect important theorem declarations.
- Run `#print axioms`.
- Check for `sorryAx`.
- Record any remaining linter warnings.

**Phase F — Documentation**

Update the relevant documentation when a significant stage is completed.

Document:

- Mathematical objective.
- Main assumptions.
- Important intermediate lemmas.
- Proof strategy.
- Final theorem.
- Lean and Mathlib versions.
- Compilation status.
- Axiom dependencies.
- Important debugging lessons.

Do not describe proposed but uncompiled work as completed.

---

# Overarching objective

Develop mathematically sound, fully machine-checked Lean proofs using the actual Mathlib environment.

The priority order is:

1. Mathematical correctness.
2. Correct formalization.
3. Compatibility with the installed Lean/Mathlib version.
4. Complete compiler verification.
5. Proof integrity and axiom auditing.
6. Maintainability and documentation.
7. Minimizing debugging cycles.

A one-shot solution is desirable, but never at the expense of mathematical rigor or verification.

**The final objective is a coherent, reproducible Lean development that can be reopened in a future Colab session and verified without relying on undocumented assumptions or previous conversational context.**