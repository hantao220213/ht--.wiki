全库倒出，首先配置tnsnames.ora和linstener.ora 文件；
导出说明：远程导出全表数据(其中10.10.xxx.xx是远程数据库的ip）db是数据库用户名，work是数据库用户密码，ecssent是数据库名
导出：exp datamap/Yss#123@192.168.104.123:1521/orcl file=D:datamap_20231017.dmp log=D:\para20230724.dump  owner=datamap

导入说明：imp 登录名称/用户密码@服务命名 FILE=数据文件存储的路径以及名称 log=日志存储的路径以及名称 FULL=Y  IGNORE=y(因为有的表已经存在，然后它就报错，对该表就不进行导入,然后忽略该报错)
imp datamap/Yss#123@192.168.167.55:1521/orcl  file=D:\datamap_20231017.dmp log=D:\datamap_20231017.dmp.txt full=y ignore=y

错误：
导入数据库时经由常规路径由 EXPORT:V11.02.00 创建的导出文件
IMP-00013: 只有 DBA 才能导入由其他 DBA 导出的文件
IMP-00000: 未成功终止导入

操作如下：
* 1.连接oracle数据库服务器，或者登录DBA
* 2.数据命令：sqlplus / as sysdba
* 3.给用户权限：grant dba to datamap;

* 导出表结构：
* EXP datamap/Yss#123@192.168.104.123:1521/orcl FILE=D:\ORACLE_TABLE_INFO.dmp OWNER=datamap GRANTS=N INDEXES=N ROWS=N CONSISTENT=Y STATISTICS=NONE

* # 创建实例：
* 1. 登录oracle 服务器，su - oracle 切换到oracle用户；

* 2.sqlplus /as sysdba dba 用户身份连接数据库（确保完全时dba用户可以connect SYS as SYSDBA; 然后数据密码）；
* 3.查询所有表空间文件路径信息：select name from v$datafile;
* 4.创建表空间：
* create tablespace clearshare_index logging datafile '/home/oracle/database/oracle/oradata/orcl/clearshare_index01.dbf' size 100M autoextend on next 1M maxsize unlimited extent management local;
* create tablespace clearshare_data logging datafile '/home/oracle/database/oracle/oradata/orcl/clearshare_data01.dbf' size 100M autoextend on next 1M maxsize unlimited extent management local;

* 5.创建用户：
* create user clearshare identified by oracle default tablespace clearshare_data temporary tablespace TEMP profile DEFAULT;
* 6.授权：
* grant connect,resource to  clearshare;
* grant unlimited tablespace to  clearshare;
* grant restricted session to  clearshare;
* grant exp_full_database to clearshare;
* grant imp_full_database to clearshare;
* ALTER USER clearshareQUOTA UNLIMITED ON clearshare_data ;
* 7.删除用户：
* 删除用户：drop user clearshare 级联删除 drop user clearshare cascade;
* 8.删除表空间：
* DROP TABLESPACE clearshare_data INCLUDING CONTENTS AND DATAFILES;
* DROP TABLESPACE clearshare_index INCLUDING CONTENTS AND DATAFILES;

* 错误处理：
* 1.导入数据表，提示表空间不存在时，创建对应的表空间，然后把表空间授权给导入数据的用户即可。


