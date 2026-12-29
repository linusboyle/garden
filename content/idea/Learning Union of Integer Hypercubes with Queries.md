---
title: Learning Union of Integer Hypercubes with Queries
date: 2021-01-17
aliases: []
tags: []
---
# Learning Union of Integer Hypercubes with Queries (with applications to monadic decomposition)
[https://ucl-pplv.github.io/CAV21/poster\_P\_201/#tab-extended](https://ucl-pplv.github.io/CAV21/poster_P_201/#tab-extended)

使用active learning学习一组hypercube的集合，或者说是学习一组整点集的hypercube表示。可以被用于monadic decomposition.

学习方式其实比较简单，因为给定一个点之后朝四个方向可以用二分查找找到边界，只是需要注意找的边界过远（对应另一个hypercube）这种情况。