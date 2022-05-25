# Proof methods (work in progress)

The cookbook's section on [Proof Methods](https://isabelle.systems/cookbook/src/proofs/methods/) is recommended reading.
For more information see the `isar-ref.pdf` _ch. 9 Generic tools and packages_, especially _chs. 9.2.1-9.2.2, 9.3.1, 9.4.3-9.4.4_.
Refer to _chs. 12.1-12.2_ for more tools (see also _chs. 12.4-12.8_ for some more uncommon tactics).
See _chs. 9.3.2, 9.4.2_ for theorem attributes that allow the automatic tools to use them effectively.

**_TODO_** induct/induction

- induction by function rules, as opposed to "normal" induction
  following the rules of the function `Suc`/`S`.
  See `prog-prove.pdf`, 4.4.3 Computation Induction
- other induction rules like `nat_induct_non_zero` and `nat_induct_at_least`

**_TODO_** \[intro]/introduction rules

**_TODO_** sorry

listed from ~weak to strong

**_TODO_** the `..` ("default") and `.` ("immediate") tactics. something like:

- `.` proves an already known result
  (including rewriting constant abbreviations)
- `..` proves a goal through a single application of one of
  the natural deduction axioms

**_TODO_** unfold (acts on all subgoals)

_simp_.
Simplifies terms as much as possible using a set of predefined
simplification rules. Will apply simplifications to both sides of equations
until equality is reached, or no more rules are applicable.
Lemmas/Theorems can be added to the list of simplifications by

```isabelle
lemma <name> [simp]: "<lemma>"

```

however care needs to be taken as `simp` will blindly apply matching rules,
which can easily result in infinite loops.
A far more robust option is to add or suppress rules for proofs as needed:

```isabelle
apply(simp add: <additional rule names>
           del: <rules to suppress>)

```

Alternatively, `simp` can be instructed to only use a given set of rules
with `simp only: <rules>`.

Sources: `prog-prove.pdf`, `tutorial.pdf` chapter 3.1.4

**_TODO_** auto (acts on all subgoals)
