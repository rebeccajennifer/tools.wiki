# DOT Diagrams

This page describes a simple example and instructions on how to run
`dot`.

*From Wikipedia: `DOT` is a graph description language, developed as a
part of the Graphviz project.*

`dot` is the program used to process `.dot` files written in `DOT` :)

---

## Resource

A comprehensive resource on `DOT` can be found
[here](https://graphviz.org/doc/info/lang.html).

Download [here](https://graphviz.org/download/).

---

## Command

This command processes the `.dot` file into a `.svg`.

```bash
dot -Tsvg [file-name.dot](http://file-name.dot/) > file-name.svg
```

---

## Sample Files

```cpp
//______________________________________________________________________
// File name: [top-level.dot](http://top-level.dot/)
//______________________________________________________________________
digraph TopLevel
{
  // Create nodes
  system_a
  [ shape = rectangle
  , label = "System A"
  , URL   = "system-a.svg" // Links this node to another page
  ]

  system_b
  [ shape = rectangle
  , label = "System B"
  ]

  // Connect nodes
  system_a -> system_b
}
```
```
//______________________________________________________________________
// File name: [system-a.dot](http://system-a.dot/)
//______________________________________________________________________
digraph SystemA
{
  // Create nodes
  top_level
  [ shape = rectangle
  , label = "Top Level"
  , URL   = "top-level.svg"
  ]

  system_a_0
  [ shape = rectangle
  , label = "Sub System A.0"
  ]

  system_a_1
  [ shape = rectangle
  , label = "Sub System A.1"
  ]

  // Connect nodes
  system_a_0 -> system_a_1
}
```

I wrote this note somewhere but I don't know what it means:

```
a -> b [headlabel="*", taillabel="1"]
```