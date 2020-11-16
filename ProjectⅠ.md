[文档](../blob/master/doc/WWW/pintos.pdf)称应该有个名为`DESIGNDOC`的纯文本文件来描述改了什么，但我想用markdown。

## 目标

* [ ] 重写[`timer_sleep()`](../blob/master/src/devices/timer.c)，避免busy waiting。
* [ ] 把FCFS调度改成优先级调度
  * [x] `schedule`应选择高优先级线程
  * [ ] 高优先级线程加到`ready_list`时，应抢占
  * [ ] 锁、信号量、条件变量应优先唤醒高优先级线程
  * [ ] 当前线程降低自身优先级后，应yield，与`thread_set_priority`有关
  * [ ] 需考虑优先级反转，实现优先级捐赠（仅对于锁），与`thread_get_priority`有关
  * 线程不会修改其它线程的优先级
* [ ] 实现多级反馈队列

## 数据结构

<!--
Copy here the declaration of each new or changed `struct` or `struct` member, global or static variable, `typedef`, or enumeration.
Identify the purpose of each in 25 words or less.
-->

暂时没改。

## 算法

<!--
Briefly describe your implementation.
-->

`thread_pop_highest_priority`从`ready_list`中找到优先级最高的线程，移除并返回之。

`next_thread_to_run`不再使用`list_pop_front`，以`thread_pop_highest_priority`替代之。

## 分析

<!--
Critique your design, pointing out advantages and disadvantages in your design choices.
-->

现在`next_thread_to_run`的复杂度从`O(1)`涨到了`O(n)`，`n`为`ready_list`的长度，用堆重新写一下应该能降到`O(lgn)`。