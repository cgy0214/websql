<p align="center">
  <strong>简体中文</strong> | <a href="README.md">English</a>
</p>

<h1 align="center" style="margin: 30px 0 30px; font-weight: bold;">websql v4.0.7</h1>
<h4 align="center">网页SQL管理工具，SQL执行、Text2Sql、ETL同步、动态数据源、SQL管理等功能 ——— 简约而不简单</h4>

<p align="center">
	<a href="https://gitee.com/boy_0214/websql/stargazers"><img src="https://gitee.com/boy_0214/websql/badge/star.svg?theme=gvp"></a>
	<a href="https://gitee.com/boy_0214/websql/members"><img src="https://gitee.com/boy_0214/websql/badge/fork.svg?theme=gvp"></a>
	<a href="https://www.oracle.com/cn/java/technologies/downloads/"><img src="https://img.shields.io/badge/JDK-1.8+-orange)"></a>
    <a href="https://maven.apache.org"><img src="https://img.shields.io/badge/maven-3.5+-e4ec27.svg"></a>
    <a href="https://gitee.com/boy_0214/websql/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-GPL3.0-blue.svg"></a>
    <a href="https://websql.cgygeo.com"><img src="https://img.shields.io/badge/demo-%E6%BC%94%E7%A4%BA%E7%8E%AF%E5%A2%83-8A2BE2.svg"></a>
    <a href="https://gitee.com/boy_0214/websql/wikis/pages"><img src="https://img.shields.io/badge/wiki-%E5%B8%AE%E5%8A%A9%E6%96%87%E6%A1%A3-16b777.svg"></a>
    <a href="https://zread.ai/cgy0214/websql"><img src="https://img.shields.io/badge/Ask_Zread-_.svg?style=flat&color=00b0aa&labelColor=000000&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTQuOTYxNTYgMS42MDAxSDIuMjQxNTZDMS44ODgxIDEuNjAwMSAxLjYwMTU2IDEuODg2NjQgMS42MDE1NiAyLjI0MDFWNC45NjAxQzEuNjAxNTYgNS4zMTM1NiAxLjg4ODEgNS42MDAxIDIuMjQxNTYgNS42MDAxSDQuOTYxNTZDNS4zMTUwMiA1LjYwMDEgNS42MDE1NiA1LjMxMzU2IDUuNjAxNTYgNC45NjAxVjIuMjQwMUM1LjYwMTU2IDEuODg2NjQgNS4zMTUwMiAxLjYwMDEgNC45NjE1NiAxLjYwMDFaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00Ljk2MTU2IDEwLjM5OTlIMi4yNDE1NkMxLjg4ODEgMTAuMzk5OSAxLjYwMTU2IDEwLjY4NjQgMS42MDE1NiAxMS4wMzk5VjEzLjc1OTlDMS42MDE1NiAxNC4xMTM0IDEuODg4MSAxNC4zOTk5IDIuMjQxNTYgMTQuMzk5OUg0Ljk2MTU2QzUuMzE1MDIgMTQuMzk5OSA1LjYwMTU2IDE0LjExMzQgNS42MDE1NiAxMy43NTk5VjExLjAzOTlDNS42MDE1NiAxMC42ODY0IDUuMzE1MDIgMTAuMzk5OSA0Ljk2MTU2IDEwLjM5OTlaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik0xMy43NTg0IDEuNjAwMUgxMS4wMzg0QzEwLjY4NSAxLjYwMDEgMTAuMzk4NCAxLjg4NjY0IDEwLjM5ODQgMi4yNDAxVjQuOTYwMUMxMC4zOTg0IDUuMzEzNTYgMTAuNjg1IDUuNjAwMSAxMS4wMzg0IDUuNjAwMUgxMy43NTg0QzE0LjExMTkgNS42MDAxIDE0LjM5ODQgNS4zMTM1NiAxNC4zOTg0IDQuOTYwMVYyLjI0MDFDMTQuMzk4NCAxLjg4NjY0IDE0LjExMTkgMS42MDAxIDEzLjc1ODQgMS42MDAxWiIgZmlsbD0iI2ZmZiIvPgo8cGF0aCBkPSJNNCAxMkwxMiA0TDQgMTJaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00IDEyTDEyIDQiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgo8L3N2Zz4K&logoColor=ffffff"></a>

</p>



## 🎯 前言

- [快速开始](https://gitee.com/boy_0214/websql/wikis/Home)

开源不易，点个 star 鼓励一下吧！⭐

---

## 🔧 webSql 核心介绍

**webSql** 支持动态配置 `多数据源`、`权限控制`、在线 `执行SQL`、跨库 `查询`、数据`开发`、 AI` Text2Sql、常用 `SQL文本实时获取`、`导出、打印` 结果集、可控的 `日志记录`、团队 `数据隔离`、`危险` SQL限制运行、生产环境 `数据` 同步、`OpenAPI`、ETL抽取、元数据查询、SQL生成、定时 `监测数据趋势` 告警功能；众多功能集一身的 `SQL在线执行工具`。

---

## 🗄️ 支持的数据库产品

| 数据库            | 适配度 | 功能描述 |
|:---------------|:-----|:--------|
| MySQL          | ✅ | 支持所有功能 |
| Oracle         | ✅ | 支持所有功能 |
| H2             | ✅ | 支持所有功能 |
| PostgreSQL     | ✅ | 支持所有功能 |
| SQLite         | ✅ | 支持所有功能 |
| SQL Server     | ✅ | 不支持元数据 |
| 达梦数据库          | ✅ | 支持所有功能 |
| Doris          | ✅ | 支持所有功能 |
| TiDB           | ✅ | 支持所有功能 |
| ClickHouse     | ✅ | 支持所有功能 |
| OceanBase      | ✅ | 支持所有功能 |
| 自定义数据源         | 部分 | 不支持元数据 |
| 人大金仓 Kingbase8 | 部分 | 不支持元数据 |
| 神州通用 Oscar     | 部分 | 不支持元数据 |
| 阿里云 MaxCompute | 部分 | 不支持元数据 |

---

## ⚙️ 软件架构

| 技术栈 | 模块 | 描述     |
|:------|:---|:-------|
| Spring Boot | 后端 | 后端框架   |
| JPA | 后端 | 数据层    |
| Druid | 后端 | 连接池    |
| sa-token | 后端 | 权限框架   |
| fastjson | 后端 | JSON工具 |
| easyCaptcha | 后端 | 验证码    |
| langchain4j | 后端 | ai框架   |
| Layui | 前端 | 前端框架   |
| CodeMirror | 前端 | 编辑器    |

---

## 📦 WebSql 功能模块一览

WebSql 主要功能模块：

- **数据源管理** —— 数据源动态配置多种数据库连接进行入池
- **SQL管理** —— SQL窗口执行脚本，功能强大；SQL列表保存常用SQL文本
- **日志管理** —— 执行脚本记录，登录系统会产生详细日志可供查询
- **用户管理** —— 可新增不同用户，赋予不同操作权限登录系统使用
- **团队管理** —— 不同团队之间，数据完全隔离，更细致的权限控制
- **监测管理** —— 不同团队自定义SQL，定时执行数据监测，达到阈值自定义告警通知
- **参数设置** —— 参数设置中可以操作更多细致化控制
- **OpenAPI** —— 支持HTTP调用系统接口形式执行SQL动作 [<a href='https://gitee.com/boy_0214/websql/wikis/pages?sort_id=7884992&doc_id=3405209'>查看示例</a>]
- **枢易方舟** —— 实现多源、跨库的数据同步，支持定时ETL任务，并提供便捷的执行计划管理
- **开箱即用** —— 提供jar、docker镜像，内置H2数据库，一条命令即可启动，真正的开箱即用

---


## 🚀 应用部署

[多种部署方式推荐](https://gitee.com/boy_0214/websql/wikis/pages?sort_id=7654654&doc_id=3405209#-%E9%83%A8%E7%BD%B2%E6%96%B9%E5%BC%8F)

### JAR部署

- **运行环境**：JDK 8 / JDK 17
- **数据库**：使用内置H2不需要独立安装数据库及创建表结构，系统会自动创建
- **默认端口**：80
- **访问路径**：http://localhost/index
- **指定端口号**：--server.port=8080
- **默认登录账号**：admin/admin

```bash
nohup java -jar websql.jar >> web.log &
```

### Docker部署

> 运行下面命令,拉取最新镜像并创建容器;参数可自行修改 📚 [开发文档](https://gitee.com/boy_0214/websql/wikis/pages?sort_id=7676296&doc_id=3405209)
```bash
docker run -di \
  -name websql \
  -v Your Path:/websql/data \
  -e H2_CONSOLE_ENABLED=true \
  -e DRUID_ENABLED=true \
  -e OPENAI_API_KEY=Your Key\
  -p 80:80 \
  registry.cn-beijing.aliyuncs.com/cgycms/websql:latest
  
  # 查看日志
docker logs websql
```

---

## 🌐 演示环境

[演示环境](https://websql.cgygeo.com)


账号密码：**demo** / **demo123**

> 配置较低，可能会出现不稳定情况。

---


## 👨‍💻 参与贡献

欢迎参与开发，欢迎提issue、pr，项目地址：[https://gitee.com/boy_0214/websql](https://gitee.com/boy)

📚 [开发文档](https://gitee.com/boy_0214/websql/wikis/pages?sort_id=7676296&doc_id=3405209)


---

## 🚀 未来规划

- **聚焦大数据开发平台基础架构**  
  优化核心框架，提升稳定性与扩展性，支撑更高效的海量数据开发流程。

- **整合轻量级数据可视化平台**  
  提供简洁、直观的数据展示与交互功能，助力快速洞察数据价值。

始终秉持 **"简约而不简单"** 的理念，聚焦大数据开发领域，追求功能简洁、体验流畅、易用可靠。

欢迎参与贡献，共同打造一个实用, 高效的开源数据产品。

## 💬 交流群

**QQ交流群**：498265967 [<a href="http://qm.qq.com/cgi-bin/qm/qr?_wv=1027&k=HHuK-ks_qF9KdaWI8UuIPzp22Qg3jSJ7&authKey=fBFgaomxUn3%2BfMgrRzHq9ZMyBZZ0eSAaU2JBO1oXe94RbnkUhlSI2SKjHjVK8Mij&noverify=0&group_code=498265967">点击加入</a>]

<img src="https://foruda.gitee.com/images/1698638140621421548/945994da_1509614.jpeg" width="230px" title="微信群" />

<br>

- 群主虽然是个菜鸟但是乐于助人 🤝
- 第一时间收到框架更新通知 🔔
- 第一时间收到框架 bug 通知 🐛

---

## 📈 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=viarotel-org/escrcpy,https:/,gitee.com/boy_0214&type=Date)](https://star-history.com/#viarotel-org/escrcpy&https:/&gitee.com/boy_0214&Date)