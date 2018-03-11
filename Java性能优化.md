# Java性能优化
#### 内存分配
- 从静态存储区域分配，如全局变量，static变量；
- 在栈上创建，如函数内局部变量的存储单元，函数执行结束后这些单元被释放；
- 在堆上分配，也叫动态内存分配，如malloc或new，free或delete，使用灵活。
**栈的读写速度比堆快**

#### Java栈
两种与栈空间有关的异常：StackOverFlowError(请求的栈深度大于最大可用的栈深度)和OutOfMemoryError(扩展栈中没有足够的内存空间来支持栈的发展),可以使用`-XSS`参数来设置虚拟机栈的大小。

#### Java缓冲区
7个基本缓冲区，分别为ByteBuffer、ShortBuffer、IntBuffer、CHarBuffer、FloatBuffer、DoubleBuffer、LongBuffer。

#### API调用优化建议
- 采用Clone()方式创建对象
- 避免对boolean判断（存疑，避免多余操作即可）Byte 1byte  short 2byte Char 2byte Int-4byte Long 8byte Float 4byte Double 8byte
- 了解用静态方法代替实例方法——当方法不需要访问对象的外部
- 合理使用final关键字
- instanceof:判断对象是否是特定类的一个实例
- 用位运算代替部分算数运算
- 二维数组的访问速度较快，但占用内存空间较大
- 布尔运算代替位运算
- 提取公共表达式
- 取反操作符降低可读性
- 不重复初始化变量


