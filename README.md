# lean_primer
Lean proof visualizor

Claude: "A compiled Lean project is a graph in which every declaration has a name, a type (the statement) and a proof term that references other declarations."

## Glossary
| Lean | Prog | Dependency graph | Proof-state graph |
| --- | --- | --- | --- |
| statement | type | node's label | root goal |
| proof | value (term) of that type | node's body | closed tree: root to no open leaves |
| theorem | named constant | node | n/a |
| hypothesis | parameter / local in scope | n/a (local) | context part of a state |
| goal | typed hole | n/a | open leaf |
| kernel | type checker (core language only) | checks each node | checks the final term, not the path |
| tactic | metaprogram that emits a term | n/a | edge |
