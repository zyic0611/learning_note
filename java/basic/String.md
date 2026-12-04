# String

**String 不可变，说的是对象内容不变，引用变量仍然可以指向另一个对象。**

```java
String s = "Hello";
s = s + " World";
System.out.println(s); // Hello World
```

原来的 `"Hello"` 没有被修改，拼接得到新的字符串，`s` 改为指向结果。

## 为什么设计成不可变

字符串经常作为配置、路径和 Map 的 key。如果内容能被别人改掉，传给方法的参数或哈希键就会在使用过程中变样。不可变让字符串可以安全共享，也让字符串常量池复用和哈希值缓存更容易实现。

多个线程可以安全读取同一个 String 对象，但共享的引用变量如果要在不同线程间更新，仍然需要解决可见性问题。

## 字面量、new 和常量池

```java
String s1 = "Java";
String s2 = "Java";
String s3 = new String("Java");

System.out.println(s1 == s2);      // true
System.out.println(s1 == s3);      // false
System.out.println(s1.equals(s3)); // true
```

字面量引用的是驻留字符串，相同内容的字面量可以复用同一个对象。`new String(...)` 在语义上创建不同的 String 对象，所以内容相等也不代表引用相等。

“这一行创建几个对象”要看字面量之前是否已驻留，不能固定回答两个；底层字符存储也可能共享。JDK 9 起 String 的常见实现用 `byte[]` 加编码标记，不再总是 `char[]`。

## 拼接什么时候能复用

```java
String c = "HelloWorld";
String d = "Hello" + "World";
System.out.println(c == d); // true，常量表达式在编译期合并

String a = "Hello";
String b = "World";
String e = a + b;
System.out.println(c == e); // false，运行期拼接结果不是驻留字面量
```

如果变量是符合条件的 `final` 编译期常量，也可以参与常量折叠。普通变量不属于这类常量，不能只根据当前赋的值判断引用相等。

JDK 8 的常见编译方式把拼接转成 `StringBuilder`；JDK 9 起通常用 `invokedynamic`，具体策略交给运行时。**记住语义即可，不要把某一版编译器的实现当成所有版本都固定的步骤。**

## StringBuilder 和 StringBuffer

循环里反复 `s = s + part`，每次都要得到包含已有前缀的新结果，长字符串会带来大量复制。单线程累积内容可以用 `StringBuilder.append()`，它维护可变缓冲区，容量不足时再扩容，最后 `toString()` 得到 String。

`StringBuilder` 不保证线程安全。`StringBuffer` 对主要操作做同步，但多次调用组成的业务动作仍可能需要额外同步。局部拼接通常直接用 StringBuilder。

## intern 的作用和代价

`intern()` 返回内容相同的驻留字符串：池里有就返回已有对象，没有就建立驻留关系。**调用不会修改原变量，想复用返回值需要接住它。**

```java
String province = rs.getString("province");
if (province != null) {
    province = province.intern();
}
```

数据库读出的省份名称如果大量重复，驻留有机会减少长期保留的重复字符串。收益取决于重复率、对象生命周期和已有引用，读出的临时对象也不是调用完就马上回收。

驻留本身有查找和维护成本。低重复率或数量不受控的数据不适合随意 `intern()`，也可以使用业务范围内的字典复用。
