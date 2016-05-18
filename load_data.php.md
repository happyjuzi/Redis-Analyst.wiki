load_data.php

## 功能：
    将结果文件导入到mysql

## 依赖：
    正确配置了config.ini

##参数说明

-h 帮助信息

-d 日期（如20160518），用于新表的后缀（完整表名为 juzi_redis_20160518）

-f 结果文件名称，结果文件存储到csv目录下，如 -f juzi.csv,则结果文件路径为 csv/juzi.csv
   

##范例

php ~/html/Redis-Analyst/load_data.php -f juzi.csv

