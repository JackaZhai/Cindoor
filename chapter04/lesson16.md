# 第16课：结构体与自定义数据类型

## 学习目标
- 掌握 `struct` 的声明、初始化与成员访问。
- 学会使用指向结构体的指针以及 `->` 运算符。
- 理解自定义数据类型（`typedef`）的应用场景。
- 完成学生信息管理小系统：动态存储、录入、排序与查找。

## 结构体基础
结构体用于将不同类型的数据组合成一个整体：

```c
typedef struct {
    char name[20];
    int id;
    double score;
} Student;
```

- 可以通过点运算符访问成员：`student.score`
- 使用 `typedef` 为结构体起别名，便于使用。

## 指向结构体的指针
使用指针操作结构体成员时，采用 `->`：

```c
Student alice = {"Alice", 1001, 92.5};
Student *p = &alice;
printf("%s %.1f\n", p->name, p->score);
```

- 指针常用于函数参数，避免复制整个结构体。

## 学生信息管理案例
### 功能需求
- 动态申请结构体数组存储学生信息。
- 支持录入、排序（按成绩或学号）、查找（按姓名或学号）。
- 输出统计信息，如平均成绩、最高/最低分。

### 实现步骤
1. 读取学生数量，使用 `malloc` 分配 `Student` 数组。
2. 编写函数：
   - `void input_students(Student *arr, int n);`
   - `void sort_by_score(Student *arr, int n);`
   - `const Student *find_by_id(const Student *arr, int n, int id);`
3. 使用指针遍历数组，必要时利用 `strcmp` 进行字符串比较。
4. 输出结果后释放内存。

### 示例代码片段
```c
void sort_by_score(Student *arr, int n) {
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - 1 - i; j++) {
            if (arr[j].score < arr[j + 1].score) {
                Student tmp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = tmp;
            }
        }
    }
}
```

## 课堂练习
1. 根据上述步骤实现完整的学生信息管理程序。
2. 扩展功能：
   - 支持按成绩段统计学生数量。
   - 保存数据到文件，练习文件输入输出（预告后续进阶课程）。
   - 使用 `struct` 嵌套（如 `Date` 类型表示生日）。

通过本课学习，学生将掌握结构体与指针的综合运用，为构建复杂数据结构和模块化程序打下坚实基础。
