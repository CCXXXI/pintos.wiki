## 某潜在的bug记录

### 表现

* `~/pintos/src/userprog$ make check`报错
  * `Run didn't start up properly: no "Pintos booting" message`
* ???
  * `Kernel PANIC at ../../threads/vaddr.h:88 in vtop(): assertion `is_kernel_vaddr(vaddr)' failed.`

### 原因分析兼复现方法

* 在`src/`或更高层的目录下`make clean`

### 解决方案

正在寻找……:worried:
