# 房屋租赁管理系统 - 前后端分离改造

## 项目概述

本项目是一个房屋租赁管理系统，已经完成前后端分离改造，并适配MySQL 8.0数据库。

## 技术栈

### 后端
- Spring Boot 2.2.2
- MyBatis Plus 2.3
- MySQL 8.0
- Shiro 1.3.2

### 前端
- Vue 2.6
- Element UI
- Axios

## 项目结构

```
├── frontend-admin/      # 管理系统前端
│   ├── src/             # 前端源码
│   ├── public/          # 静态资源
│   ├── package.json     # 依赖配置
│   └── vue.config.js    # 前端配置
├── frontend-front/      # 用户系统前端
│   ├── src/             # 前端源码
│   ├── public/          # 静态资源
│   ├── package.json     # 依赖配置
│   └── vue.config.js    # 前端配置
├── springboot02098g12/  # 后端服务
│   ├── src/             # 后端源码
│   ├── pom.xml          # Maven依赖
│   └── application.yml  # 后端配置
├── db/                  # 数据库脚本
└── README.md            # 项目文档
```

## 改造内容

1. **前后端分离**
   - 将前端代码从后端resources目录分离到独立的frontend-admin和frontend-front目录
   - 配置前端代理，指向后端API
   - 实现CORS跨域支持

2. **MySQL 8.0适配**
   - 更新MySQL连接器版本为8.0.28
   - 使用新的驱动类com.mysql.cj.jdbc.Driver
   - 配置数据库连接URL，添加时区和SSL参数

3. **API接口优化**
   - 确保所有控制器使用@RestController注解
   - 优化响应格式，确保前后端数据交互顺畅

## 使用方法

### 后端服务

1. **启动MySQL服务**
   - 确保MySQL 8.0服务已启动
   - 创建数据库springboot02098g12
   - 执行db/springboot02098g12.sql脚本导入数据

2. **配置数据库连接**
   - 编辑springboot02098g12/src/main/resources/application.yml
   - 修改数据库用户名和密码

3. **启动后端服务**
   ```bash
   cd springboot02098g12
   mvn spring-boot:run
   ```
   - 服务将在 http://localhost:8080/springboot02098g12 运行

### 前端项目

#### 管理系统前端

1. **安装依赖**
   ```bash
   cd frontend-admin
   npm install
   ```

2. **启动开发服务器**
   ```bash
   npm run serve
   ```
   - 服务将在 http://localhost:8081 运行

#### 用户系统前端

1. **安装依赖**
   ```bash
   cd frontend-front
   npm install
   ```

2. **启动开发服务器**
   ```bash
   npm run serve
   ```
   - 服务将在 http://localhost:8082 运行

## 注意事项

1. **MySQL服务**
   - 确保MySQL 8.0服务已启动
   - 数据库用户名和密码需与application.yml配置一致

2. **端口占用**
   - 后端服务使用8080端口
   - 管理系统前端使用8081端口
   - 用户系统前端使用8082端口
   - 确保这些端口未被其他应用占用

3. **CORS配置**
   - 后端已配置CORS跨域支持
   - 前端代理配置已正确设置

4. **依赖管理**
   - 前端项目使用npm管理依赖
   - 后端项目使用Maven管理依赖
   - 确保所有依赖已正确安装

## 访问地址

- 后端API: http://localhost:8080/springboot02098g12
- 管理系统: http://localhost:8081
- 用户系统: http://localhost:8082