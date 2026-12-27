# Two binary tree traversals in C

A university project at ESI that builds and checks two less common ways to walk through a binary search tree, shown step by step in the terminal.

| Traversal | How it visits the tree |
| --- | --- |
| **Branch by branch** | Follows one branch from its leaf up, then the next, skipping nodes already visited |
| **Leaf by leaf** | Visits all the leaves, ignores them, visits the new leaves, and continues up to the root |

Both work from left to right and from right to left.

## Example

```
        50
      /    \
    25      75
   /  \    /  \
 12   37  62   87
```

* Leaf by leaf, left to right: 12, 37, 62, 87, 25, 75, 50
* Branch by branch, left to right: 12, 25, 50, 37, 62, 75, 87

## What the program does

* Creates 10 trees and compares each traversal with a second, simpler method to check that it is correct.
* Lets you choose a traversal and see its result.
* Animates each traversal on an example tree.

## Run it

The program uses `windows.h`, so it needs Windows and a C compiler such as GCC.

```bash
gcc "main (3).c" -o traversals
./traversals
```

The data structure functions were generated with the Z-to-C converter of Pr D.E. Zegour (ESI).
