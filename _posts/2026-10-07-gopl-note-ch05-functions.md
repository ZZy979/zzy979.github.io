---
title: 《Go程序设计语言》笔记 第5章 函数
date: 2026-10-07 18:48:08 +0800
categories: [Go, GOPL]
tags: [go, function, recursion, error handling, anonymous function, closure, depth-first search, breadth-first search, variadic argument, defer statement]
---
函数可以将语句序列打包为一个单元，然后可以从程序中的其他地方多次调用。函数可以将一个大任务分解成更小的部分，这些部分可能由不同的人独立完成。函数对用户隐藏其实现细节。由于这些原因，函数对于任何编程语言都是一个至关重要的部分。

我们已经见过了很多函数。本章将进行更深入的讨论。本章的运行示例是网络爬虫，它是网络搜索引擎的一个组件，负责获取网页、发现其中的链接、获取由这些链接标识的页面等。我们通过这个例子探索递归、匿名函数、错误处理以及Go特有的函数方面。

## 5.1 函数声明
函数声明包括函数名、参数列表、结果列表（可选）以及函数体。

```go
func name(parameter-list) (result-list) {
	body
}
```

参数列表指定了函数**形式参数**(parameter)的名字和类型。形式参数是局部变量，其值由调用者提供，称为**实际参数**(argument)。结果列表指定了函数返回值的类型。如果函数返回单个无名结果或根本不返回结果，则括号是可选的，通常会省略。调用无返回值的函数只是为了其副作用。

例如，在`hypot()`函数中，

```go
func hypot(x, y float64) float64 {
	return math.Sqrt(x*x + y*y)
}

fmt.Println(hypot(3, 4)) // "5"
```

`x`和`y`是声明的形式参数，`3`和`4`是调用的实际参数，函数返回一个`float64`值。

与形参一样，结果也可以命名。在这种情况下，每个名字声明一个局部变量，初始化为其类型的零值（从而可以通过赋值的方式返回结果）。

具有结果列表的函数必须以无参数的`return`语句结束，除非执行明显无法到达函数末尾，例如函数以`panic()`调用或没有`break`的无限`for`循环结束。

可以将一系列相同类型的形参或结果合并，这样类型只写一次。这两个声明是等价的：

```go
func f(i, j, k int, s, t string)                { /* ... */ }
func f(i int, j int, k int, s string, t string) { /* ... */ }
```

注：在Go中，`s, t string`这种写法称为 "factored" ：从`s string, t string`中“提取”出公共部分`string`，类似于数学上的提取公因式。另外，`var`、`const`和`import`等都有类似的写法，见3.6节和[A Tour of Go]({% post_url 2021-04-03-a-tour-of-go %}) 2.1.2节。

这里有4种方式声明“有两个`int`参数、返回一个`int`的函数”。空白标识符可用于强调参数未使用。

```go
func add(x int, y int) int   { return x + y }
func sub(x, y int) (z int)   { z = x - y; return }
func first(x int, _ int) int { return x }
func zero(int, int) int      { return 0 }

fmt.Printf("%T\n", add)   // "func(int, int) int"
fmt.Printf("%T\n", sub)   // "func(int, int) int"
fmt.Printf("%T\n", first) // "func(int, int) int"
fmt.Printf("%T\n", zero)  // "func(int, int) int"
```

函数的类型有时称为其**签名**(signature)。如果两个函数具有相同的形参类型序列和相同的结果类型序列，则它们具有相同的类型或签名。参数和结果的名字不影响签名，是否使用factored形式声明也不影响。

函数调用必须按照声明的顺序为每个形参提供一个实参。**Go没有默认参数值**，也不能按名字指定实参，因此形参和结果的名字对于调用者并不重要（除了文档）。

在Go中，**参数按值传递**，因此函数接收的是每个实参的副本；对副本的修改不影响调用者。但是，如果实参包含某种引用（如指针、切片、映射、函数或channel），则调用者可能会受到函数对实参**间接**引用的变量所做修改的影响。

偶尔可能会遇到没有函数体的函数声明，这表明函数是用其他语言实现的。

```go
package math

func Sin(x float64) float64 // implemented in assembly language
```

## 5.2 递归
函数可以是**递归的**(recursive)，也就是说函数可以直接或间接地调用自身。递归是解决许多问题的强大技术，对于处理递归数据结构至关重要。在第4.4节，我们使用树上的递归实现了简单的插入排序（其中`appendValues()`和`add()`函数就是递归的）。在本节中，将再次使用它来处理HTML文档。

下面的示例程序使用了一个非标准包`golang.org/x/net/html`，它提供了一个HTML解析器。`golang.org/x/...`模块包含Go团队设计和维护的包，例如网络编程、国际化文本处理、移动平台、图像处理、密码学和开发者工具等。（注：详细列表见[Sub-repositories](https://pkg.go.dev/golang.org/x)）

下面展示了我们需要的`golang.org/x/net/html` API部分。函数`html.Parse()`读取字节序列，解析并返回HTML文档树的根节点，类型为`html.Node`。HTML有多种节点，这里只关心`<name key="value">`形式的**元素**节点。

golang.org/x/net/html

```go
package html

type Node struct {
	Type                    NodeType
	Data                    string
	Attr                    []Attribute
	FirstChild, NextSibling *Node
}

type NodeType uint32

const (
	ErrorNode NodeType = iota
	TextNode
	DocumentNode
	ElementNode
	CommentNode
	DoctypeNode
)

type Attribute struct {
	Key, Val string
}

func Parse(r io.Reader) (*Node, error)
```

[gopl.io/ch5/findlinks1](https://github.com/ZZy979/gopl.io/blob/main/ch5/findlinks1/main.go)

`main()`函数将标准输入解析为HTML，使用递归函数`visit()`提取链接，并打印这些链接。

`visit()`函数遍历一棵HTML节点树，从每个anchor元素`<a href="...">`的`href`属性提取链接，将链接添加到一个字符串切片，并返回结果切片。为了向下遍历节点`n`的树，`visit()`对`n`的每个子节点递归调用自身，子节点保存在链表`FirstChild`中，指向下一个节点的指针是`NextSibling`。

下面用Go的主页运行`findlinks1`，将`fetch`（1.5节）的输出通过管道连接到`findlinks1`的输入。

```shell
$ go build gopl.io/ch1/fetch
$ go build gopl.io/ch5/findlinks1
$ ./fetch https://go.dev | ./findlinks1
/
#main-content
#
/solutions/case-studies
/solutions/use-cases
/security/
/learn/
/ref/spec
/doc
https://pkg.go.dev/std
/doc/devel/release
/doc/effective_go
https://pkg.go.dev
...
```

注：
* 运行该程序前需要先下载依赖的模块，在项目根目录(gopl.io)中执行以下命令：

```shell
$ go get golang.org/x/net@v0.58.0
$ go mod tidy
```

`go get`命令会将指定的模块下载到$GOPATH/pkg/mod目录，`go mod tidy`命令会自动更新项目根目录中的go.mod文件。

* `golang.org/x/net`模块的最新版本要求的Go版本可能太高。支持Go 1.25的最新模块版本是v0.58.0。

注意页面中出现了不同形式的链接（相对的和绝对的）。稍后将看到如何相对于根URL (https://go.dev)解析它们以创建绝对URL。

下一个程序使用递归遍历HTML节点树，并打印树的结构。遇到每个元素时，将元素标签压入栈，然后打印栈。

[gopl.io/ch5/outline](https://github.com/ZZy979/gopl.io/blob/main/ch5/outline/main.go)

注意一个微妙之处：虽然`outline()`向`stack` “压入”了元素，但并没有相应的“弹出”操作。这是因为当`outline()`递归调用自身时，被调用者接收的是`stack`的副本，向其中添加元素不影响调用者的`stack`。因此当函数返回时，调用者的`stack`与调用前一样。

下面是 <https://go.dev> 的页面结构：

```shell
$ go build gopl.io/ch5/outline
$ ./fetch https://go.dev | ./outline
[html]
[html head]
[html head meta]
[html head title]
[html head link]
[html body]
[html body div]
[html body div]
[html body div div]
[html body div div form]
[html body div div form div]
[html body div div form div a]
...
```

大多数HTML文档只需要几层递归就能处理，但构建需要极深递归的病态网页并不难。许多编程语言使用固定大小的函数调用栈，大小通常从64 KB到2 MB。固定大小的栈限制了递归深度，因此在递归遍历大型数据结构时必须小心避免**栈溢出**；此外，固定大小的栈甚至可能造成安全风险。相比之下，Go使用可变大小的栈，初始很小，可以按需扩展到GB量级。这让我们可以安全地使用递归，而不必担心溢出。

练习5.1 修改`findlinks`程序，使用递归而不是循环调用`visit()`来遍历`n.FirstChild`链表。

练习5.2 编写一个函数，填充一个从元素名（如`p`、`div`、`span`等）到HTML文档树中具有该名称的元素数量的映射。

练习5.3 编写一个函数，打印HTML文档树中所有文本节点的内容。忽略`<script>`和`<style>`元素，因为其内容在web浏览器中不可见。

练习5.4 扩展`visit()`函数，使其从文档中提取其他类型的链接，如图像、脚本和样式表。

## 5.3 多个返回值
一个函数可以返回多个结果。我们已经见过许多返回两个值的标准库函数的例子：期望的计算结果和一个错误值或布尔值。下面的例子展示了如何自己编写这样的函数。

下面的程序是`findlinks`的变体，它自己发起HTTP请求，这样就无需再运行`fetch`。因为HTTP请求和解析操作可能会失败，因此`findLinks()`返回两个结果：链接列表和错误。HTML解析器通常可以从错误的输入中恢复，因此`Parse()`很少失败，它失败通常是由于底层I/O错误。

[gopl.io/ch5/findlinks2](https://github.com/ZZy979/gopl.io/blob/main/ch5/findlinks2/main.go)

函数`findLinks()`中有四个`return`语句，每个都返回一对值。前三个`return`将来自`http`和`html`包的底层错误传递给调用者。其中，第一个将错误将原样返回；后两个通过`fmt.Errorf()`（7.8节）添加了额外的上下文信息。如果函数成功，最后的`return`语句返回链接列表，没有错误。

我们必须确保`resp.Body`被关闭，从而即使在发生错误的情况下也能正确释放网络资源。Go的垃圾回收器会回收未使用的内存，但不能假定它会释放未使用的操作系统资源（例如打开的文件和网络连接）。它们应该被显式关闭。

调用多值函数的结果是一个值元组。调用者必须显式地将值赋给变量：

```go
links, err := findLinks(url)
```

要忽略一个值，可以将其赋给空白标识符：

```go
links, _ := findLinks(url) // errors ignored
```

注：Go并没有元组类型，因此不能将多值函数的调用结果赋给单个变量：

```go
res := findLinks(url) // error: assignment mismatch
```

多值函数可以直接返回另一个多值调用的结果（前提是数量和类型一致），例如：

```go
func findLinksLog(url string) ([]string, error) {
	log.Printf("findLinks %s", url)
	return findLinks(url)
}
```

当调用具有多个参数的函数时，可以将多值调用作为**唯一的**实参。虽然很少在生产代码中使用，但这个特性在调试中有时很方便，因为可以使用单条语句打印一个调用的所有结果。例如，以下两个打印语句具有相同的效果。

```go
log.Println(findLinks(url))

links, err := findLinks(url)
log.Println(links, err)
```

注：要将多值函数`f`的调用结果直接传递给另一个函数`g`，`g`必须接受与`f`的返回值**相同**数量和类型的参数，或者接受任意数量且类型匹配的参数（如`Println`）。另外，多值调用前后不能有其他实参。例如：

```go
func f() (x, y int) {...}
func g(x, y int) {...}
func h(x, y, z int) {...}

g(f())    // OK
h(f(), 0) // error
fmt.Println(f())         // OK
fmt.Println("f()=", f()) // error
```

精心选择的名字可以传达函数结果的含义，尤其是当函数返回多个相同类型的结果时。例如：

```go
func Size(rect image.Rectangle) (width, height int)
func Split(path string) (dir, file string)
func HourMinSec(t time.Time) (hour, minute, second int)
```

但命名多个结果并不总是必要的。例如，惯例规定`bool`结果表示成功，`error`结果表示错误信息，它们都无需解释。

在具有命名结果的函数中，可以省略`return`语句的操作数，这称为**裸return** (bare return)。

```go
// CountWordsAndImages does an HTTP GET request for the HTML
// document url and returns the number of words and images in it.
func CountWordsAndImages(url string) (words, images int, err error) {
	resp, err := http.Get(url)
	if err != nil {
		return
	}
	doc, err := html.Parse(resp.Body)
	resp.Body.Close()
	if err != nil {
		err = fmt.Errorf("parsing HTML: %s", err)
		return
	}
	words, images = countWordsAndImages(doc)
	return
}

func countWordsAndImages(n *html.Node) (words, images int) { /* ... */ }
```

裸return是一种按顺序返回每个命名结果变量的简写形式。因此在上面的函数中，每个`return`语句等价于

```go
return words, images, err
```

在像这样有很多`return`语句和多个结果的函数中，裸return可以减少代码重复，但可能使代码更难理解。例如，乍一看并不能明显看出前两个`return`等价于`return 0, 0, err`（因为`words`和`images`初始化为零值），而最后一个`return`等价于`return words, images, nil`。因此，最好少用裸return。

练习5.5 实现`countWordsAndImages()`。（如何分词见练习4.9）

练习5.6 修改3.2节`surface`程序中的`corner()`函数，使用命名结果和裸return语句。

## 5.4 错误
有些函数总是能成功。例如，`strings.Contains()`和`strconv.FormatBool()`对所有可能的参数值都有明确的结果，并且不会失败——除非遇到灾难性的、不可预测的情况（如内存不足），导致这种错误的原因很复杂，恢复的可能性很小。

还有一些函数只要满足前提条件也总是能成功。例如，函数`time.Date()`总是能根据年、月、日等参数构造一个`time.Time`，除非最后一个参数（时区）为`nil`，这会引发panic。这种panic是明显的bug信号，在编写良好的程序中永远不应该发生。

对于许多其他函数，即使在编写良好的程序中也不能保证成功，因为它取决于程序员无法控制的因素。例如，任何进行I/O操作的函数都会面临错误的可能性，即使是简单的读写操作。

因此，错误是包的API的重要组成部分，而失败只是几种预期行为之一——这就是Go的处理错误方式。

对于将失败看作预期行为的函数，它们会返回一个额外的结果（通常是最后一个）。如果失败只有一种可能的原因，额外结果是一个布尔值，通常称为`ok`。例如，在这个缓存查找的例子中，键不存在是唯一的失败原因：

```go
value, ok := cache.Lookup(key)
if !ok {
	// ...cache[key] does not exist...
}
```

更常见的情况是（尤其是对于I/O），失败有多种可能的原因，调用者需要详细信息。在这种情况下，额外结果的类型是`error`。

内置类型`error`是接口类型（将在第7章详细介绍）。现在只需知道一个`error`可能是nil或非nil，nil表示成功、非nil表示失败。非nil错误有一个错误消息字符串，可以通过调用其`Error()`方法或调用直接打印（如`fmt.Println(err)`或`fmt.Printf("%v", err)`）来获取。

通常，当函数返回非nil错误时，其结果是未定义的，应该被忽略。不过，少数函数在发生错误时可能会返回部分结果。例如，如果在读取文件时发生错误，调用`Read()`会返回能够读取的字节数**和**错误信息。有些调用者可能需要在处理错误之前处理不完整的数据。因此这类函数对其结果有清楚的文档说明是非常重要的。

Go的错误处理有别于其他使用**异常**机制的语言。尽管Go确实有一种勉强称得上异常的机制（见5.9节），但它仅用于报告真正意外错误（表示有bug，如数组下标越界、空指针解引用），而不是常规错误（如输入错误、I/O失败）。

这种设计的原因是，异常往往会将常规错误以难以理解的栈跟踪的形式报告给终端用户，其中包含大量无用的程序结构信息，但缺乏关于出错原因的上下文。相比之下，Go使用普通的控制流（如`if`和`return`）来处理错误，这要求程序员更多地关注错误处理逻辑，而这正是重点。

### 5.4.1 错误处理策略
调用者应当检查函数返回的错误并采取适当的处理措施。根据具体情况，存在多种可能性。下面来看看常用的五种方式。

首先，也是最常见的，是**传播**错误，从而被调用者的失败会变成调用者的失败。5.3节的`findLinks()`函数就是这样的例子。如果调用`http.Get()`失败，`findLinks()`会直接向调用者返回HTTP错误：

```go
resp, err := http.Get(url)
if err != nil {
	return nil, err
}
```

相比之下，如果调用`html.Parse()`失败，`findLinks()`不会直接返回HTML解析器的错误，因为它缺少两条关键信息：错误发生在解析器中，以及正在解析的URL。在这种情况下，`findLinks()`构造了一个新的错误，其中包含这两条信息以及底层解析错误：

```go
doc, err := html.Parse(resp.Body)
resp.Body.Close()
if err != nil {
	return nil, fmt.Errorf("parsing %s as HTML: %v", url, err)
}
```

函数`fmt.Errorf()`使用`fmt.Sprintf()`格式化错误消息并返回一个新的`error`值。我们用它在原始错误消息前添加额外的上下文信息。当错误最终由`main()`函数处理时，它应该提供从根本原因到最终失败的清晰因果链，就像NASA的事故调查：

```
genesis: crashed: no parachute: G-switch failed: bad relay orientation
```

（起源：坠毁：无降落伞：G开关故障：继电器方向不良）

由于错误消息经常链式组合在一起（像上面这样），因此消息字符串应避免大写和换行。最终的错误可能很长，但在用`grep`等工具搜索时，它们是自包含的（注：即根据特定关键词找到的行就是完整错误消息，不需要查看前后的行）。

在设计错误消息时要深思熟虑，让每个消息都是对问题有意义的描述，具有足够的相关细节；也要保持一致性，让同一函数或同一包中的一组函数返回的错误在形式上相似，并且可以以相同的方式处理。

例如，`os`包保证文件操作（如`Open()`、`Read()`、`Write()`、`Close()`等）返回的错误不仅描述了失败原因（权限不足、目录不存在等），还包括了文件名，因此调用者在构造错误消息时无需再添加这些信息。

一般来说，被调用函数负责报告执行的操作和参数值，调用者负责添加它有但被调用者没有的信息（例如上面调用`html.Parse()`中的URL）。

下面继续讨论处理错误的第二种策略。对于偶发的或不可预测的错误，**重试**失败的操作可能是有意义的。可能需要指定两次重试之间的延迟、限制重试次数或者超时时间，以防止无限重试。

[gopl.io/ch5/wait](https://github.com/ZZy979/gopl.io/blob/main/ch5/wait/wait.go)

第三，如果无法继续运行，调用者可以打印错误并优雅地结束程序，但是这种策略通常仅限于程序的`main`包。库函数应该将错误传播给调用者，除非错误意味着内部不一致，即bug。

```go
// (In function main)
if err := WaitForServer(url); err != nil {
	fmt.Fprintf(os.Stderr, "Site is down: %v\n", err)
	os.Exit(1)
}
```

实现相同效果的更方便的方式是调用`log.Fatalf()`（等价于`log.Printf()` + `os.Exit(1)`）。

```go
if err := WaitForServer(url); err != nil {
	log.Fatalf("Site is down: %v\n", err)
}
```

所有`log`函数都会默认在错误消息前添加时间和日期。这种默认格式对于长时间运行的服务器很有帮助：

```
2006/01/02 15:04:05 Site is down: no such domain: bad.gopl.io
```

对于交互式工具，可以将`log`包使用的前缀设置为命令的名称，并禁止显示日期和时间：

```go
log.SetPrefix("wait: ")
log.SetFlags(0)
```

第四，在某些情况下，只需记录错误然后继续。同样，可以选择使用`log`包，这会添加前缀和换行符：

```go
if err := Ping(); err != nil {
	log.Printf("ping failed: %v; networking disabled", err)
}
```

或者直接打印到标准错误流：

```go
if err := Ping(); err != nil {
	fmt.Fprintf(os.Stderr, "ping failed: %v; networking disabled\n", err)
}
```

第五，在少数情况下，可以安全地忽略错误：

```go
dir, err := os.MkdirTemp("", "scratch")
if err != nil {
	return fmt.Errorf("failed to create temp dir: %v", err)
}
// ...use temp dir...
os.RemoveAll(dir) // ignore errors; $TMPDIR is cleaned periodically
```

调用`os.RemoveAll()`可能会失败，但程序忽略了，因为操作系统会定期清理临时目录。应该养成在每次函数调用后都考虑错误处理的习惯。当你故意忽略一个错误时，要使用注释清楚地记录你的意图。

注：实际上，`fmt`包的打印函数也会返回错误，但习惯上不处理这类错误。

Go的错误处理有一种特别的编码风格：处理失败的代码通常放在成功的逻辑之前。如果错误导致函数返回，则成功的逻辑不会在`else`块中缩进，而是保持外部层级。因此，函数往往展现出一种共同结构：首先是一系列初始检查以拒绝错误，之后是函数的实际逻辑，尽量减少缩进。

小结：五种常用的错误处理策略：①传播，②重试，③结束程序，④记录并继续，⑤忽略。

### 5.4.2 文件结尾(EOF)
通常，只有终端用户会对函数可能返回的各种错误感兴趣，中间程序逻辑则不然。不过，有时程序必须根据错误类型采取不同的动作。考虑尝试从文件中读取n个字节的数据。如果n等于文件长度，则任何错误都表示失败。如果n小于文件长度（例如反复读取固定大小的块，直到文件结束），则调用者必须对文件结束错误作出不同的响应（文件结束不是失败）。因此，`io`包保证任何由文件结束引起的读取失败都返回一个单独的错误`io.EOF`，定义如下：

```go
// EOF is the error returned by Read when no more input is available.
var EOF = errors.New("EOF")
```

调用者可以使用简单的比较来检测这个错误，如下面的循环所示。（4.3节中的`charcount`程序提供了一个更完整的示例）

```go
in := bufio.NewReader(os.Stdin)
for {
	r, _, err := in.ReadRune()
	if err == io.EOF {
		break // finished reading
	}
	if err != nil {
		return fmt.Errorf("read failed: %v", err)
	}
	// ...use r...
}
```

由于EOF不需要更多的描述，所以`io.EOF`有固定的错误消息`"EOF"`。对于其他错误，可能需要报告更详细的信息，所以不能用固定的错误值。在7.11节中，我们将介绍一种更系统的方法来区分某些特定的错误值。

## 5.5 函数值
在Go中，函数是**第一类值**(first-class value)：与其他值一样，函数值拥有类型，可以赋值给变量、传递给函数或从函数返回。函数值可以像函数一样被调用。例如：

```go
func square(n int) int     { return n * n }
func negative(n int) int   { return -n }
func product(m, n int) int { return m * n }

f := square
fmt.Println(f(3))     // "9"
fmt.Printf("%T\n", f) // "func(int) int"

f = negative
fmt.Println(f(3)) // "-3"

f = product // compile error: can't assign func(int, int) int to func(int) int
```

函数类型的零值是`nil`。调用nil函数值会导致panic：

```go
var f func(int) int
f(3) // panic: call of nil function
```

函数值是**不可比较**的，因此不能用作映射的键。但函数值可以与`nil`比较：

```go
var f func(int) int
if f != nil {
	f(3)
}
```

普通值可以对数据进行参数化，而函数值使我们可以对行为进行参数化。标准库包含许多这样的例子。例如，`strings.Map()`对字符串的每个字符应用一个函数，将结果组成另一个字符串。

```go
func add1(r rune) rune { return r + 1 }

fmt.Println(strings.Map(add1, "HAL-9000")) // "IBM.:111"
fmt.Println(strings.Map(add1, "VMS"))      // "WNT"
fmt.Println(strings.Map(add1, "Admix"))    // "Benjy"
```

5.2节的`findLinks()`函数使用辅助函数`visit()`访问HTML文档中的所有节点，并对每个节点执行一个操作（在这个例子中，操作只能是“将超链接添加到切片”）。使用函数值，可以将遍历树的逻辑与对每个节点执行的操作逻辑分离，从而可以用不同的操作重用遍历逻辑。

[gopl.io/ch5/outline2](https://github.com/ZZy979/gopl.io/blob/main/ch5/outline2/outline.go)

`forEachNode()`函数接受两个函数参数`pre`和`post`，分别在访问节点`n`的子节点之前和之后调用。这种设计给了调用者很大的灵活性。例如，函数`startElement()`和`endElement()`打印HTML元素的开始和结束标签（例如`<b>...</b>`）。

```go
var depth int

func startElement(n *html.Node) {
	if n.Type == html.ElementNode {
		fmt.Printf("%*s<%s>\n", depth*2, "", n.Data)
		depth++
	}
}

func endElement(n *html.Node) {
	if n.Type == html.ElementNode {
		depth--
		fmt.Printf("%*s</%s>\n", depth*2, "", n.Data)
	}
}
```

这两个函数还使用了一个技巧来缩进输出。`%*s`中的副词`*`表示可变宽度（相对于`%10s`的固定宽度）。宽度和字符串分别由参数`depth*2`和`""`提供（注：由于打印的字符串本身是个空串，指定宽度结果是打印了`depth*2`个空格）。

如果在HTML文档上调用`forEachNode()`：

```go
forEachNode(doc, startElement, endElement)
```

就会得到比之前的`outline`程序更详尽的页面结构：

```shell
$ go build gopl.io/ch5/outline2
$ ./outline2 https://www.gopl.io
<html>
  <head>
    <meta>
    </meta>
    <title>
    </title>
    <style>
    </style>
  </head>
  <body>
    <table>
      <tbody>
        <tr>
          <td>
            <a>
              <img>
              </img>
...
```

练习5.7 将`startElement()`和`endElement()`开发成通用的HTML美化打印器(pretty-printer)。打印注释节点、文本节点和每个元素的属性(`<a href="...">`)。当元素没有子元素时，使用简写形式`<img/>`而不是`<img></img>`。编写一个测试以确保输出能够被成功解析（见第11章）。

练习5.8 修改`forEachNode()`，使`pre`和`post`函数返回一个布尔结果，指示是否继续遍历。用它编写一个具有以下签名的函数`ElementByID()`，用于查找具有指定`id`属性的第一个HTML元素。一旦找到匹配项就立即停止遍历。

```go
func ElementByID(doc *html.Node, id string) *html.Node
```

练习5.9 编写一个函数`expand(s string, f func(string) string)`，将`s`中的每个子串`"$foo"`替换为`f("foo")`返回的文本。

## 5.6 匿名函数
具名函数只能在包级别声明，但可以使用**函数字面值**在任何表达式中表示函数值。函数字面值的语法类似于函数声明，但`func`关键字后没有函数名。函数字面值是一种表达式，其值称为**匿名函数**(anonymous function)（注：相当于其他语言的Lambda表达式）。

函数字面值允许我们在使用时定义函数。例如，前面的`strings.Map()`调用可以改写为

```go
strings.Map(func(r rune) rune { return r + 1 }, "HAL-9000")
```

更重要的是，以这种方式定义的函数可以访问整个词法作用域，因此内部函数可以引用外围函数中的变量，如下例所示：

[gopl.io/ch5/squares](https://github.com/ZZy979/gopl.io/blob/main/ch5/squares/main.go)

函数`squares()`返回另一个类型为`func() int`的函数。调用`squares()`会创建一个局部变量`x`并返回一个匿名函数，每次调用该函数时都会递增`x`并返回它的平方。第二次调用`squares()`将创建另一个变量`x`并返回一个新的匿名函数（注：与之前返回的匿名函数的状态相互独立）。

这个例子说明函数值不仅是代码，还可以具有**状态**。匿名内部函数可以访问和更新外围函数`squares()`的局部变量`x`。这些隐藏的变量引用就是我们将函数分类为引用类型的原因，也是函数值不可比较的原因。像这样访问外部变量的函数值是使用一种称为**闭包**(closure)的技术实现的，Go程序员经常用这个术语来表示函数值。

注：
* 闭包可以简单理解为**函数+它定义时的词法作用域**。
* `squares()`的局部变量`x`在函数返回后本该消失，但匿名函数仍然能访问它，这就是闭包在起作用。

这里我们再次看到了一个变量的生存期不由其作用域决定的例子：变量`x`在`squares()`返回之后仍然存在（隐藏在`f`中）。（注：上一个例子是2.3.2节中返回局部变量的地址，另见2.3.4和2.7节的说明）

作为一个学术性的例子，考虑计算机科学课程安排问题：学习每门课程时需要先完成前置课程。前置课程由`prereqs`给定，即每门课程到其前置课程列表的映射：

```go
// prereqs maps computer science courses to their prerequisites.
var prereqs = map[string][]string{
	"algorithms": {"data structures"},
	"calculus":   {"linear algebra"},

	"compilers": {
		"data structures",
		"formal languages",
		"computer organization",
	},

	"data structures":       {"discrete math"},
	"databases":             {"data structures"},
	"discrete math":         {"intro to programming"},
	"formal languages":      {"discrete math"},
	"networks":              {"operating systems"},
	"operating systems":     {"data structures", "computer organization"},
	"programming languages": {"data structures", "computer organization"},
}
```

这种问题被称为拓扑排序(topological sorting)。从概念上讲，前置条件构成了一个有向图，其中顶点表示课程，边从课程指向其依赖的课程。这个图是无环的：不存在从一个顶点出发返回自身的路径（这表示某门课程是其自身的前置课程）。下面的代码使用图的深度优先搜索(depth-first search)来计算符合要求的课程序列：

[gopl.io/ch5/toposort](https://github.com/ZZy979/gopl.io/blob/main/ch5/toposort/main.go)

注：在这个例子中，把 "visit" 换成 "learn" 更容易理解：要学习一门课程，先递归地学习所有前置课程，然后学习这门课程并记录顺序。

当匿名函数需要递归时（如本例所示），必须先声明一个变量，然后将匿名函数赋给该变量。如果合成一步，函数字面值将不在变量`visitAll`的作用域内，因此它无法递归调用自身：

```go
visitAll := func(items []string) {
	// ...
	visitAll(m[item]) // compile error: undefined: visitAll
	// ...
}
```

程序`toposort`的输出如下所示。结果是确定性的，这是因为映射`prereqs`的值是切片，其迭代顺序是确定的，并且在首次调用`visitAll()`之前对`prereqs`的键进行了排序。

```
1:	intro to programming
2:	discrete math
3:	data structures
4:	algorithms
5:	linear algebra
6:	calculus
7:	formal languages
8:	computer organization
9:	compilers
10:	databases
11:	operating systems
12:	networks
13:	programming languages
```

下面回到`findLinks`的例子。我们将链接提取函数`Extract()`移动到单独的包`links`中，因为在第8章会再次用到它。我们将`visit()`函数替换为一个匿名函数，直接向`links`切片添加链接，并使用`forEachNode()`来处理遍历。由于`Extract()`只需要`pre`函数，因此`post`参数传递`nil`。

[gopl.io/ch5/links](https://github.com/ZZy979/gopl.io/blob/main/ch5/links/links.go)

与前两个版本不同，这个版本不是直接输出`href`属性原始值，而是将其解析为相对于请求URL (`resp.Request.URL`)的绝对URL，结果可用于`http.Get()`调用。

注：例如， "/foo" 相对于 "https://example.org" 的解析结果是 "https://example.org/foo" 。

网页爬取的核心是图遍历问题。`toposort`示例展示了深度优先遍历，这里的网络爬虫将使用广度优先遍历(breadth-first traversal)。在第8章将探讨并发遍历。

下面的函数实现了广度优先遍历算法。调用者提供待访问项的初始列表`worklist`和一个函数值`f`。每一项都由一个字符串标识。函数`f`对每一项返回一个新的待访问项列表（注：即每个节点的邻接点列表）。当所有项都被访问后，`breadthFirst()`函数返回。集合`seen`用于记录已访问过的项。

[gopl.io/ch5/findlinks3](https://github.com/ZZy979/gopl.io/blob/main/ch5/findlinks3/findlinks.go)

参数`f(item)...`将`f`返回的列表中的所有项添加到`worklist`中。

注：广度优先遍历一般用队列实现。在上面的代码中，`items`相当于当前“层”的队列，`worklist`相当于下一“层”的队列。

在我们的爬虫中，项是URL。提供给`breathFirst()`的参数`f`的`crawl()`函数会打印URL，调用`Extract()`提取链接并返回，作为后续待爬取的URL。

为了启动爬虫，我们使用命令行参数作为初始URL。

我们从<https://go.dev>开始，下面是程序输出的部分链接：

```shell
$ go build gopl.io/ch5/findlinks3
$ ./findlinks3 https://go.dev
https://go.dev/
https://go.dev/solutions/case-studies
https://go.dev/solutions/use-cases
https://go.dev/security/
https://go.dev/learn/
https://go.dev/ref/spec
https://go.dev/doc
https://pkg.go.dev/std
https://go.dev/doc/devel/release
https://go.dev/doc/effective_go
https://pkg.go.dev
...
```

当所有可达的网页都已被爬取或计算机内存耗尽时，该程序才会结束。

练习5.10 重写`topoSort()`函数，使用映射而不是切片，并删除初始排序。验证结果是否是有效的拓扑排序（尽管是不确定的）。

练习5.11 假设微积分是线性代数的前置课程，完善`topoSort()`函数，使其能检测存在环路。

练习5.12 5.5节的`outline2`中的`startElement()`和`endElement()`函数共用了全局变量`depth`。将其改为匿名函数，共享`outline()`函数的局部变量。

练习5.13 修改`crawl()`，将发现的页面保存到本地，必要时创建目录。不要保存来自其他域名的页面。例如，如果原始页面来自golang.org，只保存该域名的页面，排除vimeo.com的页面。

练习5.14 使用`breathFirst()`函数遍历其他数据结构。例如，`toposort`示例中的课程依赖关系（有向图），计算机上的文件系统层次结构（树），或者城市的公交或地铁线路（无向图）。

### 5.6.1 警告：捕获迭代变量
在本节中，将看到Go的词法作用域规则的一个陷阱，可能会导致令人惊讶的结果。这个陷阱甚至会困住有经验的程序员。

考虑一个程序，它创建一组目录，之后删除它们。可以使用一个函数值切片来保存清理操作。（为简洁起见，这个例子省略了所有错误处理）

```go
var rmdirs []func()
for _, d := range tempDirs() {
	dir := d               // NOTE: necessary!
	os.MkdirAll(dir, 0755) // creates parent directories too
	rmdirs = append(rmdirs, func() {
		os.RemoveAll(dir)
	})
}

// ...do some work...

for _, rmdir := range rmdirs {
	rmdir() // clean up
}
```

为什么要在循环体中将循环变量`d`赋给的一个新的局部变量`dir`，而不是直接将循环变量命名为`dir`：

```go
var rmdirs []func()
for _, dir := range tempDirs() {
	os.MkdirAll(dir, 0755)
	rmdirs = append(rmdirs, func() {
		os.RemoveAll(dir) // NOTE: incorrect!
	})
}
```

原因在于循环变量的作用域规则。在上面第二段程序中，`for`循环引入了一个新的词法块，其中声明了变量`dir`。这个循环创建的所有函数值都“捕获”了同一个变量——**变量的内存地址，而不是特定时刻的值**。当循环结束时，`dir`保存的是最后一次迭代的值，结果所有`os.RemoveAll()`调用将会删除同一目录。

注：这也是Java要求Lambda表达式所捕获的变量必须是事实最终变量的原因，详见[《Java核心技术》笔记 卷I 第6章]({% post_url 2024-09-19-java-note-v1ch06-interfaces-lambda-expressions-and-inner-classes %}) 6.2.6节。

通常，为了绕开这个问题，会引入一个**与外层变量同名的局部变量**，导致声明看起来有些奇怪：

```go
for _, dir := range tempDirs() {
	dir := dir // declares inner dir, initialized to outer dir
	// ...
}
```

这种风险并非基于范围的`for`循环独有。下面的例子由于意外捕获了索引变量`i`也存在同样的问题。

```go
var rmdirs []func()
dirs := tempDirs()
for i := 0; i < len(dirs); i++ {
	os.MkdirAll(dirs[i], 0755) // OK
	rmdirs = append(rmdirs, func() {
		os.RemoveAll(dirs[i]) // NOTE: incorrect!
	})
}
```

循环变量捕获问题在使用`go`语句（第8章）或`defer`（5.8节）时最常遇到，因为它们都可能将函数值的执行推迟到循环结束之后。

## 5.7 变参函数
**变参函数**(variadic function)是接受可变数量参数的函数。最熟悉的例子是`fmt.Printf()`及其变体。

要声明变参函数，需要在最后一个参数的类型前加上省略号`...`，表示该函数接受任意数量的该类型参数。

[gopl.io/ch5/sum](https://github.com/ZZy979/gopl.io/blob/main/ch5/sum/main.go)

```go
func sum(vals ...int) int {
	total := 0
	for _, val := range vals {
		total += val
	}
	return total
}
```

上面的`sum()`函数返回零个或多个`int`参数的和。在函数体中，`vals`的类型是`[]int`切片。在调用`sum()`时，可以为`vals`参数提供任意数量的值。

```go
fmt.Println(sum())           //  "0"
fmt.Println(sum(3))          //  "3"
fmt.Println(sum(1, 2, 3, 4)) //  "10"
```

调用者会隐式地分配一个数组，将实参复制到数组中，并将整个数组的切片传递给函数。下面的调用展示了当实参已经在切片中时如何调用变参函数：在最后一个实参后加上省略号。

```go
values := []int{1, 2, 3, 4}
fmt.Println(sum(values...)) // "10"
```

虽然`...int`参数在函数体中的行为类似于切片，但变参函数的类型不同于具有普通切片参数的函数。

```go
func f(...int) {}
func g([]int)  {}

fmt.Printf("%T\n", f) // "func(...int)"
fmt.Printf("%T\n", g) // "func([]int)"
```

变参函数经常用于字符串格式化。下面的`errorf()`函数构造了一个以行号开头的格式化错误消息。后缀`f`是接受`Printf`风格格式字符串的变参函数的一种广泛遵循的命名约定。

```go
func errorf(linenum int, format string, args ...interface{}) {
	fmt.Fprintf(os.Stderr, "Line %d: ", linenum)
	fmt.Fprintf(os.Stderr, format, args...)
	fmt.Fprintln(os.Stderr)
}

linenum, name := 12, "count"
errorf(linenum, "undefined: %s", name) // "Line 12: undefined: count"
```

`interface{}`表示任意类型的值（注：类似于Java的`Object`），将在第7章介绍。

练习5.15 编写类似于`sum()`的变参函数`max()`和`min()`。当没有提供任何实参的情况下这些函数应该做什么？编写至少需要一个参数的变体。

练习5.16 编写`strings.Join()`的变参版本。

练习5.17 编写一个变参函数`ElementsByTagName()`，给定一个HTML节点树和零个或多个名字，返回与其中一个名字匹配的所有元素。下面是两个示例调用：

```go
func ElementsByTagName(doc *html.Node, name ...string) []*html.Node

images := ElementsByTagName(doc, "img")
headings := ElementsByTagName(doc, "h1", "h2", "h3", "h4")
```

## 5.8 defer语句
前面的`findlinks`示例直接使用`http.Get()`的输出作为`html.Parse()`的输入。如果请求URL的内容确实是HTML，这能够正常工作。但许多URL包含图像、纯文本或其他格式，将这些内容输入HTML解析器可能会产生不良后果。

下面的程序获取一个HTML文档并打印其标题。`title()`函数检查服务器响应的`Content-Type`标头，如果文档不是HTML则返回错误。

[gopl.io/ch5/title1](https://github.com/ZZy979/gopl.io/blob/main/ch5/title1/title.go)

下面是一些运行示例：

```shell
$ go build gopl.io/ch5/title1

$ ./title1 https://gopl.io
The Go Programming Language

$ ./title1 https://go.dev/doc/effective_go
Effective Go - The Go Programming Language

$ ./title1 https://go.dev/doc/gopher/frontpage.png
title: https://go.dev/doc/gopher/frontpage.png has type image/png, not text/html
```

注意代码中存在重复的`resp.Body.Close()`调用，这确保在所有执行路径下（包括失败）都关闭了网络连接。随着函数变得更加复杂、要处理的错误更多，这种重复的清理逻辑可能会使代码难以维护。Go独有的`defer`机制可以让事情变得简单。

从语法上讲，`defer`语句是一个普通的函数或方法调用前面加上关键字`defer`。函数和参数表达式在执行语句时进行求值，但实际调用会被**推迟**(deferred)到包含`defer`语句的函数执行完成后，无论是正常结束（如`return`语句）还是异常结束（如panic）。一个函数可以包含多条`defer`语句，其执行顺序与调用顺序相反。

注：`defer`语句类似于C++的RAII思想（利用对象的析构函数自动释放资源），但执行时机不同：析构函数是离开作用域时执行，`defer`是当前函数结束时执行。另见本节后面“循环中的`defer`语句”示例。

`defer`语句经常与成对的操作一起使用，例如打开/关闭、连接/断开连接、加锁/解锁，以确保资源在所有情况下都能被释放，无论控制流有多复杂。释放资源的`defer`语句应该紧跟在**成功**获取资源之后（获取资源→错误检查→defer）。在下面的`title()`函数中，用一条`defer`语句替代了之前所有的`resp.Body.Close()`调用：

[gopl.io/ch5/title2](https://github.com/ZZy979/gopl.io/blob/main/ch5/title2/title.go)

除了网络连接，其他资源也可以使用同样的模式，例如关闭文件：

```go
package os

func ReadFile(name string) ([]byte, error) {
	f, err := Open(name)
	if err != nil {
		return nil, err
	}
	defer f.Close()
	return io.ReadAll(f)
}
```

或者解锁mutex（见9.2节）：

```go
var mu sync.Mutex
var m = make(map[string]int)

func lookup(key string) int {
	mu.Lock()
	defer mu.Unlock()
	return m[key]
}
```

`defer`语句还可用于在调试复杂函数时将“进入”(on entry)和“退出”(on exit)动作配对。下面的`bigSlowOperation()`函数立即调用了`trace()`，该函数执行“进入”动作（打印日志），然后返回一个函数值来执行相应的“退出”动作。通过推迟调用返回的函数，我们可以在一条语句中为函数的入口和所有出口插入埋点，甚至在两个动作之间传递值（如`start`）。但不要忘记`defer`语句最后的括号，否则“进入”动作将在退出时执行，而“退出”动作根本不会执行！

[gopl.io/ch5/trace](https://github.com/ZZy979/gopl.io/blob/main/ch5/trace/main.go)

每次调用`bigSlowOperation()`时，都会记录其进入、退出和时长（用`time.Sleep()`来模拟耗时的操作）。

```shell
$ go build gopl.io/ch5/trace
$ ./trace
2015/11/18 09:53:26 enter bigSlowOperation
2015/11/18 09:53:36 exit bigSlowOperation (10.000589217s)
```

被推迟的函数会在`return`语句更新函数的结果变量**之后**运行。由于匿名函数可以访问外围函数的变量（包括命名结果），所以推迟的匿名函数可以观测到函数的结果。

考虑函数`double()`：

```go
func double(x int) int {
	return x + x
}
```

通过命名其结果变量并添加`defer`语句，就可以让函数在每次调用时打印其参数和结果。

```go
func double(x int) (result int) {
	defer func() { fmt.Printf("double(%d) = %d\n", x, result) }()
	return x + x
}

_ = double(4)
// Output:
// "double(4) = 8"
```

对于像`double()`这样简单的函数来说，这种技巧是多余的，但在具有很多`return`语句的函数中可能很有用。

推迟的匿名函数甚至可以修改外围函数的返回值：

```go
func triple(x int) (result int) {
	defer func() { result += x }()
	return double(x)
}

fmt.Println(triple(4)) // "12"
```

因为被推迟的函数直到函数执行结束后才执行，循环中的`defer`语句需要特别注意。以下代码可能会耗尽文件描述符，因为在处理完所有文件之前，不会关闭任何文件：

```go
for _, filename := range filenames {
	f, err := os.Open(filename)
	if err != nil {
		return err
	}
	defer f.Close() // NOTE: risky; could run out of file descriptors
	// ...process f...
}
```

一种解决方案是将循环体（包括`defer`语句）移到另一个函数中，在每次循环时调用。

```go
for _, filename := range filenames {
	if err := doFile(filename); err != nil {
		return err
	}
}

func doFile(filename string) error {
	f, err := os.Open(filename)
	if err != nil {
		return err
	}
	defer f.Close()
	// ...process f...
}
```

下面的示例是`fetch`程序（1.5节）的改进版，将HTTP响应写入本地文件而不是标准输出，将URL路径的最后一段作为文件名。

[gopl.io/ch5/fetch](https://github.com/ZZy979/gopl.io/blob/main/ch5/fetch/main.go)

推迟调用`resp.Body.Close()`已经很熟悉了。对`f.Close()`也推迟调用来关闭本地文件看似很合理，但这会产生微妙的错误。通过`os.Create()`打开一个文件进行写入时会按需创建。在许多文件系统上（尤其是NFS），写入错误不会立即报告，而是被延迟到文件关闭时。如果不检查关闭操作的结果（就像直接`defer f.Close()`），可能会导致严重的数据丢失无法被发现。但是，如果`io.Copy()`和`f.Close()`都失败了，我们倾向于报告`io.Copy()`的错误，因为它先发生，更可能告诉我们根因。

练习5.18 在不改变行为的前提下重写`fetch()`函数，使用`defer`关闭文件。

## 5.9 panic
Go的类型系统会在编译时捕获很多错误，但其他错误（例如数组下标越界或空指针解引用）只能在运行时检查。当Go运行时检测到这些错误时，就会**panic**。

在发生panic时，正常执行会停止，该goroutine中所有推迟的函数调用会被执行，程序崩溃并输出日志消息。日志消息包括**panic值**（通常是某种错误消息），以及每个goroutine的**栈跟踪**(stack trace)（显示panic发生时的函数调用栈）。此日志消息通常有足够的信息来诊断问题的根因，无需再次运行程序，因此程序崩溃的错误报告应该始终包含它。

并非所有的panic都来自运行时。可以直接调用内置函数`panic()`，它接受任何值作为参数。当某些“不可能”的情况发生时，panic通常是最好的选择。例如，遇到了逻辑上不可能发生的`case`：

```go
switch s := suit(drawCard()); s {
case "Spades":   // ...
case "Hearts":   // ...
case "Diamonds": // ...
case "Clubs":    // ...
default:
	panic(fmt.Sprintf("invalid suit %q", s)) // Joker?
}
```

断言函数的前置条件成立是一种很好的做法，但这很容易被滥用。除非你能提供更详细的错误消息或更快地检测到错误，否则断言运行时会检查的条件是没有意义的。

```go
func Reset(x *Buffer) {
	if x == nil {
		panic("x is nil") // unnecessary!
	}
	x.elements = nil
}
```

尽管Go的panic机制类似于其他语言的异常，但panic的适用场景却大不相同。由于panic会导致程序崩溃，它一般用于严重错误，例如程序内部的逻辑不一致。勤奋的程序员认为任何崩溃都表明代码中有bug。在健壮的程序中，“预期的”错误（例如不正确的输入、配置错误或I/O失败）应该使用`error`值来处理。

考虑`regexp.Compile()`函数，它将正则表达式编译成可高效匹配的形式。如果正则表达式不合法，该函数会返回一个错误。但如果调用者知道某个特定的调用不会失败，检查这个错误就是不必要且累赘的。在这种情况下，引发panic是合理的。

由于大多数正则表达式都是程序源代码中的字面值（程序员自己可以保证正确性），因此`regexp`包提供了包装器函数`MustCompile()`执行这项检查的：

```go
package regexp

func Compile(expr string) (*Regexp, error) { /* ... */ }

func MustCompile(expr string) *Regexp {
	re, err := Compile(expr)
	if err != nil {
		panic(err)
	}
	return re
}
```

该函数使调用者能够方便地用编译后的正则表达式初始化包级别变量，如下所示：

```go
var httpSchemeRE = regexp.MustCompile(`^https?:`) // "http:" or "https:"
```

当然，不应该用不可信的输入值（例如用户输入的字符串）调用`MustCompile()`。`Must`前缀是此类函数的常见命名约定，例如4.6节中的`template.Must()`。

当发生panic时，所有推迟的函数都会以相反的顺序执行。如下例所示：

[gopl.io/ch5/defer1](https://github.com/ZZy979/gopl.io/blob/main/ch5/defer1/defer.go)

该程序会将以下内容打印到标准输出：

```
f(3)
f(2)
f(1)
defer 1
defer 2
defer 3
```

在调用`f(0)`时发生panic，导致三个推迟的`fmt.Printf()`调用被执行。然后程序终止，将panic消息和栈跟踪打印到标准错误流（为清晰做了简化）：

```
panic: runtime error: integer divide by zero

main.f(0)
        src/gopl.io/ch5/defer1/defer.go:11
main.f(1)
        src/gopl.io/ch5/defer1/defer.go:13
main.f(2)
        src/gopl.io/ch5/defer1/defer.go:13
main.f(3)
        src/gopl.io/ch5/defer1/defer.go:13
main.main()
        src/gopl.io/ch5/defer1/defer.go:7
```

在下一节将看到，函数可以从panic中恢复，从而不会终止程序。

为了诊断问题，`runtime`包允许程序员使用相同的机制打印堆栈。在`main()`中推迟调用`printStack()`：

[gopl.io/ch5/defer2](https://github.com/ZZy979/gopl.io/blob/main/ch5/defer2/defer.go)

会向标准输出额外打印以下文本：

```
goroutine 1 [running]:
main.printStack()
        src/gopl.io/ch5/defer2/defer.go:17
panic(...)
        runtime/panic.go:783
main.f(0)
        src/gopl.io/ch5/defer2/defer.go:22
main.f(1)
        src/gopl.io/ch5/defer2/defer.go:24
main.f(2)
        src/gopl.io/ch5/defer2/defer.go:24
main.f(3)
        src/gopl.io/ch5/defer2/defer.go:24
main.main()
        src/gopl.io/ch5/defer2/defer.go:12
```

`runtime.Stack()`能够打印已经被“释放”的函数的信息，这是因为Go的panic机制在释放堆栈**之前**运行推迟的函数。

## 5.10 recover
通常，发生panic时不做任何处理是正确的，但并非总是如此。也许有可能以某种方式恢复，或者至少在退出前执行清理操作。例如，遇到意外问题的web服务器可以关闭连接，而不是让客户端挂起；在开发过程中，也可以向客户端报告错误，帮助调试。

如果在推迟的函数中调用了内置函数`recover()`，并且包含`defer`语句的函数发生panic，`recover()`将结束当前的panic状态并返回panic值（类型为`interface{}`）。发生panic的函数不会继续执行，而是正常返回。其他时候调用`recover()`没有任何效果并返回`nil`。

为了说明这一点，考虑开发一种语言的解析器(parser)。考虑到其复杂性，即使它看起来工作正常，在某些边界情况可能仍然隐藏着bug。相比让解析器崩溃，我们可能更希望将panic转化为普通的解析错误，或许附加额外消息以提醒用户提交错误报告。

```go
func Parse(input string) (s *Syntax, err error) {
	defer func() {
		if p := recover(); p != nil {
			err = fmt.Errorf("internal error: %v", p)
		}
	}()
	// ...parser...
}
```

`Parse()`中推迟的函数会从panic中恢复，使用panic值构造错误消息；更高级的版本可能还包括整个调用栈（使用`runtime.Stack()`）。然后推迟的函数将其赋值给`err`结果，并返回给调用者。

不加区分地从panic恢复不是可取的做法，因为在panic之后很难保证包级别变量的状态有良好定义或文档说明。例如，或许对数据结构的关键更新不完整，文件或网络连接打开了但未关闭，或者获得的锁未释放。此外，将崩溃替换为日志文件中的一行可能会导致bug被忽视。

在同一包中从panic恢复可能有助于简化复杂或意外错误的处理。但作为一般规则，你不应该试图恢复其他包的panic。公共API应将通过`error`报告失败。同样地，你不应该恢复他人的函数（如调用者提供的回调）引起的panic，因为无法保证其安全性。

例如，`net/http`包提供了一个web服务器，将收到的请求分发给用户提供的handler函数。当某个handler引发panic时，服务器会调用`recover()`、打印栈跟踪并继续运行，而不是杀掉进程。这在实践中很方便，但确实存在泄漏资源或使失败的handler处于未指定状态从而导致其他问题的风险。

基于以上原因，最安全的做法是有选择地恢复。换句话说，只恢复旨在被恢复的panic，这种情况应该很少见。为了表达这种意图，可以使用一种不同的、未导出的类型作为panic值，并判断`recover()`返回的值是否具有这种类型（在下一个例子中将会看到这种方式）。如果是，则将panic报告为普通`error`；如果不是，则用相同的值调用`panic()`以回到panic状态。

下面的例子是5.8节中`title`程序的变体，如果HTML文档包含多个`<title>`元素则报告错误。在这种情况下，它通过用特殊类型`bailout`的值调用`panic()`来中止递归。

[gopl.io/ch5/title3](https://github.com/ZZy979/gopl.io/blob/main/ch5/title3/title.go)

推迟的函数调用`recover()`并检查panic值，如果该值为`bailout{}`则报告一个普通错误。所有其他非nil值都表示意外的panic，在这种情况下使用该值调用`panic()`，撤销`recover()`的效果并回到panic状态。（这个例子在一定程度上违反了我们关于不要对“预期”错误使用panic的建议，这里只是为了说明这种机制）

在某些情况下，没有办法恢复。例如，内存不足会导致Go运行时以致命错误终止程序。

练习5.19 使用`panic()`和`recover()`编写一个不包含`return`语句但返回非零值的函数。
