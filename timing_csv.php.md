timing_csv.php

## 功能：
    对redis-rdb-tools的输出结果做进一步处理，以便可以直接通过load data命令导入到mysql中

##参数说明

-d 分隔符(默认为#)，用于对redis的键名进行分割，分为key_prefix和key_suffix,如al_co#xxx,可以指定为“#”

-f 结果文件名称，将结果文件存储到csv目录下，如 -f juzi.csv,则结果文件路径为 csv/juzi.csv
   