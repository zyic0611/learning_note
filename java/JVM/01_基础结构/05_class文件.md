# class 文件

## 先定位：class 文件是什么

class 文件是 JVM 能识别的二进制格式，描述一个类或接口的全部信息：版本、常量池、访问标志、字段、方法、字节码和属性。

**JVM 只认 class 文件格式**，不关心它是不是 javac 从 Java 源码编译来的。Kotlin、Scala 等语言只要编译成 class 文件，也能运行在 JVM 上，这就是 JVM 跨语言的基础。

## 一个 class 文件长什么样

按 JVM 规范，class 文件是一串紧凑的二进制数据，顺序固定：

| 部分 | 作用 |
|---|---|
| 魔数 magic | 固定 `0xCAFEBABE`，标识这是 class 文件 |
| 版本号 minor/major | 编译产物的 class 文件版本，如 JDK 8 = 52、JDK 17 = 61 |
| 常量池 constant_pool | 字面量 + 类、字段、方法的符号引用，其他部分通过下标引用它 |
| 访问标志 access_flags | public、final、abstract、interface、enum 等 |
| 类信息 this_class / super_class / interfaces | 当前类、父类、实现的接口，都存常量池下标 |
| 字段表 fields | 字段的访问标志、名字、描述符和属性 |
| 方法表 methods | 方法的访问标志、名字、描述符和属性，核心是 `Code` 属性 |
| 属性表 attributes | 可扩展的附加信息：`Code`、`ConstantValue`、`LineNumberTable`、`Signature` 等 |

## 魔数和版本号

- 开头 4 个字节是魔数 `0xCAFEBABE`，JVM 加载时用它确认文件格式。
- 接着是 minor version 和 major version，各 2 字节。**高版本编译出的 class 文件不能被低版本 JVM 加载**，会抛 `UnsupportedClassVersionError`。例如 JDK 8 编译出来 major 是 52，JDK 17 是 61。

## 常量池：class 文件里最重要的部分

常量池存两类东西：

- **字面量**：数值、字符串等，如 `CONSTANT_Integer`、`CONSTANT_Float`、`CONSTANT_Long`、`CONSTANT_Double`、`CONSTANT_String`、`CONSTANT_Utf8`。
- **符号引用**：类、接口、字段、方法的名字和描述符，如 `CONSTANT_Class`、`CONSTANT_Fieldref`、`CONSTANT_Methodref`、`CONSTANT_InterfaceMethodref`、`CONSTANT_NameAndType`。

几个要点：

- 常量池下标从 **1** 开始，0 表示“不引用任何常量”；`constant_pool_count` 等于表项数 + 1。
- `long` 和 `double` 占 **2 个表项**，计数时算两次。
- 类、字段、方法、属性里凡是出现名字的地方，存的都是常量池下标，不重复存字符串。
- 字节码里的方法调用、字段访问用的也是常量池里的**符号引用**，运行时才解析成直接引用，见 [动态链接深入](04_动态链接深入.md)。
- class 文件里的常量池是静态的；类加载后会在方法区（JDK 8 起是元空间）生成**运行时常量池**，见 [常量池体系](07_常量池体系.md)。

## 描述符：类型和签名怎么表示

字段和方法的类型用描述符表示：`B` byte、`C` char、`S` short、`I` int、`J` long、`F` float、`D` double、`Z` boolean、`V` void；对象用 `L全限定名;`，数组在前面加 `[`。

方法描述符 = `(参数列表)返回值`：

- `String getName(int id)` → `(I)Ljava/lang/String;`
- `void main(String[] args)` → `([Ljava/lang/String;)V`
- `long add(long a, long b)` → `(JJ)J`

## 字段和方法

**字段表**：每个字段记录访问标志、名字（常量池下标）、描述符（常量池下标）和属性。`static final` 的基本类型或 String 常量可能带 `ConstantValue` 属性。

**方法表**：每个方法记录访问标志、名字、描述符和属性，最重要的属性是 **`Code`**：

- `max_stack`：操作数栈最大深度；
- `max_locals`：局部变量表大小（slot 数）；
- `code[]`：字节码指令；
- `exception_table`：异常处理表（try-catch 的字节码表示）；
- 其他属性：`LineNumberTable`（字节码偏移 → 源码行号）、`LocalVariableTable`（局部变量调试信息）、`StackMapTable`（类型检查用，加速字节码校验）等。

抽象方法和 native 方法没有方法体，所以**没有 `Code` 属性**。

## 属性表：可扩展的附加信息

属性表是 class 文件可扩展的地方，统一格式是：属性名（常量池下标）+ 长度 + 内容。常见属性：

| 属性 | 挂在哪里 | 作用 |
|---|---|---|
| `Code` | 方法 | 方法体：字节码、max_stack、max_locals、异常表 |
| `ConstantValue` | 字段 | static final 常量的值 |
| `LineNumberTable` | Code 内 | 字节码位置对应的源码行号 |
| `LocalVariableTable` | Code 内 | 局部变量的名字、类型、作用域（调试用） |
| `StackMapTable` | Code 内 | 类型检查用的栈映射帧 |
| `Signature` | 类/字段/方法 | 保留泛型签名信息，反射可以拿到 |
| `SourceFile` | 类 | 源文件名 |
| `Exceptions` | 方法 | throws 声明的受检异常 |

## 两个特殊方法名

- **`<init>`**：实例构造器，对应 Java 的构造方法；必须调用父类构造器 `super()` 或本类其他构造器 `this()`。
- **`<clinit>`**：类初始化方法，由编译器把静态字段的显式赋值和静态代码块合并生成，类初始化时执行一次；接口也可以有 `<clinit>`，只做字段初始化。
- 编译期常量（`static final` 基本类型或 String）可能通过 `ConstantValue` 属性赋值，不写进 `<clinit>`。

## 常见字节码指令

| 类别 | 指令 |
|---|---|
| 加载/存储 | `iload`/`istore`、`aload`/`astore` 等 |
| 运算 | `iadd`、`isub`、`imul`、`idiv` 等 |
| 类型转换 | `i2l`、`l2i` 等 |
| 对象创建/访问 | `new`、`newarray`、`getfield`、`putfield`、`getstatic`、`putstatic` |
| 方法调用 | `invokevirtual`（虚方法）、`invokespecial`（构造器/私有/父类）、`invokestatic`（静态）、`invokeinterface`（接口）、`invokedynamic`（动态调用，Lambda 用） |
| 控制流 | `ifeq`、`goto`、`ireturn`、`areturn`、`return` 等 |
| 同步 | `monitorenter`、`monitorexit`（synchronized 代码块） |
| 异常 | `athrow` |

## 怎么查看 class 文件

- `javap -v -p Xxx.class`：看版本、常量池、访问标志、字段、方法和 Code 属性。
- `javap -c Xxx.class`：看反编译后的字节码指令。
- `xxd Xxx.class | head`：看十六进制，开头是 `cafe babe`。
- IDE 插件 jclasslib 可以可视化查看。

## 面试常追问

- **class 文件包含哪些部分？** 魔数、版本号、常量池、访问标志、类/父类/接口、字段、方法、属性。
- **魔数是多少？为什么需要？** `0xCAFEBABE`，JVM 加载时用它识别 class 文件格式。
- **版本号有什么用？** major 对应 JDK 版本（JDK 8 = 52、JDK 17 = 61）；高版本 class 不能被低版本 JVM 加载，会报 `UnsupportedClassVersionError`。
- **常量池里有什么？** 字面量（数字、字符串等）和符号引用（类、字段、方法的名字 + 描述符）。
- **为什么说 JVM 跨语言？** JVM 只认 class 文件格式，任何语言只要能编译成 class 文件都能在 JVM 上运行。
- **`Code` 属性里有什么？** `max_stack`、`max_locals`、字节码 `code[]`、异常表 `exception_table` 及其他属性。
- **为什么抽象方法没有 Code 属性？** 抽象方法只有声明没有方法体。
- **`<init>` 和 `<clinit>` 区别？** `<init>` 是实例构造器，创建对象时调用；`<clinit>` 是类初始化方法，由静态字段赋值和静态代码块合并生成，类初始化时执行一次。
- **泛型信息在 class 文件里吗？** 字节码层面泛型被擦除，但 `Signature` 属性保留泛型签名，反射可以拿到。
- **`invokedynamic` 是干什么的？** JDK 7 引入的动态调用指令，Lambda 和动态语言用它在运行时决定调用目标。

## 面试怎么答

问“说说 class 文件的结构”，按这条线答：

1. **定位**：JVM 能识别的二进制格式，描述一个类的全部信息；JVM 只认 class 文件，所以支持多语言。
2. **结构**：魔数 `0xCAFEBABE` → 版本号 → 常量池 → 访问标志 → 类/父类/接口 → 字段表 → 方法表 → 属性表。
3. **常量池**：字面量 + 符号引用（类、字段、方法的名字和描述符），其他部分通过下标引用；运行时解析成直接引用。
4. **方法**：方法表核心是 `Code` 属性，含 `max_stack`、`max_locals`、字节码和异常表；抽象方法和 native 方法没有 Code。
5. **特殊点**：`<init>` 构造器、`<clinit>` 类初始化；属性表可扩展（`ConstantValue`、`LineNumberTable`、`Signature` 等）。

**一句话记住：** class 文件 = 魔数 + 版本 + 常量池 + 访问标志 + 类/接口 + 字段 + 方法 + 属性；常量池存字面量和符号引用，方法体的字节码在 Code 属性里。
