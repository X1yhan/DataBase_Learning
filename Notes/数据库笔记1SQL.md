# sql语句的相关知识
- sql语句允许单行或多行书写，以分号结尾
- sql语句不区分大小写
- 允许使用空格和缩进
- 注释：
  - 单行注释：-- 注释内容
  - 多行注释：/* 注释内容 */
## 1 DDL- 数据库操作（数据定义语言）Data Definition Language
### 1.1 查询
1. 查询所有数据库
` show databases; `
2. 查询当前数据库
` select database(); `
### 1.2 创建
`create database [if not exists] 数据库名[字符集][collate 排序规则];`

需要注意的是中括号中的内容是可选的(下面一样)

举个例子：
````
mysql> create database MyFirstSQL;
Query OK, 1 row affected (0.10 sec)

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| myfirstsql         |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.00 sec)
 ````
### 1.3 删除
` drop database [if exists] 数据库名; `
### 1.4 使用
` use 数据库名; `
后续在使用表操作时，需要先使用`use 数据库名;`切换到对应的数据库。

## 2 DDL-表操作
### 2.1 查询当前数据库所有表
` show tables; `

举个例子：
````
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| myfirstsql         |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.01 sec)

mysql> use myfirstsql;
Database changed
mysql> show tables;
Empty set (0.00 sec)
````
因为这里我只是创建了数据库，没有创建表，所以查询表为空。
### 2.2 查询表结构（这个用的比较多）                                   
` desc 表名; `

### 2.3 查询指定表的建表语句
` show create table 表名; `
### 2.4 表的创建
````
create table [if not exists] 表名(
    列名 数据类型 [comment '注释'],
    列名 数据类型 [comment '注释'],
    ...
);
````
这里有一个细节，最后一个列名后面不需要逗号。另外数据类型包括日期类型详情可以参考[数据类型](https://dev.mysql.com/doc/refman/8.0/en/data-types.html)

举个例子：
````
mysql> create table students(
    -> id int ,
    -> name varchar(50),
    -> age int
    -> ) ;
Query OK, 0 rows affected (0.06 sec)

mysql> show tables;
+----------------------+
| Tables_in_myfirstsql |
+----------------------+
| students             |
+----------------------+
1 row in set (0.00 sec)
````


### 2.5 表的修改
#### 添加字段
`alter table 表名 add 列名 数据类型 [comment '注释'];`
 
 代码体现：
 ````
 mysql> alter table students add gender int;
Query OK, 0 rows affected (0.05 sec)
Records: 0  Duplicates: 0  Warnings: 0

mysql> desc students;
+--------+-------------+------+-----+---------+-------+
| Field  | Type        | Null | Key | Default | Extra |
+--------+-------------+------+-----+---------+-------+
| id     | int         | YES  |     | NULL    |       |
| name   | varchar(50) | YES  |     | NULL    |       |
| age    | int         | YES  |     | NULL    |       |
| gender | int         | YES  |     | NULL    |       |
+--------+-------------+------+-----+---------+-------+
4 rows in set (0.01 sec)

 ````
 #### 修改字段
 - 修改数据类型：
 
`alter table 表名 modify 列名 数据类型 [comment '注释'];`

 - 修改字段名和字段类型：
 
 `alter table 表名 change 旧列名 新列名 数据类型 [comment '注释'];`
 #### 删除字段
`alter table 表名 drop 列名;`
#### 修改表名
`alter table 表名 rename to 新表名;`
#### 删除表
`drop table [if exists] 表名;`

## 3 DML-数据操作语言（Data Manipulation Language）

### 3.1 增加数据
#### 给指定字段添加数据
`insert into 表名(列名1,列名2,...) values(值1,值2,...);`

#### 给所有字段添加数据
`insert into 表名 values(值1,值2,...);`

#### 批量添加数据
`insert into 表名(列名1,列名2,...) values(值1,值2,...),(值1,值2,...),...;`

`insert into 表名 values(值1,值2,...),(值1,值2,...),...;`

注意：
- 批量添加数据时，每个值必须与列名一一对应。
- 批量添加数据时，每个值的类型必须与列名的类型一致。


### 3.2 修改数据

`update 表名 set 列名1=值1,列名2=值2,... [where 条件];`
- 需要注意的是如果没有where语句，则会修改所有数据。

### 3.3 删除数据
`delete from 表名 [where 条件];`
- 需要注意的是如果没有where语句，则会删除所有数据。
- delete语句不能删除某个字段的值，只能删除整个行。（可以用update语句修改某个字段的值）

## 4 DQL-查询语言（Data Query Language）

### 4.1 查询多个字段
`select 列名1,列名2,... from 表名;`或者
`select * from 表名;`

### 4.2 设置别名
`select 列名1 as 别名1,列名2 as 别名2,... from 表名;`

### 4.3 去除重复记录（distinct）
`select distinct 列名1,列名2,... from 表名;`

### 4.4 条件查询（where）
- 语法：`select 列名1,列名2,... from 表名 where 条件;`
- 条件：>、<、>=、<=、=、<>、！= 、between and、in、like、is null。具体细节可以参考[条件查询](https://www.runoob.com/mysql/mysql-where-clause.html)

### 4.5 聚合函数
聚合函数指的是将一列数据作为一个整体，进行纵向计算。是对**列**进行计算，返回一个值。比如在全班同学的成绩中找一个最大值

#### 常见的聚合函数有
函数 | 功能
----|---
count() | 统计行数
sum() | 统计总和
avg() | 统计平均值
max() | 统计最大值
min() | 统计最小值

具体语法：`select 聚合函数(列名) from 表名;`

### 4.6 分组查询（group by）
#### 语法：
`select 列名1,列名2,... from 表名 where 条件 group by 列名1,列名2,...[having 分组后的过滤条件];`

#### 区别where和having
- where是在分组之前进行筛选，having是在分组之后进行筛选。
- where后面不能使用聚合函数，having后面可以使用聚合函数。

#### 举个例子：
1. 根据性别分组，统计每个性别的人数。

`select gender,count(*) from students group by gender;`

2. 根据班级分组，统计每个班级的人数。

`select class,count(*) from students group by class;`

3. 查询成绩低于60分的学生的班级，并且根据班级分组，统计每个班级的人数。

`select class,count(*) from students where score<60 group by class;`

### 4.7 排序查询（order by）很常见
#### 语法：
`select 列名1,列名2,... from 表名 order by 列名1 [asc|desc],列名2 [asc|desc],...;`
- 默认为asc升序排序。
- 可以使用desc降序排序。
- 可以根据多个字段排序。

#### 举个例子：
1. 根据分数对学生进行降序排序。

`select * from students order by score desc;`

2. 根据分数对学生降序排序，分数相同，再按照学号进行升序排序。

`select * from students order by score desc,id asc;`

### 4.8 分页查询（limit）
#### 语法：
`select 列名1,列名2,... from 表名 limit 偏移量,行数;`
- 偏移量：从第几条数据开始查询。（起始页码）
- 行数：查询几条数据。（查询记录数）
- 分页查询的公式：`limit (页码-1)*每页显示记录数,每页显示记录数;`
- 注意分页查询在**不同**数据库中语法可能会有**差异**。

#### 举个例子：
1. 查询第1页，每页显示5条记录。

`select * from students limit 0,5;`

2. 查询第2页，每页显示5条记录。

`select * from students limit 5,5;`

### 4.9 DQL的执行顺序
之前我们学习的查询语句的执行顺序是：
1. select 子句：选择要返回的列。
2. from 子句：指定要查询的表。
3. where 子句：筛选符合条件的行。
4. group by 子句：根据指定的列对行进行分组。
5. having 子句：筛选符合条件的分组。
6. order by 子句：对结果进行排序。
7. limit 子句：限制返回的行数。

这是代码的编写顺序，而非执行顺序，执行顺序是：
1. from 子句
2. where 子句
3. group by 子句
4. having 子句
5. select 子句
6. order by 子句
7. limit 子句

## 5 DCL-数据控制语言（Data Control Language）
用于管理数据库、用户控制数据库的访问权限

### 5.1 管理用户

### 5.1.1 查询用户(select ..from.. )
`use mysql;`

`select * from user;`

### 5.1.2 创建用户(create user ...identified by... )  
`create user '用户名'@'主机名' identified by '密码';`

举个例子:
1. 创建一个用户itcast，只能在当前主机localhost登录，密码为123456。

`create user 'itcast'@'localhost' identified by '123456';`

2. 创建一个heima用户，只能在任何主机登录，密码为123456。

`create user 'heima'@'%' identified by '123456';`
### 5.1.3 删除用户(drop user ...@... )
`drop user '用户名'@'主机名';`

### 5.1.4 修改用户密码(alter user ...identified with ..by... )
`alter user '用户名'@'主机名' identified with 本地密码 by '新密码';`

举个例子：修改heima用户的密码为123。

`alter user 'heima'@'%' identified with 本地密码 by '123';`

## 5.2 管理权限
一些常用的权限：
权限|说明
---|---
all，all privileges|所有权限
select|查询权限
insert|插入权限
update|更新权限
delete|删除权限
alter|修改权限
drop|删除权限
create|创建权限

### 5.2.1 查询权限(show grants for ...@...)
`show grants for '用户名'@'主机名';`

### 5.2.2 授予权限(grant ...on ...to ...@...)
`grant 权限列表 on 数据库名.表名 to '用户名'@'主机名';`

### 5.2.3 撤销权限(revoke ...on ...from ...@...)
`revoke 权限列表 on 数据库名.表名 from '用户名'@'主机名';`
