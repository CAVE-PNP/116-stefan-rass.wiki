# Isabelle

- [Getting Started](#getting-started)
  - [Theories and Imports](#theories-and-imports)
- [General](#general)
- [Technical Overview](#technical-overview)
  - [Structure](#structure)
  - [Versions](#versions)

## Getting Started

The best option to start working with Isabelle seems to be reading
[`prog-prove.pdf`](https://isabelle.in.tum.de/dist/doc/prog-prove.pdf))
and trying to solve as many of the exercises as possible.

Even though working with Isar (the proof abstraction language of Isabelle) feels mostly declarative,
most mathematical definitions resemble a _functional_ style.
Therefore for those not already familiar with functional programming,
a short introduction of its main concepts (like currying) and way of thinking may be beneficial.

### Theories and Imports

Isabelle proof source files are called _Theories_.
Theories can be grouped into _Sessions_.

A sort of minimal working example of a theory file is the following. Note that the file name needs to match the theory name or Isabelle will not run any code, so this example file must be named `Example.thy`.

```isabelle
theory Example
  imports Main
begin

end
```

Note that files missing an `end` will execute without warnings but cannot be imported, as Isabelle will complain about a `Malformed theory`.

Importing `Main` (a part of `HOL`) gives access to many classical mathematical definitions and results, including a.o. the natural numbers, sets, and lists.
`Complex_Main` is an extension including the real numbers and beyond.
In the absence of reasons against it, importing one of these is highly recommended as a baseline (see `prog-prove.pdf`).

For more information and advanced concepts see [Sessions](#sessions).

## General

> Remember that `f t u` means `(f t) u` and not `f (t u)`!
>
> equality has a high priority \[...] `¬ ¬ P = P` means `¬ ¬ (P = P)` and
> not `(¬ ¬ P) = P`. When using `=` to mean logical equivalence,
> enclose both operands in parentheses, as in `(A ^ B) = (B ^ A)`

## Technical Overview

### Structure

Terms like "Isabelle/\<name>" denote "\<name> in the context of Isabelle".
For instance, Isabelle/jEdit is the bundled IDE,
Isabelle/HOL is the specification for constructing higher-order logic
and Isabelle/ML is the use of (a dialect of standard) ML in the Isabelle environment.

Notable components:

- Isabelle/Pure: logical framework, the "kernel" of Isabelle
  - the "assembly" of Isabelle; basically only supports natural deduction,
    everything else (including advanced tactics) is just a layer of abstraction
    constructing terms for Isabelle/Pure
  - written in [Standard ML](https://standardml.org)
    (SML '97, Isabelle uses the [PolyML](https://www.polyml.org/) implementation)
- [Isabelle/HOL](https://isabelle.in.tum.de/doc/logics.pdf):
  formalization of classical higher order logic; used as default session
- [Isabelle/Isar](https://isabelle.in.tum.de/library/Doc/Implementation/implementation.pdf)
  abstracts proof commands in an effort to create more readable proofs
  - proof commands are reminiscent of natural language proofs,
    e.g. `from <premises> have <proposition> by <method>`
- Isabelle/PIDE is a protocol for communication between a language kernel and an IDE
  - this is used with Isabelle/jEdit and, through an abstraction layer, with Isabelle/VSCode

### Versions

The simplest option for using Isabelle is to download a [release version](https://isabelle.in.tum.de/installation.html)
(see also [past releases](https://isabelle.in.tum.de/download_past.html)).
Developers and early adopters can opt for
[nightly builds](https://isabelle.sketis.net/devel/release_snapshot/),
or download and build the sources
(see the official [Mercurial repo](https://isabelle.sketis.net/repos/isabelle)
or [this more modern view](https://isabelle-dev.sketis.net/source/isabelle/)).

Release versions do not receive patches, but are community tested with
release candidates before going live (this then is the last chance to request
features for a release). Release versions are scheduled to release every
8-10 months.

See also [Isabelle NEWS and trends in 2020](https://files.sketis.net/Isabelle_Workshop_2020/Isabelle_2020_slides_7.pdf#page=3)
(explained in [`talk:isa-news` at ~1min](https://youtu.be/MpJZI1M_uVs?t=67)),
[this comment on the Isabelle2021-1 release](https://isabelle-dev.sketis.net/phame/post/view/49/plan_for_isabelle2021-1_release/),
and the section on [Isabelle resources](../sources#isabelle-hol).
