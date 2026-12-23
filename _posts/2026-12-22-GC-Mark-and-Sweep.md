---
layout: post
title: "GC: Mark and Sweep"
author: "Ryan Rashidian"
tags: [programming]
---

***

This post is a summary of what I learned while researching and implementing a garbage collector for Gist, my Lisp-like interpreter (coming soon).

# Garbage Collection

Before getting into the technical details and jargon, I had a general idea about what garbage collection meant. Programs request memory from the OS, then memory is later freed up manually in code, or automatically by an interpreter in a process known as **garbage collection**. If a program only ever requests more memory without freeing, it can exhaust the machines resources (and run slower as it adds more memory to its heap). Therefore, programming languages should offer some way to manage the lifetime of memory to avoid keeping allocations around after they are no longer needed. While reading "Crafting Interpreters," the author mentions that garbage collection is often not a feature to wait on. Implementing one requires a firm grasp of how allocations are handled, and where objects are located throughout an interpreter. The more complications and layers of abstraction already in place will only make implementing the garbage collector harder. And once one is already in place, it can be much easier to design around it.

The key concept for garbage collection is **reachability**, which means that a particular block of memory can or will be read in the future. In simple terms: a garbage collector's job is to free any memory that isn't reachable. The difficulty is finding ways to determine whether memory is reachable or not.

One method is to identify the **root** objects within an interpreter, then traverse any references they have to other objects recursively (this is known as a "tracing garbage collector"). This process can be given an inductive definition (26.1):

- All roots are reachable
- Any object referred to from a reachable object is itself reachable

A **root** itself is just an object that exists in a place that *can* be accessed by the VM directly, without going through a reference (any object on the VM stack for example).

There are other methods of determining reachability like "reference counting," where every object is given a count that gets incremented and decremented for its total references. Then an object can be freed when `count == 0`.

Following along with "Crafting Interpreters," the garbage collector for Gist will use a **tracing** implementation that traverses graphs of object references starting at **roots**. Specifically, it will be using a "Mark and Sweep" garbage collector.

# Mark and Sweep

Lisp was the first **managed language** that implemented a garbage collector, and many of the concepts I learned were pioneered by John McCarthy while he worked and researched at MIT. So it seems fitting that my first interpreter and garbage collector are for a Lisp-like.

The first algorithm John McCarthy designed was coined "Mark and Sweep" after the 2 fundamental steps that it takes:

- **Mark** : Trace through and mark each root along with its references
- **Sweep** : Free objects that are not marked

In practice for Gist, this involved adding a member for every object which tracks whether it has been marked for collection:

```C
typedef struct {
    ObjType type;
    bool is_marked; // New member
    struct Obj *next;
} Obj;
```

This is already enough to implement the **Sweep** step of the algorithm. It only needs to iterate through the object list and check this boolean flag. Most of the work the algorithm does is during the **Mark** step.

For marking, the garbage collector first needs to identify the **root** objects within the interpreter. These will be the points from which traversals will start. Places like the VM stack and global binding environments typically cover most of the run-time root objects. Then compile-time root objects may need to be considered as well, depending on how the garbage collector is triggered.

Next, the algorithm has to search through object references recursively starting at the roots. In "Crafting Interpreters," the **Tricolor Abstraction** is utilized for this purpose. It's a DFS traversal strategy that pushes referenced objects onto a stack, then pops them for the next search pass.

The basic principles/rules of the this abstraction are:

- Every object starts as **White**
- When an object is first reached, its colored **Gray**
- Once all its references are **Gray**, an object is colored **Black**

By the end of the marking step, every reachable object will be **Black**, and all unreachable objects will be **White** (No **Gray** colored objects are left after a complete traversal).

The following diagram shows this process in a snapshot:

![Tricolor Abstraction Diagram]({{ "/assets/images/diagram-tricolor-abstraction.png" | relative_url }})

When the marking step is finished, every object connected to a root will be colored **Black**. Objects without a connection to a root will remain **White**, and will be freed in the subsequent sweeping step. (Notice in the diagram the 2 objects alone on their own "island" with no connection to a root).

Implementing this in the Gist interpreter, a new data structure is added called the `gray_stack`. Combined with the `is_marked` member on each object, the color coding is implied by whether an object is marked or by its existence on the **Gray** stack.

- An object is **White** if it has `is_marked == false` and is not in `gray_stack`
- An object is **Black** if it has `is_marked == true` and is not in `gray_stack`
- An object is **Gray** if it's in the `gray_stack`

Another way to think about it, is that **White** is unprocessed, **Gray** is processing, and **Black** is fully processed.

Finally, determining when to trigger garbage collection is an important design choice that greatly impacts the overall performance of the interpreter. There is no wrong or right answer, but on modern machines the main idea is to balance throughput and latency for an "average" program. (Some interpreters are optionally compiled with various garbage collection modes tailored to specific use cases, for now Gist will have a single default mode, and an option to not have collection at all.) Here, I followed the advice from "Crafting Interpreters" and have collection triggered during allocations, and after a byte counter crosses certain thresholds.

```C
if (bytes_allocated > next_gc) {
    collect_garbage();
}
```

The `next_gc` target is scaled by a `GROWTH_FACTOR` of 2 after each collection, and begins initially at 1 MiB. With the trigger in place and all previous parts implemented, Gist is now a **managed language** with a mark and sweep garbage collector.

# Conclusions

While working on the garbage collector for Gist, I was able to see how much depth there is to this subject. I wanted to use this post partly to digest the concepts I've been learning. It gets complicated fast... So many aspects of the design are completely arbitrary, and optimizations often benefit only specific use cases while having negative effects on others. Even too much "balance" can be like a car that tries to do everything, but is never great at any of them. I'm sure these are things I'll be revisiting in the future while I continue the early development of the Gist interpreter. But having a garbage collector that "works" is a major milestone for this project, and was the last thing I wanted to have in place before making it public and open source.

In a more general sense, I feel like this project has really helped me grow as a developer. There has been a lot of uncertainty about the impact AI will have on the world recently, and there are some who might say what I'm doing is antiquated. But with this project, I've been so far removed from that discussion (and removed from this entire century in some ways), that it has become a nice place for me to tune out and focus my mind. With this milestone, I consider Gist a fully fledged programming language (based on my self-imposed goals, not necessarily just Turing-completeness).

Public GitHub repository on 2027-01-01, New Years Day. :)

# References

Nystrom, R. (2021). *Crafting Interpreters*. Genever Benning.

- [e-book](https://craftinginterpreters.com/)

***

