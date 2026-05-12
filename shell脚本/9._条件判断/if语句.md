`if` 判断语句用于根据条件的真假来决定程序的执行流程。

### 1\. 基本的 `if` 语句

```python
if condition:
    # 如果条件为真，执行这个代码块
    print("Condition is true")
```

### 2\. `if-else` 语句

```python
if condition:
    # 如果条件为真，执行这个代码块
    print("Condition is true")
else:
    # 如果条件为假，执行这个代码块
    print("Condition is false")
```

### 3\. `if-elif-else` 语句

```bash
if condition1:
    # 如果条件1为真，执行这个代码块
    print("Condition1 is true")
elif condition2:
    # 如果条件1为假，且条件2为真，执行这个代码块
    print("Condition2 is true")
else:
    # 如果条件1和条件2都为假，执行这个代码块
    print("Both conditions are false")
```
```bash
if 判断条件1; then
    # 条件1为真的分支代码1
    echo "条件1为真"
    # 更多的命令
elif 判断条件2; then
    # 条件2为真的分支代码2
    echo "条件2为真"
    # 更多的命令
elif 判断条件3; then
    # 条件3为真的分支代码3
    echo "条件3为真"
    # 更多的命令
else
    # 以上条件都为假的分支代码N
    echo "以上条件都为假"
    # 更多的命令
fi

```

### 4\. 嵌套 `if` 语句

```python
if condition1:
    if condition2:
        print("Both conditions are true")
    else:
        print("Condition1 is true, but Condition2 is false")
else:
    print("Condition1 is false")
```

**说明：**

-   多个条件时，逐个条件进行判断，第一次遇为“真”条件时，执行其分支，而后结束整个if语句
-   if 语句可嵌套