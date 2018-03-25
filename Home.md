1. 安装mysql
2. 建库
```
create database tx;
```
3. 授权用户
```
CREATE USER 'ethgas'@'localhost' IDENTIFIED BY 'station';
GRANT ALL ON tx.* to 'ethgas'@'localhost';
```