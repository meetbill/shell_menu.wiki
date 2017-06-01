# tools
* [01_DenyRootLogin.sh](#01_DenyRootLogin.sh)
* [02_CreateUser.sh](#02_CreateUser.sh)
* [03_AuditAction.sh](#03_AuditAction.sh)
* [04_Change_sshdport.sh](#04_Change_sshdport.sh)
* [05_account_timeout.sh](#05_account_timeout.sh)
* [06_rmtrash.sh](#06_rmtrash.sh)

## 01_DenyRootLogin.sh
功能：添加linux操作审计操作，日志记录在/var/log/Command_history.log
此日志文件如果需要删除时，在执行删除操作时，会提示没有权限，这个就是chattr对文件实现的保护功能了，如果需要删除此文件，需要执行
```
chattr -a /var/log/Command_history.log
chmod 777 /var/log/Command_history.log
```
## 02_CreateUser.sh
功能：创建普通用户，并添加sudoer权限

## 03_AuditAction.sh 
功能：添加 linux 用户操作审计

## 04_Change_sshdport.sh
功能：更改sshd端口

## 05_account_timeout.sh
功能：添加用户超时退出功能

## linux_safe.sh
功能：锁定多次登陆失败的用户
```
修改如下文件：
/etc/pam.d/sshd    （远程ssh）
/etc/pam.d/login    (终端)


在第一行下即#%PAM-1.0的下面添加:
auth    required    pam_tally2.so    deny=3    unlock_time=600 even_deny_root root_unlock_time=1200

各参数解释:

deny               设置普通用户和root用户连续错误登陆的最大次数，超过最大次数，则锁定该用户 
unlock_time        设定普通用户锁定后，多少时间后解锁，单位是秒； 
even_deny_root     也限制root用户； 
root_unlock_time   设定root用户锁定后，多少时间后解锁，单位是秒； 


手动解除锁定：
例如，查看test用户的错误登陆次数：
pam_tally2 –u test
例如，清空 work 用户的错误登陆次数，
pam_tally2 –u work –-reset 
```
功能：设置密码复杂度
```
/etc/pam.d/common-password
找到同时有 “password” 和 “pam_cracklib.so” 字段并且附加有 “ucredit=-1 lcredit=-2 dcredit=-1 ocredit=-1” 的那行，它表示密码必须至少包含一个大写字母（ucredit），两个小写字母（lcredit），一个数字（dcredit）和一个标点符号（ocredit）。

普通用户设置密码时生效
```
## 06_rmtrash.sh
功能：替代rm命令，进行删除文件时，会移至回收站