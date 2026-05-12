`trap` 是 Shell 脚本中用于捕捉信号（如 `SIGINT`、`SIGTERM` 等）并执行指定命令的内置命令。它常用于清理资源、优雅地终止程序，或执行一些收尾操作。

---

## 1\. `trap` 语法：

```bash
trap 'command1; command2; ...' SIGNAL1 SIGNAL2 ...
```

-   `'command1; command2; ...'`：指定捕获到信号后执行的命令。
-   `SIGNAL1 SIGNAL2 ...`：要捕获的信号名称或编号。

```plsql
#进程收到系统发出的指定信号后，将执行自定义指令，而不会执行原操作
trap '触发指令' 信号

#忽略信号的操作
trap '' 信号
 
#恢复原信号的操作
trap '-' 信号

#列出自定义信号操作
trap -p

#当脚本退出时，执行finish函数
trap finish EXIT 
```
---

## 2\. 常见信号：

| 信号 | 数值 | 说明 |
| --- | --- | --- |
| `SIGHUP` | `1` | 终端挂起 (终端关闭时进程收到此信号) |
| `SIGINT` | `2` | 中断 (Ctrl+C 触发) |
| `SIGQUIT` | `3` | 退出 (Ctrl+\ 触发) |
| `SIGKILL` | `9` | 强制终止 (不能被捕获) |
| `SIGTERM` | `15` | 终止 (常用于 kill 命令) |
| `SIGSTOP` | `19` | 暂停 (Ctrl+Z 触发，不能被捕获) |
| `SIGCONT` | `18` | 继续执行（`fg`、`bg` 恢复暂停的进程） |

可以用 `kill -l` 查看所有信号。

---

## 3\. 示例

### (1) 捕获 `SIGINT`（Ctrl+C）：

```bash
#!/bin/bash

trap 'echo "检测到 Ctrl+C，进程即将退出"; exit 1' SIGINT

while true; do
    echo "运行中... 按 Ctrl+C 终止"
    sleep 2
done
```

**效果**：按 `Ctrl+C` 终止时，输出 `"检测到 Ctrl+C，进程即将退出"`，然后退出。

---

### (2) 退出前清理临时文件：

```bash
#!/bin/bash

tmp_file="/tmp/testfile.txt"
echo "创建临时文件 $tmp_file"
touch "$tmp_file"

trap 'echo "清理临时文件"; rm -f "$tmp_file"; exit 0' SIGINT SIGTERM

while true; do
    echo "运行中..."
    sleep 3
done
```

**效果**：

-   脚本运行时会创建 `/tmp/testfile.txt`。
-   当脚本收到 `SIGINT`（Ctrl+C）或 `SIGTERM`（kill 发送的默认信号）时，`trap` 触发，删除临时文件后退出。

---

### (3) `EXIT` 捕获脚本结束：

`EXIT` 不是一个信号，而是在脚本正常退出时触发。

```bash
#!/bin/bash

trap 'echo "脚本即将结束"; rm -f /tmp/testfile.txt' EXIT

echo "创建文件 /tmp/testfile.txt"
touch /tmp/testfile.txt

echo "脚本结束前 3 秒"
sleep 3
```

**效果**：

-   无论是 `exit` 退出，还是脚本执行完毕，`trap` 都会触发，清理 `/tmp/testfile.txt`。

---

### (4) 禁用某个信号：

```bash
trap '' SIGINT
```

**作用**：

-   这个命令会屏蔽 `Ctrl+C`（`SIGINT`），使用户无法用 `Ctrl+C` 终止脚本。

如果要恢复默认行为：

```bash
trap - SIGINT
```
---

## 4\. 解除 `trap`

如果不想继续捕获某个信号，可以用：

```bash
trap - SIGNAL
```

例如：

```bash
trap - SIGINT  # 取消对 Ctrl+C 的捕获
```
---

## 5\. 适用场景

-   **清理临时文件**（如 `rm -f /tmp/tmpfile`）
-   **优雅退出**（确保进程释放资源）
-   **屏蔽** `Ctrl+C` **以防止中断关键任务**
-   **日志记录**（如 `echo "脚本被中断" >> logfile`）

---

### 总结：

-   `trap` 可以捕获信号并执行自定义命令。
-   `EXIT` 适用于脚本结束时的清理工作。
-   `trap '' SIGNAL` 可以屏蔽信号，`trap - SIGNAL` 可恢复默认行为。