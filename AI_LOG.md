# AI_LOG —— AI 辅助开发日志

| 项目 | 内容 |
| --- | --- |
| 项目 | 智能设备监控系统 SmartDeviceMonitor |
| 学号 / 姓名 | 24110741034 / 李锦福 |
| 记录范围 | 2026-11-03 至 2026-12-24（实验一至实验八及最终提交整理） |
| 记录方式 | 依据仓库提交历史（`git log`）与实际交付物整理，逐条记录 AI 参与的环节、产出与人工核验结果 |
| 版本 | v1.0（2026-12-24） |

## 一、使用原则

1. **AI 只做辅助，不做决策**：需求取舍、技术选型（JavaEE 8 / Tomcat 9 / JDK 8 / Maven / MySQL 8）由本人确定，AI 只在该基线内产出代码与文档草稿。
2. **代码必须能跑通才算完成**：AI 生成的每一段代码都在本机 JDK 1.8 + Tomcat 9.0.124 + MySQL 8.0 环境实际构建（`mvn clean package`）、部署（WAR 放入 `webapps` 后命令行 `startup.bat`）并浏览器回归验证。
3. **禁止越界的技术栈**：明确要求不使用 `jakarta.*`、不引入 Spring 等框架、不换成 Tomcat 10+，出现 Jakarta 依赖一律要求改回 `javax`。
4. **敏感信息不外泄**：数据库口令等通过环境变量（`DB_URL` / `DB_USER` / `DB_PASSWORD`）注入，仓库只提交 `config/db.properties.example` 样例。
5. **文档与代码同源**：`README.md`、`DEPLOY.md`、需求文档、架构与数据库文档中的类名、字段名、URL、版本号均与仓库实际文件核对后再落笔。

## 二、日志明细

| 序号 | 日期 | 任务 / 实验阶段 | 使用的 AI 能力 | 提示要点（概括） | AI 产出 | 人工核验与修改 | 结论 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | 2026-11-03 | 项目初始化（初次提交） | 对话式代码生成 | 用 JavaEE 做一个设备台账 Demo，Servlet + JSP + MySQL | 初始 Maven war 工程骨架、若干 Servlet/JSP 雏形 | 本机跑通后提交；发现初版混入 Jakarta 依赖，记为待迁移项 | 采纳（后续重构） |
| 02 | 2026-11-30 | 实验三/四：基线迁移 | 代码改写 + 构建报错诊断 | 全部改回 `javax.servlet.*`，锁定 Tomcat 9 + JDK 8，补建库建表脚本 | `pom.xml`（servlet 4.0.1 / jsp 2.2 / jstl 1.2 / mysql 8.0.33）、`sql/init.sql` | 逐项核对依赖 scope（servlet、jsp 为 provided）；`mvn clean package` 通过；确认 war 名与上下文路径 | 采纳（`281dfc8`） |
| 03 | 2026-11-30 | 实验四/五：分层与列表、新增 | 分层代码生成 + 注释补全 | 按 entity/dao/service/servlet 分层，列表用 JSTL/EL 渲染，新增做非空校验 | `Device`、`DeviceDAO`（PreparedStatement + `mapRow`）、`DeviceService`、`DeviceListServlet`、`AddDeviceServlet`、`deviceList.jsp`、`addDevice.jsp` | 复核 SQL 全部使用占位符；确认列表按 id 升序、中文不乱码；补充中文注释 | 采纳（`2b68e65`） |
| 04 | 2026-11-30 | 实验六：登录与会话 | 过滤器 + Session 代码生成 | 登录页 + Session 保存登录人 + 过滤器拦截未登录 + 统一 UTF-8 | `LoginServlet`、`LogoutServlet`、`EncodingFilter`、`LoginFilter`、`web.xml` 过滤器顺序、`login.jsp`、`dashboard.jsp` | 核对 `web.xml` 中 encoding 先于 login；验证未登录访问 `/deviceList` 被 302 到登录页；确认放行清单含 `/health` | 采纳（`0fabcda`） |
| 05 | 2026-12-01 | 实验五核心闭环：编辑、编号唯一、变更留痕 | 业务规则实现 + 边界条件推演 | 编辑要能回显并保存，编号重复要拦住（编辑排除自身），每次变更记录修改人和时间 | `EditDeviceServlet`、`DeviceDAO.countByCode(code, excludeId)`、`DeviceDAO.update`（`update_time=now()`）、`DeviceService.updateDevice` 校验链、`editDevice.jsp` | 手工构造三类用例验证：新增重复编号、编辑改成他人编号、编辑仅改状态不改编号；确认第二类被拦截、第三类可通过 | 采纳（`a56be89`） |
| 06 | 2026-12-01 | 实验七：部署加固 | 配置外置改造 + 探活接口 + 脚本 | 数据库口令不要写死，加健康检查接口，给可执行的验证脚本和故障排查分支 | `DBUtil` 的 `envOr` 环境变量回退、`HealthServlet`（200/UP、503/DOWN）、`scripts/verify-deploy.ps1`、`deploy/deploy.sh`、`DEPLOY.md`、`config/db.properties.example` | 实测两条分支：MySQL 正常返回 200/UP，停库后返回 503/DOWN；按 `DEPLOY.md` 从关 Tomcat 开始完整复演一遍部署 | 采纳（`a91a886`） |
| 07 | 2026-12-01 | 交付文档 | 文档结构化生成 | 把项目简介、技术栈、核心功能、启动步骤整理成 README | `README.md`（含目录结构、配对部署验证小节） | 核对文中类名、脚本路径与实际仓库一致；补「尚未获得他人在独立环境部署记录」的真实说明 | 采纳（`7d6e22e`） |
| 08 | 2026-12-01 | 实验一至实验八：实验报告整理 | 格式统一 + 表达精简 | 按课程模板补全各实验报告，去除红色标注，转为提交版 | 实验 1–8 报告排版整理与文字校订 | 逐份核对截图位置、命令与结果一致性；确认提交版已去除红色标注 | 采纳（`5676f79`、`673c677`） |
| 09 | 2026-12-24 | 提交合规整改 | 仓库体检 + 文档补写 | 仓库名改为课程要求格式，补齐 AI_LOG、需求文档、架构与数据库文档 | 仓库更名 `javaee-cd-2026-24110741034-lijinfu`；新增 `AI_LOG.md`、`需求文档.md`、`架构与数据库文档.md` | 三份文档中的类名、表结构、URL、版本号逐项与源码和 `sql/init.sql` 对照；完成提交并核对远端文件清单 | 采纳 |

## 三、AI 产出的核验方式（每次必做）

| 核验项 | 具体做法 |
| --- | --- |
| 能否编译 | `mvn clean package -DskipTests` 通过，产物 `target/SmartDeviceMonitor.war` |
| 能否部署 | WAR 放入 Tomcat 9 `webapps`，命令行 `startup.bat` 启动，日志出现 `Server startup in ... ms` |
| 功能是否正确 | 浏览器走完登录 → 列表 → 新增 → 编辑 → 总览全链路，并专项验证重复编号拦截、留痕字段 |
| 技术栈是否越界 | 全局搜索 `jakarta`，确认无残留；确认部署容器为 Tomcat 9 |
| 安全底线 | SQL 全部 `PreparedStatement`；仓库内无真实口令（仅 `db.properties.example`） |
| 文档是否与代码一致 | 类名、URL、表字段、版本号逐条对照源码与 `sql/init.sql` |

## 四、AI 使用中的典型问题与处理

1. **默认给出 Jakarta 写法**：早期生成内容使用了 `jakarta.servlet.*`，与 Tomcat 9 不兼容。处理：明确在提示中固定「JavaEE 8 / `javax` / Tomcat 9 / JDK 8」，并要求复查 `pom.xml` 依赖。
2. **编号唯一校验漏掉「排除自身」**：初次生成的编辑逻辑把自身也算作重复。处理：指出该边界条件，改为 `countByCode(code, id)`（`and id <> ?`）。
3. **口令硬编码**：初版 `DBUtil` 直接写死 root 口令。处理：改为环境变量优先、默认值回退，并把样例抽到 `config/db.properties.example`。
4. **文档与实现漂移**：文档中曾出现与代码不一致的接口路径。处理：所有文档落笔前以仓库文件为准逐条核对。

## 五、声明

- 本日志记录的 AI 参与范围仅限：代码草稿生成、错误诊断建议、文档草稿与排版整理。
- 需求分析、技术选型、验收判断、部署验证与最终提交均由本人完成。
- 报告中所有截图、命令输出均来自本人本机环境的真实执行结果。
