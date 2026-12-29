---
title: SC operational semantics
date: 2024-03-16
tags:
  - idea
see also:
  - "[[memory consistency model|WMM]]"
---

In [[Sequential Consistency]], the memory state is a function from location to value, M.

![](Pasted%20image%2020220123210958.png)

The SC has no internal steps of memory subsystem. So fence has no effect, and the whole semantics is straight-forward:

![](Pasted%20image%2020220123211055.png)