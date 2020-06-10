![motif.js' framework logo : a square and a circle imbricated, to figure two pattern working together to form a new one](https://raw.githubusercontent.com/wiki/Skaant/motif-js/motif-js-logo.svg)

# motif.js

Generative pattern-oriented framework

*It's alright ! `motif` is the only french word used in this project*.

## What do patterns ?
Patterns serve a whole lot of different, and infinitely adaptable, purposes.

The `motif.js` framework is an implementation of the generative patterns concept, and so on ...

1. **Its main purpose is to create and maintain operational code.**

   The [explorers](explorer) serve as interface between users/developers and managed code.

   Through the basic `explorer.cli.processor` and pattern instance's files :

   * Instantiate patterns using `_constructors` *(see, [Why not simply use `class`](Why-not-simply-use-`class`))*
   * Check instances conformity to pattern's `_specs`, to reduce breaking changes pop

1. **A more conceptual framework's purpose is to make code alive.**

   Code can be *felt and formed* through [commands](command) exposed by explorers and which implement :

   * The action of *retrieving* (list, get ...),
   * The action of *displaying* (CLI, documentation, graphics ...),
   * The action of *updating content* (1..*),
   * The action of *updating location* (1..*).

1. **Concretely, patterns does :**

   * **Manage [themselves and their] instances** (create new, update, list, delete ...),
   * **Test instances** against specifications (the `.spec.js` file, used mainly for unit testing).
   * **Document instances**,
   * **Combine themselves by consuming each others' services**.

1. **They identify concepts to define a glossary and to focus attention on unique processors.**

   *It could introduce the concept of code jewel.*

   Which accelerates code generation, is less prone to errors (by reducing repetition), and handle changes in a way more agile manner.

1. **They also aim to black-box the logic (association others patterns' services) to answer specific and clear requirements.**

### Commands

Another frank answer to this very question is : look at the `_commands` exposed by a `motif` instance to know what this pattern does.

## How to use patterns ?
*See [How to use patterns ?](how-to-use-patterns) for the full tutorial.*

As previously said, `motif.js` pattern are not only descriptive. Let's see how.

There is multiple interactive composable parts shared between packages, and so on, bundled with `motif motif`.

### The `hi explorer`
*(To be renamed in `cli` explorer.)*

1. Say `hi` to the `motif` pattern :

   ```bash
   npm start motif hi
   ```
### The `constructor` series
### The `processor` series

   * Programs' logic
   * Test
   * Document
   * Reports

## Topics

1. [**Patterns**](pattern)

   * [Getting started with patterns](./getting-started-with-patterns), **getting started at all !**
1. Pattern [**instances**](instance)
1. Pattern **processor(s)**
1. Pattern **occurrences**

   * Specifications for file name & folder path `_motifs/<motif_id>/<motif_id>.motif.js`
   * Specifications for the `*.motif.js` file content format
1. Pattern documentation routine

   * The **project's table of patterns**
   * *Calling pattern instances'* documentation routine
1. Pattern test routine

   * *Calling pattern instances'* test routine
1. [**Implicit patterns** : definition and list](./implicit-patterns)
1. [**Context patterns** and **bundles** : definitions and lists](./context-patterns-and-bundles)