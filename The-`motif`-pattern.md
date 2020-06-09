All `motif` instances are built (not inherited but prototype-copied) on one or on the combination of "higher-order" patterns, even if they usually use only one, and that is is the `motif` pattern.

## Philosophy

> Everything is object

This assertion is well implemented by most OOP, where all classes are specialization of the top-level `Object` object.

> Everything is patterns

There is necessarily a moment where **the snake bite its tail** ...

A moment where what is defined is also what is defining : this is the `motif` pattern.

## Implementation

All pattern's properties should be copied to consuming/combining patterns, which can easily **extend or override** these with their own properties definition.

All `motif` pattern properties can be found in every `motif` instance, as the original pattern stated it or as lower-level patterns redefined it.

So it would be more secure if the `motif` pattern doesn't hold too much features.