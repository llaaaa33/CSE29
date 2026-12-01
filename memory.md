# Where does my stuff live? 🧠

[← back home](index.md)

When a C program runs, its memory is split into regions. The two I used the most in CSE 29 are the **stack** and the **heap**.

![Diagram of the stack and the heap, with a pointer on the stack pointing to an int on the heap](images/stack-heap.svg)

```c
int x = 29;
int *p = malloc(sizeof(int));
*p = x;
free(p);
```

- `x` and `p` are local variables, so they live on the **stack**.
- `malloc` gives back an address on the **heap**, and `p` stores that address.
- `*p = x;` copies `29` into the heap memory that `p` points to.
- `free(p);` gives the heap memory back. After that, using `*p` is a bug!

| | Stack | Heap |
| :-- | :-- | :-- |
| Who manages it? | The compiler, automatically | *Me*, with `malloc` and `free` |
| How long does it last? | Until the function returns | Until I call `free` |
| Grows toward... | lower addresses | higher addresses |

---

[← back home](index.md) · Next: [Do NOT press the red button →](segfault.md)
