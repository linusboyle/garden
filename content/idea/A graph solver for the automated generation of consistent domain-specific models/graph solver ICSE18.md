---
title: graph solver ICSE18
date: 2021-01-17
aliases: []
tags: []
---

# graph solver ICSE18
Background
----------

建模框架和工具的测试需要生成合适的模型。这些模型的合法条件一般是由一个metamodel指定，并用若干的well-formed constraints约束。

通过生成合法的模型，也可进行图数据库的测试。一般的，内部使用图模型的工具，都可以用graph model进行测试。

本文解决的问题是给定metamodel、well-formed constraints，自动地生成合法的图模型。

目前的一般做法是将此问题规约到约束求解问题，使用logic solver如[[SMT|SMT]]求解。文中指出此类方法的问题：

> (logic solver) which primarily excel in _finding inconsistencies_ in complex specifications. However, the _generation models_ as a side-effect of the proof construction is much less efficient.

文中的方法不从证明出发，而是从partial model开始，对模型本身进行精化，在过程中去检查规范。即先生成再证明，而不是先证明再生成。这种方法要求对模型空间进行有效的搜索。这种搜索依赖于若干的精化规则，包括unit propagation.

Formalism
---------

A metamodel defines the basic structures of a model

![[_private/3. References/Papers/A graph solver for the automated generation of consistent domain-specific models/image.png]]

WF constraints further restrict valid models of the language by defining additional design rules.

### Metamodel

Formally, a metamodel defines a vocabulary $\Sigma=\{C\_1, \cdots,C\_n, exist, R\_1,\cdots,R\_m,\sim \}$ 

*   $C\_i$是type predicate，表示一个对象是否是某个类型
*   $R\_j$是Reference predicate​，表示对象间存在引用关系
*   ~是（对象的）等价关系
*   exist是存在谓词，表示一个object是否存在

### Partial Model

A partial model is represented as a 3-valued logic structure P = $(Obj\_P,I\_P)$ of Σ **in 3-valued logic.** 

*   Obj表示对象集合
*   I是解释函数，给所有上述predicate一个在Obj上的解释。

三值逻辑中有unknown值½。

### Refinement

一步精化可以被形式化地表示为函数ref: $Obj\_P \rightarrow 2^{Obj\_Q}$，P和Q为精化前和后的partial model。精化要满足对任意$p\_1,p\_2\in Obj\_P,q\_1\in ref(p\_1),q\_2 \in ref(p\_2)$:

![[_private/3. References/Papers/A graph solver for the automated generation of consistent domain-specific models/1_image.png]]

其中$\sqsubseteq$是三值逻辑上的关系：$X\sqsubseteq Y \equiv (X = \frac 1 2) \lor (X = Y)$