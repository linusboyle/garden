---
title: HMC Model checking for hardware memory models
date: 2024-02-25
created time: "[[2024-02-25]]"
tags:
  - idea
see also:
  - "[[HMC - 注释]]"
  - "[[memory consistency model|WMM]]"
aliases:
  - HMC
---

Presents the first stateless model checking method that supports dependency-tracking models.

![[Classification of memory consistency model]]

## Exploration

The HMC algorithm consists of an *interpreter* and an *exploration* procedure.

Interpreter takes the program, simulate an execution and produces the next event to add to a graph. 

![[Pasted image 20240225200744.png]]

The exploration algorithm records a set of alternatives to explore, and a set of read events for revisiting. When a read event is added, other options of read from order are pushed to $\Gamma$

Since during the exploration, the graph is only partial, so some writes to the same location might not present. Later, when a write event is added, the algorithm checks if there's read in the revisiting set T, and add the alternative.

The procedure uses [[dynamic partial-order reduction]] for exploring alternatives. It chooses an alternative in reversed order (most recently added to the set) and modify the event graph, making it only contain events that are added before the read. Furthermore, for well-prefixedness, prefixes of the write event is recorded and added.