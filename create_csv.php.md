create_csv.php

## 功能：
    对redis-rdb-tools的**结果文件**做进一步处理，以便可以直接通过load data命令导入到mysql中

##参数说明

-i 文件的绝对路径

-d 分隔符(默认为#)，用于对redis的键名进行分割，分为key_prefix和key_suffix,如al_co#xxx,可以指定为“#”

-f 结果文件名称，将结果文件存储到csv目录下，如 -f juzi.csv,则结果文件路径为 csv/juzi.csv
   
-s redis server id, 数字类型，主要用于区分不同redis实例

##范例

rdb -c memory ~/Downloads/dump02.rdb.bak >> /demo.csv 

php ~/html/Redis-Analyst/create_csv.php -i /demo.csv -d "#" -f juzi.csv 

*结果文件格式如下：*

    0,hash,"u#3916748219418852",183,ziplist,7,14
    0,hash,"u#3926244827695419",183,ziplist,7,14
    0,hash,"c#1774262",150,ziplist,4,19