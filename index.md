# Hi, I'm llaaaa33 👋

```
$ ssh llaaaa33.github.io
Password: ********

Welcome to llaaaa33's corner of the internet.
Last login: Tue Dec  1 2026 from the CSE basement labs
```

This little site is my **Lab 10** project for *CSE 29: Systems Programming* at <u>UC San Diego</u>, Fall 2026.
It is written entirely in ***Markdown*** and published with [GitHub Pages](https://pages.github.com/).

---

## What's on this site

1. [My CSE 29 journal](journal.md) &mdash; ten weeks of C, week by week
2. [Where does my stuff live?](memory.md) &mdash; the stack, the heap, and one pointer between them
3. [Do NOT press the red button](segfault.md) &mdash; seriously, don't

Each page links to the next one, and the last one links back here, so you can go around in a loop. 🔁

## A picture of memory

![Diagram of the stack and the heap, with a pointer on the stack pointing to an int on the heap](images/stack-heap.svg)

## Things I can do now

- Write C that talks directly to memory
- Use `malloc` and `free` (and *remember* to `free`)
- ~~Panic~~ Calmly read a compiler error
- Build a tiny web server in C
  - ...and now a website without writing any HTML by hand

> Every segfault is just the computer asking: *"are you **sure** about that pointer?"*

## Hello, world (the C way)

```c
#include <stdio.h>

int main(void) {
    printf("Hello from CSE 29!\n");
    return 0;
}
```

## CSE 29 by the numbers

| Thing | How many |
| :---- | -------: |
| Weeks | 10 |
| Labs | 10 |
| Programming assignments | 5 |
| Segfaults | `SIZE_MAX` (roughly) |

---

Next stop: [my CSE 29 journal →](journal.md)

<sub>Course site: [cse29.site](https://cse29.site) · Source for this page: [github.com/llaaaa33/CSE29](https://github.com/llaaaa33/CSE29)</sub>
