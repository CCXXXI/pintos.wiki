**大概完成了，在修bug**

## 先修bug

### 表现

* 在[`ProjectⅠ`](https://github.com/CCXXXI/pintos/tree/Project%E2%85%A0)的基础上，`~/pintos/src/userprog$ make check`报错
  * `Kernel PANIC at ../../threads/vaddr.h:88 in vtop(): assertion 'is_kernel_vaddr(vaddr)' failed.`
* 但[`ORIGINS`](https://github.com/CCXXXI/pintos/tree/ORIGINS)没有这个问题

### 原因分析

* 使用二分法检查，发现了出乎意料的结果
  * [这时](https://github.com/CCXXXI/pintos/commit/b9abb072960f2a04eaf89efb4ec865206328e997)的结果和[`ORIGINS`](https://github.com/CCXXXI/pintos/tree/ORIGINS)是一致的
  * 下一次commit，也就是[这次](https://github.com/CCXXXI/pintos/commit/2022bf521ad0f462cf3e8c984ad742a33a898e1e)之后，会出现上述报错
* 继续追踪，发现了这个调用链
  * `sema_up`的最后调用了`thread_yield`（`ProjectⅠ`加的），为了实现优先级调度
  * `thread_yield`调用了`schedule`，为了实现调度
  * `schedule`调用了`thread_schedule_tail`，来完成调度过程
  * `thread_schedule_tail`会调用`process_activate`，这个是被`#ifdef USERPROG`控制的，所以在`ProjectⅡ`才出问题
  * `process_activate`会调用`pagedir_activate`来将当前进程的页表设置为`active`
  * `pagedir_activate`会调用`vtop`来把虚拟地址转换为物理地址
  * `vtop`通过调用`is_kernel_vaddr`断言此页表地址是`kernel virtual address`
  * 断言失败

### 解决方案

* 问题在于`sema_up`在不合适的时机调用了`thread_yield`
  * 增加全局变量`ready_to_run`，`main`开始时设为`false`，`run_task`准备就绪时设为`true`
  * `sema_up`仅在`ready_to_run`设为`true`时调用`thread_yield`

### 另一种解决方案

* 跳过`ProjectⅠ`直接写`ProjectⅡ`也是可行的，所以可以从[`ORIGINS`](https://github.com/CCXXXI/pintos/tree/ORIGINS)创建新分支来绕过`ProjectⅠ`引入的bug
  * 但我想完成能同时通过两者的代码

## 目标

* [x] 参数传递
* [x] 用户内存访问
* [x] 系统调用
  * [x] `exit`
  * [x] `write`
  * [x] `exec`
  * [x] `wait`
  * [x] `halt`
  * [x] `create`
  * [x] `remove`
  * [x] `open`
  * [x] `filesize`
  * [x] `read`
  * [x] `seek`
  * [x] `tell`
  * [x] `close`
* [x] 进程终止信息
* [x] 执行中文件不可写入

## 参数传递

* `process_execute`和`start_process`中，从`file_name`中分离出`cmd`
  * 注意`strtok_r`会修改传入的字符串，应该把作为`const char *`的`file_name`复制一份再把副本传进去
* `start_process`中，在`load`成功后，设置栈以实现参数传递
  * 栈的布局在[文档](../blob/master/doc/WWW/pintos.pdf)的`3.5.1  Program Startup Details`节有详细描述
  * `esp`需要作为多种不同类型参与运算，且实际的值相同，写成`union`比较优雅

## 用户内存访问

* 对于用户提供的指针`ptr`，在解引用前，必须先检查：
  * `ptr != NULL`
  * `is_user_vaddr(ptr)`
  * `pagedir_get_page(thread_current()->pagedir, ptr) != NULL`
* 任意检查不通过则中止用户进程，`exit_code`应为`-1`
* 通过该指针访问的整段内存都应检查合法性，而不只是起始位置
  * 只需要检查首尾和中间每页即可
* 有个名为`multi-oom`的测试点，巨大而充满攻击性，易耗尽资源后陷入内核错误导致不通过，限制存活进程数可以缓解压力

## 系统调用

* 共13个系统调用，实现13个同名函数，声明同[`lib/user/syscall.h`](../blob/master/src/lib/user/syscall.h)
  * 要加上`static`，另外实现当然是不同的
* `syscall_handler`中，检测参数合法性，转发至对应函数，保存返回值（若有）
  * 参数与返回值的传递格式约定见[文档](../blob/master/doc/WWW/pintos.pdf)的`3.5 80x86 Calling Convention`节
  * 其它有些地方也需要检测合法性，写个类似`ASSERT`的宏比较好

### `exit`

* 每个`struct thread`创建时，分配一个对应的`struct process`
* `struct process`中保存`exit_code`，设置当前进程的`exit_code`后调用`thread_exit`即可
  * `exit_code`应初始为`-1`，这样就不用每次异常退出时都设一次`-1`了

### `write`

* 若`fd == STDOUT_FILENO`，调用`putbuf`（完成这个就可以做一些基本的测试了）
* 否则调用`file_write`（在`open`之后再实现）

### `exec`

* `pid_t pid = process_execute(cmd_line)`
* 然后并不能直接返回`pid`，加载成功与否要在`start_process`中确定
* `process_execute`中，返回之前设置父子进程关系，保存在`struct process`中
* 之后父进程就可以通过返回的`pid`得到子进程的`struct process`，在其中加个`struct semaphore sema_load`，父进程挂在上面，子进程在确定加载成功与否后，设置自身状态（也保存在`struct process`中），唤醒父进程

### `wait`

* `wait`的实现有点麻烦，但不写大多数测试点过不了，可以临时写成`timer_sleep(TIMER_FREQ)`
* 其实也没有很麻烦，一句`return process_wait(pid)`就行了
* `process_wait`这边，在以上已经写好的情况下，只需要先在子进程的`struct semaphore sema_wait`（也保存在`struct process`中）上挂一下，然后回收一下资源，返回`exit_code`即可

### `halt`

* 调用`shutdown_power_off`

### `create`

* 调用`filesys_create`

### `remove`

* 调用`filesys_remove`

### `open`

* 调用`filesys_open`，返回的`struct file *`需要映射成`int fd`，哈希表或者平衡树之类的实现大概比较高效，简单一点存成链表也能用

### `filesize`

* 调用`file_length`

### `read`

* 若`fd == STDIN_FILENO`，调用`input_getc`
* 否则调用`file_read`

### `seek`

* 调用`file_seek`

### `tell`

* 调用`file_tell`

### `close`

* 调用`file_close`，然后删除并释放对应映射
* 另外`exit`时应该把打开的文件全部`close`

## 进程终止信息

* `process_exit`中以指定格式输出终止信息即可

## 执行中文件不可写入

* 加载成功后`filesys_open`并`file_deny_write`自己的可执行文件，退出时`file_allow_write`并`file_close`

## 然而bug没修完

### 表现

* `thread_current()`中时有`assertion 'is_thread(t)' failed`，但无法稳定复现

### 原因分析

* 推测为`ProjectⅠ`时的调度实现有问题，但无法稳定复现的bug太难分析了

### 解决方案

* 知らない

## 测试结果

由于上面提到的无法稳定复现的bug，每次测试结果略有差异，不发生上述bug时的结果如下：

```
pass tests/filesys/base/syn-write
pass tests/userprog/args-none
pass tests/userprog/args-single
pass tests/userprog/args-multiple
pass tests/userprog/args-many
pass tests/userprog/args-dbl-space
pass tests/userprog/sc-bad-sp
pass tests/userprog/sc-bad-arg
pass tests/userprog/sc-boundary
pass tests/userprog/sc-boundary-2
pass tests/userprog/sc-boundary-3
pass tests/userprog/halt
pass tests/userprog/exit
pass tests/userprog/create-normal
pass tests/userprog/create-empty
pass tests/userprog/create-null
pass tests/userprog/create-bad-ptr
pass tests/userprog/create-long
pass tests/userprog/create-exists
pass tests/userprog/create-bound
pass tests/userprog/open-normal
pass tests/userprog/open-missing
pass tests/userprog/open-boundary
pass tests/userprog/open-empty
pass tests/userprog/open-null
pass tests/userprog/open-bad-ptr
pass tests/userprog/open-twice
pass tests/userprog/close-normal
pass tests/userprog/close-twice
pass tests/userprog/close-stdin
pass tests/userprog/close-stdout
pass tests/userprog/close-bad-fd
pass tests/userprog/read-normal
pass tests/userprog/read-bad-ptr
pass tests/userprog/read-boundary
pass tests/userprog/read-zero
pass tests/userprog/read-stdout
pass tests/userprog/read-bad-fd
pass tests/userprog/write-normal
pass tests/userprog/write-bad-ptr
pass tests/userprog/write-boundary
pass tests/userprog/write-zero
pass tests/userprog/write-stdin
pass tests/userprog/write-bad-fd
pass tests/userprog/exec-once
pass tests/userprog/exec-arg
pass tests/userprog/exec-bound
pass tests/userprog/exec-bound-2
pass tests/userprog/exec-bound-3
pass tests/userprog/exec-multiple
pass tests/userprog/exec-missing
pass tests/userprog/exec-bad-ptr
pass tests/userprog/wait-simple
pass tests/userprog/wait-twice
pass tests/userprog/wait-killed
pass tests/userprog/wait-bad-pid
pass tests/userprog/multi-recurse
pass tests/userprog/multi-child-fd
pass tests/userprog/rox-simple
pass tests/userprog/rox-child
pass tests/userprog/rox-multichild
pass tests/userprog/bad-read
pass tests/userprog/bad-write
pass tests/userprog/bad-read2
pass tests/userprog/bad-write2
pass tests/userprog/bad-jump
pass tests/userprog/bad-jump2
pass tests/userprog/no-vm/multi-oom
pass tests/filesys/base/lg-create
pass tests/filesys/base/lg-full
pass tests/filesys/base/lg-random
pass tests/filesys/base/lg-seq-block
pass tests/filesys/base/lg-seq-random
pass tests/filesys/base/sm-create
pass tests/filesys/base/sm-full
pass tests/filesys/base/sm-random
pass tests/filesys/base/sm-seq-block
pass tests/filesys/base/sm-seq-random
pass tests/filesys/base/syn-read
pass tests/filesys/base/syn-remove
pass tests/filesys/base/syn-write
All 80 tests passed.
```
