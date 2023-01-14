1. 重置 root 用户密码

sudo passwd root

==================================================
2， 切换 root 用户
su

=================================================

3. 修改 host 文件

sed -ri 's/^#?(PasswordAuthentication)\s+(yes|no)/\1 yes/' /etc/ssh/sshd_config

sed -ri 's/^#?(PermitRootLogin)\s+(yes|no)/\1 yes/' /etc/ssh/sshd_config

sed -ri 's/^/#/;s/sleep 10"\s+/&\n/' /root/.ssh/authorized_keys

===================================================
4. 重启ssh 服务

systemctl restart sshd.service


