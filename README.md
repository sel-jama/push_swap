# Push Swap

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
