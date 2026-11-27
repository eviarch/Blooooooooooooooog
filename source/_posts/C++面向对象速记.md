---
title: Cpp 面向对象速记：继承访问权限、虚函数与虚继承
date: 2026-11-18 18:20:00
updated: 2026-11-27 19:20:01
permalink: /2026/11/18/cpp-object-oriented-notes/
tags: ["Cpp", "Object-Oriented", "Inheritance", "Virtual Function"]
categories: ["Programming", "Cpp"]
thumbnail: "/post_images/Cpp面向对象速记/thumbnail.png"
---

C++ 中 `virtual` 这个词出现在多个不同语境中：

- 虚函数：实现运行时多态；
- 虚析构函数：保证通过基类指针删除派生类对象时能正确析构；
- 虚继承：解决菱形继承中的基类重复问题。

它们共享同一个关键字，但解决的问题并不相同。本文从继承访问权限开始，梳理这几组容易混淆的概念。

## 一、继承方式改变的是访问权限

假设有一个基类：

```cpp
class Base {
public:
    int public_member;

protected:
    int protected_member;

private:
    int private_member;
};
```

三种继承方式的效果如下：

| 基类中的成员 | `public` 继承 | `protected` 继承 | `private` 继承 |
| --- | --- | --- | --- |
| `public` 成员 | `public` | `protected` | `private` |
| `protected` 成员 | `protected` | `protected` | `private` |
| `private` 成员 | 不可直接访问 | 不可直接访问 | 不可直接访问 |

对应写法：

```cpp
class PublicDerived : public Base {
};

class ProtectedDerived : protected Base {
};

class PrivateDerived : private Base {
};
```

这里需要区分两件事：

1. **基类成员本身在基类中的访问级别**；
2. **派生类继承后，这些成员在派生类中的访问级别**。

继承方式只能收紧访问权限，不能让基类中的 `private` 成员变得可访问。

`private` 成员虽然不能被派生类直接访问，但它仍然属于基类子对象的一部分。派生类可以通过基类提供的公有或受保护接口间接使用它。

### 使用建议

- `public` 继承最常用，表示“派生类是一种基类”，即通常所说的 `is-a` 关系。
- `protected` 继承和 `private` 继承表示“基于基类实现”，更接近 `is-implemented-in-terms-of`。
- 如果只是想复用实现，组合通常比 `protected` 或 `private` 继承更清晰。
- `class` 的默认继承方式是 `private`，`struct` 的默认继承方式是 `public`。

## 二、虚函数与运行时多态

普通成员函数在编译期根据静态类型决定调用哪个版本；虚函数则可以通过基类指针或引用，在运行时调用实际对象类型对应的版本。

### 一个完整例子

```cpp
#include <iostream>
#include <vector>

class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;
};

class Square : public Shape {
public:
    explicit Square(double side) : side_(side) {
    }

    double area() const override {
        return side_ * side_;
    }

private:
    double side_;
};

class Circle : public Shape {
public:
    explicit Circle(double radius) : radius_(radius) {
    }

    double area() const override {
        return 3.141592653589793 * radius_ * radius_;
    }

private:
    double radius_;
};

int main() {
    std::vector<Shape *> shapes;
    shapes.push_back(new Square(2.0));
    shapes.push_back(new Circle(1.0));

    for (const Shape *shape : shapes) {
        std::cout << shape->area() << '\n';
    }

    for (Shape *shape : shapes) {
        delete shape;
    }

    return 0;
}
```

这里的 `shape->area()` 会根据指针实际指向的对象类型调用 `Square::area()` 或 `Circle::area()`，而不是统一调用 `Shape::area()`。

### 为什么基类析构函数要写成虚函数

如果通过基类指针删除派生类对象：

```cpp
Shape *shape = new Square(2.0);
delete shape;
```

而基类析构函数不是虚函数，那么只删除基类部分，派生类部分可能无法正确析构，从而造成资源泄漏或未定义行为。

因此，只要一个类准备作为多态基类使用，就应提供虚析构函数：

```cpp
virtual ~Shape() = default;
```

注意：一个类含有虚函数，并不意味着它的析构函数会自动变成虚函数，仍需要显式声明。

### `override` 的作用

```cpp
class Square : public Shape {
public:
    double area() const override;
};
```

`override` 不会改变函数行为，它的价值在于让编译器检查派生类函数是否确实覆盖了基类虚函数。

如果参数列表、常量性等细节写错，编译器会直接报错，而不是悄悄定义出一个新函数。

派生类覆盖虚函数时不必再次写 `virtual`，因为虚函数属性会沿继承链保留；不过写上也不会错。现代 C++ 更推荐使用 `override` 明确表达意图。

## 三、纯虚函数与抽象类

纯虚函数使用 `= 0` 声明：

```cpp
class Shape {
public:
    virtual double area() const = 0;
};
```

包含纯虚函数的类是抽象类，不能直接创建对象：

```cpp
// Shape shape;  // 错误：抽象类不能实例化
```

只有所有纯虚函数都被具体派生类覆盖之后，派生类才能实例化。如果派生类没有覆盖某个纯虚函数，那么派生类仍然是抽象类。

### 常见误解：纯虚函数必须提供实现吗

不必须。

纯虚函数可以只有声明：

```cpp
virtual void print() const = 0;
```

也可以额外提供定义：

```cpp
void Base::print() const {
    // 可选实现
}
```

即使提供了定义，只要函数仍以 `= 0` 声明，所在类依然是抽象类，具体派生类仍然必须覆盖它。

派生类在需要时也可以显式调用基类版本：

```cpp
void Derived::print() const {
    Base::print();
}
```

因此，更准确的说法是：

- 纯虚函数使类成为抽象类；
- 纯虚函数可以没有实现，也可以有实现；
- 具体派生类必须覆盖所有纯虚函数，除非派生类本身仍然是抽象类。

## 四、虚继承与菱形继承

虚继承中的 `virtual` 和虚函数没有直接关系。

它主要用来解决菱形继承中的基类重复问题。

### 一个菱形继承结构

```text
        Person
        /    \
   Student  Teacher
        \    /
 TeachingAssistant
```

如果 `Student` 和 `Teacher` 都普通继承 `Person`，那么 `TeachingAssistant` 中会包含两份 `Person` 子对象，访问 `Person` 的成员时也可能产生歧义。

使用虚继承后，两条继承路径共享同一个 `Person` 子对象：

```cpp
#include <iostream>
#include <string>

class Person {
public:
    explicit Person(const std::string &name) : name_(name) {
    }

    const std::string &name() const {
        return name_;
    }

private:
    std::string name_;
};

class Student : virtual public Person {
public:
    explicit Student(const std::string &name) : Person(name) {
    }
};

class Teacher : virtual public Person {
public:
    explicit Teacher(const std::string &name) : Person(name) {
    }
};

class TeachingAssistant : public Student, public Teacher {
public:
    explicit TeachingAssistant(const std::string &name)
        : Person(name), Student(name), Teacher(name) {
    }
};

int main() {
    TeachingAssistant assistant("Ada");
    std::cout << assistant.name() << '\n';
    return 0;
}
```

这里 `TeachingAssistant` 中只有一份 `Person`，调用 `assistant.name()` 不存在二义性。

### 谁负责初始化虚基类

在虚继承体系中，虚基类由最派生类负责初始化。

在上面的例子中，虽然 `Student` 和 `Teacher` 的构造函数都写了 `Person(name)`，但真正构造 `TeachingAssistant` 时，最终负责初始化 `Person` 的是 `TeachingAssistant` 自己：

```cpp
TeachingAssistant(const std::string &name)
    : Person(name), Student(name), Teacher(name) {
}
```

如果最派生类没有直接初始化虚基类，编译器会尝试调用虚基类的默认构造函数。

### 不要混淆虚继承和虚函数

| 概念 | 解决的问题 |
| --- | --- |
| 虚函数 | 通过基类接口调用派生类实现 |
| 虚析构函数 | 正确销毁多态对象 |
| 虚继承 | 让多条继承路径共享同一个虚基类子对象 |

## 五、常见误区汇总

| 说法 | 实际情况 |
| --- | --- |
| “纯虚函数必须提供实现” | 不必须；可以提供，也可以完全不提供 |
| “只要有虚函数，析构函数就自动是虚函数” | 不会自动变虚，需要显式声明 |
| “虚继承会让普通函数变成虚函数” | 不会，虚继承只影响基类子对象的共享方式 |
| “派生类覆盖虚函数时必须再写 `virtual`” | 不必须，推荐写 `override` 做检查 |
| “继承方式能访问基类 `private` 成员” | 不能，派生类只能通过基类接口间接访问 |
| “`protected` 继承和 `public` 继承对派生类内部没有区别” | 有区别，继承后成员在派生类中的访问级别不同 |

## 小结

可以把本文内容压缩成四句话：

1. 继承方式决定基类成员在派生类中的访问级别。
2. 虚函数让基类指针或引用在运行时调用正确的派生类实现。
3. 纯虚函数定义抽象接口，具体派生类必须完成实现。
4. 虚继承用于共享虚基类子对象，和函数动态绑定是两件不同的事。

理解这些概念时，最重要的不是记住语法，而是分清它们各自解决的问题。
