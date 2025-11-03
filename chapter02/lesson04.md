# 第4课：选择结构

## 学习目标
- 掌握 `if`、`else if`、`else` 的基本语法及嵌套结构的编写方法。
- 理解 `switch` 语句的使用场景，并与 `enum` 枚举类型结合提高代码可读性。
- 学会使用条件运算符 `?:` 编写简洁的条件表达式。
- 能够设计多条件分支程序，如成绩等级分类器。

## `if` 语句基础
`if` 语句根据条件表达式的真假执行不同分支：

```c
if (score >= 60) {
    printf("及格\n");
} else {
    printf("不及格\n");
}
```

- 条件表达式非零视为真，零视为假。
- 多条件判断时，使用 `else if` 形成链式结构。
- 嵌套 `if` 需注意缩进与逻辑清晰度，必要时可提前返回或拆分函数。

## `switch` 与 `enum`
`switch` 适合对离散值进行分支处理：

```c
enum Weekday { MON = 1, TUE, WED, THU, FRI, SAT, SUN };
int day;
scanf("%d", &day);
switch (day) {
    case MON:
    case TUE:
    case WED:
    case THU:
    case FRI:
        printf("工作日\n");
        break;
    case SAT:
    case SUN:
        printf("周末\n");
        break;
    default:
        printf("输入无效\n");
}
```

- 每个 `case` 后通常配合 `break` 防止“贯穿”到下一个分支。
- `enum` 提供语义化的常量名称，使代码更易理解与维护。

## 条件运算符 `?:`
语法：`condition ? expr_true : expr_false`

```c
int max = (a > b) ? a : b;
```

适用于简单的双分支选择，但不应嵌套过多，避免可读性下降。

## 课堂练习：成绩等级分类器
1. 输入学生分数（0-100），根据区间输出等级：
   - `>= 90`: `A`
   - `[80, 90)`: `B`
   - `[70, 80)`: `C`
   - `[60, 70)`: `D`
   - `< 60`: `E`
2. 要求：
   - 使用 `if-else` 实现一次。
   - 使用 `switch` + 枚举实现一次（可以通过 `score / 10` 判断）。
   - 使用条件运算符给出“通过/不通过”的快速判断。
3. 扩展：当分数超出 0-100 时，输出错误提示并终止判断。

通过本课学习，学生能够灵活选择合适的分支结构，提高程序的可读性与可维护性。
