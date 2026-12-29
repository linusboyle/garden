---
title: Data-driven Verification of Procedural Programs with IntegerArrays
date: 2024-05-25
tags:
  - reference
  - ICE
  - verification
  - Horn-ICE
see also:
authors:
zotero url:
aliases:
---


本文是Horn-ICE的扩展，主要解决的问题是综合带有全称量词的不变式以支持数组程序。

核心方法是将含有数组的数据点，分为若干个离散的数据点，其中只包括布尔和整型的数据。这一步骤首先确定一个数量n，分别为每个数组引入n个变量，代表其特定位置上的数据。（比如a=[1,2]变成k1=0,k2=0,ak1=1,ak2=2等四个数据点）

然后，对所有可能的位置组合，生成一个数据点。原来的数据点的约束(Horn子句)对应地转换到离散的数据点上：

![[Pasted image 20240525162051.png]]

n如果过小，则新的数据集可能无解（即使原来的数据集是有解的）。但是可以证明如果n足够大则一定能找到解，故在算法中持续地增加n即可（如果n大于所有原始数据中的数组长度，则肯定能有解）。

如果得到了离散数据集上的解，则只需将对应的n个变量进行全称约束，即得到了原来数据集上的一个解。

整体算法如下

![[Pasted image 20240525162238.png]]

## Related

- [[20250613043001 Constrained Horn clauses|CHCs]]
- [[Peer Review]] of OOPSLA24 submission: [[Reviews on Data-driven Verification of Procedural Programs with Integer Arrays]]