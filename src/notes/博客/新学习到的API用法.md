# 新学习到的API用法

## SpringBoot自带的工具类

- ObjectUtils  isEmpty()挺好用的拿来判断字符串有没有内容
- DigestUtil
- BeanUtils.copyProperties （record的也可以复制到class的bean对象）

## Apache的工具类

- apache 的common包
  - StringUtils.join(dateList, ",");  将list转换为字符串，中间用分隔符分隔开
  - 

## Stream流

- 组装数据时的几个新用法

  - ```java
    Map<Long, Orders> ordersMap = ordersList.stream().collect(Collectors.toMap(Orders::getId, orders -> orders));
    ```

  - ```java
    Map<Long, List<OrderDetail>> orderDetailListByGrouping = orderDetailList.stream().collect(Collectors.groupingBy(OrderDetail::getOrderId));
    ```

  - ```java
    Collections.emptyList()
    CollectionUtils.isEmpty(ordersList)
    ```


  - ```java
    //bizIds    = [100, 200, 300, 400]
    //objects   = [true, false, true, false]   ← 100和300被该用户点赞过
    
    //IntStream.range 生成:  0, 1, 2, 3
    //filter 后留下:        0, 2          （0和2对应true）
    //mapToObj 换成id:      100, 300
    //collect 成 Set:      {100, 300}    ← 返回结果
    
    IntStream.range(0, objects.size())
        .filter(i-> BooleanUtil.isTrue((Boolean) objects.get(i)))
        .mapToObj(i-> bizIds.get(i))
        .collect(Collectors.toSet());
    ```



- Duration

  - Duration.ofHours(12) 表示现在的时间加上12小时的时间，结合duration对象.toMillis()可以很方便得到12小时后的毫秒

    等价于`System.currentMillis() + 12h的毫秒` 

- BeanUtil hutool工具包的

  - copyList：把一个A类型的list转换成一个B类型的list

- Math包

  - max方法

- TimeUnit包

  - convert



## Lombok

- 给dto写一个of方法

  ```java
  @Data
  @AllArgsConstructor(staticName = "of")//就是这一行
  ```

  

## Mysql小技巧

- 让使用in去查找时，结果和参数保持同一顺序



## Redis小技巧

ZSet的popmin