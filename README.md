# Push Swap

[Sorting strategy](#sorting-strategy) · [Operation vocabulary](#operation-vocabulary) · [Source organization and portability](#source-organization-and-portability)

An integer list goes in. A sequence of stack instructions comes out. The checker replays the instructions to verify the result.

### Read an instruction by hand

For the input `2 1 3`, one valid sequence is `sa`. Stack tops are on the left.

| | Stack A | Stack B |
| --- | --- | --- |
| Before | `2 1 3` | empty |
| After `sa` | `1 2 3` | empty |

For larger inputs, the implementation assigns ranks, finds target positions, and compares the rotation costs of moving candidates. Rotations in the same direction can be combined. [Ranks](get_rank.c) · [Target positions](set_position.c) · [Move selection](sort_stack.c)

### Count and check the moves

Supply the compatible `libft/` expected by the [Makefile](Makefile), including the project’s linked-list definitions. That dependency is absent from this checkout.

~~~sh
make
make bonus
./push_swap 3 2 5 1 4 | wc -l
./push_swap 3 2 5 1 4 | ./checker 3 2 5 1 4
~~~

## Sorting strategy

The input parser validates numeric arguments, integer range, and duplicates before constructing linked-list stacks. Each node gains a rank so later decisions depend on relative order rather than the magnitude of the original integer.

The initial partition moves lower-ranked nodes to B and reduces A to three elements. A specialized small sort arranges those three. For each remaining B node, the algorithm chooses an insertion target in A and expresses the rotation needed on both stacks as signed costs. Positive costs rotate forward, negative costs reverse.

Candidate selection minimizes `abs(cost_a) + abs(cost_b)`. When both signs agree, move execution combines rotations with `rr` or `rrr` before pushing the selected node back. The selection metric is a heuristic and does not claim a globally minimal instruction sequence. [Partition and small sort](mini_quick_sort.c) · [Costs](set_cost.c) · [Execution](sort_stack.c)

## Operation vocabulary

| Family | Instructions |
| --- | --- |
| Swap top values | `sa`, `sb`, `ss` |
| Transfer top value | `pa`, `pb` |
| Rotate head to tail | `ra`, `rb`, `rr` |
| Rotate tail to head | `rra`, `rrb`, `rrr` |

The sorter writes one operation per line. The bonus checker reads operations, applies them to the initial input, and evaluates the final stack state. Count and correctness are separate measurements.

## Source organization and portability

[check_args.c](check_args.c) and [parse_stack.c](parse_stack.c) prepare stacks. [get_rank.c](get_rank.c) annotates relative order, [set_position.c](set_position.c) tracks insertion positions, and each instruction family has its own C file.

The missing Libft must include this project’s node fields such as rank, position, target position, and rotation costs. A generic linked-list library may have an incompatible structure. Use a C compiler and Make after restoring the matching dependency. The build outputs `push_swap` and, through `make bonus`, `checker`.
