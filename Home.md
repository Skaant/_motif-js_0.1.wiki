![motif.js' framework logo : a square and a circle imbricated, to figure two pattern working together to form a new one](https://raw.githubusercontent.com/wiki/Skaant/motif-js/motif-js-logo.svg)

# motif.js

Generative pattern-oriented framework

*It's alright ! `motif` is the only french word used in this project*.

## What does patterns ?
Patterns serve a whole lot of, and infinitely adaptable, different purposes.

The `motif.js` framework is an implementation of the generative patterns concept, and so on **its main purpose is to create operational code**. But it does also package a variety of built-in features in the place of **commands**.

Commands can be browsed through the explorer.

While every pattern can implements its custom explorer, **`motif` exposes a generalist engine on which run its own explorer, as the `motif.js` application's entrypoint**.

*Please see the `motif.explorer` documentation for the list of commands.*

`/** List of motif.motif._commands */`

## How to use patterns ?
*See [How to use patterns ?](how-to-use-patterns) for the full tutorial.*

As previously said, `motif.js` pattern are not only descriptive. Let's see how.

There is multiple interactive composable parts shared between packages, and so on, bundled with `motif motif`.

1. **The `explorer` series**

   Say `hi` to the program.

   ```bash
   npm start motif hi
   ```
2. **The `constructor` series**
3. **The `processor` series**

   * Programs' logic
   * Test
   * Document
   * Reports

## Topics

1. [**Patterns** and **instances** of pattern](./patterns-and-instances)

   * [Getting started with patterns](./getting-started-with-patterns), **getting started at all !**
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