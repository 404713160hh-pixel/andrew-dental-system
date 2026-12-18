# 安德鲁牙科连锁管理系统（Andrew's Dental Chain）

[![Build Andrew Dental](https://github.com/404713160hh-pixel/andrew-dental-system/actions/workflows/booking.yml/badge.svg)](https://github.com/404713160hh-pixel/andrew-dental-system/actions/workflows/booking.yml)

> 中南大学商学院《系统分析与设计》课程项目（学号 `1602240215`）。围绕连锁牙科诊所多门店扩张场景，实现**品牌官网 + 员工协同工作台（Vue 3）+ 患者端微信小程序（原生 TypeScript）+ Fastify REST API + PostgreSQL 17 事务数据库**全栈一体化交付，并配套 148 页中南大学附件 6 规范系统设计文档。

- **在线官网与员工工作台**：https://andrewdental.top/ （员工入口：https://andrewdental.top/login ）
- **完整系统设计文档 PDF**：[docs/design/1602240215.pdf](docs/design/1602240215.pdf)（10 章 · 正文 140 页 / 全本 148 页 · 65 幅图 · 75 张表 · 14 篇 GB/T 7714 参考文献）
- **设计基线清单**：[docs/design/README.md](docs/design/README.md) · [docs/design/delivery-manifest.json](docs/design/delivery-manifest.json)

---

## 核心界面实拍预览

### 1. 对外品牌官网与员工门户
| 品牌官网首页（`/`） | 工作人员登录门户与演示角色入口（`/login`） |
| :---: | :---: |
| ![官网首页](docs/screenshots/01_portal_home.png) | ![员工登录门户](docs/screenshots/02_staff_login.png) |

### 2. 员工协同工作台与总部经营激励看板
| 预约总览与周历排期（`/appointments`） | 门诊成本分摊与季度利润试算（`/visit-profit`） |
| :---: | :---: |
| ![预约总览](docs/screenshots/03_staff_appointments.png) | ![成本与季度利润](docs/screenshots/04_staff_visit_profit.png) |

| 总部经营概览、月度趋势与季度激励审批工作台（`/compensation`） |
| :---: |
| ![经营激励工作台](docs/screenshots/05_staff_compensation.png) |

---

## 线上评审快速体验

### 1. 员工工作台（Web 端）
打开 [https://andrewdental.top/login](https://andrewdental.top/login)，点击「课程演示账号」卡片中的角色按钮并输入页面提示的统一演示密码即可按不同权限体验完整业务流：

| 演示账号 | 对应角色 | 可体验核心能力 |
| --- | --- | --- |
| `hq` | 总部管理员 | 全连锁预约/接诊/经营报表、员工账号与岗位授权、季度利润试算、季度激励审批与两阶段发放 |
| `manager.a` | 门诊店长 | 授权门诊医生排班与牙椅封锁、运营费用登记、月度账证底稿生成与双人独立复核关账 |
| `front.a` | 前台员工 | 患者建档与 10 分钟关联邀请码签发、代客预约、到诊签到改派、生成唯一结算单与分次线下收款 |
| `doctor.a` | 在岗医生 | 本人出诊排班与接诊队列、确认实际治疗项目与千分位耗材用量、查看本人已批准季度激励 |

> 注：以上预设演示账号与统一演示密码仅用于课程评审快捷登录；系统自主注册及新建正式账号统一强制执行 12 位以上强密码、加盐 `scrypt` 派生及首次强制改密策略。

### 2. 患者端微信小程序
使用微信扫一扫下方小程序太阳码，即可在真机上浏览门诊、医生团队、项目参考与爱牙科普，并登录患者演示账号体验 90 天号源查询、300 秒短时占位、预约确认及改期取消：

<img src="admin-web/src/assets/andrew-mini-program-code.jpeg" alt="安德鲁牙科微信小程序码" width="220">

> 说明：因高校课程项目不具备医疗机构企业主体资质，微信原生一键登录接口显式返回 `501 WECHAT_NOT_CONFIGURED`，患者端以“账号密码注册/登录 + 前台 10 分钟一次性邀请码绑定既有患者档案”形成完整身份核验闭环；参考价目页在未启用演示参考区间开关时自动降级展示门诊现行开放服务基准目录。

---

## 系统核心亮点与技术架构

- **三端单一权威数据源**：Vue 3 官网与 14 条路由员工工作台、13 个页面原生 TypeScript 微信小程序共用同一套 Fastify 后端（86 个经 Zod `.strict()` 校验的 REST 接口）与 PostgreSQL 17 事务数据库（11 份顺序迁移、41 张物理表、330 个字段、17 个显式索引、12 个数据库触发器）。
- **数据库层刚性防冲突**：基于 PostgreSQL `btree_gist` 落地 4 条排他约束（医生跨店班次不重叠、同医生/同牙椅/同患者占用区间不重叠），配合确定性资源锁序、300 秒短时占位与 `Idempotency-Key` 幂等回执消除并发双订与断网重提交。
- **全链路医疗合规与隐私门禁**：全连锁单一患者主档、三态逐项过敏延迟约束触发器、版本化隐私告知（`2026-11-06-v2`）与未满 14 周岁监护人同意强制校验、前台 10 分钟 SHA-256 一次性邀请码关联既有档案。
- **可审计的诊后财务与 10% 季度激励闭环**：到诊签到改派、实际医生确认治疗与千分位耗材成本生成列、单次就诊唯一结算单、五类线下方式分次防超收登记、门诊月费按收入/就诊数精确分摊、双维度 Maker-Checker 独立关账、保留亏损的跨店季度净贡献合并及最大余数法分配至整分。

---

## 仓库目录结构

| 文件夹 | 说明 |
| --- | --- |
| `admin-web/` | Vue 3 + TypeScript + Element Plus 对外官网、登录门户与 14 条路由员工工作台 |
| `miniprogram/` | 原生 TypeScript + Vant Weapp 患者端微信小程序（13 个页面、4 项底栏导航） |
| `booking-api/` | Fastify + Zod 后端服务，承载认证鉴权、排班预约、到诊结算与季度激励核算 |
| `shared/` | 前后端与小程序共用的 TypeScript 契约类型与激励核算共享模块 |
| `database/` | PostgreSQL 17 顺序 SQL 迁移脚本（`001_booking_core.sql` 至 `011_visit_costs.sql`） |
| `scripts/` | 本地内嵌 PostgreSQL 启动、演示密码管理与微信工程同步脚本 |
| `deploy/` | Docker 镜像、Nginx 反向代理、HTTPS 证书续期与预览站无损升级脚本 |
| `docs/` | 148 页中南大学附件 6 规范系统设计文档 PDF、可编辑 TeX 源稿、矢量图与实机截图 |
| `.github/` | GitHub Actions 自动构建工作流（全工作区类型检查与三端打包验证） |

---

## 本地运行与构建

安装 Node.js 24 与 npm 11，在仓库根目录执行 `npm ci`：

1. 启动本地 PostgreSQL：`npm run dev:postgres`
2. 另开终端执行数据库迁移、种子初始化并启动后端：
   ```bash
   npm run db:migrate && npm run db:seed && npm run db:demo
   npm run dev:api
   ```
3. 启动官网与员工工作台：`npm run dev:admin`，浏览器访问 `http://127.0.0.1:5173`
4. 构建微信小程序：`npm run build -w @andrew/miniprogram`，使用微信开发者工具导入 `miniprogram/` 目录（详见 [miniprogram/README.md](miniprogram/README.md)）

一键检查与全量构建：

```bash
npm run check:booking
npm run build:booking
```

服务器部署从根目录 `compose.yaml` 与 `.env.compose.example` 开始；课程预览站若需展示 24 项演示参考价目，可在服务端环境文件中设置 `ALLOW_TREATMENT_REFERENCES=true`（默认 `false`，生产关闭时小程序自动降级展示门诊开放服务基准目录）。
