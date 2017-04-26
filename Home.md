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