cx_Oracle模块
---
1.在线

pip install cx_Oracle

2.离线

https://pypi.org/project/cx_Oracle/7.0.0/#files

3.Github官方

https://github.com/oracle/python-cx_Oracle

4.windows下python安装连接oracle安装包

[windows下python安装连接oracle安装包](https://blog.csdn.net/a739642134/article/details/78296940)

Python连接Oracle
---

import cx_Oracle
con = cx_Oracle.connect("user/passport@SID")
cursor = con.cursor()
cursor.execute("SELECT * FROM SS")
row = cursor.fetchone()
print row[3],
cursor.close()
con.close()

1.连接方式，user是oracle用户名，password是密码，SID是oracle配置中的SID，在tnsnames.ora中

`1、con = cx_Oracle.connect("user","password","SID")`

`2、con = cx_Oracle.connect("user/password@SID")`

`3、con = cx_Oracle.connect('user','password','10.33.155.111:1521/SID')`

`4、con = cx_Oracle.connect('user/password@10.34.133.155:1521/SID')`

2.

