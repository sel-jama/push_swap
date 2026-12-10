# Push Swap

> C · Stack operations · Sorting

A 42 sorting project that takes a list of integers and emits operations that sort them using two stacks.

![One stack operation. A push moves the top value from one stack onto the other.](docs/project-diagram.svg)

## How the sorter chooses moves

1. Validate the input and give each integer a rank.
2. Calculate a target position and rotation cost for moving values between the stacks.
3. Choose a low-cost move and combine rotations when both stacks move in the same direction.

See [`get_rank.c`](get_rank.c), [`set_position.c`](set_position.c), and [`sort_stack.c`](sort_stack.c) for the strategy.

## Build prerequisite

The sorter and bonus checker expect a compatible `libft/` directory, which is absent from this checkout. Supply the project’s compatible copy with its linked-list definitions before building.

~~~bash
make
./push_swap 3 2 5 1 4

make bonus
./push_swap 3 2 5 1 4 | ./checker 3 2 5 1 4
~~~

The bonus checker reads the emitted operations and verifies the resulting order.
