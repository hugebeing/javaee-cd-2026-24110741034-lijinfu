# SmartDeviceMonitor 智能设备监控系统

一个基于 **JavaEE8（`javax.*`）** 的 MVC 分层教学项目，用于演示设备登记、查询、编辑、编号唯一校验、变更留痕与登录拦截等完整 Web 业务闭环。

## 技术栈

| 类别 | 选型 | 说明 |
| --- | --- | --- |
| 规范 / 语言 | JavaEE 8，Java 8，Servlet 4.0，JSP + JSTL 1.2 | 全部使用 `javax.servlet.*` 命名空间 |
| 容器 | Apache Tomcat 9.0.x | **仅支持 Tomcat 9**，不支持 Tomcat 10/11 的 `jakarta.*` 命名空间 |
| 数据库 | MySQL 8.0，驱动 `mysql-connector-java 8.0.33` | 库名 `javaee_lab4`，表 `device` |
| 构建 | Maven 3.6+（本机 3.8.8），`maven-war-plugin 3.3.1` | 打包为 `SmartDeviceMonitor.war` |

> 基线约束：本项目不使用 `jakarta.*` 包名、不使用 JakartaEE 依赖、不配置 Tomcat 10+；如更换容器，必须保持 Tomcat 9 与 JDK 8。

## 核心功能

- 登录 / 注销：Session 记录登录用户，`LoginFilter` 拦截受保护路径，未登录跳转登录页。
- 设备列表：分页前的全量列表，展示编号、名称、类型、位置、状态、最近修改人与修改时间。
- 新增设备：表单录入，提交后回写列表。
- 编辑设备：修改名称 / 类型 / 位置 / 状态，记录操作人 `update_by` 与修改时间 `update_time`。
- 编号唯一校验：Service 层查重 + 数据库唯一键 `uk_device_code` 兜底，重复编号被拦截并提示。
- 总览统计：设备总数、在线、离线数量。
- 健康检查：`/health` 接口返回数据库连通状态与设备数量，供部署后探活。

## 本地开发启动

1. 准备环境：JDK 1.8、Maven 3.6+、Tomcat 9、MySQL 8.0。
2. 初始化数据库：执行 `sql/init.sql`（内含建库、建表、唯一约束与演示数据）。
3. 构建 WAR：在工程根目录执行 `mvn clean package -DskipTests`，产物为 `target/SmartDeviceMonitor.war`。
4. 部署：将 WAR 放入 Tomcat 9 的 `webapps` 目录，命令行启动 `startup.bat`（或 `startup.sh`）。
5. 访问：`http://localhost:8080/SmartDeviceMonitor/login.jsp`，测试账号 `admin` / `123456`。

数据库连接可通过环境变量 `DB_URL`、`DB_USER`、`DB_PASSWORD` 覆盖；未设置时回退到教学默认值，样例见 `config/db.properties.example`。

## 项目文档

| 文档 | 内容 |
| --- | --- |
| [需求文档.md](./需求文档.md) | 背景与目标、范围、角色权限、功能需求与验收标准、业务规则、非功能需求 |
| [架构与数据库文档.md](./架构与数据库文档.md) | 分层架构与包职责、请求映射、关键流程、数据库表设计与 DDL、资源管理 |
| [AI_LOG.md](./AI_LOG.md) | AI 辅助开发日志：每阶段提示要点、AI 产出、人工核验与修改 |
| [DEPLOY.md](./DEPLOY.md) | 部署文档：环境前提、初始化、构建、部署、验证、FAQ |
| [实验报告/](./实验报告) | 实验一至实验八报告（提交版） |
| [答辩材料/智能设备监控系统-课程设计答辩.pptx](./答辩材料/智能设备监控系统-课程设计答辩.pptx) | 课程设计答辩演示文稿（全稿背景统一版） |

## 部署方式

从零复现的完整步骤（环境前提、获取源码、初始化、构建、部署、验证、故障分支）见部署文档：

- [DEPLOY.md](./DEPLOY.md)

部署后可运行 `scripts/verify-deploy.ps1` 校验登录页与 `/health` 健康接口；Linux / 云服务器参考脚本见 `deploy/deploy.sh`。

## 目录结构

```
SmartDeviceMonitor/
├── pom.xml
├── README.md
├── DEPLOY.md
├── 需求文档.md
├── 架构与数据库文档.md
├── AI_LOG.md
├── 答辩材料/智能设备监控系统-课程设计答辩.pptx
├── sql/init.sql
├── config/db.properties.example
├── scripts/verify-deploy.ps1
├── deploy/deploy.sh
└── src/main/
    ├── java/com/smartdevice/
    │   ├── entity/    # Device 实体
    │   ├── dao/       # DeviceDAO（JDBC，PreparedStatement）
    │   ├── service/   # DeviceService（编号唯一、变更留痕）
    │   ├── servlet/   # 登录/列表/新增/编辑/总览/注销/健康检查
    │   ├── filter/    # 编码过滤器、登录过滤器
    │   └── util/      # DBUtil 连接工具
    └── webapp/        # JSP 视图与 WEB-INF/web.xml
```

## 配对部署验证

> 本节用于记录他人在独立环境中对本项目的部署验证结果。

- 截至本报告时点，**尚未获得搭档或教师在独立环境中部署本项目的记录**（无对方仓库部署记录、issue 链接或截图）；本项目在本机 Tomcat 9 + MySQL 8 环境已完成自部署回归验证，证据见实验七 / 实验八报告。
- 待搭档完成独立部署后，在此补充：部署人、环境、部署结果、对方仓库记录 / issue 链接 / 截图。
