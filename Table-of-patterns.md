*Generated Thu Jun 11 2020 06:46:22 GMT+0200*

* Number of patterns identified : 12

## Patterns by id alphabetical order

* [assertion](#assertion)
* [command](#command)
* [config](#config)
* [constructor](#constructor)
* [enum](#enum)
* [explorer](#explorer)
* [file](#file)
* [folder](#folder)
* [instance](#instance)
* [motif](#motif)
* [processor](#processor)
* [spec](#spec)


## `assertion`

*No description for this pattern yet.*





## `command`


> Code can be *felt* through [commands](command) exposed by the explorer.

A *command* expose selected processors' and specific features which can be browsed through [explorers](explorer).

Commands implements iterative logic and combine various patterns' processors.

Both commands and processors can interact with the file system.





## `config`

*No description for this pattern yet.*





## `constructor`

*No description for this pattern yet.*





## `enum`

*No description for this pattern yet.*





## `explorer`


Explorers are interfaces between the `motif.js` framework and users/consumers.

The first historical explorer, used for DEV, is the `cli.explorer`.

Other explorers to be implemented are :
* `web.explorer`
* `api.explorer`
* `game.explorer`






## `file`

*No description for this pattern yet.*





## `folder`

*No description for this pattern yet.*





## `instance`

*No description for this pattern yet.*





## `motif`


A *pattern* describes a **repetition of traits** shared by a set of individuals : its **instances**.

Patterns is made of three parts :

* Pattern definition (description, configuration ...)
* Pattern instances
* Pattern instances processors (with the shape `processor(instance, ...params)`)



### Explorers

* `hi`



## `processor`


Processors are **engines that process instances** in all sort of manners.

These are mainly use inside `_motifs/<motif_id>/_processors` folders.






## `spec`


*Specifications* make a list of assertions concerning :

* Pattern definition,
* Pattern instances,
* Pattern processors.




