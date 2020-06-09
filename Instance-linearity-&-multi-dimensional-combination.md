Instances should be the most linear possible : avoid nesting instances by recognizing the prime nature of each and putting it in the highest folder possible.

Nesting is for specialization, but patterns and its instances should aim for the highest degree of abstraction, the most universal scope.

```bash
_motifs
\ processor
  \ _enums
    \ id
\ command
  \ _enums
    \ id
\ explorer
```

In fact, folders hierarchy cannot host correctly the combining nature of patterns due to pattern multi-dimensional features (combos); which give to it its exponential factor.

Consider the previous example, and know that there is actually :

1. An `explorer.cli.processor.js` (should it be `explorer.cli` and `cli.processor` ?)
1. A `motif.explorers.id.enum.js`

For the first example : the `processor` consumes `explorer.cli` (cli interfaces) instances (which themselves notably consume some `motif` properties, notably `_commands`).

It's a two-dimension association that can be express generically by :

`(processor > cli) x (explorer > cli)`, where the first dimension is *specialization* (up/down) and the second one is *combination* (crossing).

The second example make us think that we can manipulate n-dimensional combination, such as :

`((explorer > motif) > id) x enum ... x processor x file ...`

**The number of dimensions can seem vertiginous, but a good pattern framework design should quickly circle on itself !**

That's what the folder tree structure cannot represent.

*See more about the required patterns circle for `motif.js` to run in [Core patterns](#core-patterns).*