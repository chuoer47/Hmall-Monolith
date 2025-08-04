# 黑马商城 - 单体项目

该仓库帮助学习[黑马商城微服务](https://www.bilibili.com/video/BV1S142197x7)
的初学者快速了解/部署该单体项目。

## 项目简介

黑马商城是一个基于单体架构的电子商务平台。该项目包含商品展示、用户管理、购物车、订单处理、支付集成等核心电商功能，适合作为学习和二次开发的基础框架。

项目采用前后端分离的开发模式。部署为单体应用，后续将拆分微服务架构。

由于微服务开发的相关视频没有详细介绍该单体项目，本仓库为个人后端学习，在`学习笔记`文件夹中记录相关学习笔记。

## 技术栈

### 后端
- 框架：Spring Boot 
- 持久层：MyBatis-Plus
- 数据库：MySQL
- 缓存：Redis
- 安全：Spring Security
- API文档：Swagger/OpenAPI

### 部署
- 服务器：Nginx
- 容器化：Docker (可选)

## 安装与配置

1. 创建数据库，导入初始化数据：

根据`mysql`文件夹中的相关SQL语句创建数据库并导入初始化数据。

2. 修改数据库配置：
   
编辑 `src/main/.../resources/application_dev.yml` 文件，修改数据库连接信息：


3. 配置Redis(可选)

4. 构建与启动后端

5. 安装与启动前端

## 使用说明

1. 后端服务启动后，API文档可访问：`http://localhost:8080/doc.html`
2. 前端服务启动后，可访问：`http://localhost:18080`
3. 默认账号：jack/123


## 项目结构
```
hmall\  # 项目根目录
├── hm-common\  # 公共模块：存放共用工具类、配置、异常处理等
│   ├── pom.xml  # 公共模块依赖配置
│   ├── src\
│   │   ├── main\
│   │   │   ├── java\
│   │   │   │   └── com\
│   │   │   │       └── hmall\
│   │   │   │           └── common\
│   │   │   │               ├── advice\  # 全局异常处理切面
│   │   │   │               │   └── CommonExceptionAdvice.java  # 统一异常处理类
│   │   │   │               ├── config\  # 公共配置类
│   │   │   │               │   ├── JsonConfig.java  # JSON序列化配置
│   │   │   │               │   └── MyBatisConfig.java  # MyBatis公共配置
│   │   │   │               ├── domain\  # 公共数据模型
│   │   │   │               │   ├── PageDTO.java  # 分页结果封装
│   │   │   │               │   ├── PageQuery.java  # 分页查询参数
│   │   │   │               │   └── R.java  # 统一响应结果封装
│   │   │   │               ├── exception  # 自定义异常类
│   │   │   │               └── utils  # 公共工具类
│   │   │   └── resources\
│   │   │       └── META-INF\
│   │   │           ├── spring-configuration-metadata.json  # 配置元数据
│   │   │           └── spring.factories  # Spring自动配置入口
│   │   └── test\  # 公共模块测试代码
│   │       └── java\
├── hm-service\  # 业务服务模块：核心业务逻辑实现
│   ├── pom.xml  # 服务模块依赖配置
│   ├── src\
│   │   ├── main\
│   │   │   ├── java\
│   │   │   │   └── com\
│   │   │   │       └── hmall\
│   │   │   │           ├── HMallApplication.java  # 应用启动类
│   │   │   │           ├── config  # 服务特定配置
│   │   │   │           ├── controller  # 接口控制器
│   │   │   │           ├── domain  # 业务数据模型
│   │   │   │           │   ├── dto  # 数据传输对象
│   │   │   │           │   ├── po  # 持久化对象（数据库映射）
│   │   │   │           │   ├── query  # 查询参数对象
│   │   │   │           │   └── vo  # 视图返回对象
│   │   │   │           ├── enums  # 业务枚举类
│   │   │   │           ├── interceptor  # 拦截器
│   │   │   │           ├── mapper  # 数据访问层
│   │   │   │           ├── service  # 业务服务接口
│   │   │   │           │   └── impl  # 业务服务实现
│   │   │   │           └── utils\  # 服务特定工具类
│   │   │   └── resources\  # 服务配置资源
│   │   │       ├── application-dev.yaml  # 开发环境配置
│   │   │       ├── application-local.yaml  # 本地环境配置
│   │   │       ├── application.yaml  # 主配置文件
│   │   │       ├── hmall.jks  # 证书文件（用于HTTPS等）
│   │   │       └── mapper  # MyBatis映射文件
│   │   └── test  # 服务模块测试代码
└── pom.xml  # 项目总父pom，管理全局依赖和模块
```

## 资源链接

- [黑马商城](https://www.bilibili.com/video/BV1S142197x7)
- [下载链接](https://pan.baidu.com/s/1JX0fhmV82mgPeBBbAMNV0w?pwd=7988#list/path=%2Fsharelink3232509500-557912393106311%2F0%E3%80%812024%E6%9C%80%E6%96%B0SpringCloud%E5%BE%AE%E6%9C%8D%E5%8A%A1%E5%BC%80%E5%8F%91%E4%B8%8E%E5%AE%9E%E6%88%98%2FSpringCloud%E5%BE%AE%E6%9C%8D%E5%8A%A1%E2%80%94%E8%B5%84%E6%96%99%2Fday03-%E5%BE%AE%E6%9C%8D%E5%8A%A101%2F%E8%B5%84%E6%96%99&parentPath=%2Fsharelink3232509500-557912393106311)
- [MyBatis-Plus中文开发文档](https://baomidou.com/introduce/)


## 致谢

感谢黑马提供的学习资源。