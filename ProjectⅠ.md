[文档](../blob/master/doc/WWW/pintos.pdf)称应该有个名为`DESIGNDOC`的纯文本文件来描述改了什么，但我想用markdown。

## 目标

* [x] 重写[`timer_sleep()`](../blob/master/src/devices/timer.c)，避免busy waiting
* [ ] 把FCFS调度改成优先级调度
  * [x] `schedule`应选择高优先级线程
  * [x] 高优先级线程加到`ready_list`时，应抢占
  * [x] 锁、信号量、条件变量应优先唤醒高优先级线程
  * [x] 当前线程降低自身优先级后，应yield，与`thread_set_priority`有关
  * [ ] 需考虑优先级反转，实现优先级捐赠（仅对于锁），与`thread_get_priority`有关
  * 线程不会修改其它线程的优先级
* [ ] 实现多级反馈队列

## 重写[`timer_sleep()`](../blob/master/src/devices/timer.c)，避免busy waiting

pintos自带的三种同步原语(`Semaphore` `Lock` `Monitor`)看起来都不太适用，还是得用底层的`thread_block`和`thread_unblock`。

`struct thread`加个属性`wake_up_time`，表示这个线程什么时候醒。

加个`struct list sleep_list`，存所有在睡觉的线程。

`timer_sleep()`的实现改为【计算并设置`wake_up_time`】【按升序加进`sleep_list`】【`thread_block()`】。

`timer_interrupt()`里加个检查，判断`sleep_list`队首（睡醒时间最早的那个）是不是该醒了。

可以用堆重写一下以提升性能。

但是27个tests没有一个是关于`timer_sleep()`的，懒得写了。

## 把FCFS调度改成优先级调度

### `schedule`应选择高优先级线程

`thread_pop_highest_priority`从`ready_list`中找到优先级最高的线程，移除并返回之。

`next_thread_to_run`不再使用`list_pop_front`，以`thread_pop_highest_priority`替代之。

现在`next_thread_to_run`的复杂度从`O(1)`涨到了`O(n)`，`n`为`ready_list`的长度，用堆重新写一下应该能降到`O(lgn)`。

### 高优先级线程加到`ready_list`时，应抢占

`thread_create`中加上`thread_yield`即可。

### 锁、信号量、条件变量应优先唤醒高优先级线程

首先是信号量，把`thread_pop_highest_priority`扩展一下就可以复用了。

锁调用了信号量，于是自然完成不必修改。

最后是条件变量，需要重新实现，把信号量包装一下就行了，两者区别仅在于`sema_up`或者叫`cond_signal`会不会增加存量而已。

### 当前线程降低自身优先级后，应yield，与`thread_set_priority`有关

`thread_set_priority`中加上`thread_yield`即可。

### 需考虑优先级反转，实现优先级捐赠（仅对于锁），与`thread_get_priority`有关

## 实现多级反馈队列

**todo**