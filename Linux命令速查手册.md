# Linux 命令速查手册

---

## 一、文件与目录操作

| 命令 | 说明 | 示例/常用参数 |
|------|------|---------------|
| `ls` | 列出目录内容 | `-l`（竖排展示）、`-a`（显示所有文件）、`-h`（人类可读文件大小）<br>例：`ls -lh /home` |
| `pwd` | 显示当前工作目录路径 | `pwd` |
| `cd` | 切换目录 | `cd /home`、`cd ..`（上一级）、`cd ~`（回家目录） |
| `mkdir` | 创建新目录 | `-p`（递归创建多级目录）<br>例：`mkdir -p new_folder/sub` |
| `rmdir` | 删除空目录 | `rmdir empty_folder` |
| `rm` | 删除文件或目录 | `-r`（递归删除）、`-f`（强制删除）<br>例：`rm -rf test/`（慎用 `rm -rf /`） |
| `cp` | 复制文件或目录 | `-r`（复制目录）<br>例：`cp file1 file2`、`cp -r dir1 dir2` |
| `mv` | 移动/重命名文件/目录 | 例：`mv old_name new_name`、`mv file /path/to/dir/` |
| `touch` | 创建空文件/更新时间戳 | 例：`touch new_file.txt` |
| `cat` | 查看小文件内容 | 例：`cat filename` |
| `more/less` | 分页查看大文件 | `less filename`（推荐，可上下滚动）<br>空格下一页，b 上一页 |
| `head` | 显示文件开头 | `-n 10`（显示前10行）<br>例：`head -n 10 filename` |
| `tail` | 显示文件末尾 | `-n 10`（显示后10行）、`-f`（实时追踪日志）<br>例：`tail -f logfile` |
| `file` | 查看文件类型 | 例：`file filename` |

---

## 二、文件权限与所有权

| 命令 | 说明 | 示例/常用参数 |
|------|------|---------------|
| `chmod` | 修改文件权限 | `u/g/o/a`（用户/组/其他/所有）、`+/-`（增减）、`r/w/x`（读/写/执行）<br>例：`chmod 755 script.sh`、`chmod +x script.sh` |
| `chown` | 修改所有者与所属组 | 例：`chown user:group filename` |
| `sudo` | 以超级管理员权限执行 | 例：`sudo apt update` |

---

## 三、文件查找与内容检索

| 命令 | 说明 | 示例/常用参数 |
|------|------|---------------|
| `find` | 在目录树中查找文件 | 按名称：`find /home -name "*.txt"`<br>7天内修改：`find . -type f -mtime -7` |
| `grep` | 搜索 | `grep [-n] 关键字 文件路径` |
| `wc` | 数量统计 | `-c` 统计字节数、`-m` 统计字符数、`-l` 统计行数、`-w` 统计单词数量 |
| `which` | 查找命令完整路径 | 例：`which python` |
| `locate` | 数据库快速查找 | 例：`locate passwd`（需先 `updatedb`） |

---

## 四、系统进程管理

| 命令 | 说明 | 示例/常用参数 |
|------|------|---------------|
| `ps` | 显示进程快照 | 例：`ps aux`（所有进程） |
| `top/htop` | 动态监控进程 | `htop`（需安装） |
| `kill` | 终止进程 | `-9`（强制）<br>例：`kill 1234`、`kill -9 1234` |
| `pkill` | 按进程名终止 | 例：`pkill firefox` |
| `jobs/bg/fg` | 后台作业管理 | 命令后加 `&` 后台运行 |

---

## 五、系统信息与性能监控

| 命令 | 说明 | 示例/常用参数 |
|------|------|---------------|
| `uname` | 显示系统信息 | `-a`（全部信息） |
| `df` | 磁盘空间 | `-h`（人类可读） |
| `du` | 目录磁盘占用 | `-sh`（汇总可读）<br>例：`du -sh /home` |
| `free` | 内存使用 | `-h` |
| `uptime` | 运行时间与负载 | 例：`uptime` |
| `whoami` | 显示当前用户名 | 例：`whoami` |

---

## 六、网络相关命令

| 命令 | 说明 | 示例/常用参数 |
|------|------|---------------|
| `ping` | 测试网络连通 | 例：`ping www.baidu.com` |
| `curl/wget` | 下载文件 | 例：`wget http://example.com/file` |
| `ssh` | 远程登录 | 例：`ssh username@host_ip` |
| `scp` | 远程文件复制 | 例：`scp file.txt user@remote_host:/path` |
| `netstat/ss` | 网络连接 | `-tuln`（查看监听端口），`ss` 替代 `netstat` |
| `ip` | 网络配置 | 例：`ip addr show`（查看IP） |

### 防火墙
| 操作 | 指令 |
| :--- | :--- |
| 查看防火墙状态 | `systemctl status firewalld` / `firewall-cmd --state` |
| 暂时关闭防火墙 | `systemctl stop firewalld` |
| 永久关闭防火墙(禁用开机自启) | `systemctl disable firewalld` |
| 暂时开启防火墙 | `systemctl start firewalld` |
| 永久开启防火墙(启用开机自启) | `systemctl enable firewalld` |
| 开放指定端口 | `firewall-cmd --zone=public --add-port=8080/tcp --permanent` |
| 关闭指定端口 | `firewall-cmd --zone=public --remove-port=8080/tcp --permanent` |
| 立即生效(重新加载) | `firewall-cmd --reload` |
| 查看开放端口 | `firewall-cmd --zone=public --list-ports` |


## 七、压缩与解压

| 命令 | 说明 | 示例/常用参数 |
|------|------|---------------|
| `tar` | 打包解包（常配合gzip） | `-c`（创建）、`-x`（解压）、`-z`（gzip）、`-j`（bzip2）、`-v`（过程）、`-f`（指定文件）、`-C`（解压目录）<br>压缩：`tar -zcvf archive.tar.gz files/`<br>解压：`tar -zxvf archive.tar.gz -C /path` |
| `gzip/gunzip` | gz 压缩/解压 | 例：`gzip file`、`gunzip file.gz` |
| `zip/unzip` | zip 压缩/解压 | 例：`zip -r archive.zip files`、`unzip archive.zip -d /path` |

---

## 八、基础命令语法与路径

### 命令基本语法

```
command [-options] [parameter]
```

- `ls [-a -l -h] [Linux路径]`

### 路径类型

| 路径类型 | 说明 | 示例 |
|---------|------|------|
| 绝对路径 | 以 `/` 开头，从根目录开始 | `/home/user/file.txt` |
| 相对路径 | 相对于当前目录 | `./file.txt` |

### 特殊路径符号

| 符号 | 含义 |
|------|------|
| `.` | 当前目录 |
| `..` | 上一级目录（`cd ..`、`cd ../..`） |
| `~` | 家目录 |
| `/` | 根目录 |

### 常用操作速查

| 操作 | 命令 |
|------|------|
| 创建目录 | `mkdir -p 文件路径` |
| 创建文件 | `touch 路径` |
| 复制 | `cp 文件 目标`；`cp -r 目录 目标` |
| 移动/重命名 | `mv 源 目标` |
| 删除 | `rm [-r -f] 目标` |
| 查看文件 | `cat`、`more`、`less`、`head -n`、`tail -n` |

### 高级操作

| 操作 | 说明 |
|------|------|
| 通配符 `*` | 匹配任意内容（`test*`、`*test`、`test*`） |
| 管道 `\|` | 将左侧结果作为右侧输入 |
| 重定向 `>` | 覆盖写入 |
| 重定向 `>>` | 追加写入 |
| `echo` | 输出内容 |
| `tail -f` | 实时跟踪文件 |

---

## 九、Vim 编辑器

### 三种模式

1. **命令模式** → 按 `i`/`a`/`o`/`I`/`A`/`O` → **输入模式**
2. **输入模式** → 按 `Esc` → **命令模式**
3. **命令模式** → 按 `:` → **底线命令模式**

### 命令模式常用操作

| 操作 | 说明 |
|------|------|
| `i` | 光标前插入 |
| `a` | 光标后插入 |
| `o` | 下一行插入 |
| `dd` | 删行 |
| `ndd` | 删 n 行 |
| `yy` | 复制 |
| `nyy` | 复制 n 行 |
| `p` | 粘贴 |
| `u` | 撤销 |
| `Ctrl+r` | 反向撤销 |
| `gg` | 首行 |
| `G` | 尾行 |
| `0` | 行首 |
| `$` | 行尾 |
| `/关键词` | 搜索 |
| `n` | 下一个 |
| `N` | 上一个 |
| `dG` | 从当前行向下全删 |
| `dgg` | 向上全删 |
| `D` | 删到行尾 |
| `d0` | 删到行首 |

### 底线命令

| 命令 | 说明 |
|------|------|
| `:w` | 保存 |
| `:q` | 退出 |
| `:wq` | 保存退出 |
| `:q!` | 强制退出 |
| `:set nu` | 显示行号 |
| `:set paste` | 粘贴模式 |

---

## 十、用户与权限管理

| 操作 | 命令 |
|------|------|
| 切换用户 | `su - 用户名`；退出：`exit`/`Ctrl+d` |
| 临时 root | `sudo 命令` |
| 创建用户组 | `groupadd 组名` |
| 删除用户组 | `groupdel 组名` |
| 创建用户 | `useradd -g 组名 用户名` |
| 删除用户 | `userdel -r 用户名` |
| 查看用户 | `getent passwd` |
| 查看组 | `getent group` |
| 权限数字 | `r=4`、`w=2`、`x=1` |
| 修改权限 | `chmod [-R] 权限 文件` |
| 修改所有者 | `chown [-R] 用户:组 文件` |

---

## 十一、服务与软件管理

| 操作 | 命令 |
|------|------|
| 软件安装（RPM系） | `yum -y install/remove/search 包名` |
| 启动服务 | `systemctl start 服务名` |
| 停止服务 | `systemctl stop 服务名` |
| 查看服务状态 | `systemctl status 服务名` |
| 设置开机自启 | `systemctl enable 服务名` |
| 禁止开机自启 | `systemctl disable 服务名` |

**常用服务：** `sshd`、`firewalld`、`NetworkManager`

---

## 十二、链接与网络配置

| 操作 | 命令 |
|------|------|
| 软链接 | `ln -s 源文件 链接名` |
| 固定IP配置 | 编辑 `/etc/sysconfig/network-scripts/ifcfg-ens33`：<br>`BOOTPROTO=static`<br>添加 `IPADDR`、`NETMASK`、`GATEWAY`、`DNS1` |
| 后台下载 | `wget -b 链接` |
| 下载文件 | `curl -O 下载文件` |

---

## 十三、端口与进程

| 操作 | 命令 |
|------|------|
| 端口范围 | 1 ~ 65535 |
| 查看端口 | `netstat -anp \| grep 端口` |
| 查看进程 | `ps -ef \| grep 关键字` |
| 杀进程 | `kill -9 进程ID` |
| 系统监控 | `top`、`df -h`、`free -h` |

---

## 十四、Shell 脚本基础

### 执行脚本

```bash
bash 脚本.sh
# 或
chmod +x 脚本.sh && ./脚本.sh
```

### 变量

| 操作 | 命令 |
|------|------|
| 引用变量 | `$变量名` |
| 删除变量 | `unset 变量名` |

### 运算

| 操作 | 命令 |
|------|------|
| 整数运算 | `$((1+2))` |
| 表达式运算 | `expr 1 * 2` |

### 预定义变量

`$0`、`$*`、`$#`、`$?`、`$$`

### 条件判断

```bash
test 条件
[ 条件 ]
```

### 比较符

| 符号 | 含义 |
|------|------|
| `-eq` | 等于 |
| `-ne` | 不等于 |
| `-lt` | 小于 |
| `-le` | 小于等于 |
| `-gt` | 大于 |
| `-ge` | 大于等于 |

### 流程控制

`if` / `elif` / `else`、`case`、`for((;;))`、`while`

### 文本处理

`cut`、`awk`
