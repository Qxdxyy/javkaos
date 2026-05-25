# 📊 Java 期末考试题目全面分析与两天复习计划

> 考试平台：CourseGrading | 主类名：`Main`（不带包名） | 题目数：约21道编程题

---

## 一、题目分类统计

### 🔴 高频核心考点（必考，占分约80%）

---

#### 1. 数组操作（3题）

| 序号 | 题目 | 核心技能 |
|:----:|------|----------|
| ① | **学生成绩分析** | 数组遍历、总分/平均分、及格/不及格人数、最高/最低分、if-else分支判断班级等级 |
| ② | **一周气温统计** | 数组遍历、平均气温、最高/最低气温、高于平均的天数统计、多条件天气判断 |
| ③ | **商品价格结算系统** | 双数组操作、小计金额、总金额、阶梯折扣(满500打8折 / 满300打9折)、统计数量≥3的商品种类 |

#### 2. 面向对象 — 继承与多态（4题）

| 序号 | 题目 | 核心技能 |
|:----:|------|----------|
| ④ | **会员消费折扣系统** | 父类`Member` + `VIPMember`(8折) / `NormalMember`(无折扣)，多态调用`getPrice()` |
| ⑤ | **员工工资计算系统** | 父类`Employee` + `FullTimeEmployee`(月薪) / `PartTimeEmployee`(时薪×工时)，多态调用`getSalary()` |
| ⑥ | **图形面积计算** | 父类`Shape`抽象类 + `Circle` / `Rectangle` 子类重写`getArea()`，多态遍历输出 |
| ⑦ | **交通费用计算** | 父类`Transport` + `Bus`(每公里1元) / `Taxi`(起步10元+每公里2元)，多态调用`getFee()` |

#### 3. 文件读写（5题）

| 序号 | 题目 | 核心技能 |
|:----:|------|----------|
| ⑧ | **统计数字5出现次数** | `BufferedReader`读取num.txt → 每行统计字符'5' → `BufferedWriter`写入count5.txt |
| ⑨ | **每行求和** | 读取num.txt → 每行实数求和 → 写入result.txt（保留1位小数） |
| ⑩ | **每行求最大值** | 读取data.txt → 每行找最大值 → 写入result.txt |
| ⑪ | **文件内容反转** | 读取input.txt → `StringBuilder.reverse()`反转每行 → 写入output.txt |
| ⑫ | **运算表达式求解** | 读取question.txt中的`a+b`/`a-b`/`a*b`/`a/b`/`a%b`表达式 → 计算并写入 |

#### 4. 面向对象 — 类与对象/封装（2题）

| 序号 | 题目 | 核心技能 |
|:----:|------|----------|
| ⑬ | **图书信息管理** | `Book`类(书名/作者/价格)，`isExpensive()`判断价格≥50，批量录入数组，统计数量和总价 |
| ⑭ | **学生管理** | `Student`类(学号/姓名/专业/成绩)，`JudeGrade()`判断成绩≥60，批量录入，统计合格人数和平均分 |

#### 5. 面向对象 — 接口（1题）

| 序号 | 题目 | 核心技能 |
|:----:|------|----------|
| ⑮ | **形状面积计算器** | `Shape`接口(`getArea()`/`getPerimeter()`)，`Circle`/`Rectangle`/`Triangle`实现，海伦公式求三角形面积 |

---

### 🟡 次要考点

#### 6. 字符串处理（3题）

| 序号 | 题目 | 核心技能 |
|:----:|------|----------|
| ⑯ | **提取数字×2** | `Character.isDigit()`提取数字字符 → 拼接整数 → 乘2输出 |
| ⑰ | **单词统计与字符筛选** | `split(" ")`分割 → 统计长度≥3的单词 → 统计大写字母 |
| ⑱ | **两个数逆置后求和** | 整数反转(自动去前导零) → 求和 |

#### 7. 基础算法（2题）

| 序号 | 题目 | 核心技能 |
|:----:|------|----------|
| ⑲ | **求解质数** | 输入N，遍历判断质数，输出小于N的质数个数 |
| ⑳ | **简单表达式求解** | 解析`add(a,b)`/`sub(a,b)`/`max(a,b)`/`min(a,b)`/`doubleMe(a)` |

#### 8. 综合应用（1题）

| 序号 | 题目 | 核心技能 |
|:----:|------|----------|
| ㉑ | **超市收银系统** | HashMap统计+键盘循环录入+文件输出+金额格式化 |

---

## 二、📅 两天复习计划

### 🔴 第一天：核心基础 + 高频OOP（约8小时）

| 时段 | 内容 | 具体任务 |
|------|------|----------|
| **上午 8:30-11:30** | **数组操作专项** | 手写③②①题：学生成绩分析 → 一周气温统计 → 商品价格结算。重点：数组声明与初始化、for循环遍历、累加求和、最大/最小值算法、if-elseif-else多分支 |
| **下午 13:30-15:30** | **OOP继承多态(上)** | 手写④⑤题：会员折扣系统 + 员工工资系统。重点：父类定义(属性+方法)、子类`extends`、`@Override`重写、父类数组存储子类对象(`Member[] arr = new Member[n]`)、多态调用 |
| **下午 15:45-17:45** | **OOP继承多态(下)** | 手写⑥⑦题：图形面积 + 交通费用。重点：抽象类/抽象方法、构造方法传参、`super()`调用 |
| **晚上 19:00-21:00** | **OOP接口+类封装** | 手写⑮⑬⑭题：Shape接口(含海伦公式)、Book类、Student类。重点：`implements`关键字、接口方法实现、批量输入`while(sc.hasNext())`+`"end"`结束 |

#### 第一天睡前自查清单

- [ ] 能独立写出完整的继承/多态代码框架
- [ ] 理解 `父类类型 变量 = new 子类类型()` 的多态本质
- [ ] 能区分抽象类(`extends`)和接口(`implements`)的使用场景
- [ ] 掌握数组遍历的3种方式(for / for-each / Arrays.toString)

---

### 🔴 第二天：文件IO + 字符串 + 算法 + 综合模拟（约8小时）

| 时段 | 内容 | 具体任务 |
|------|------|----------|
| **上午 8:30-11:30** | **文件读写专项** | 手写⑧⑨⑩⑪⑫五道题。核心模板必须背熟：`BufferedReader`/`BufferedWriter`/`FileReader`/`FileWriter`、`readLine()`循环、`split()`分割、`write()`+`newLine()`、`close()` |
| **下午 13:30-15:30** | **字符串+基础算法** | 手写⑯⑰⑱⑲⑳题：`Character.isDigit()`、`split(" ")`、`Character.isUpperCase()`、`StringBuilder.reverse()`、质数判断、`substring`/`indexOf`解析表达式 |
| **下午 15:45-17:00** | **综合应用题** | 手写㉑超市收银系统：综合运用HashMap统计、文件输出、`String.format("%.2f")`格式化 |
| **晚上 18:00-20:00** | **全真模拟考试** | 随机抽取3-4道不同类型的题，限时完成。推荐组合：1道数组 + 1道OOP + 1道文件IO + 1道字符串 |
| **晚上 20:00-21:00** | **查漏补缺** | 回顾错题、背诵常用代码片段、确认API记忆准确 |

---

## 三、⚠️ 必背代码模板

### 1. 文件读写模板

```java
import java.io.*;

// 读取文件
BufferedReader br = new BufferedReader(new FileReader("num.txt"));
String line;
while ((line = br.readLine()) != null) {
    // 处理每行
}
br.close();

// 写入文件
BufferedWriter bw = new BufferedWriter(new FileWriter("result.txt"));
bw.write("内容");
bw.newLine();
bw.close();
```

### 2. 继承多态模板

```java
// 父类
class Member {
    protected String name;
    public Member(String name) { this.name = name; }
    public double getPrice(double price) { return price; }
}
// 子类
class VIPMember extends Member {
    public VIPMember(String name) { super(name); }
    @Override
    public double getPrice(double price) { return price * 0.8; }
}
// 多态使用
Member[] members = new Member[n];
members[i] = new VIPMember("张三");
```

### 3. 接口模板

```java
interface Shape {
    double getArea();
    double getPerimeter();
}
class Circle implements Shape {
    private double radius;
    public Circle(double r) { this.radius = r; }
    public double getArea() { return 3.14 * radius * radius; }
    public double getPerimeter() { return 2 * 3.14 * radius; }
}
```

### 4. 数组操作模板

```java
int[] arr = new int[n];
// 遍历求和
int sum = 0;
for (int i = 0; i < arr.length; i++) {
    sum += arr[i];
}
// 最大值/最小值
int max = arr[0], min = arr[0];
for (int v : arr) {
    if (v > max) max = v;
    if (v < min) min = v;
}
```

### 5. 常用方法速查表

| 功能 | 代码 |
|------|------|
| 判断数字字符 | `Character.isDigit(ch)` |
| 判断大写字母 | `Character.isUpperCase(ch)` |
| 字符串分割 | `str.split(" ")` 或 `str.split(",")` |
| 字符串反转 | `new StringBuilder(str).reverse().toString()` |
| 保留两位小数 | `String.format("%.2f", value)` |
| 去除前导零 | `Integer.parseInt(str)` 自动处理 |
| 海伦公式 | `p=(a+b+c)/2.0; area=Math.sqrt(p*(p-a)*(p-b)*(p-c))` |
| 读取整行 | `Scanner.nextLine()` 或 `BufferedReader.readLine()` |
| 字符串替换 | `str.replace(old, new)` |
| 截取子串 | `str.substring(begin, end)` |

---

## 四、💡 考试注意事项

| # | 要点 |
|:--|------|
| 1 | **主类名必须是 `Main`**，不要带包名 |
| 2 | **先搭框架再填充细节**：先写类结构、输入输出骨架，再细化逻辑 |
| 3 | **输出格式严格匹配**：空格、冒号、小数点位数必须与样例完全一致 |
| 4 | **文件路径**：直接使用文件名如 `"num.txt"`，放在项目根目录 |
| 5 | **输入结束标记**：批量输入时通常用 `"end"` 作为结束标志 |
| 6 | **时间分配**：OOP题约20-25分钟，文件IO题约15-20分钟，数组/字符串题约10-15分钟 |
| 7 | **Scanner用完记得关闭**：`sc.close()` 避免资源泄漏 |
| 8 | **注意整数除法**：需要小数结果时用 `double` 类型或 `* 1.0` |

---

> **总结**：考试核心是 **OOP三大特性（封装、继承、多态）+ 文件读写 + 数组操作**，这三类占总分约80%。两天时间集中攻克高频考点，熟练背诵代码模板，通过考试问题不大 💪
