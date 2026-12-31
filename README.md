<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

<h1 align="center" style="margin: 30px 0 30px; font-weight: bold;">websql v4.0.7</h1>
<h4 align="center">A web-based SQL management tool for SQL execution, Text2SQL, ETL sync, dynamic data sources, SQL management and more — Simple yet powerful</h4>

<p align="center">
	<a href="https://gitee.com/boy_0214/websql/stargazers"><img src="https://gitee.com/boy_0214/websql/badge/star.svg?theme=gvp"></a>
	<a href="https://gitee.com/boy_0214/websql/members"><img src="https://gitee.com/boy_0214/websql/badge/fork.svg?theme=gvp"></a>
	<a href="https://www.oracle.com/cn/java/technologies/downloads/"><img src="https://img.shields.io/badge/JDK-1.8+-orange)"></a>
    <a href="https://maven.apache.org"><img src="https://img.shields.io/badge/maven-3.5+-e4ec27.svg"></a>
    <a href="https://gitee.com/boy_0214/websql/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-GPL3.0-blue.svg"></a>
    <a href="https://websql.cgygeo.com"><img src="https://img.shields.io/badge/demo-Live%20Demo-8A2BE2.svg"></a>
    <a href="https://gitee.com/boy_0214/websql/wikis/pages"><img src="https://img.shields.io/badge/wiki-Documentation-16b777.svg"></a>
    <a href="https://zread.ai/cgy0214/websql"><img src="https://img.shields.io/badge/Ask_Zread-_.svg?style=flat&color=00b0aa&labelColor=000000&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTQuOTYxNTYgMS42MDAxSDIuMjQxNTZDMS44ODgxIDEuNjAwMSAxLjYwMTU2IDEuODg2NjQgMS42MDE1NiAyLjI0MDFWNC45NjAxQzEuNjAxNTYgNS4zMTM1NiAxLjg4ODEgNS42MDAxIDIuMjQxNTYgNS42MDAxSDQuOTYxNTZDNS4zMTUwMiA1LjYwMDEgNS42MDE1NiA1LjMxMzU2IDUuNjAxNTYgNC45NjAxVjIuMjQwMUM1LjYwMTU2IDEuODg2NjQgNS4zMTUwMiAxLjYwMDEgNC45NjE1NiAxLjYwMDFaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00Ljk2MTU2IDEwLjM5OTlIMi4yNDE1NkMxLjg4ODEgMTAuMzk5OSAxLjYwMTU2IDEwLjY4NjQgMS42MDE1NiAxMS4wMzk5VjEzLjc1OTlDMS42MDE1NiAxNC4xMTM0IDEuODg4MSAxNC4zOTk5IDIuMjQxNTYgMTQuMzk5OUg0Ljk2MTU2QzUuMzE1MDIgMTQuMzk5OSA1LjYwMTU2IDE0LjExMzQgNS42MDE1NiAxMy43NTk5VjExLjAzOTlDNS42MDE1NiAxMC42ODY0IDUuMzE1MDIgMTAuMzk5OSA0Ljk2MTU2IDEwLjM5OTlaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik0xMy43NTg0IDEuNjAwMUgxMS4wMzg0QzEwLjY4NSAxLjYwMDEgMTAuMzk4NCAxLjg4NjY0IDEwLjM5ODQgMi4yNDAxVjQuOTYwMUMxMC4zOTg0IDUuMzEzNTYgMTAuNjg1IDUuNjAwMSAxMS4wMzg0IDUuNjAwMUgxMy43NTg0QzE0LjExMTkgNS42MDAxIDE0LjM5ODQgNS4zMTM1NiAxNC4zOTg0IDQuOTYwMVYyLjI0MDFDMTQuMzk4NCAxLjg4NjY0IDE0LjExMTkgMS42MDAxIDEzLjc1ODQgMS42MDAxWiIgZmlsbD0iI2ZmZiIvPgo8cGF0aCBkPSJNNCAxMkwxMiA0TDQgMTJaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00IDEyTDEyIDQiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgo8L3N2Zz4K&logoColor=ffffff"></a>

</p>



## 🎯 Introduction

- [Quick Start](https://gitee.com/boy_0214/websql/wikis/Home)

Open source is not easy. Give us a star to show your support! ⭐

---

## 🔧 What is webSql?

**webSql** is an all-in-one **online SQL execution tool** that supports dynamically configured **multiple data sources**, **access control**, online **SQL execution**, cross-database **queries**, data **development**, AI **Text2SQL**, quick access to frequently used **SQL snippets**, **exporting and printing** result sets, controllable **logging**, team **data isolation**, blocking **dangerous** SQL statements, production **data** synchronization, **OpenAPI**, ETL extraction, metadata queries, SQL generation, and scheduled **data trend monitoring** with alerting.

---

## 🗄️ Supported Databases

| Database | Compatibility | Description |
|:---------------|:-----|:--------|
| MySQL | ✅ | All features supported |
| Oracle | ✅ | All features supported |
| H2 | ✅ | All features supported |
| PostgreSQL | ✅ | All features supported |
| SQLite | ✅ | All features supported |
| SQL Server | ✅ | Metadata not supported |
| DM (Dameng) | ✅ | All features supported |
| Doris | ✅ | All features supported |
| TiDB | ✅ | All features supported |
| ClickHouse | ✅ | All features supported |
| OceanBase | ✅ | All features supported |
| Custom data source | Partial | Metadata not supported |
| Kingbase8 (Kingbase) | Partial | Metadata not supported |
| Oscar (Shenzhou General) | Partial | Metadata not supported |
| Alibaba Cloud MaxCompute | Partial | Metadata not supported |

---

## ⚙️ Architecture

| Tech Stack | Layer | Description |
|:------|:---|:-------|
| Spring Boot | Backend | Backend framework |
| JPA | Backend | Data access layer |
| Druid | Backend | Connection pool |
| sa-token | Backend | Authentication and authorization framework |
| fastjson | Backend | JSON utility |
| easyCaptcha | Backend | Captcha |
| langchain4j | Backend | AI framework |
| Layui | Frontend | Frontend framework |
| CodeMirror | Frontend | Editor |

---

## 📦 Feature Modules

Main modules of WebSql:

- **Data Source Management** — Dynamically configure multiple database connections and manage them in a pool
- **SQL Management** — Powerful SQL window for executing scripts, plus a SQL list for saving frequently used SQL snippets
- **Log Management** — Records of executed scripts; logging into the system generates detailed logs for querying
- **User Management** — Create users and assign different operational permissions for system access
- **Team Management** — Complete data isolation between teams for finer-grained permission control
- **Monitoring Management** — Teams define custom SQL for scheduled data monitoring, with configurable alert notifications when thresholds are reached
- **Parameter Settings** — Additional fine-grained controls available in settings
- **OpenAPI** — Execute SQL via HTTP API calls [<a href='https://gitee.com/boy_0214/websql/wikis/pages?sort_id=7884992&doc_id=3405209'>View examples</a>]
- **Shuyi Fangzhou (Big Data Development)** — Multi-source, cross-database data synchronization with scheduled ETL tasks and convenient execution plan management
- **Ready Out of the Box** — JAR and Docker image provided, with an embedded H2 database; start with a single command

---



## 🚀 Deployment

[Recommended deployment options](https://gitee.com/boy_0214/websql/wikis/pages?sort_id=7654654&doc_id=3405209#-%E9%83%A8%E7%BD%B2%E6%96%B9%E5%BC%8F)

### JAR Deployment

- **Runtime**: JDK 8 / JDK 17
- **Database**: Uses embedded H2 — no need to install a separate database or create table structures; they are created automatically
- **Default port**: 80
- **Access URL**: http://localhost/index
- **Custom port**: --server.port=8080
- **Default credentials**: admin/admin

```bash
nohup java -jar websql.jar >> web.log &
```

### Docker Deployment

> Run the command below to pull the latest image and create a container; parameters can be customized 📚 [Developer Documentation](https://gitee.com/boy_0214/websql/wikis/pages?sort_id=7676296&doc_id=3405209)
```bash
docker run -di \
  -name websql \
  -v Your Path:/websql/data \
  -e H2_CONSOLE_ENABLED=true \
  -e DRUID_ENABLED=true \
  -e OPENAI_API_KEY=Your Key\
  -p 80:80 \
  registry.cn-beijing.aliyuncs.com/cgycms/websql:latest
  
  # View logs
docker logs websql
```

---

## 🌐 Live Demo

[Live Demo](https://websql.cgygeo.com)


Credentials: **demo** / **demo123**

> Resources are limited, so the demo may be unstable at times.

---


## 👨‍💻 Contributing

Contributions are welcome — feel free to submit issues and pull requests. Repository: [https://gitee.com/boy_0214/websql](https://gitee.com/boy_0214/websql)

📚 [Developer Documentation](https://gitee.com/boy_0214/websql/wikis/pages?sort_id=7676296&doc_id=3405209)


---

## 🚀 Roadmap

- **Focus on the big data development platform infrastructure**  
  Optimize the core framework to improve stability and extensibility, supporting more efficient large-scale data development workflows.

- **Integrate a lightweight data visualization platform**  
  Provide simple and intuitive data display and interaction to help users quickly uncover data value.

We always uphold the philosophy of **"Simple yet powerful"**, focusing on big data development and pursuing concise features, smooth experience, and ease of use and reliability.

Contributions are welcome — let's build a practical and efficient open-source data product together.

## 💬 Community

**QQ Group**: 498265967 [<a href="http://qm.qq.com/cgi-bin/qm/qr?_wv=1027&k=HHuK-ks_qF9KdaWI8UuIPzp22Qg3jSJ7&authKey=fBFgaomxUn3%2BfMgrRzHq9ZMyBZZ0eSAaU2JBO1oXe94RbnkUhlSI2SKjHjVK8Mij&noverify=0&group_code=498265967">Click to join</a>]

<img src="https://foruda.gitee.com/images/1698638140621421548/945994da_1509614.jpeg" width="230px" title="WeChat Group" />

<br>

- The group owner is still a beginner, but always happy to help 🤝
- Get framework update notifications as soon as they are released 🔔
- Get bug notifications as soon as they are found 🐛

---

## 📈 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=viarotel-org/escrcpy,https:/,gitee.com/boy_0214&type=Date)](https://star-history.com/#viarotel-org/escrcpy&https:/&gitee.com/boy_0214&Date)
