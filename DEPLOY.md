# SmartDeviceMonitor 部署文档（DEPLOY.md）

> 智能设备监控系统，JavaEE8（javax.*）+ Tomcat 9 + JDK 1.8 + Maven 3.8 + MySQL 8。
> 本文档面向没有参与本项目开发的同学，按步骤即可在一台干净机器上把项目跑起来并通过浏览器访问。

## 一、环境前提

| 软件 | 版本要求 | 本机实际版本 / 路径 |
| --- | --- | --- |
| JDK | 1.8（必须 8，不要用 JDK 11+ 配 Tomcat 9 之外的容器） | JDK 1.8.0_512，`JAVA_HOME=C:\Javajdk8` |
| Maven | 3.6+（本机 3.8.8） | `D:\MAVEN\apache-maven-3.8.8`；若 `mvn` 未加入 PATH，使用 `bin\mvn.cmd` 全路径调用 |
| Tomcat | 9.0.x（必须 9，不支持 Tomcat 10 的 jakarta 命名空间） | 9.0.124，`C:\TOMCAT9\apache-tomcat-9.0.124` |
| MySQL | 8.0.x | 本机 `localhost:3306`，账号 `root` / 密码 `700897`；连接配置可通过环境变量 `DB_URL` / `DB_USER` / `DB_PASSWORD` 覆盖（见第三节） |
| 浏览器 | Chrome / Edge 任意近期版本 | 用于验证访问 |

> 技术基线约束：本项目使用 `javax.servlet.*`，**只能部署到 Tomcat 9**；不要放到 Tomcat 10/11，否则类名冲突无法启动。

## 二、获取源码

```bash
# 使用课程提交仓库地址克隆（Gitee 仓库名：device-monitor / javaee-cd-2026-24110741034-lijinfu，同一份代码）
git clone https://gitee.com/yjf-lostfound/device-monitor.git
cd device-monitor
```

工程根目录结构：

```
SmartDeviceMonitor/
├── pom.xml                  # Maven 构建配置，打包为 war
├── sql/init.sql             # 数据库初始化脚本（建库、建表、唯一约束、演示数据）
├── config/db.properties.example  # 数据库连接配置模板（环境变量样例）
├── scripts/verify-deploy.ps1     # 部署后健康验证脚本（Windows PowerShell）
├── deploy/deploy.sh              # 云服务器（Linux）部署脚本参考
├── src/main/java/com/smartdevice/
│   ├── entity/              # Device 实体
│   ├── dao/                 # DeviceDAO（JDBC，PreparedStatement）
│   ├── service/             # DeviceService（业务规则：编号唯一、变更留痕）
│   ├── servlet/             # 登录/列表/新增/编辑/总览/注销/健康检查
│   ├── filter/              # 编码过滤器、登录过滤器
│   └── util/                # DBUtil 连接工具（环境变量优先，默认值回退）
└── src/main/webapp/         # JSP 视图与 WEB-INF/web.xml
```

## 三、数据库初始化

1. 确保 MySQL 服务已启动，端口 3306。
2. 执行初始化脚本（脚本内含建库 `javaee_lab4`、建表 `device`、编号唯一约束与演示数据）：

```bash
# Windows（mysql.exe 在 PATH 时可直接用 mysql）
mysql -uroot -p700897 < sql/init.sql

# 或登录后 source
mysql -uroot -p700897
mysql> source sql/init.sql;
```

3. 校验表结构与数据：

```sql
USE javaee_lab4;
SHOW COLUMNS FROM device;
SELECT id, code, name, status, update_by, update_time FROM device;
```

`device` 表关键字段：`code`（编号，唯一键 `uk_device_code`）、`name`、`type`、`location`、`status`（在线/离线）、`create_time`、`update_by`（最后修改人）、`update_time`（最后修改时间）。

> 数据库连接配置已外置（实验七加固）：优先读取环境变量 `DB_URL`、`DB_USER`、`DB_PASSWORD`，未设置时回退到本机教学默认值。
> 更换数据库时，优先在启动 Tomcat 前设置上述环境变量，无需改源码；配置样例见 `config/db.properties.example`。
> 仅当需要修改默认回退值时，才调整 `src/main/java/com/smartdevice/util/DBUtil.java` 后重新打包。

## 四、构建 WAR 包

在工程根目录执行：

```bash
# 确保 JAVA_HOME 指向 JDK 8
set JAVA_HOME=C:\Javajdk8        # Windows cmd
# export JAVA_HOME=/path/to/jdk8 # Linux

mvn clean package -DskipTests
```

构建成功后产物位于：

```
target/SmartDeviceMonitor.war
```

## 五、部署到 Tomcat 9（脱离 IDE）

本项目不在 IDE（IDEA/Trae）内部启动，而是把 WAR 交给独立安装的 Tomcat 9，用命令行启动。

### 1. 停止旧实例（如已运行）

```bash
# Windows
cd C:\TOMCAT9\apache-tomcat-9.0.124\bin
shutdown.bat
```

### 2. 清理旧应用并放入新 WAR

```powershell
$tomcat = "C:\TOMCAT9\apache-tomcat-9.0.124"
# 删除旧解压目录与旧 war，避免残留
Remove-Item "$tomcat\webapps\SmartDeviceMonitor" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item "$tomcat\webapps\SmartDeviceMonitor.war" -Force -ErrorAction SilentlyContinue
# 拷入新构建的 war
Copy-Item "target\SmartDeviceMonitor.war" "$tomcat\webapps\SmartDeviceMonitor.war"
```

### 3. 命令行启动 Tomcat

```bash
cd C:\TOMCAT9\apache-tomcat-9.0.124\bin
startup.bat
```

启动后 Tomcat 会自动解压 `webapps\SmartDeviceMonitor.war` 为同名目录。首次启动约需 10–20 秒，可观察 `logs\catalina.<日期>.log` 与控制台输出确认 `Server startup in xxx ms`。

## 六、验证访问

### 1. 本机验证

浏览器打开登录页：

```
http://localhost:8080/SmartDeviceMonitor/login.jsp
```

测试账号：`admin` / `123456`。

登录后核心业务闭环：

1. 进入「设备列表」查看全部设备；
2. 点「登记新增设备」录入一条记录，提交后回到列表可见；
3. 点某条记录「编辑」，修改名称 / 位置 / 状态后保存，列表中该记录更新，且「最近修改人」「最近修改时间」被记录；
4. 总览页统计设备总数、在线、离线数量。

### 2. 局域网 / 外部设备验证

查看本机局域网 IP（Windows：`ipconfig`，WLAN 网卡 IPv4）：

```
http://172.26.39.106:8080/SmartDeviceMonitor/login.jsp
```

同一局域网内的另一台电脑或手机浏览器访问上面地址即可。若打不开，检查：

- Windows 防火墙是否放行入站 8080 端口；
- Tomcat `conf/server.xml` 中 HTTP Connector 端口（默认 8080）；
- 两台设备是否在同一网段。

### 3. 命令行健康检查

```bash
# 登录页可达性检查，期望返回 200
curl -I http://localhost:8080/SmartDeviceMonitor/login.jsp

# 健康检查接口（未登录可访问）：数据库连通返回 200 与 UP 文本，失败返回 503 与 DOWN
curl http://localhost:8080/SmartDeviceMonitor/health
# 期望：UP - database connected, device count = n
```

也可直接运行部署后验证脚本（Windows PowerShell），依次检查登录页与健康接口：

```powershell
pwsh -File scripts\verify-deploy.ps1
```

## 七、业务规则说明（非纯 CRUD）

1. **设备编号全局唯一**：新增、编辑时在 Service 层查重，编辑排除自身；数据库层另有唯一键 `uk_device_code` 兜底。重复编号会被拦截并提示「设备编号【xxx】已存在 / 已被其他设备占用」。
2. **变更留痕**：新增与编辑都会把当前登录用户写入 `update_by`，编辑时由数据库 `now()` 刷新 `update_time`，列表页展示最近修改人与修改时间。
3. **登录拦截**：除登录页、登录接口、注销接口外，其余路径经 `LoginFilter` 校验 Session，未登录访问受保护资源会 302 重定向到登录页。

## 八、常见问题（FAQ）

| 现象 | 原因与处理 |
| --- | --- |
| 启动报 `ClassNotFoundException: javax.servlet...` 或类找不到 | 误用 Tomcat 10/11；本项目是 javax 命名空间，必须用 Tomcat 9。 |
| 登录页能打开，列表/操作报数据库连接失败 | 检查 MySQL 是否启动；核对环境变量 `DB_URL`/`DB_USER`/`DB_PASSWORD`（未设置则用默认值）；检查连接串 `serverTimezone`、`allowPublicKeyRetrieval` 与 `characterEncoding` 参数。可先访问 `/health` 接口，返回 DOWN 时消息即数据库异常原因。 |
| 页面中文乱码 | 确认 `EncodingFilter` 已映射 `/*`，JSP 与响应均为 UTF-8；数据库连接串含 `characterEncoding=utf8`。 |
| 提交新增报编号重复 | 业务规则拦截属正常现象；换一个未占用的编号即可。 |
| WAR 放入后长时间 404 / 目录未生成 | WAR 尚未解压完成，等待 10–20 秒；查看 `logs\catalina.<日期>.log` 是否有部署异常；确认 `webapps\SmartDeviceMonitor` 解压目录已生成。 |
| 上下文路径错误（404 或访问不到） | 上下文路径与 WAR 文件名一致，为 `/SmartDeviceMonitor`；确认浏览器地址栏路径拼写正确，未把 WAR 改名导致上下文变化。 |
| 8080 端口被占用 | 先用 `netstat -ano | findstr 8080` 定位占用进程；修改 `conf/server.xml` 的 Connector 端口，或先关闭占用 8080 的其他 Tomcat/进程。 |
| 误用 Tomcat 10/11 启动报类找不到 | 本项目为 javax 命名空间，必须用 Tomcat 9；Tomcat 10/11 使用 jakarta 命名空间，类名不兼容，换用 Tomcat 9 即可。 |
| 手机/其他电脑打不开 | 放行防火墙 8080 入站规则，确认双方同网段，使用局域网 IP 而非 localhost。 |

## 九、技术与版本清单

- 语言 / 规范：Java 8，Servlet 4.0（JavaEE8，javax.*），JSP + JSTL 1.2
- 容器：Apache Tomcat 9.0.124
- 数据库：MySQL 8.0，驱动 `mysql-connector-java 8.0.33`
- 构建：Maven 3.8.8，`maven-war-plugin 3.3.1`
- 上下文路径：`/SmartDeviceMonitor`

## 十、部署工件清单

| 工件 | 仓库路径 | 说明 |
| --- | --- | --- |
| 部署文档 | `DEPLOY.md` | 环境前提、获取源码、初始化、构建、部署、验证与故障分支 |
| 数据库初始化脚本 | `sql/init.sql` | 建库 `javaee_lab4`、建表 `device`、唯一约束与演示数据 |
| 配置文件模板 | `config/db.properties.example` | 数据库连接环境变量样例（DB_URL/DB_USER/DB_PASSWORD） |
| 部署后验证脚本 | `scripts/verify-deploy.ps1` | Windows PowerShell 检查登录页与 `/health` 健康接口 |
| 云服务器部署脚本 | `deploy/deploy.sh` | Linux 下初始化库、清理旧应用、拷贝 WAR、启动 Tomcat 9 的参考脚本 |
| WAR 构建产物 | `target/SmartDeviceMonitor.war` | 由 `mvn clean package -DskipTests` 生成，不入版本库 |
