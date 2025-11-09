# 前言

中医药作为我国的传统瑰宝，越来越受到人们的关注。为了更好地传承和发扬中医药文化，同时满足现代人对于便捷购药的需求，我们开发了基于SSM（Spring+SpringMVC+MyBatis）框架的中药店电商平台。在此，我们为您提供详细的项目介绍和免费源码获取方式。

## 内容介绍

本项目是一个基于SSM框架的中药店电商平台，主要包括以下几个模块：用户模块、商品模块、购物车模块、订单模块和后台管理模块。用户可以在平台上浏览商品、添加购物车、提交订单、在线支付等操作。后台管理员可以对商品、订单等进行管理。

## 技术介绍

- 语言：Java
- 使用框架：Spring、SpringMVC、MyBatis
- 前端技术：JS、Vue、CSS3
- 开发工具：IDEA/Eclipse
- 数据库：MySQL 5.7/8.0
- 数据库管理工具：phpstudy/Navicat
- JDK版本：jdk1.8
- Maven：apache-maven 3.8.1-bin
- 前端环境：Node.Js 12\14\16

## 核心代码

以下是一段与项目相关的核心代码，展示了商品查询功能：

```java
// GoodsMapper.xml
<select id="queryGoods" resultType="com.example.entity.Goods">
    SELECT * FROM goods WHERE goods_name LIKE CONCAT('%', #{goodsName}, '%')
</select>

// GoodsService.java
public List<Goods> queryGoods(String goodsName) {
    return goodsMapper.queryGoods(goodsName);
}
```

## 免费源码获取

```
5000套系统成品在线演示视频，复制到流浪器： 
```
```
https://www.yuque.com/yuqueyonghux32e1j/kxdc9g/ad8oz3bamkxmay0e#Cxun
```
![下载](https://img12.360buyimg.com/ddimg/jfs/t1/339687/11/1349/28408/68ad865fF412d7877/adaa650483a100f2.jpg)

## 项目截图

![封面图片](https://img10.360buyimg.com/ddimg/jfs/t1/326942/37/18686/119803/68c1ba9fF6a31ad68/efa028f7cca670a6.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/337940/34/9312/64699/68c1ba77F914dd38e/2b37222b6ece9627.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/337822/2/9427/26473/68c1ba77F8cdfe272/234f7fdd3c82ee1b.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/333458/6/11858/66234/68c1ba77F678a573e/251943343aea0dfd.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/346958/31/1872/49320/68c1ba77F12349618/411781ca9c8fb78f.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/342757/11/1984/9497/68c1ba78F1bb1e272/89a734f63c034bd7.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/338248/6/9263/45895/68c1ba78Fcbe611a5/e736ac3bc6440cf5.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/332329/10/11872/36409/68c1ba79Fcec96c1e/dda93ac6c9b86317.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/337840/28/9325/25773/68c1ba79F9cce64b4/0e34cf07820fd102.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/342870/6/1928/59597/68c1ba79F51676648/841f07d8c44aed9e.jpg)

