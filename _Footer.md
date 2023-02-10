## 2023-2-10

**Packet Order Matters! Improving Application Performance by Deliberately Delaying Packets**
Hamid Ghasemirahni, Tom Barbette, Georgios P. Katsikas, and Alireza Farshin, KTH Royal Institute of Technology; Amir Roozbeh, KTH Royal Institute of Technology and Ericsson Research; Massimo Girondi, Marco Chiesa, Gerald Q. Maguire Jr., and Dejan Kostić, KTH Royal Institute of Technology

* 当今网络应用在高数据速率下实现低延迟，很大程度上取决于传入流量如何与系统的缓存交互。传入的数据包如果具有高时间和空间局部性则会对与缓存交互带来很大的好处。文章尝试分析包顺序对网络应用的影响程度；分析对现实网络包数据重排序的可能性；提出了Reframer对包进行重排序并验证其性能。

  * 包顺序的重要性：提出了 *空间局部性指数（SLF）* ，定义为同一流中连续到达某个网络设备的平均数据包数。根据不同SLF生成测试数据流，收集相应指标（延迟、带宽、处理每个包需要的CPU周期数、L1级Cache未命中率）。随着SLF的增加，相应指标都有明显的提升。证明了包顺序对网络应用性能的巨大影响。
  
  * 现实场景下对包进行重排序的可能性：以研究人员所在的大学校园网络包数据作为真实数据，分析了同一流包的Spatial distance和Temporal distance，证明只要延迟一定时间，在时间和空间方面考虑都有很大可能对现实的包进行重排序。

  * Reframer的设计、实现和评估：提出了包分类、缓冲的软件Reframer，主要数据结构为一个Hash表和一个双向链表。能够对来自不同流的数据包缓冲、重排序，并根据不同的调度策略发出。实验证明将Reframer部署在专门的服务器/DUT服务器上都能带来明显的性能提升，并且Reframer的带宽和性能提升效果随着并行运行它的核心数的增加而线性提升，具有良好的可扩展性。

* 未来的工作可以针对heavy hitter设计单独的判断和优化办法。