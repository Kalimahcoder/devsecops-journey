USER AND PERMISSION
Creates mkdir /tmp/team
echo "Hi teamate" > /tmp/team/plan.txt
we got a file name as plan.txt. Now we going to check the permission of this file
ls -l /tmp/team
-rw-r---- : it has 3 group section. 
1) is user wit rw-: means read and write 
2) is group with r--: means read only
3) is other with ---: mean can do nothing on this file

How to changg the mode?
First way: chmod u+x /tmp/team/plan.txt :it means user section add x stand for execute the file
u stand for user, g stand for group, o stand for other
another example: chmod g+wx /tmp/team/plan.txt : it means group section just appended 2 bit w and x for group's permission

Second way: using digit to change mode that was easier and better tha first way
r = 4, w = 2, x = 1; total= 7 (all permission rwx)
chmod 700 /tmp/team/plan.txt: it means user has all permission and the othes has nothing
example:
640: user rw, group r, other nothing
751: user rwx, group rx, other x

What is user and what is group?
For example: -rw-r----- 1 kali devs 12 Dec 13 17:30 plan.txt
look at kali devs 
kali is user
devs is group

How to create a user?
sudo adduser username

How to create a group?
sudo groupadd groupname

How to add user in group?
sudo usermod -aG groupname username

How to point the  group in to the file?
sudo chgrp groupname /directory/.../file.txt

How to change onwer of the file
chown username:groupname /tmp/team/plan.txt: change file onwer
chown username:groupname /download* : change directory onwer
chowm username: /download* : groupname default username

How to login with new user was created but below main user
su - username

For logout: exit

How to clean all?
remove user: sudo deluser --remove-home username
remove group: sudo groupdel groupname
remove dir has content in it: rm -r /tmp/team





