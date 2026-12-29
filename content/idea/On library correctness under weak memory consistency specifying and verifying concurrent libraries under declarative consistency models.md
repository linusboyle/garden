---
title: "On library correctness under weak memory consistency : specifying and verifying concurrent libraries under declarative consistency models"
date: 2024-08-12
tags:
  - reference
see also:
  - "[[索引]]"
  - "[[2024-08-12]]"
authors:
zotero url:
aliases:
---
## Linearizability 的问题

[[Linearizability]] 是定义在[[Sequential Consistency|SC]]模型下的，因为它要求能找到一个（符合hb的）调用事件的全序。文章中给出了例子说明[[Linearizability]]在[[memory consistency model|WMM]]下的问题：

1. SC下这个全序关系可以从SC保证的全序中推导出来，但WMM下不保证事件间存在全序，因此难以推导这个调用间的全序关系
2. 可能在[[memory consistency model|WMM]]下运行的程序找不出上述的全序关系

此外，[[Linearizability]]基于Sequential Specification，而有的库是为并发场景设计的，本身并没有顺序规约（比如exchanger用于线程间交换数据，但在单线程下没有意义）

## Specification in WMM

可以这么理解，在传统的History（表示一个执行）定义中确定了一个具体的调用-返回事件序列，hb相应的在这个序列上定义。这个hb本身就是偏序的，所以更直接的定义方式就是把执行建模为事件图上的偏序关系，用这些偏序关系的组合（传递闭包 e.g.）表示hb。当然，此时图上的序关系不是rf，ws等，而是同步关系so等

## Annotation

(8/12/2024, 11:57:57 PM)

“For better scalability, concurrent systems are often verified compositionally: each constituent library of the system is specified separately, and each library implementation is verified against its specification.” ([Raad et al., 2019, p. 681](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=1&annotation=H59E8SF4))

“automated tools for checking or proving library correctness [Bouajjani et al. 2017; Vafeiadis 2010; Zhu et al. 2015].” ([Raad et al., 2019, p. 682](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=2&annotation=YI479L8H))

“Similar weak behaviours are typically exposed at higher-level abstractions.” ([Raad et al., 2019, p. 682](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=2&annotation=SEL5WXIT))

“We thus seek to specify and verify concurrent libraries in a general fashion, agnostic to the underlying memory model (SC or WMC)” ([Raad et al., 2019, p. 682](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=2&annotation=EPGG7DA9))

“A common approach for specifying the behaviour of concurrent libraries is to first specify their behaviour in a sequential setting, and then extend it to concurrency” ([Raad et al., 2019, p. 683](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=3&annotation=94SZC7TY))

“Concretely, the sequential specification of a library can be defined as the set of method call sequences it accepts” ([Raad et al., 2019, p. 683](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=3&annotation=97LQ9MH8)) aka history

“As such, given a sequential specification of library L, to describe the L behaviour concurrently, we can require that the method calls in G can be totally ordered to form a sequence that is allowed by the sequential specification.” ([Raad et al., 2019, p. 683](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=3&annotation=ZI3YELG7))

“However, linearisability-style specifications are often too restrictive due to three main limitations.” ([Raad et al., 2019, p. 683](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=3&annotation=M9K56AMT))

“it is not always suitable in weak memory concurrency (WMC) settings.” ([Raad et al., 2019, p. 683](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=3&annotation=TJI5R2Q4))

“the total order to may not exist at all.” ([Raad et al., 2019, p. 684](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=4&annotation=DLHYMCY3))

“In general, linearisability-style specifications are suitable in the SC setting where the total order to can be inferred from the total execution order afforded by SC. In a WMC setting however, such total execution order does not generally exist, and so concurrent libraries need not enforce a total order amongst their method calls” ([Raad et al., 2019, p. 685](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=5&annotation=TMLWSRZR))

“moves away from the linearisability-style specifications, allowing for direct specifications that avoid the total order” ([Raad et al., 2019, p. 685](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=5&annotation=LMTRH9PP))

“we argue that the pair representation in the style of linearisability specifications is an artefact of SC” ([Raad et al., 2019, p. 685](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=5&annotation=QFC49AEK))

“However, in the WMC setting, the hb order is generally determined as a transitive closure of other orders, including the program order. As such, the pair representation is of little use in the general context of WMC” ([Raad et al., 2019, p. 685](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=5&annotation=QGF27SU7))

“the synchronisation order so: hb ≜ (po ∪ so)+” ([Raad et al., 2019, p. 686](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=6&annotation=FJ4ADEZC))

“We refer to these cycles as benign as they are naturally present in the associated libraries due to the bidirectional synchronisation amongst methods” ([Raad et al., 2019, p. 686](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=6&annotation=BDJC96VA))

“we require that the only cycles present in hb be those comprising solely so edges” ([Raad et al., 2019, p. 686](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=6&annotation=3AEV259K))

“in the example above it is not possible to construct a sequential execution that agrees with hb” ([Raad et al., 2019, p. 686](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=6&annotation=DQUA3WAF))

“The so order is determined by libraries and their guarantees. For instance, in case of a queue library, an enqueue event adding value v synchronises with the dequeue event that removes v .” ([Raad et al., 2019, p. 686](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=6&annotation=XP7DDIIM))

“weak specifications are the only viable option as these libraries do not lend themselves to strong linearisability-style specifications” ([Raad et al., 2019, p. 687](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=7&annotation=LLRTTJZN))

“to support scalability, the consistency requirements (specification) of data structures need to be relaxed” ([Raad et al., 2019, p. 687](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=7&annotation=VEJD8CWK))

“However, it is possible that such a to cannot be constructed for all events, even though the events on each library can be totally ordered.” ([Raad et al., 2019, p. 687](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=7&annotation=UM4TKBIM))

“This per-library validation is inspired by the per-location definitions in declarative WMC models.” ([Raad et al., 2019, p. 688](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=8&annotation=SGI6Q64V))

“To this end, per-library validation is carried out with respect to the hb relation calculated for the overall execution. That is, the hb relation is first calculated for the entire execution and then restricted to events of each individual library, whereupon per-library validation is carried out as discussed above.” ([Raad et al., 2019, p. 688](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=8&annotation=YTPNU5CB))

“plain executions.” ([Raad et al., 2019, p. 689](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=9&annotation=7DCCJRYR))

“Event labels are of the form m(v1, ... , vn, v) and represent a method invocation with arguments v1, ... , vn and return value v” ([Raad et al., 2019, p. 689](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=9&annotation=XMF6QBPF))

“even the most fundamental operations can be formulated as library operation” ([Raad et al., 2019, p. 691](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=11&annotation=4S47DAW3))

“our framework is agnostic to the underlying concurrency model; as such, all specifications developed in our framework are usable under both SC and WMC settings” ([Raad et al., 2019, p. 691](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=11&annotation=RD4NIZZ2))

“the traces of memory events generated by concurrent program are commonly represented as a set of execution graphs,” ([Raad et al., 2019, p. 691](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=11&annotation=HMGF8UUE))

“com relation denotes the communication order.” ([Raad et al., 2019, p. 691](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=11&annotation=VLQTBEQ5))

“The so relation denotes the synchronisation order. Intuitively, so denotes those (po ∪ com)+ paths that contribute to the ‘happens-before’ relation: so ⊆ (po ∪ com)+” ([Raad et al., 2019, p. 692](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=12&annotation=LQQGX3QT))

“we define the concurrent library L as the tuple ⟨M, Mc, loc, Gc, Gwf⟩.” ([Raad et al., 2019, p. 692](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=12&annotation=ZITIJGAZ))

“Consistency” ([Raad et al., 2019, p. 694](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=14&annotation=86BMI433))

“the happens-before relation is first calculated for the overall program execution, and then restricted to the events of each librar” ([Raad et al., 2019, p. 694](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=14&annotation=MECTHHKF))

“hat is, each event is associated with a (unique) constructor c (of the same library) that precedes e in hb order and owns the locations accessed by e.” ([Raad et al., 2019, p. 694](zotero://select/library/items/V8CXMQK7)) ([pdf](zotero://open-pdf/library/items/TJJ452WM?page=14&annotation=IJ9HTCXZ))
