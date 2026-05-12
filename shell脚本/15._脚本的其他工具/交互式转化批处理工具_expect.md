# 语法：

`expect [选项] [ -c cmds ] [ [ -[f|b] ] cmdfile ] [ args ]`

| 命令 | 作用 |
| --- | --- |
| `spawn` | 启动新的进程，例如 SSH、FTP、Sudo 等 |
| `expect` | 从进程接收并匹配字符串 |
| `send` | 向进程发送字符串（通常是模拟用户输入） |
| `interact` | 允许用户与进程交互，Expect 退出控制 |
| `exp_continue` | 允许匹配多个字符串后继续执行 Expect 逻辑 |

# 终止 `expect` 进程

`expect` 默认会等待进程结束，如果需要提前退出：

```plsql
send "exit\r"
expect eof
```

# Expect 与 Shell 结合

```plsql
#!/bin/bash

server_ip="192.168.1.100"
username="litao"
password="your_password"

expect <<EOF
spawn ssh $username@$server_ip
expect "password:"
send "$password\r"
expect "$ "
send "echo 'Login successful'\r"
expect "$ "
send "exit\r"
expect eof
EOF
```

shell脚本利用循环调用expect在CentOS和Ubuntu上批量创建用户

```plsql
NET=10.0.0
user=root
password=magedu
for ID in 7 8 100;do
ip=$NET.$ID
expect <<EOF
set timeout 20
spawn ssh $user@$ip
expect {
        "yes/no" { send "yes\n";exp_continue }
        "password" { send "$password\n" }
}
expect "#" { send "useradd test\n" }
expect "#" { send "exit\n" }
expect eof
EOF
done
```