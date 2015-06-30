Welcome to the python-gjbc-wiki wiki!
####1.1.定制交互式命令行
```
环境变量
export PYTHONSTARTUP=~/.pythonstartup
```
####1.2.安装setuptools
```
sudo python ez_setup.py setuptools
使用easy_install
sudo easy_install py
```
####1.3.迭代器
```
基于两个方法
next
__iter__
```
####1.4.协同程序
```
multitask 模块
```
####1.5.itertools模块
```
islice 窗口迭代器
tee 往返迭代器
groupby uniq迭代器
```
####2.3.常见的装饰器模式
```
参数检查
缓存
代理
上下文提供者
```
####2.4 with
```
实现两个方法 __enter__  __exit__
contextlib模块给with语句提供了一些辅助类,最有用的是contextmanager
```
####3.2访问超类中的方法
```
类的__mro__特性用来存储线性化计算的结果
```
####3.4.1描述符
```
描述符类基于3个特殊方法 __set__ __get__ __delete__
元编程是运行时通过添加新的计算功能,或改变已有功能来改变程序行为的一种技巧.
```
####3.4.2属性
```
property提供了一个内建的描述符类型,它知道如何将一个特性链接到一组方法上.
```
####3.5槽
```
槽允许使用__slots__特性为指定的类制定一个静态的特性列表,并跳过每个实例中__dict__列表的创建工作
```
####3.6元编程
```
__new__ 必须返回一个类的实例.可以在对象创建之前或之后修改类.在比__init__更低的层次上.
```
####4.2.1变量
```
常量:使用大写和一个下划线
私有变量:加前导下划线
```
####4.8有用的工具
```
Pylint:元代码分析器 easy_install logilab.pylintinstaller
CloneDigger:重复代码侦测工具 easy_install CloneDigger
```