[文档](../blob/master/doc/WWW/pintos.pdf)称应该有个名为`DESIGNDOC`的纯文本文件来描述改了什么，但我想用markdown。

## 目标

* [x] 重写`timer_sleep()`，避免busy waiting
* `thread_mlfqs`为`false`时使用优先级调度，为`true`时使用多级反馈队列调度
* [x] 实现优先级调度
  * [x] `schedule`应选择高优先级线程
  * [x] 高优先级线程加到`ready_list`时，应抢占
  * [x] 锁、信号量、条件变量应优先唤醒高优先级线程
  * [x] 当前线程降低自身优先级后，应yield
  * [x] 需考虑优先级反转，实现优先级捐赠（仅对于锁）
  * 线程不会修改其它线程的优先级
* [x] 实现多级反馈队列
  * [x] 此时优先级仅由公式决定，不受其它因素影响
  * [x] 实现定点数运算
  * [x] 实现优先级的定时更新

## 重写`timer_sleep()`，避免busy waiting

pintos自带的三种同步原语(`Semaphore` `Lock` `Monitor`)看起来都不太适用，还是得用底层的`thread_block`和`thread_unblock`。

`struct thread`加个属性`wake_up_time`，表示这个线程什么时候醒。

加个`struct list sleep_list`，存所有在睡觉的线程。

`timer_sleep()`的实现改为【计算并设置`wake_up_time`】【按升序加进`sleep_list`】【`thread_block()`】。

`timer_interrupt()`里加个检查，判断`sleep_list`队首（睡醒时间最早的那个）是不是该醒了。

可以用堆重写一下以提升性能。

但是27个tests没有一个是关于`timer_sleep()`的，懒得写了。

## 实现优先级调度

### `schedule`应选择高优先级线程

实现[`heap`](../blob/master/src/threads/heap.c)，然后把`ready_list`改成`ready_q`即可。

### 高优先级线程加到`ready_list`时，应抢占

`thread_create`中加上`thread_yield`即可。

### 锁、信号量、条件变量应优先唤醒高优先级线程

首先是信号量，实现`thread_pop_highest_priority`，从传入的`LIST`中找到优先级最高的线程，移除并返回之。

锁调用了信号量，于是自然完成不必修改。

最后是条件变量，需要重新实现，把信号量包装一下就行了，两者区别仅在于`sema_up`或者叫`cond_signal`会不会增加存量而已。

### 当前线程降低自身优先级后，应yield

`thread_set_priority`中加上`thread_yield`即可。

### 需考虑优先级反转，实现优先级捐赠（仅对于锁）

`thread`间直接捐赠比较难维护，考虑`thread`捐赠给`lock`，`lock`再捐赠给`thread`。

#### 数据结构

##### `thread` to `lock`：
* `lock.semaphore.waiters`刚好维护了捐赠者，无需额外记录
* `thread`加属性`donee`，维护受赠者
* `lock`加属性`priority`，维护最高捐赠额

##### `lock` to `thread`：
* `thread`加属性`donor`，维护捐赠者
* `lock.holder`刚好维护了受赠者，无需额外记录
* `thread`加属性`base_priority`，维护无捐赠优先级

#### 函数

* 实现`lock_update_priority` `thread_update_priority`用于更新优先级，二者需要互相调用
  * 可以假定不会有循环调用，因为如果有的话必然会有deadlock，而pintos——至少暂时——没实现解除deadlock的方法
* `thread_set_priority`要改一下，修改`base_priority`然后调用`thread_update_priority`
* `lock_acquire` `lock_try_acquire`的内容拆一下，分成`lock_acquire_fail` `lock_acquire_success`
  * `lock_try_acquire`成功则调用`lock_acquire_success`，失败则直接返回
  * `lock_acquire`会先调用`lock_try_acquire`，成功则返回，失败则`lock_acquire_fail` `sema_down` `lock_acquire_success`三连
* 三处捐赠改变点：
  * `lock_acquire_fail`应用`thread`对`lock`的捐赠
  * `lock_acquire_success`解除`thread`对`lock`的捐赠，应用`lock`对`thread`的捐赠
  * `lock_release`解除`lock`对`thread`的捐赠

## 实现多级反馈队列

### 此时优先级仅由公式决定，不受其它因素影响

`lock_update_priority` `thread_update_priority` `thread_set_priority`在`thread_mlfqs`为`true`时直接`return`。

更好的处理可能是让`thread_update_priority`在不同策略下有不同表现，然后上述三个函数在不同策略下有不同调用点。

但是写起来太麻烦了，直接`return`效果也差不多。

### 实现定点数运算

[文档](../blob/master/doc/WWW/pintos.pdf)给的算法很详细了，但没给命名，后者难度更大一些。

如果可以用更高级的语言的话，应该把定点数封装成类，然后写运算符重载，可惜这里只有c可用。

于是只好写宏，一个微不足道的好处是新增[`.h`文件](../blob/master/src/threads/fixed_point.h)不需要改[`Makefile`](../blob/master/src/Makefile.build)。

### 实现优先级的定时更新

需要维护的值主要是`nice` `load_avg` `recent_cpu` `priority`，其中`load_avg`为全局变量，其它三个为每个`thread`所持有。

#### `nice`

* 仅由`thread_set_nice`修改

#### `load_avg`

* 每`TIMER_FREQ`，先于`recent_cpu`更新

#### `recent_cpu`

* 每`tick`更新当前线程的`recent_cpu`
* 每`TIMER_FREQ`更新所有线程的`recent_cpu`，需先更新`load_avg`

#### `priority`

* 每次更新`load_avg`或`recent_cpu`后，更新`priority`
