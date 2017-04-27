Welcome to the shell_menu wiki!

# 使用
```
$curl -o shell_menu.zip https://codeload.github.com/BillWang139967/shell_menu/zip/master
$unzip shell_menu.zip
$shell_menu-master
$./main.sh -c
```
# tools
## audit_action.sh
功能：添加linux操作审计操作，日志记录在/var/log/Command_history.log
此日志文件如果需要删除时，在执行删除操作时，会提示没有权限，这个就是chattr对文件实现的保护功能了，如果需要删除此文件，需要执行
```
chattr -a /var/log/Command_history.log
chmod 777 /var/log/Command_history.log
```
## change_sshd_port.sh
功能：更改sshd端口
## create_user.sh
功能：创建普通用户并禁止root用户登陆(username输入时为空时,只禁止root用户登陆)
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