# （纯新手向）CTF中SSTI在jinja2模板引擎中的使用

SSTI，中文名称模板引擎注入。在学习该漏洞的利用手法之前，我们先要搞明白两个基础概念：<span style="color:#7b61ff">什么是框架？什么是模板引擎？</span>

**<span style="color:#e64340">web框架</span>**

框架是一套预先设计好的程序结构和功能集合，开发者可以在此基础上构建 Web 应用，而不必从零实现底层功能。

例如，一个 Web 网站通常需要处理 HTTP 请求、路由分发、用户会话、响应生成等工作。Web 框架将这些功能封装起来，提供统一的接口，让开发者专注于业务逻辑。

总之就是说，框架是一套功能极其丰富且完备的积木，你可以用它搭建自己的web网站服务，是一个可延展的结构，并不是说界限给你限制住，让你只能在框架内发挥

**<span style="color:#e64340">模板引擎</span>**

模板引擎是一种根据预先编写的模板和动态数据，生成最终文本内容的工具。

以网页为例，开发者可以提前编写 HTML 模板，将动态数据的位置留出来，再由模板引擎填充数据、执行条件判断和循环等操作，最终生成完整的 HTML 页面。

什么意思呢，开发者可能要设计一个个人主页，但是用户是如此之多，不可能给每个用户单独写一篇html。他可以使用模板引擎，只撰写一篇模板，随后使用引擎往模板内填充动态的用户信息。

当然，生成每个用户对应的html页面只是最基础的一种功能。一个模板引擎提供了相当强大的功能，可以在html中执行控制语句。

```jinja2
{% if score >= 60 %}
    <p>考试通过</p>
{% else %}
    <p>考试不通过</p>
{% endif %}
```

以上是执行控制语句的例子。可以动态渲染客户看到的画面

##### 总结

我们必须知道，日常中我们听到的框架，并不仅仅指web框架。其可以细分为前端框架、后端框架、应用框架等等。每种框架的使用场景并不相同，我们这里仅仅研究flask框架（后端）下对jinja2模板引擎的模板注入。

## SSTI是怎么发生的？

我们来想象一个现实生活中的web交互场景：

某个网页的源码是这样

```jinja2
from flask import Flask, request, render_template_string

app = Flask(__name__)

@app.route("/welcome")
def welcome():
    name = request.args.get("name")

    template = f"""
    <h1>欢迎来到 {name} 的个人主页！</h1>
    """

    return render_template_string(template)
```

其中name参数的传递，name = request.args.get("name")，依赖于url的get请求方法，它会从http报文中提取到形如

```http
example.com/?name=shrimp
```

提取到name=shrimp！template = f"""
    <h1>欢迎来到 {name} 的个人主页！</h1>
    """

此时name是变量名，背后就是我们刚刚传入的shrimp。

return render_template_string(template)，这条语句的作用是将这一整条html语句进行渲染

这一切看起来很正常，那么ssti是如何实现的？

也许我们在传入name时，可以传入一些特殊构造的数据，比如<span style="color:#ed7b2f">{{7*7}}</span>

我们把它拼进语句里面，得到的是：

```python
欢迎来到{{7*7}}的个人主页！
```

我们将这句话送进jinja2模板引擎渲染，而jinja2自动识别到{{}}双大括号内的内容，并做了处理，所以最后呈现的是

```jinja2
欢迎来到49的个人主页！
```

所谓模板注入，就是利用用户输入边界模糊，让模板引擎处理我们伪造的数据！

到目前为止，我们只是能够确定存在模板注入，对于如何通过这个漏洞拿到flag还差很多。我们接着学习

## python的一些补充知识

1.类与对象

在python中，类是创建对象的模板。我们所熟悉的类有我们日常使用的list,dict这样的数据类型，当然，我们也可以自己创造类

```python
class Student:
    def __init__(self, name):
        self.name = name

a = Student("Alice")
b = Student("Bob")
```

看！我们创造了一个student类，这个类包含了学生的名字。在创造类时，我们也可以创造一些该类对应的方法。所谓方法，可以理解为”只有该类才能调用的函数“。比如我们很熟悉的列表中的append方法

2.父类与子类

```python
class Animal:
    pass

class Dog(Animal):
    pass

class Cat(Animal):
    pass
```

我们创建了一个类：animal。假设animal有一些自己的属性和方法，比如进食、睡觉。现在我们又想创造dog cat这两种动物。显然，我们想让dog cat也具有进食、睡觉这样的最基础的方法，所以我们可以将这两者作为animal的子类生成，这样，dog cat就天生具备了animal的一些基础属性方法。此外，我们可以给dog cat重新写一些属性方法。

animal和dog cat的关系，就是父类、子类的关系

在父类和子类间，还存在着一些特殊属性和魔术方法：

```python
名称	作用
__class__	获取对象所属的类
__base__	获取类的一个直接父类
__bases__	获取类的所有直接父类
__mro__	获取方法解析顺序
__subclasses__()	获取当前类的直接子类
```

 也就是说，我们可以在已知子类或者父类的情况下，通过魔术方法的调用获得其子类、父类！

类又有什么用呢？这和我的ssti有什么关系？

这就涉及到python语言中相当关键的理念：<span style="color:#3370ff">万物皆可为对象</span>

所谓对象，我们可以通俗地理解为是 Python 程序运行过程中存在的实体。

```python
def hello():
    print("Hello")

a = hello

a()
```

这种写法在C语言中是难以想象的，在python，我们可以将任何东西当作一个变量来看待，甚至是一个类，一个模块！

```python
import os

print(type(os))
print(os.__class__)

#输出<class 'module'>
#<class 'module'>
```

如果你是python新手，或者只学过C语言，建议这一块的知识自己去深入钻研了解一下。本人才疏学浅，只能带大家浅尝辄止。理解python中对象的思想，对以后的学习是大有裨益的。

回到正题！我们可以通过模板注入让jinja2模板引擎渲染我们自己构造的数据！接下来我们便利用这一个小小的切口，来一步步RCE。

## 实际利用

我们先直接给出payload，再一步步解析：

```python
{{ ''.__class__.__base__.__subclasses__()[132].__init__.__globals__['popen']('cat /flag').read() }}
```

首先，我们创建了一个空字符。

我们使用

```python
__class__
```

得到了str的类

```python
<class 'str'>
```

这是非常好的开始！接下来使用

```python
__base__
```

base方法，是找到当前类的基类。或者说就是父类，在python中，最”终极“的父类是<span style="color:#e64340">object</span>

接下来，我们要在终极父类的子类中，找到可以使用的部分

```python
__subclasses__
```

这个方法是找到当前类的所有直接子类。我们为了使用init、global方法，需要找到底层完全由python编写的一个直接子类。实际上，我们通常使用os._wrap_close这个类，这通常是在第133位，索引的132位。因为它足够底层，而且是完全由python编写的，可以使用以上提到的两个方法（为什么一定要这两个方法？）

我们现在找到了os._wrap_close类！我们接下来要加载init，初始化函数，将对象类型从类变成函数。为什么？因为global是函数对象的专属属性，其作用是<span style="color:#e64340">该函数所在模块的全局命名空间字典</span>

在全局命名空间字典中，我们能找到我们所需要的终极武器。

所以，什么是<span style="color:#ed7b2f">全局命名空间</span>？

**全局命名空间**是指在一个 Python 模块级别定义的变量、函数、类以及导入的模块所构成的名字到对象的映射表。就是在当前python文件中，你定义的所有的全局变量、导入的所有模块、所有的自带的、自己写的函数。总之，全局命名空间中有对应模块中绑定的全局名称及其对象。

我们需要的终极武器，也就藏在全局命名空间中——

```python
路径一（直接取os）：{{ ...__globals__['os'].popen('cat /flag').read() }}
路径二（取builtins）：{{ ...__globals__['__builtins__']['__import__']('os').popen('cat /flag').read() }}
路径三（直接取popen）：{{ ...__globals__['popen']('cat /flag').read() }}
```

路径一：Python 在加载模块时，会将该模块顶层 `import` 的所有依赖（如 `os`）存入该模块的全局命名空间字典中。如果目标类（如 `os._wrap_close`）所在的模块直接导入了 `os`，我们就可以直接从 `__globals__` 字典中提取出 `os` 模块对象，进而调用其自带的 `popen` 或 `system` 方法执行系统命令。

路径二：`__builtins__` 是 Python 解释器启动时自动注入到每个模块全局命名空间中的“终极武器库”。即使目标模块没有显式导入 `os`，`__builtins__` 中也必定包含 `__import__`、`eval`、`exec` 等核心内置函数。通过提取 `__import__` 动态加载 `os` 模块，即可绕过依赖限制实现 RCE。

路径三：某些特定类（如 `os._wrap_close`）的 `__init__` 方法在定义时，其所在模块的作用域内直接将 `popen` 作为全局函数或变量存在。此时 `__globals__` 字典中直接包含了 `popen` 这个可调用对象，省去了获取 `os` 模块的中间步骤，直接调用即可完成命令执行

### 总的攻击流程

到了现在，整个攻击链条已经非常完整了。当用户输入能够被 Jinja2 当作模板源码解析时，攻击者可以尝试利用模板表达式访问服务器端对象。如果进一步获得了可调用的 Python 功能，并且环境没有阻断相应操作，就可能将 SSTI 升级为 RCE。我们可以直接通过寻找父类、再寻找所有子类、找到python函数对象，最后来到全局命名空间，找到我们的大杀器，可以实现导入os这样的直接与系统交互的模块，然后直接执行linux的命令，拿到flag。（顺便一提，flag大多藏在上一级目录中，所以需要cat ../flag的形式）

## 一些常见的绕过过滤的方法

### 1、{{ }}被拦截：使用{%  %}执行里面的语句来绕过

双大括号内的语句是“表达式输出”，{% %}内的语句是控制语句和模板指令。所以我们只需要将双括号改过来，使用print方法即可绕过

```jinja2
{%print(lipsum.__globals__.os.popen('cat /flag').read())%}
```

（这是我让千问写的例子，这种攻击方法我也没掌握。主要是看看绕过方法qaq）

### 2、__下划线被拦截，最简单粗暴、却也最有效

下划线被拦截，这意味着我们无法再通过直接写魔术方法来不断地追踪到我们想要的模块。我们可以通过使用jinja2自带的函数attr来进行绕过

```jinja2
{{ ''.__class__ }}
```

相当于

```jinja2
{{ ''|attr('__class__') }}
```

但是还是没有解决__被过滤的问题！

解决方法是使用jinja2的request.args方法（笑

这种方法可以允许我们将参数附着在http请求中。最后格式大概是这个样子：

```jinja2
{{ ''

   |attr(request.args.a)
   |attr(request.args.b)
   |attr(request.args.c)
   |attr(request.args.d)
   |attr(request.args.e)
}}
```

```http
&a=__class__&b=__base__&c=__subclasses__&d=__init__&e=__globals__
```

第一条是写在注入里面的，第二条是写在http请求里面的get方法里的。将我们需要的字符后缀在请求中，逐个读取、往里填充

### 3、[ ]被拦截

用 __getitem__() 方法替代
obj[key] 这种写法，底层调用的其实就是 

```python
obj.__getitem__(key)
```

后话

笔者也只是一个新手CTFer，正在努力学习ing...这也是笔者写的第一篇博客，如果读到这里能够帮到您，或者对您有一些启发，那真是太好了。笔者才疏学浅，很多知识没有能力深入讲透，希望能对您起到抛砖引玉的效果，知道接下来该深入了解哪些方面的知识。以后也会努力持续更新博客！至于什么主题，笔者现在也不知道呢                                                                                                                

2026.12.2
