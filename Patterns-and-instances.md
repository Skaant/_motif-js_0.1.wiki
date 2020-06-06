A ***pattern*** describes a repetition of traits shared by a set of different individuals.

These individuals are named ***instances***.

*In architecture, ...*

*In computer science, ...*

## What does a pattern ?
A pattern is first *descriptive* [\[1\]][1].

> [Descriptive form] preserves the  instructional  nature of patterns, as a cache of known solutions to recurring design problems. [\[1\]][1]

> Design patterns provide a common design lexicon, and communicate both the structure of a design and the reasoning  behind it. [\[1\]][1]

The `motif.js` framework has the main purpose to add a second _active-specification_ dimension to patterns implementations across your or your group's projects; in order to re-use, test and document these in an automatic way.

*`motif.js` make the patterns speak !*

The main uses of a pattern as defined by [the `motif` pattern](the-motif-pattern) are :

### Interoperability

* Defines a standard format of properties
* Defines a standard format of folders & files

### Specifications

* Description
* Tests

### Externalization 

* Generates documentation (ex: readme, wiki, jam stack ...)
* Logs build & tests outputs

### Automation

* Commands for : creation, diagnostic, processing

### Scope coverage

* Recursive sub-folders tree exploration
* Commands can be run in any folder as an independent scope

## The `motif` pattern

*I chose the "motif" word only to make this expression understandable.*

The `motif.js` framework's top-level pattern is simply `motif`, a simple instance of the pattern it specifies. 

Its only specificity is that its interface serves as an entry-point for the framework scripts. Apart from that, **it's a simple instance of the pattern it specifies**.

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

## How to use patterns ?

Patterns are implemented as a standard javascript `Object` and can be instantiated using
[`motif.create`](motif-create).

For pattern usage, please see the tutorial : [Getting started with patterns](./getting-started-with-patterns).

[1]: https://www.researchgate.net/publication/3981737_Generative_design_patterns "Generative design patterns publication"