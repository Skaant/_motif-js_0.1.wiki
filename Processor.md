*Generated Thu Jun 11 2020 06:46:22 GMT+0200*

* `id` : `processor`


Processors are **engines that process instances** in all sort of manners.

These are mainly use inside `_motifs/<motif_id>/_processors` folders.



It can be whatever from a simple javascript function (example : `motif._processors.list`), to CLI (ex: `explorer._processors.cli`) or even maybe a VRI ...

> Are processors necessarily pattern-specific ?
> How could we associate them to multiple patterns ?

Processor should optimally be a **pure function** (for testing, modularity, state control ...).

