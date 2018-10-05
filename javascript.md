#### 等号比较

第一种是`==`比较，它会自动转换数据类型再比较，很多时候，会得到非常诡异的结果；

第二种是`===`比较，它不会自动转换数据类型，如果数据类型不一致，返回`false`，如果一致，再比较。



`NaN`这个特殊的Number与所有其他值都不相等，包括它自己 

```
NaN === NaN; // false
```



唯一能判断`NaN`的方法是通过`isNaN()`函数：

```
isNaN(NaN); // true
```



最后要注意浮点数的相等比较：

```
1 / 3 === (1 - 2 / 3); // false
```

这不是JavaScript的设计缺陷。浮点数在运算过程中会产生误差，因为计算机无法精确表示无限循环小数。要比较两个浮点数是否相等，只能计算它们之差的绝对值，看是否小于某个阈值：

```
Math.abs(1 / 3 - (1 - 2 / 3)) < 0.0000001; // true
```



#### null和undefined

大多数情况下，我们都应该用`null`。`undefined`仅仅在判断函数参数是否传递的情况下有用。 



#### strict模式

在strict模式下运行的JavaScript代码，强制通过`var`申明变量 

启用strict模式的方法是在JavaScript代码的第一行写上：

```
'use strict';
```



#### 判断是否拥有属性

`in` 和 `hasOwnProperty() ` 

in为true可能是继承了父类的属性， `hasOwnProperty() ` 是自己的属性

```js
var xiaoming = {
    name: '小明'
};
'name' in xiaoming; // true
'grade' in xiaoming; // false
'toString' in xiaoming; // true
xiaoming.hasOwnProperty('name'); // true
xiaoming.hasOwnProperty('toString'); // false
```

#### for ... of

遍历iterable的值 Array/Set/Map

for ... in 遍历的是键  可能会遍历到额外的属性

```js
var a = ['A', 'B', 'C'];
a.name = 'Hello';
for (var x in a) {
    console.log(x); // '0', '1', '2', 'name'
}
```

#### 变量提升

提升整个函数的声明语句到最前面 但不会提升赋值，即声明前可以使用，但值为undefined

因此要把函数内所有变量的声明写在最前面

#### 局部作用域

var 变量作用于是函数

let变量作用域是代码块（ES6）

#### 常量（ES6）

const 块级作用域

#### 函数调用 

可以传入任意个参数

传入多的被忽略，少的默认undefined

#### arguments参数

另外隐含的arguments参数是所有传入参数列表

#### rest参数（ES6）

```js
function foo(a, b, ...rest) {
    console.log('a = ' + a);
    console.log('b = ' + b);
    console.log(rest);
}
```

#### 解构赋值

有些时候，如果变量已经被声明了，再次赋值的时候，正确的写法也会报语法错误：

```js
// 声明变量:
var x, y;
// 解构赋值:
{x, y} = { name: '小明', x: 100, y: 200};
// 语法错误: Uncaught SyntaxError: Unexpected token =
```

这是因为JavaScript引擎把`{`开头的语句当作了块处理，于是`=`不再合法。解决方法是用小括号括起来：

```
({x, y} = { name: '小明', x: 100, y: 200});
```



交换两个变量

```js
var x=1, y=2;
[x, y] = [y, x]
```

如果一个函数接收一个对象作为参数，那么，可以使用解构直接把对象的属性绑定到变量中。例如，下面的函数可以快速创建一个`Date`对象：

```javascript
function buildDate({year, month, day, hour=0, minute=0, second=0}) {
    return new Date(year + '-' + month + '-' + day + ' ' + hour + ':' + minute + ':' + second);
}
```

#### this（大坑）

必须用 对象.方法 调用 才能指向对象，否则：

- 非严格模式，this指向-全局变量window
- 严格模式，this指向undefined

this必须是直接在方法内，不能是内部嵌套的函数

#### apply与call

第一个参数是this指向的对象

apply把剩下的参数打包，call则依次传入

#### map和parseInt

map传递三个参数 value, index, array

parseInt接收两个参数 string, radix

所以直接用arr.map(parseInt)不能正确地把arr中的字符串转化为整数，而应该

```js
arr.map(function(x){return parseInt(x);})
```

#### 包装对象

```js
new String('123') === String('123') // false 前面是包装对象，后面不是包装对象，而是类型转换
```

number调用toString方法：

```js
123..toString(); // '123', 注意是两个点！
(123).toString(); // '123'
```

#### Json

- 序列化`JSON.stringify`

  第一个参数是对象，

  第二个参数可以传入Array，只输出指定的属性；也可以传入一个函数，每一个键的值都会被函数处理(包括嵌套的值)

  对象可以定义 `toJSON` 方法，直接返回json应该序列化的对象

- 反序列化 `JSON.parse()`

  第一个参数是JSON字符串

  第二个参数是函数，接收键和值，返回修改后的值

#### 面向对象

##### 原型

`var s = Object.create(Student)` Student是一个对象 以一个对象为原型创建一个新对象，相当于继承，但新对象没有属性。调用属性的时候从向上找到其原型的属性。



##### 构造函数

普通函数用new即返回一个对象，该函数即为构造函数。构造函数首字母大写。

方法声明在prototype中

```js
function Student(name) {
    this.name = name;
}

Student.prototype.hello = function () {
    alert('Hello, ' + this.name + '!');
};
```

##### 原型继承

创建一个原型对象来桥接

![js-proto-extend](https://cdn.liaoxuefeng.com/cdn/files/attachments/001439872160923ca15925ec79f4692a98404ddb2ed5503000/l)

```js
function inherits(Child, Parent) {
    var F = function () {};
    F.prototype = Parent.prototype;
    Child.prototype = new F();
    Child.prototype.constructor = Child;
}
```

##### class继承（ES6）

写法类似于java 

与原型继承效果一样 只是写法简便了 

```js
class PrimaryStudent extends Student {
    constructor(name, grade) {
        super(name); // 记得用super调用父类的构造方法!
        this.grade = grade;
    }

    myGrade() {
        alert('I am at grade ' + this.grade);
    }
}
```



#### Promise

```js
new Promise(function(resolve, reject) {
    if (...) {
        resolve('ok')
    } else {
        reject('error')
    }
}).then(function (result) {
    console.log('成功：' + result);
}).catch(function (reason) {
    console.log('失败：' + reason);
});
```