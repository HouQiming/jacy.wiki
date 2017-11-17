[和C的接口](cn_c_interface)

[和JS的接口](cn_js_interface)

[跨平台问题](cn_cross_platform)

[类指针操作：把一个数组中的一段当作另一种类型来用](cn_pointer_like)

### 常见坑

在这种形式的`for`循环里：
```javascript
for i=0:n-1
```
`i`的类型会变成`iptr`而非`int`。如果把`i`传给某个函数的`int`类型参数的话，需要强转成`int(i)`，例如：
```javascript
auto LoadSomethingByIntIndex(int a)
    //...

for i=0:n-1
    LoadSomethingByIntIndex(int(i))
```

在赋值前使用不能优化成常量的变量的时候，变量的值会是0值（0，0.0或NULL），比如：
```javascript
Writeln(a)
a=new string
```
会输出NULL。

但对于能优化成常量的变量，不管赋值前后，值都是那个常量，比如：
```javascript
Writeln(a)
a=42
Writeln(a)
```
会输出两个42。
