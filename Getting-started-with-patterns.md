Follow the steps below :

1. [Instantiate a pattern](#instantiate-a-pattern)
1. [Retrieve patterns](#retrieve-patterns)
1. [Test patterns](#test-patterns)
1. [Document patterns](#document-patterns)

## Instantiate a pattern

Creates a custom `motif` pattern's folder and file using [`p-new`](./pattern-create).

```bash
node index p-new <path> <id>

# Example
node index p-new . motif
```

## Retrieve patterns

* [`api/get-motif <motif_id>`](./api/get-motif)
* [`api/get-motifs`](./api/get-motifs)

## Test patterns
Uses *retrieve patterns*.

* [`api/test-motif <motif_id>`](./api/test-motif)
* [`api/test-motifs`](./api/test-motifs)

## Document patterns
Uses *retrieve patterns*.

* [`api/doc-motif <motif_id>`](./api/doc-motif)
* [`api/doc-motifs`](api/doc-motifs)