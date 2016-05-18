
[redis-rdb-tools安装步骤](http://www.ttlsa.com/python/redis-rdb-tools-analysis-of-reids-dump-file-and-memory-usage/)

## 常见优化步骤：

### 1. 对key进行分组统计。

**sql:**

    SELECT `key_prefix`,`type`,count(*) total,floor(sum(size_in_bytes)/1000/1000) "size/M",AVG(num_elements) avg_element FROM juzi_redis_20160517 GROUP BY `key_prefix` ORDER BY total DESC

**结果范例:**

    al_col	4	522213	282	8.4931
    al_tag	4	183324	34	3.4193
    sub	4	120790	20	4.0725

**建议:**

  1. 减少组员个数 
  2. 减少组员的元素个数 
  3. 删除无用的key
