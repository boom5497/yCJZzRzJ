# 前言

欢迎来到基于SSM（Spring、SpringMVC、MyBatis）的高校宿舍管理系统项目。本项目旨在为高校宿舍管理提供一套便捷、高效、实用的解决方案。通过本项目，您可以轻松实现宿舍分配、维修申请、宿舍检查等功能，为高校宿舍管理工作带来极大的便利。

# 内容介绍

本项目主要分为以下几个模块：宿舍管理、学生管理、维修管理、公告管理等。以下是各模块的简要介绍：

1. 宿舍管理：实现宿舍楼栋、房间、床位的信息管理，支持宿舍分配及调整。
2. 学生管理：对学生信息进行管理，包括基本信息、入住、退宿等操作。
3. 维修管理：学生可以提交维修申请，管理员可以查看申请并进行派单处理。
4. 公告管理：管理员可以发布宿舍相关公告，学生可以查看公告内容。

# 技术介绍

- 语言：Java
- 使用框架：Spring、SpringMVC、MyBatis
- 前端技术：JS、Vue、CSS3
- 开发工具：IDEA/Eclipse
- 数据库：MySQL 5.7/8.0
- 数据库管理工具：phpstudy/Navicat
- JDK版本：jdk1.8
- Maven：apache-maven 3.8.1-bin
- 前端环境：Node.Js 12\14\16

# 核心代码

以下是一段实现宿舍分配功能的代码示例：

```java
@Service
public class DormitoryService {

    @Autowired
    private DormitoryMapper dormitoryMapper;

    public boolean allocateDormitory(Integer studentId, Integer dormitoryId) {
        // 检查宿舍是否还有空床位
        Dormitory dormitory = dormitoryMapper.selectByPrimaryKey(dormitoryId);
        if (dormitory.getAvailable() <= 0) {
            return false;
        }

        // 分配宿舍
        dormitory.setAvailable(dormitory.getAvailable() - 1);
        dormitoryMapper.updateByPrimaryKey(dormitory);

        // 保存学生与宿舍的关联关系
        // ...

        return true;
    }
}
```

# 免费源码获取

```
5000套系统成品在线演示视频，复制到流浪器： 
```
```
https://www.yuque.com/yuqueyonghux32e1j/kxdc9g/ad8oz3bamkxmay0e#Cxun
```
![下载](https://img12.360buyimg.com/ddimg/jfs/t1/339687/11/1349/28408/68ad865fF412d7877/adaa650483a100f2.jpg)

# 项目截图

![封面图片](https://img13.360buyimg.com/ddimg/jfs/t1/324342/11/13774/144690/68b48b43F9fa41b23/ffc0f3e7659ddbd6.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/340709/21/4607/41281/68b48b1bFb1c15ab8/ae7c122e62cff7eb.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/329093/17/7242/85652/68b48b1cF2fed7883/d4b29043e7a432fa.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/340345/24/4657/53546/68b48b1dF6096b275/72bf9d29d8a3bac0.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/331929/35/7103/33748/68b48b1dFc37cf1fb/b54ea43e436220de.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/325057/33/13900/33494/68b48b1eF3e22f737/1bcd5ffceb71dcea.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/330232/26/6924/31657/68b48b1eF3608937b/6cadd76400bac39d.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/336413/10/4496/40350/68b48b1fFe462478d/6f15072803f207dd.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/338323/31/4625/37986/68b48b20F811ff598/d1c9266a46be513a.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/329355/15/7140/40814/68b48b20F67adc3d9/111fa0c86ed87c7d.jpg)
