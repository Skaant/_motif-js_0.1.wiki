All `motif` instances are built (not inherited but prototype-copied) on one or on the combination of "higher-order" patterns, even if they usually use only one, and that is is the `motif` pattern.

## Philosophy

> Everything is object

This assertion is well implemented by most OOP, where all classes are specialization of the top-level `Object` object.

> Everything is patterns

Even patterns are pattern !

There is necessarily a moment **when the snake bite its tail** ...

A moment where what is defined is also what is defining : this is the `motif` pattern.

## Implementation

### Patterns' `motif` combination

All pattern's properties should be copied to consuming/combining patterns, which can easily **extend or override** these with their own properties definition.

In other words : **all `motif` pattern properties can be found in every `motif` instance**, if not overridden by a lower-level pattern.

It would be more secure for the `motif` pattern not to hold too much features.

### `motif` instance specification

The same way, **all patterns' instances are `motif` instances** and so on, **they must meet the `motif.instance.spec`.**