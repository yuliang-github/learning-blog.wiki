均为RR隔离级别，InnoDB引擎

表结构如下

```SQL
CREATE TABLE t_lock_demo (
  `id` INT(11) NOT NULL,
  `uniq_key` INT(11) NOT NULL,
  `normal_key` INT(11) NOT NULL,
  `no_key` VARCHAR(45) NOT NULL,
PRIMARY KEY (`id`),
UNIQUE INDEX `uniq_key` (`uniq_key`),
INDEX `idx_key` (`normal_key`));
```
表中，id为主键；uniq_key为唯一索引；normal_key为普通非唯一索引；no_key为普通列；

一、主键索引

场景一：表中无数据

聚簇索引树上的间隙锁为：(-∞,+∞)
```SQL
事务1
    begin;
    select * from t_lock_demo where id = 6 for update;
 
事务2：
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (5, 5, 5, '5');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (6, 6, 6, '6');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (7, 7, 7, '7');（阻塞）
 
加锁情况：
1、整个聚簇索引树都被锁住了
场景总结：通过主键加锁，当表中无数据时，间隙锁为(-∞,+∞)，当未匹配到数据时，行锁退化为间隙锁，所以在该场景下锁住了(-∞,+∞)这个间隙，相当于锁表。
```

场景二：表中有数据

主键数据
|  1   | 6  | 10 | 15 |
|  ----  | ----  |----  |----  |

聚簇索引树上的间隙锁为：(-∞，1)，（1，6），（6,10），（10,15），（15，+∞）
```SQL
对存在的记录加锁
 
事务1
    begin;
    select * from t_lock_demo where id = 6 for update;
 
事务2
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (5, 5, 5, '5');（不阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE id = 6;（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (7, 7, 7, '7');（不阻塞）
 
加锁情况：
1、聚簇索引上6这一行
--------------------------------------------------------------------------------------
对不存在的记录加锁
 
事务1
    begin;
    select * from t_lock_demo where id = 8 for update;
 
事务2
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (5, 5, 5, '5');（不阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE id = 6;（不阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (7, 7, 7, '7');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (8, 8, 8, '8');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (9, 9, 9, '9');（阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE id = 10;（不阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (11, 11, 11, '11');（不阻塞）
 
加锁情况：
1、聚簇索引上范围为(6,10)的间隙
场景总结：通过主键加锁，当查询条件匹配到行时，仅对匹配到的行加行锁；当未匹配到行时，会退化间隙锁，锁住查询条件所在的间隙，如上例中的（6,10）。
```

二、唯一索引

场景一：表中无数据

uniq_key索引树上的间隙锁为：(-∞，+∞）

```SQL
事务1
    begin;
    select * from t_lock_demo where uniq_key = 6 for update;
 
事务2：
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (5, 5, 5, '5');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (6, 6, 6, '6');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (7, 7, 7, '7');（阻塞）
 
加锁情况：
1、整个uniq_key二级索引树都被锁住了
场景总结：通过唯一索引加锁，当表中无数据时，行锁退化间隙锁，锁住查询条件所在的间隙，所以在该场景下锁住了(-∞,+∞)这个间隙，相当于锁表。
```

场景二：表中有数据

数据

1	1	1	1
6	6	6	6
10	10	10	10
15	15	15	15
uniq_key索引树上的间隙锁为：(-∞，1)，（1，6），（6,10），（10,15），（15，+∞）
```SQL
对存在的记录加锁
 
事务1
    begin;
    select * from t_lock_demo where uniq_key = 6 for update;
 
事务2
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (5, 5, 5, '5');（不阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE uniq_key = 6;（阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE id = 6;（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (7, 7, 7, '7');（不阻塞）
 
加锁情况：
1、uniq_key二级索引树上6这一行
2、聚簇索引树上6这一行
--------------------------------------------------------------------------------------
对不存在的记录加锁
事务1
    begin;
    select * from t_lock_demo where uniq_key = 8 for update;
 
事务2
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (5, 5, 5, '5');（不阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE uniq_key = 6;（不阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (7, 7, 7, '7');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (8, 8, 8, '8');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (9, 9, 9, '9');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (7, 20, 20, '20');（不阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (8, 21, 20, '20');（不阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (9, 22, 20, '20');（不阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE uniq_key = 10;（不阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (11, 11, 11, '11');（不阻塞）
 
加锁情况：
1、uniq_key二级索引树上范围为(6,10)的间隙
场景总结：通过唯一索引加锁，当查询条件匹配到行时，仅对匹配到的行加行锁；当未匹配到行时，会退化间隙锁，锁住查询条件所在的间隙，如上例中的（6,10）。
```


三、普通索引的情况
场景一：表中无数据
normal _key索引树上的间隙锁为：(-∞，+∞）
normal _key索引树上的临键锁为：无
```SQL
事务1
    begin;
    select * from t_lock_demo where normal_key = 6 for update;
 
事务2
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (5, 5, 5, '5');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (6, 6, 6, '6');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (7, 7, 7, '7');（阻塞）
 
加锁情况：
1、整个normal_key二级索引树都被锁住了
场景总结：通过普通索引加锁，当表中无数据时，行锁退化间隙锁，锁住查询条件所在的间隙，所以在该场景下锁住了(-∞,+∞)这个间隙，相当于锁表。
```

场景二：表中有数据
数据

1	1	1	1
6	6	6	6
10	10	10	10
15	15	15	15
normal_key索引树上的间隙锁为：(-∞，1)，（1，6），（6,10），（10,15），（15，+∞）
normal_key索引树上的临键锁为：(-∞，1]，（1，6]，（6,10]，（10,15]
```SQL
对存在的记录加锁
 
事务1
    begin;
    select * from t_lock_demo where normal_key = 6 for update;
 
事务2
    UPDATE t_lock_demo set no_key = 'demo' WHERE normal_key = 1;（不阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (5, 5, 5, '5');（阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE normal_key = 6;（阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE id = 6;（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (7, 7, 7, '7');（阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE normal_key = 10;（不阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (11, 11, 11, '11');（不阻塞）
-- 这里有一个特殊情况，执行以下1、2语句的时候会阻塞,3、4语句不会阻塞，初步怀疑是插入意向锁，还未找到答案
    1、UPDATE t_lock_demo set id = 100 WHERE normal_key = 1;（阻塞）
    2、INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (100, 100, 1, '1');（阻塞）
    3、UPDATE t_lock_demo set id = 100 WHERE normal_key = 10;（不阻塞）
    4、INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (101, 101, 10, '10');（不阻塞）
 
加锁情况：
1、normal_key二级索引树上临键锁(1,6]、间隙锁(6,10)
2、聚簇索引树上索引为6这一行
--------------------------------------------------------------------------------------
对不存在的记录加锁
 
事务1：
    begin;
    select * from t_lock_demo where normal_key = 8 for update;
 
事务2：
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (5, 5, 5, '5');（不阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE normal_key = 6;（不阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (7, 7, 7, '7');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (8, 8, 8, '8');（阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (9, 9, 9, '9');（阻塞）
    UPDATE t_lock_demo set no_key = 'demo' WHERE uniq_key = 10;（不阻塞）
    INSERT INTO t_lock_demo (`id`, `uniq_key`, `normal_key`, `no_key`) VALUES (11, 11, 11, '11');（不阻塞）
 
加锁情况：
1、normal_key二级索引树上间隙锁(6,10)
```
场景总结：通过普通索引加锁，当查询未匹配到记录时，行锁退化间隙锁，锁住查询条件所在的间隙；当查询匹配到记录时，会锁住加在所匹配记录上的临键锁和右侧的间隙锁。