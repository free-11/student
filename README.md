# 学生信息管理系统

一个前后端分离的学生信息管理练习项目：后端使用 Spring Boot 提供 REST API，前端使用 Vue 3 构建管理界面，数据存储在 MySQL 中。

## 技术栈

| 模块 | 技术 |
| --- | --- |
| 后端 | Java 21、Spring Boot 3.2、Spring MVC、Spring Security |
| 数据访问 | MyBatis、MySQL |
| 前端 | Vue 3、Vue Router、Axios、Vite |
| 构建 | Maven、npm |

## 项目结构

```text
student/
|-- src/            # Spring Boot 后端源码
|-- frontend/       # Vue 3 前端
|-- pom.xml         # 后端 Maven 配置
|-- run.ps1         # Windows 启动脚本（PowerShell）
`-- run.bat         # Windows 启动脚本（批处理）
```

## 本地运行

### 环境要求

- JDK 21
- MySQL 8
- Node.js 与 npm

### 后端

先在 MySQL 中准备好数据库，并按本地环境修改后端配置文件中的数据库连接信息，然后运行：

```bash
mvn spring-boot:run
```

### 前端

```bash
cd frontend
npm install
npm run dev
```

启动后按终端输出的地址在浏览器中访问前端页面。

## 说明

本项目为学习与课程练习用途，用于熟悉 Spring Boot + MyBatis + Vue 的前后端分离开发流程。
