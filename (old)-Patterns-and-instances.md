A ***pattern*** describes a repetition of traits shared by a set of different individuals.

These individuals are named ***instances***.

*See [concept's origins](#concepts-origins) in architecture, and computer science.*

## What does a pattern ?
A pattern is first *descriptive* [\[1\]][1].

> [Descriptive form] preserves the  instructional  nature of patterns, as a cache of known solutions to recurring design problems. [\[1\]][1]
>
> Design patterns provide a common design lexicon, and communicate both the structure of a design and the reasoning  behind it. [\[1\]][1]

The `motif.js` framework has the main purpose to add a second _active-specification_ dimension to patterns implementations across your or your group's projects; in order to re-use, test and document these in an automatic way.

*`motif.js` make the patterns speak !*

### Specifications in action !

Currently there is three fields of application for specifications, and in general for patterns :

1. [File system (Managing patterns with files and folders)](#managing-patterns-with-files-and-folders),
2. Testing,
3. Documentation.

We could consider new ones, like : deployment, live status report, database reports ...

### Managing patterns with files and folders

**File system** is the keystone of `motif.js` implementation. *Why ? Because we're still stuck in an tree-representation of ideas (see file explorer) in place of nodal/neuronal-representation.*

Its commonly admitted than a folder hierarchy can be referred as a *Composite* pattern, where a file is the *Leaf* and a folder the *Composite*.

This predicate drives a lot of implicit basic bricks' design choices (example : start the name of a pattern instance with an underscore, like `_motifs/` (for a directory) or `_**.config.js` (for a file).

#### Scope

The `scope` is the root folder of pattern applications.

It is in fact made of :
* The path of the folder considered as the project commands' root scope,

   * Defined in `/_motifs/command/_command.motif.config.js`,
   * Bound on the `commandMotifConfig.root` property,
* The target `_motifs`' parent folder, or in other words, its location in the project.

Lets look at the edifying default example :

```js
/** /_motifs/command/_command.motif.config.js */

module.exports = {
  /** Default value : your active folder.
   * 
   * @todo Optimize `root` value
   */
  root: __dirname + '/../..'
}

/** **.js */

/**
 * `motifMotif` is the key `motif.js` pattern,
 *  required from (and which the scope is)
 *  the root of your active directory.
 */
motifMotif.scope // Returns `/`
```

#### Files occurrences

From a purely *file-system aspect*, an instance occurs following this regular expression : `/(?:.*)\/_motifs\/(.*)\/(?:.*)motif.js/`.

*This point is more related to [instances](#instances-of-pattern).*

### Motivations
The main motivations of a pattern as defined by [the `motif` pattern](the-motif-pattern) :

* **Interoperability :** Defines a standard format of files and folders,
* **Specifications :** Description, testing,
* **Externalization :** Generates documentation, logs build & tests outputs,
* **Automation :** Commands for creation, diagnostic, processing,
* **Scope coverage :** Sub-folders, independent scope for commands.

### How to use patterns ?

For pattern usage, please see the tutorial : [Getting started with patterns](./getting-started-with-patterns).

## Understanding the `motif` pattern

*I chose the "motif" word only to make this expression understandable.*

The `motif.js` framework's top-level pattern is simply `motif`, **an instance of the pattern it specifies**.

## Instances of pattern
A pattern somehow lives in the recurring traits that can be found in its occurrences : **instances**.

### Practically
About the `motif` pattern and its instances, recurring traits can be found in the `motif.create` factory

```js
motif.create(path, id, options = {})
```

* Its scope (the directory given by the `path` parameter)
* Its [scope-unique] identifier
* Its various `{ ...options }` which act as its specifications

Example of instantiation without option :

```js
motif.create('/server/templates', 'template.fragment')
```

[1]: https://www.researchgate.net/publication/3981737_Generative_design_patterns "Generative design patterns publication"