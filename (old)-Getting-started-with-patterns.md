Follow the steps below :

1. [Instantiate a pattern](#instantiate-a-pattern)
1. [Retrieve patterns](#retrieve-patterns)
1. [Test patterns](#test-patterns)
1. [Document patterns](#document-patterns)

## Instantiate a pattern

Creates a custom `motif` pattern's folder and file using [`motif new`](./motif-new).

```bash
npm start motif new <path> <id>

# Examples
npm start motif new . enum
npm start motif new ./client component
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