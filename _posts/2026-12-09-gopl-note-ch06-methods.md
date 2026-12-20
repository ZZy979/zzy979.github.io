---
title: 《Go程序设计语言》笔记 第6章 方法
date: 2026-12-09 22:00:46 +0800
categories: [Go, GOPL]
tags: [go, object-oriented programming, method, struct embedding, method value, method expression, bitset]
---
自20世纪90年代初以来，面向对象编程(object-oriented programming, OOP)一直是工业界和教育界的主导编程范式，此后开发的几乎所有广泛使用的语言都包含对OOP的支持。Go也不例外。

尽管面向对象编程没有普遍接受的定义，但就我们而言，**对象**(object)就是一个具有方法的值或变量，**方法**(method)是与特定类型关联的函数。面向对象的程序使用方法来表达每个数据结构的属性和操作，这样用户不需要直接访问对象的表示。

在前面的章节中，我们经常使用标准库中的方法，比如`time.Duration`类型的`Seconds`方法：

```go
const day = 24 * time.Hour
fmt.Println(day.Seconds()) // "86400"
```

并且在第2.5节中定义了一个自己的方法，`Celsius`类型的`String`方法：

```go
func (c Celsius) String() string { return fmt.Sprintf("%g°C", c) }
```

在本章中，我们将展示如何有效地定义和使用方法。我们还将介绍面向对象编程的两个关键原则：**封装**(encapsulation)和**组合**(composition)。

## 6.1 方法声明
方法声明和普通函数声明的区别是在函数名之前有一个额外的参数。这个参数将该函数附加到参数的类型上。

下面在一个简单的平面几何包中编写第一个方法：

[gopl.io/ch6/geometry](https://github.com/ZZy979/gopl.io/blob/main/ch6/geometry/geometry.go)

```go
package geometry

import "math"

type Point struct {
	X, Y float64
}

// traditional function
func Distance(p, q Point) float64 {
	return math.Hypot(q.X-p.X, q.Y-p.Y)
}

// same thing, but as a method of the Point type
func (p Point) Distance(q Point) float64 {
	return math.Hypot(q.X-p.X, q.Y-p.Y)
}
```

额外参数`p`叫做方法的**接收器**(receiver)。这个词是早期面向对象语言遗留的，那些语言将调用方法描述为“向对象发送消息”。（注：Go中的接收器参数类似于Python方法的`self`参数）

在Go中，接收器不使用像`this`或`self`这样的特殊名字，可以任何其他参数一样命名。由于接收器名字会被频繁使用，因此最好选择简短的名字，并在不同方法之间保持一致。一个常见的选择是类型名的第一个字母，比如`Point`使用`p`。

在调用方法时，接收器参数出现在方法名之前（和声明一样），并用`.`分隔。

```go
p := Point{1, 2}
q := Point{4, 6}
fmt.Println(Distance(p, q)) // "5", function call
fmt.Println(p.Distance(q))  // "5", method call
```

上面的两个名为`Distance`的函数声明之间没有冲突。第一个声明了包级别的函数`geometry.Distance`，第二个声明了`Point`类型的方法`Point.Distance`。

表达式`p.Distance`叫做**选择器**(selector)，因为它为`Point`类型的接收器`p`选择适当的`Distance`方法。选择器也用于选择结构体类型的字段，例如`p.X`。由于方法和字段在相同的命名空间中，在类型`Point`上再声明方法`X`会有歧义，导致编译错误。

由于每种类型都有自己的方法命名空间，因此不同类型的方法可以同名。下面定义一个表示线段序列的`Path`类型，并且也定义了`Distance`方法。

```go
// A Path is a journey connecting the points with straight lines.
type Path []Point

// Distance returns the distance traveled along the path.
func (path Path) Distance() float64 {
	sum := 0.0
	for i := range path {
		if i > 0 {
			sum += path[i-1].Distance(path[i])
		}
	}
	return sum
}
```

`Path`是一个命名的切片类型，而不是像`Point`这样的结构体类型，但我们仍然可以为它定义方法。Go允许为任意类型定义方法，这与许多其他面向对象语言不同。为简单类型（如数字、字符串、切片、映射，甚至是函数）定义额外的行为通常很方便。可以为同一个包中定义的任何命名类型声明方法，只要其底层类型不是指针或接口（注：这意味着不能直接为内置类型定义方法，而要先定义一个命名类型，如`Path`和2.5节的`Celsius`）。

这两个`Distance`方法有不同的类型。`Path.Distance`使用`Point.Distance`来计算每对相邻点之间线段的长度。

下面调用新的方法来计算直角三角形的周长：

```go
perim := Path{ {1, 1}, {5, 1}, {5, 4}, {1, 1} }
fmt.Println(perim.Distance()) // "12"
```

![计算直角三角形的周长](/assets/images/gopl-note-ch06-methods/计算直角三角形的周长.png)

在调用方法时，编译器会根据方法名和接收器的类型来确定要调用哪个函数。在上面的两次`Distance`方法调用中，第一次`path[i-1]`的类型为`Point`，因此调用`Point.Distance`；第二次`perim`的类型为`Path`，因此调用`Path.Distance`。

一个给定类型的所有方法不能同名，但不同类型的方法可以使用相同的名字，例如`Point`和`Path`的`Distance`方法；没有必要在函数名前加限定（例如`PathDistance`）来消除歧义。在这里我们看到了方法相比普通函数的第一个好处：方法名可以更短。在包外调用时这种好处会更大，因为可以使用更短的名字并且省略包名：

```go
import "gopl.io/ch6/geometry"

perim := geometry.Path{ {1, 1}, {5, 1}, {5, 4}, {1, 1} }
fmt.Println(geometry.PathDistance(perim)) // "12", standalone function
fmt.Println(perim.Distance())             // "12", method of geometry.Path
```

## 6.2 具有指针接收器的方法
调用函数时会拷贝每个实参的值，如果函数需要更新参数，或者参数太大希望避免拷贝，就必须使用指针传递变量的地址。对于需要更新接收器变量的方法也是如此：将其附加到指针类型，例如`*Point`。

```go
func (p *Point) ScaleBy(factor float64) {
	p.X *= factor
	p.Y *= factor
}
```

这个方法的名字是`(*Point).ScaleBy`。这里的括号是必需的，如果没有括号，这个表达式就会被解析为`*(Point.ScaleBy)`。

按照惯例，一个类型的所有方法的接收器应该保持一致。如果`Point`的任何方法具有指针接收器，那么`Point`的**所有**方法都应该有指针接收器，即使是那些并不需要它的方法（注：原因见[《A Tour of Go》]({% post_url 2021-04-03-a-tour-of-go %}) 3.2节的“注意”）。这里`Point`打破了这一规则，以便展示这两类方法。

只有命名类型（如`Point`）和其指针（如`*Point`）可以出现在接收器声明中。此外，为了避免歧义，不允许对本身就是指针的命名类型声明方法：

```go
type P *int
func (P) f() { /* ... */ } // compile error: invalid receiver type
```

调用`(*Point).ScaleBy`方法时需要提供一个`*Point`接收器，如下所示：

```go
r := &Point{1, 2}
r.ScaleBy(2)
fmt.Println(*r) // "{2, 4}"
```

或者

```go
p := Point{1, 2}
pptr := &p
pptr.ScaleBy(2)
fmt.Println(p) // "{2, 4}"
```

或者

```go
p := Point{1, 2}
(&p).ScaleBy(2)
fmt.Println(p) // "{2, 4}"
```

但是后两种写法有些笨拙。幸运的是，Go提供了简写语法：如果接收器`p`是`Point`类型的**变量**，但方法需要`*Point`接收器，可以简写为`p.ScaleBy(2)`，编译器会执行隐式`&p`。这仅适用于变量，包括结构体字段（如`p.X`）以及数组或切片元素（如`perim[0]`）。不能在不可寻址的`Point`接收器上调用`*Point`方法，因为无法获取临时值的地址。

```go
Point{1, 2}.ScaleBy(2) // compile error: can't take address of Point literal
```

也可以用`*Point`接收器调用`Point`方法，编译器会插入隐式的`*`操作。以下两个调用是等价的：

```go
pptr.Distance(q)
(*pptr).Distance(q)
```

总结一下，每个合法的方法调用表达式都属于以下三种情况之一：

（1）接收器实参的类型与接收器形参相同，例如两者的类型都是`T`或`*T`：

```go
p.Distance(q)   // Point
pptr.ScaleBy(2) // *Point
```

（2）接收器实参是类型为`T`的**变量**（可取地址），接收器形参的类型为`*T`。编译器会隐式地取变量的地址：

```go
p.ScaleBy(2) // implicit (&p)
```

（3）接收器实参的类型为`*T`，接收器形参的类型为`T`。编译器会隐式地解引用：

```go
pptr.Distance(q) // implicit (*pptr)
```

如果命名类型`T`的所有方法的接收器类型都是`T`（而不是`*T`），那么拷贝该类型的实例就是安全的——调用它的任何方法都必然会产生一个副本（例如`time.Duration`）。但是，如果任何方法具有指针接收器，就应该避免拷贝`T`的实例，因为这样做可能会破坏内部不变式(invariant)（注：即合法值满足的规则）。例如，拷贝`bytes.Buffer`的实例会导致原始值和副本共享相同底层数组的别名（见2.3.2节），后续方法调用将产生不可预测的影响（注：相当C++中不安全的浅拷贝）。

### 6.2.1 nil是合法的接收器
就像有的函数允许`nil`指针作为参数一样，有的方法也允许接收器为`nil`，尤其是当`nil`是该类型有意义零值时，例如映射和切片。在下面简单的整数链表中，`nil`表示空链表：

```go
// An IntList is a linked list of integers.
// A nil *IntList represents the empty list.
type IntList struct {
	Value int
	Tail  *IntList
}

// Sum returns the sum of the list elements.
func (list *IntList) Sum() int {
	if list == nil {
		return 0
	}
	return list.Value + list.Tail.Sum()
}
```

当你定义一个允许`nil`作为方法接收器值的类型时，有必要在文档注释中明确指出这一点，就像上面那样。

下面是`net/url`包中`Values`类型的部分定义：

```go
package url
// Values maps a string key to a list of values.
type Values map[string][]string

// Get returns the first value associated with the given key,
// or "" if there are none.
func (v Values) Get(key string) string {
	if vs := v[key]; len(vs) > 0 {
		return vs[0]
	}
	return ""
}

// Add adds the value to key.
// It appends to any existing values associated with key.
func (v Values) Add(key, value string) {
	v[key] = append(v[key], value)
}
```

它对外暴露了其实现是映射，映射的值是字符串切片（多值映射(multimap)），但也提供了简化映射访问的方法。用户可以根据喜好使用其内置运算符、方法，或两者并用：

[gopl.io/ch6/urlvalues](https://github.com/ZZy979/gopl.io/blob/main/ch6/urlvalues/main.go)

在最后一次调用`Get`时，`nil`接收器的行为就像空映射。可以将其等价地写成`Values(nil).Get("item")`，但`nil.Get("item")`无法通过编译，因为无法确定`nil`的类型。相比之下，最后一次调用`Add`会panic，因为试图更新nil映射。

由于`url.Values`是一种映射类型，而映射间接引用其键/值对，因此`Add`对映射元素所做的任何更改都对调用者可见。但是，与普通函数一样，方法对引用本身所做的任何更改（如将其设置为`nil`或使其引用另一个映射）都不会影响调用者。

## 6.3 通过结构体嵌入组合类型
考虑`ColoredPoint`类型：

[gopl.io/ch6/coloredpoint](https://github.com/ZZy979/gopl.io/blob/main/ch6/coloredpoint/main.go)

```go
import "image/color"

type Point struct{ X, Y float64 }

type ColoredPoint struct {
	Point
	Color color.RGBA
}
```

我们在`ColoredPoint`中**嵌入**(embed)了一个`Point`来提供`X`和`Y`字段。正如在4.4.3节中看到的，嵌入使我们能够采用语法上的简写形式，可以直接访问`ColoredPoint`中嵌入的字段，而不必提及`Point`：

```go
var cp ColoredPoint
cp.X = 1
fmt.Println(cp.Point.X) // "1"
cp.Point.Y = 2
fmt.Println(cp.Y) // "2"
```

对于**方法**也有类似的机制。我们可以使用`ColoredPoint`类型的接收器来调用嵌入的`Point`的方法，即使`ColoredPoint`没有声明任何方法：

```go
red := color.RGBA{255, 0, 0, 255}
blue := color.RGBA{0, 0, 255, 255}
var p = ColoredPoint{Point{1, 1}, red}
var q = ColoredPoint{Point{5, 4}, blue}
fmt.Println(p.Distance(q.Point)) // "5"
p.ScaleBy(2)
q.ScaleBy(2)
fmt.Println(p.Distance(q.Point)) // "10"
```

`Point`的方法被**提升**(promoted)到了`ColoredPoint`。通过这种方式，嵌入允许通过**组合**(composition)多个具有少量方法的简单类型来构建具有许多方法的复杂类型。

熟悉基于类的面向对象语言的读者可能会倾向于将`Point`视为`ColoredPoint`的基类，将二者之间的关系解释为`ColoredPoint` “是一个”(is a) `Point`。但这是错误的！注意上面的`Distance`调用，其形参类型为`Point`，而`q`是一个`ColoredPoint`。因此尽管`q`有`Point`类型的嵌入字段，也必须显式选择它。直接传递`q`是错误的：

```go
p.Distance(q) // compile error: cannot use q (ColoredPoint) as Point
```

也就是说`ColoredPoint`并不“是一个”`Point`，但“有一个”(has a) `Point`，并且还有两个从`Point`提升的方法。从实现的角度，嵌入字段会指示编译器生成额外的包装器方法，等价于：

```go
func (p ColoredPoint) Distance(q Point) float64 {
	return p.Point.Distance(q)
}

func (p *ColoredPoint) ScaleBy(factor float64) {
	p.Point.ScaleBy(factor)
}
```

当`Point.Distance`被第一个包装器方法调用时，其接收器值是`p.Point`而不是`p`。

注：换句话说，**Go的结构体嵌入描述的是类型之间的关联关系(has a)而不是继承关系(is a)**。

嵌入字段的类型也可能是指向命名类型的指针，在这种情况下，字段和方法是从被指向的对象间接提升的。这使我们可以共享公共结构并动态地改变对象之间的关系。下面的`ColoredPoint`声明嵌入了一个`*Point`：

```go
type ColoredPoint struct {
	*Point
	Color color.RGBA
}

p := ColoredPoint{&Point{1, 1}, red}
q := ColoredPoint{&Point{5, 4}, blue}
fmt.Println(p.Distance(*q.Point)) // "5"
q.Point = p.Point                 // p and q now share the same Point
p.ScaleBy(2)
fmt.Println(*p.Point, *q.Point) // "{2 2} {2 2}"
```

结构体类型可以有多个匿名字段。如果将`ColoredPoint`声明为

```go
type ColoredPoint struct {
	Point
	color.RGBA
}
```

那么该类型的值将具有`Point`的所有方法、`RGBA`的所有方法以及`ColoredPoint`直接声明的方法。当编译器将选择器`p.ScaleBy`解析为方法时，它首先查找`ColoredPoint`直接声明的名为`ScaleBy`的方法，然后是从`ColoredPoint`的嵌入字段提升的方法，然后是从`Point`和`RGBA`中的嵌入字段提升的方法，以此类推（注：即“层序遍历”）。如果选择器有歧义，即同一级有两个同名方法，则编译器会报错。

方法只能在命名类型（如`Point`）和其指针（如`*Point`）上声明。但多亏了嵌入，无名结构体类型也可能有方法，有时也很有用。

下面的技巧可以很好地说明。这个例子展示一个了简单的缓存，使用两个包级别变量实现，一个mutex（9.2节）和它保护的映射：

```go
var (
	mu      sync.Mutex // guards mapping
	mapping = make(map[string]string)
)

func Lookup(key string) string {
	mu.Lock()
	v := mapping[key]
	mu.Unlock()
	return v
}
```

下面的版本在功能上是等价的，但将两个相关变量组合在一个包级别变量`cache`中：

```go
var cache = struct {
	sync.Mutex
	mapping map[string]string
}{
	mapping: make(map[string]string),
}

func Lookup(key string) string {
	cache.Lock()
	v := cache.mapping[key]
	cache.Unlock()
	return v
}
```

新变量的名字`cache`更具表达性。并且由于其中嵌入了`sync.Mutex`字段，其`Lock`和`Unlock`方法被提升到无名结构体类型中，使我们能够用不言自明的语法锁定`cache`。

## 6.4 方法值和方法表达式
通常我们在同一个表达式中选择和调用方法，例如`p.Distance(q)`，但也可以将这两个操作分开。选择器`p.Distance`产生一个**方法值**(method value)，即将方法(`Point.Distance`)绑定到特定接收器值`p`的函数。调用该函数时只需要非接收器参数。

```go
p := Point{1, 2}
q := Point{4, 6}

distanceFromP := p.Distance        // method value
fmt.Println(distanceFromP(q))      // "5"
var origin Point                   // {0, 0}
fmt.Println(distanceFromP(origin)) // "2.23606797749979", √5

scaleP := p.ScaleBy // method value
scaleP(2)           // p becomes (2, 4)
scaleP(3)           //      then (6, 12)
scaleP(10)          //      then (60, 120)
```

注：`distanceFromP(q)`等价于`p.Distance(q)`

当API需要一个函数值，而客户端期望的行为是在某个特定接收器上调用方法时，方法值会很有用。例如，函数`time.AfterFunc`在指定的延迟后调用一个函数值。该程序在10秒后发射火箭：

```go
type Rocket struct { /* ... */ }
func (r *Rocket) Launch() { /* ... */ }

r := new(Rocket)
time.AfterFunc(10 * time.Second, func() { r.Launch() })
```

方法值语法更简短：

```go
time.AfterFunc(10 * time.Second, r.Launch)
```

与方法值相关的是**方法表达式**(method expression)。当调用方法时，与普通函数不同，我们必须使用选择器语法(`.`)指定接收器。方法表达式写作`T.f`或`(*T).f`（其中`T`是一个类型），会产生一个函数值，将第一个参数用作接收器，因此可以用常规方式调用。

```go
p := Point{1, 2}
q := Point{4, 6}

distance := Point.Distance   // method expression
fmt.Println(distance(p, q))  // "5"
fmt.Printf("%T\n", distance) // "func(Point, Point) float64"

scale := (*Point).ScaleBy
scale(&p, 2)
fmt.Println(p) // "{2 4}"
fmt.Printf("%T\n", scale) // "func(*Point, float64)"
```

注：`Point.Distance(p, q)`等价于`p.Distance(q)`

当你需要一个值来表示同一类型的多个方法，以便用多个不同的接收器调用所选的方法时，方法表达式会很有用。在以下示例中，变量`op`表示`Point`类型的`Add`或`Sub`方法，`Path.TranslateBy`为路径中的每个点调用它：

```go
type Point struct{ X, Y float64 }

func (p Point) Add(q Point) Point { return Point{p.X + q.X, p.Y + q.Y} }
func (p Point) Sub(q Point) Point { return Point{p.X - q.X, p.Y - q.Y} }

type Path []Point

func (path Path) TranslateBy(offset Point, add bool) {
	var op func(p, q Point) Point
	if add {
		op = Point.Add
	} else {
		op = Point.Sub
	}
	for i := range path {
		// Call either path[i].Add(offset) or path[i].Sub(offset).
		path[i] = op(path[i], offset)
	}
}
```

注：Go的方法值/表达式类似于Java的方法引用（见[《Java核心技术》笔记 卷I 第6章]({% post_url 2024-09-19-java-note-v1ch06-interfaces-lambda-expressions-and-inner-classes %}) 6.2.4节）和Python的绑定/未绑定方法（见[《Python基础教程》笔记 第7章]({% post_url 2024-01-24-python-note-ch07-more-abstraction %}) 7.2.3节、[《Python基础教程》笔记 第9章]({% post_url 2024-02-21-python-note-ch09-magic-methods-properties-and-iterators %}) 9.2.2节）。假设类型`C`具有方法`f`，`c`是该类型的值，各语言的对应语法如下表所示。

| 语言 | 方法值 | 方法表达式 |
| --- | --- | --- |
| Go | `c.f`<br>等价于`func(args) { c.f(args) }` |`C.f`<br>等价于`func(c C, args) { c.f(args) }` |
| Java | `c::f`<br>等价于`args -> c.f(args)` | `C::f`<br>等价于`(c, args) -> c.f(args)` |
| Python | `c.f`<br>等价于`lambda args: c.f(args)` | `C.f`<br>等价于`lambda c, args: c.f(args)` |

## 6.5 示例：位向量类型
在Go中，集合通常实现为`map[T]bool`，其中`T`是元素类型。由映射表示的集合非常灵活，但对于某些问题，专门的表示可能会超越它。例如，在数据流分析领域，元素是小的非负整数，集合包含很多元素，并且集合操作（如并集和交集）很常见，在这种情况下**位向量**(bit vector)是一种理想的选择。

位向量实现为一个无符号整数（称为“字”(word)）的切片，其中每一位都表示集合中的一个元素。如果第i位被置为1，则集合包含i。下面的程序展示了简单的位向量类型，有三个方法：

[gopl.io/ch6/intset](https://github.com/ZZy979/gopl.io/blob/main/ch6/intset/intset.go)

由于每个字有64位，为了定位`x`对应的位，我们使用商`x/64`作为字索引、余数`x%64`作为该字内的位索引。`UnionWith`操作使用按位或(OR)运算符`|`一次计算64个元素的并集。（我们将在练习6.5中再次讨论64位字的选择。）

这个实现缺少很多必要的特性，其中一些作为练习。为了能够将`IntSet`打印为字符串，我们给它添加了`String`方法，就像2.5节中的`Celsius`那样。

注意这个`String`方法与3.5.4节`printints`示例中`intsToString`的相似性，`bytes.Buffer`经常在`String`方法中以这种方式使用。`fmt`包会特殊对待具有`String`方法的类型——会调用其`String`方法，而不是打印值的原始表示（在这里是结构体），这样可以让复杂类型的值以用户友好的方式展示。这种机制依赖于接口和类型断言，将在第7章解释。

下面演示了`IntSet`的用法：

```go
var x, y IntSet
x.Add(1)
x.Add(144)
x.Add(9)
fmt.Println(x.String()) // "{1 9 144}"

y.Add(9)
y.Add(42)
fmt.Println(y.String()) // "{9 42}"

x.UnionWith(&y)
fmt.Println(x.String()) // "{1 9 42 144}"

fmt.Println(x.Has(9), x.Has(123)) // "true false"
```

注意：我们将`String`和`Has`声明为指针类型`*IntSet`的方法不是出于必要，而是为了与另外两个方法保持一致。因此，`IntSet`值没有`String`方法，偶尔会导致这样的意外结果：

```go
fmt.Println(&x)         // "{1 9 42 144}"
fmt.Println(x.String()) // "{1 9 42 144}"
fmt.Println(x)          // "{[4398046511618 0 65536]}"
```

第一个语句打印一个`*IntSet`值，它有`String`方法。第二个语句对`IntSet`变量调用`String`，编译器隐式插入`&`操作，得到的指针有`String`方法。但在第三个语句中，因为`IntSet`值没有`String`方法，`fmt.Println`会打印结构体的表示，因此不能忘记`&`运算符。将`String`声明为`IntSet`而不是`*IntSet`的方法可能是一个好主意，但这需要具体问题具体分析。

练习6.1 实现以下方法：

```go
func (*IntSet) Len() int      // return the number of elements
func (*IntSet) Remove(x int)  // remove x from the set
func (*IntSet) Clear()        // remove all elements from the set
func (*IntSet) Copy() *IntSet // return a copy of the set
```

练习6.2 定义一个变参方法`(*IntSet).AddAll(...int)`，允许添加多个值，例如`s.AddAll(1, 2, 3)`。

练习6.3 `UnionWith`计算两个集合的并集。为其他集合操作实现对应的方法：交集`IntersectWith`、差集`DifferenceWith`和对称差`SymmetricDifference`。

练习6.4 添加一个方法`Elems`，返回一个包含集合元素的切片。

练习6.5 `IntSet`使用的字类型是`uint64`，但在32位平台上64位算术可能不高效。修改程序，使用`uint`类型，这是平台最高效的无符号整数类型。定义一个常量保存`uint`的有效大小，32或64。为此可以使用表达式`32 << (^uint(0) >> 63)`。

## 6.6 封装
**封装**(encapsulation)是指一个对象的变量或方法对客户端是无法访问的。封装有时也叫做**信息隐藏**，是面向对象编程的一个关键方面。

Go只有一种控制可见性的机制：首字母大写的标识符是从定义的包中导出的，否则是未导出的。该机制适用于包成员（如类型和函数），也适用于结构体字段和类型的方法。因此，要封装一个对象，必须将其定义为结构体。

这就是上一节的`IntSet`类型声明为结构体类型的原因，尽管它只有一个字段：

```go
type IntSet struct {
	words []uint64
}
```

假设将其定义为切片类型，这需要把方法中的`s.words`替换为`*s`：

```go
type IntSet []uint64
```

尽管这个版本在本质上是等价的，但它允许其他包的客户端直接读取和修改切片。换句话说，表达式`*s`可以在任何包中使用，但`s.words`只能出现在定义`IntSet`的包中。

这种基于名字的机制的另一个结果是：**封装的最小单元是包**，而不是类型（像许多其他语言一样）。一个结构体类型的字段对同一个包中的所有代码都是可见的，无论代码出现在函数还是方法中。

封装有三个好处。首先，由于客户端不能直接修改对象的变量，要弄懂这些变量可能的值需要检查的代码更少（仅限于包内）。

第二，隐藏实现细节可以防止客户端依赖于可能变化的特性，这给了设计者更大的自由，可以在不破坏API兼容性的情况下改进实现方式。

例如，考虑`bytes.Buffer`类型。它经常用于累加非常短的字符串，因此在对象中预留一点额外空间以避免频繁分配内存是一种有益的优化。由于`Buffer`是一个结构体类型，这些空间采用一个`[64]byte`类型的未导出字段。因此添加该字段时，`bytes`包外的客户端除了性能提升以外感知不到任何变化。`Buffer`及其`Grow`方法如下所示，为简单起见做了简化：

```go
type Buffer struct {
	buf     []byte
	initial [64]byte
	/* ... */
}

// Grow expands the buffer's capacity, if necessary,
// to guarantee space for another n bytes. [...]
func (b *Buffer) Grow(n int) {
	if b.buf == nil {
		b.buf = b.initial[:0] // use preallocated space initially
	}
	if len(b.buf)+n > cap(b.buf) {
		buf := make([]byte, b.Len(), 2*cap(b.buf) + n)
		copy(buf, b.buf)
		b.buf = buf
	}
}
```

封装的第三个也是最重要的好处，是可以防止客户端随意修改对象的变量。因为对象的变量只能被同一包中的函数修改，包的作者可以确保所有函数都能维持对象的内部不变式。例如，下面的`Counter`类型允许客户端递增计数器或将其重置为零，但不能将其设置为任意值：

```go
type Counter struct { n int }

func (c *Counter) N() int     { return c.n }
func (c *Counter) Increment() { c.n++ }
func (c *Counter) Reset()     { c.n = 0 }
```

注：对于`Counter`类型，不变式可以是“`n`的值等于自初始化或上次`Reset`之后调用`Increment`的次数”。

仅用于访问或设置类型内部值的函数称为**getter**和**setter**，例如下面的`log.Logger`类型的方法。

```go
package log

type Logger struct {
	flags  int
	prefix string
	// ...
}

func (l *Logger) Flags() int
func (l *Logger) SetFlags(flag int)
func (l *Logger) Prefix() string
func (l *Logger) SetPrefix(prefix string)
```

但是，在命名getter方法时，通常省略`Get`前缀。这种简洁性偏好不仅适用于字段访问器，可以扩展到所有方法，包括其他冗余前缀，如`Fetch`、`Find`和`Lookup`。

Go的编码风格不禁止导出字段。当然，一旦导出一个字段，就无法在保证API兼容的情况下取消导出，因此最初的选择应该经过深思熟虑，并且应该考虑到不变式的复杂性、未来变化的可能性以及受变化影响的客户端代码的数量。

封装并不总是可取的。例如，`time.Duration`透露了其表示为`int64`纳秒数，使得我们可以对其使用所有常规算术和比较操作，甚至可以定义这种类型的常量：

```go
const day = 24 * time.Hour
fmt.Println(day.Seconds()) // "86400"
```

另一个例子是，将`IntSet`与本章开头的`geometry.Path`类型进行对比。`Path`被定义为一个切片类型，允许客户端使用切片字面值语法构造实例、使用range循环进行遍历等等，而这些操作对`IntSet`的客户端是禁止的。

这里的关键区别在于：`geometry.Path`本质上就是一系列点，并且预计不会向其添加新字段，因此`geometry`包透露`Path`是一个切片是合理的。相比之下，`IntSet`只是碰巧表示为`[]uint64`切片。它也可以表示为`[]uint`，或者对于稀疏或非常小的集合采用完全不同的表示，并且可能添加额外字段来记录集合中的元素数量。由于这些原因，`IntSet`应该是不透明的。

在本章中，我们学习了如何将方法与命名类型关联，以及如何调用这些方法。尽管方法对于面向对象编程至关重要，但只是拼图的一半。为了完成它，还需要接口，这是下一章的主题。
