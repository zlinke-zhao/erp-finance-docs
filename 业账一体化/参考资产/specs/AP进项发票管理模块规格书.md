# AP进项发票管理模块 — 需求分析与技术规格说明书

> ## ★ 业账一体化适配声明（开发前必读，以本节为准）
>
> 本文件来源：历史资产库 `erp-finance-docs`，**仅业务规则层可复用**；工程契约层（DDL、表头、服务接口、技术栈）已按业账一体化现行基线统一改造。**禁止再按原仓库建表或写老 ERP 的 C/S 代码**。
>
> | 项 | 现行基线（以此为准） |
> |---|---|
> | 系统架构 | 新业账一体化系统为 **Web B/S**：服务端 `ASP.NET Core 8 / C# / RESTful Web API`，PC 前端 `Vue 3 + TypeScript + Vite + Ant Design Vue + Pinia`；**不再是 C/S、不再使用 DevExpress WinForms、不再使用 WCF** |
> | 数据库边界 | **独立 `VoionFMS` 数据库（SQL Server）**，不直接读写现有 ERP 库；所有财务表在 VoionFMS 内单独建表，现有 ERP 的基础资料、往来、单据与余额按《A1-06 VoionFMS 数据库与 ERP 数据同步方案》同步过来，并做幂等与对账 |
> | 现有 ERP 边界 | 现有 ERP 保留 `.NET Framework 4.0 + WCF + DevExpress 15.1` C/S 架构，作为业务单据来源；新系统**不引用**旧 ERP 的 `EntityBase<T>` / `EntityDataFactory<T>` / WCF 程序集（运行时与数据库均独立） |
> | 开发与协作 | Codex + VS2022（后端 `.sln` / 前端 `npm + Vite`）；不自行 `svn commit` / `git commit`，由用户自行挑时机执行 |
> | 后端分层落地 | `Fi.Api/Controllers/`（Web API 控制器）、`Fi.Application/`（服务与业务规则）、`Fi.Domain/`（实体与领域模型）、`Fi.Infrastructure/`（Dapper 数据访问 + ERP 同步器）；4 空格缩进、左大括号另起一行 |
> | 前端分层落地 | `fi-web/src/{api,views,stores,components,router}/`；`src/api/` 封装 HTTP 请求，`Pinia` 管状态，`Ant Design Vue` 做组件，路由按模块域组织 |
> | 实体与数据访问 | 新系统 C# POCO + **Dapper**，连接 `VoionFMS` 库；表名/列名与本文件 DDL 一一对应，参数化 SQL + `SqlConnection` 事务，所有查询带 `companyid` 隔离；同步层按 `erpSourceId` 幂等键从 ERP 只读抽取 |
> | 表命名与表头 | `VoionFMS` 库内 `t_fi_*` / `t_bd_*` 前缀；主键 keyno INT IDENTITY(1,1)；必带 companyid VARCHAR(10)、creator/createTime/modifier/modifyTime 审计列与 erpSourceId/erpSyncTime ERP 同步追踪列；列名 PascalCase；禁用 MySQL AUTO_INCREMENT / COMMENT / ENGINE |
> | 服务契约 | `[ApiController] [Route("api/v1/<模块>")]` 继承 `ControllerBase`，`[HttpGet]/[HttpPost]/[HttpPut]/[HttpDelete]` + `ActionResult<T>`；JSON 请求/响应体即 `[FromBody]` DTO，Vue 3 经 `src/api/` 调用 |
> | 多组织与账簿 | companyid → 核算体系 → 会计政策 → 账簿（t_bd_accountBook），详见 A1-03《公共支持底座数据模型》 |
> | 多语言与准则 | 多语言按 `zh-CN / en-US / vi-VN / th-TH / fil-PH` 前后端双层资源（后端资源表 + 前端 i18n）；CAS / IFRS / 本地 GAAP 平行账簿 |
> | 基线优先级 | 与源码复核台账冲突时，以《财务模块对标金蝶_需求分析与实施计划》66 项台账与 A1-03 为准；工期仅为历史参考，实际按顺序位路线图 |
>
> **本文件 Web API 控制器**：`ApInvoiceController`（路由前缀 `api/v1（各 Action 以 [HttpXxx("/api/v1/...")] 绝对路由声明）`）｜ **代码落点**：`Fi.Api / Fi.Application/ApInvoice ｜ fi-web/src/views/ap-invoice`
> **改造统计**：DDL 7 处、接口 45 处、表名引用 24 处、口径修正 5 处

**本文件表名映射（旧 → 现行）**：

| 原表名 | 现行表名 | 说明 |
|---|---|---|
| `ap_invoice` | `dbo.t_fi_apInvoice` | VoionFMS 库内按现行表头规范新建/扩展 |
| `ap_invoice_item` | `dbo.t_fi_apInvoiceItem` | VoionFMS 库内按现行表头规范新建/扩展 |
| `ap_match_result` | `dbo.t_fi_apMatchResult` | VoionFMS 库内按现行表头规范新建/扩展 |
| `ap_cert_record` | `dbo.t_fi_apCertRecord` | VoionFMS 库内按现行表头规范新建/扩展 |
| `ap_red_letter` | `dbo.t_fi_apRedLetter` | VoionFMS 库内按现行表头规范新建/扩展 |
| `ap_invoice_attachment` | `dbo.t_fi_apInvoiceAttachment` | VoionFMS 库内按现行表头规范新建/扩展 |
| `ap_invoice_writeoff` | `dbo.t_fi_apInvoiceWriteoff` | VoionFMS 库内按现行表头规范新建/扩展 |

> **⚠ 本文件特别提示**：三单匹配、认证抵扣、红字冲红、AP01~AP07 凭证模板可复用；现有 InvoiceSystem 实为销项开票，非进项核销，本模块须从零建设。泰国 THVO 走 AP 发票池下推为已有本地化差异，须保留。

> 逐份改造明细与风险提示见：[《参考资产改造对照台账》](../../业账一体化_参考资产改造对照台账.html) ｜ [《公共支持底座数据模型 A1-03》](../../A1-03_公共支持底座数据模型.html)
>
---

## AP Purchase Invoice Management Module — Technical Specification

> **项目**: 业账一体化系统（VoionERP.Net · 替代金蝶）  
> **模块**: AP进项发票管理 (Accounts Payable Purchase Invoice Management)  
> **版本**: v1.0  
> **日期**: 2026-04-20  
> **对标系统**: 金蝶云星空 → 应付管理 → 进项发票/采购发票  
> **关联模块**: 发票查验模块规格书.md（上游验真）→ 本模块（全流程）→ 实付付款模块规格书.md（下游付款）→ 总账凭证引擎规格书.md（凭证落地）  
> **优先级**: **P0（核心缺失）** — 连接发票查验与应付付款的关键桥梁  
> **状态**: 规格设计阶段  

---

## 1. 模块定位与业务目标

### 1.1 一句话定义

**AP进项发票管理模块是ERP系统中"采购到付款(P2P)"流程的凭证锚点，负责从供应商发票录入/查验开始，经过三单匹配、入账确认、税务认证、进项抵扣，最终生成应付凭证写入总账的全流程管理。**

### 1.2 在整体流程中的位置

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐
│ 采购申请  │─▶│ 采购订单  │─▶│ 收货入库  │─▶│ 供应商发票到达     │
│ PR       │  │ PO       │  │ GR       │  │ (纸质/电子/全电)   │
└──────────┘  └──────────┘  └──────────┘  └────────┬─────────┘
                                                       │
                                                       ▼
                                            ┌──────────────────┐
                                            │  📥 发票查验      │ ← 发票查验模块（源码复核：仅部分查验调用，按基线复核）
                                            │  验真+状态检测     │
                                            └────────┬─────────┘
                                                     │ 通过
                                                     ▼
                               ┌─────────────────────────────────────────┐
                               │  📋 AP进项发票管理（本模块）              │
                               │                                         │
                               │  F1 发票录入    →  多渠道采集+标准化       │
                               │  F2 三单匹配    →  PO+GR+Invoice自动校验   │
                               │  F3 入账确认    →  应付挂账+税额处理        │
                               │  F4 认证抵扣    →  勾选确认+进项税抵扣      │
                               │  F5 红字处理    →  红字信息表+冲回          │
                               │  F6 台账报表    →  进项台账+抵扣统计        │
                               └─────────────────┬───────────────────────┘
                                                 │
                      ┌──────────────────────────┼──────────────────────┐
                      ▼                          ▼                      ▼
              ┌──────────────┐         ┌──────────────┐       ┌──────────────┐
              │ 🧾 总账凭证    │         │ 💳 实付付款    │       │ 🏛️ 税务管理    │
              │ AP01~AP07    │         │ P01~P08      │       │ 进项抵扣汇总  │
              └──────────────┘         └──────────────┘       └──────────────┘
```

### 1.3 与已有模块的衔接关系

| 上游模块 | 衔接点 | 本模块消费的数据 |
|:---|:---|:---|
| **发票查验模块** | 查验通过后的发票数据 | 验真结果、票面信息、查验状态 |
| **采购订单(PO)** | 采购入库时关联 | 采购订单号、供应商、物料明细、含税价 |
| **收货入库(GR)** | 三单匹配的关键锚点 | 入库单号、实收数量、入库日期 |
| **供应商主数据** | 供应商信息校验 | 供应商税号、银行账户、开票信息 |

| 下游模块 | 衔接点 | 本模块产出的数据 |
|:---|:---|:---|
| **实付付款模块** | 应付确认 → 付款申请 | 应付单号、金额、供应商、到期日 |
| **总账凭证引擎** | 入账 → 自动凭证 | AP01~AP07 凭证模板触发事件 |
| **税务管理模块** | 进项抵扣 → 增值税计算 | 认证状态、可抵扣税额、抵扣期间 |
| **海外发票管理** | 海外进项走人工审核 | invoice_region=海外时走海外流程 |

### 1.4 核心业务目标

| 目标 | 指标 | 当前痛点 |
|:---|:---|:---|
| **三单匹配率** | 自动匹配率≥85%，异常率≤5% | 手工核对PO/GR/发票，耗时长易出错 |
| **入账及时性** | 发票到达到应付确认≤3个工作日 | 月末集中入账，应付余额平时不准 |
| **认证完整性** | 可抵扣发票100%完成勾选认证 | 漏认证导致多交税，无法追溯 |
| **进项抵扣准确** | 抵扣税额与税局申报100%一致 | 手工统计进项，与申报表经常对不上 |
| **重复发票拦截** | 100%拦截重复报销/重复入账 | 同一张发票被不同人提交多次 |
| **凭证自动化** | 入账确认后自动生成凭证 | 手工做分录，进项税/应付/采购容易搞错 |

### 1.5 用户角色

| 角色 | 权限范围 | 典型操作 |
|:---|:---|:---|
| **应付会计** | 创建/编辑进项发票、三单匹配、入账 | 录入发票、匹配校验、确认入账 |
| **税务会计** | 认证勾选、抵扣确认、进项转出 | 批量勾选认证、处理不可抵扣项 |
| **财务主管** | 审核异常匹配、红字审批 | 审批红字信息表、异常三单匹配 |
| **采购人员** | 查看发票匹配状态、提交发票 | 上传供应商发票、查看匹配结果 |
| **出纳** | 查看待付款发票 | 查看应付到期日、准备付款 |
| **财务总监** | 进项统计报表 | 抵扣分析、税负监控 |

---

## 2. 功能全景图

### 2.1 六大功能域

```
AP进项发票管理
├── F1 进项发票录入
│   ├── F1.1 手工录入发票
│   ├── F1.2 OCR智能识别（腾讯云VatInvoiceOCR）
│   ├── F1.3 批量导入（Excel/图片包）
│   ├── F1.4 电子发票/XML自动采集
│   ├── F1.5 查验联动（自动触发发票查验模块）
│   ├── F1.6 重复发票检测
│   └── F1.7 发票信息补录与修正
│
├── F2 三单匹配
│   ├── F2.1 自动匹配引擎（PO+GR+Invoice）
│   ├── F2.2 匹配规则配置（容差/必填/阈值）
│   ├── F2.3 匹配结果审批（差异超阈值需审批）
│   ├── F2.4 部分匹配处理（分批到货/分票场景）
│   ├── F2.5 无PO处理（费用类/零星采购）
│   └── F2.6 匹配异常处理（价格差异/数量差异/税码差异）
│
├── F3 入账确认
│   ├── F3.1 应付挂账（确认应付金额）
│   ├── F3.2 税额分离（进项税额/不含税金额自动拆分）
│   ├── F3.3 多税码行处理（一张发票多税率明细）
│   ├── F3.4 费用分摊（按部门/项目/成本中心分摊）
│   ├── F3.5 自动生成凭证（触发AP01~AP07）
│   └── F3.6 入账撤回（审核前可撤回）
│
├── F4 认证抵扣
│   ├── F4.1 勾选认证（单张/批量勾选确认）
│   ├── F4.2 认证期间管理（增值税申报期关联）
│   ├── F4.3 进项转出（非应税项目/集体福利/个人消费等）
│   ├── F4.4 不可抵扣处理（专用于免税项目/非正常损失）
│   ├── F4.5 加计抵减（先进制造业/生活服务业10%/5%）
│   └── F4.6 认证撤销（申报前可撤回勾选）
│
├── F5 红字处理
│   ├── F5.1 红字信息表申请
│   ├── F5.2 供应商红字发票确认
│   ├── F5.3 红字冲回凭证
│   ├── F5.4 部分红冲处理
│   └── F5.5 红字与原蓝字关联追踪
│
└── F6 台账报表
    ├── F6.1 进项发票台账（全量+多维筛选）
    ├── F6.2 认证抵扣统计表（按期间/税码/供应商）
    ├── F6.3 三单匹配差异报告
    ├── F6.4 进项税额明细表
    ├── F6.5 应付账龄分析（按供应商/到期日）
    └── F6.6 异常发票监控看板
```

### 2.2 功能清单（按优先级）

| 编号 | 功能 | 域 | 优先级 | 说明 |
|:---|:---|:---:|:---:|:---|
| F1.1 | 手工录入发票 | F1 | **P0** | 基础录入 |
| F1.2 | OCR智能识别 | F1 | **P0** | 效率提升 |
| F1.5 | 查验联动 | F1 | **P0** | 与查验模块自动衔接 |
| F1.6 | 重复发票检测 | F1 | **P0** | 合规底线 |
| F2.1 | 自动匹配引擎 | F2 | **P0** | 核心引擎 |
| F2.2 | 匹配规则配置 | F2 | **P0** | 匹配规则 |
| F2.6 | 匹配异常处理 | F2 | **P0** | 异常必须处理 |
| F3.1 | 应付挂账 | F3 | **P0** | 核心入账 |
| F3.2 | 税额分离 | F3 | **P0** | 进项税必须准确 |
| F3.5 | 自动生成凭证 | F3 | **P0** | 凭证自动化 |
| F4.1 | 勾选认证 | F4 | **P0** | 税务合规 |
| F4.2 | 认证期间管理 | F4 | **P0** | 申报期绑定 |
| F4.3 | 进项转出 | F4 | **P0** | 合规必须 |
| F5.1 | 红字信息表申请 | F5 | **P0** | 红字起点 |
| F5.3 | 红字冲回凭证 | F5 | **P0** | 凭证冲回 |
| F1.3 | 批量导入 | F1 | P1 | 批量效率 |
| F1.4 | 电子发票自动采集 | F1 | P1 | 全电票普及后必需 |
| F1.7 | 信息补录修正 | F1 | P1 | 补充修正 |
| F2.3 | 匹配结果审批 | F2 | P1 | 差异审批 |
| F2.4 | 部分匹配处理 | F2 | P1 | 分批场景 |
| F2.5 | 无PO处理 | F2 | P1 | 费用类发票 |
| F3.3 | 多税码行处理 | F3 | P1 | 多税率明细 |
| F3.4 | 费用分摊 | F3 | P1 | 多维分摊 |
| F3.6 | 入账撤回 | F3 | P1 | 灵活处理 |
| F4.4 | 不可抵扣处理 | F4 | P1 | 不抵扣场景 |
| F4.5 | 加计抵减 | F4 | P2 | 特定行业 |
| F4.6 | 认证撤销 | F4 | P1 | 申报前撤回 |
| F5.2 | 供应商红字确认 | F5 | P1 | 双方确认 |
| F5.4 | 部分红冲 | F5 | P2 | 部分退回 |
| F5.5 | 红蓝关联追踪 | F5 | P1 | 审计追溯 |
| F6.1 | 进项发票台账 | F6 | **P0** | 全量台账 |
| F6.2 | 认证抵扣统计 | F6 | **P0** | 税务统计 |
| F6.3 | 三单匹配差异报告 | F6 | P1 | 异常分析 |
| F6.4 | 进项税额明细表 | F6 | P1 | 税额明细 |
| F6.5 | 应付账龄分析 | F6 | P1 | 资金管理 |
| F6.6 | 异常发票监控看板 | F6 | P2 | 实时监控 |

---

## 3. 数据模型设计

### 3.1 核心ER关系

```
┌──────────────────┐          ┌──────────────────┐
│  t_fi_apInvoice       │          │  t_fi_apInvoiceItem │
│  ★进项发票主表     │ 1─────N  │  ★发票明细行     │
│                  │          │                  │
│  API202604000001 │          │  行1:物料A ¥10k  │
│  供应商:XX公司    │          │  行2:物料B ¥20k  │
├──────────────────┤          ├──────────────────┤
│  t_fi_apMatchResult │          │  t_fi_apCertRecord  │
│  三单匹配结果     │ 1─────1  │  认证抵扣记录     │
│                  │          │                  │
│  PO:匹配 ✅      │          │  2026-04勾选     │
│  GR:差异 ⚠️      │          │  抵扣税额¥2.5k   │
├──────────────────┤          ├──────────────────┤
│  t_fi_apRedLetter   │          │  ap_tax_split    │
│  红字信息表       │          │  税额拆分明细     │
│                  │          │                  │
│  红冲原票关联     │          │  进项税/销项税    │
├──────────────────┤          ├──────────────────┤
│  t_fi_apInvoiceWriteoff        │                  │
│  发票核销明细     │ N────────│ (来自实付付款)   │
│                  │          │                  │
│  WO:核销¥5k      │          │                  │
└──────────────────┘          └──────────────────┘
```

### 3.2 表结构DDL

#### 表1: t_fi_apInvoice（进项发票主表）

```sql
IF OBJECT_ID('dbo.t_fi_apInvoice', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_fi_apInvoice
(
    keyno INT IDENTITY(1,1) NOT NULL,
    invoice_no VARCHAR(20) NOT NULL,  -- 发票号码(8位或20位全电)
    invoice_code VARCHAR(20) NULL,  -- 发票代码(全电票为空)
    invoice_date DATE NOT NULL,  -- 开票日期
    invoice_kind VARCHAR(4) NOT NULL,  -- 票种代码:01专票/04普票/08电子专/10电子普等
    supplier_id INT NOT NULL,  -- 供应商ID(关联supplier主表)
    supplier_name VARCHAR(200) NOT NULL,  -- 供应商名称(冗余)
    supplier_tax_code VARCHAR(30) NOT NULL,  -- 供应商税号
    buyer_name VARCHAR(200) NULL,  -- 购方名称
    buyer_tax_code VARCHAR(30) NULL,  -- 购方税号
    amount_with_tax DECIMAL(14,2) NOT NULL,  -- 价税合计
    amount_no_tax DECIMAL(14,2) NOT NULL,  -- 不含税金额
    tax_amount DECIMAL(14,2) NOT NULL,  -- 税额合计
    currency VARCHAR(6) NOT NULL DEFAULT 'CNY',  -- 币种
    source_type VARCHAR(20) NOT NULL DEFAULT 'manual',  -- 来源: manual手工/ocr识别/batch批量/xml电子/xml_auto自动采集
    source_ref_id INT NULL,  -- 关联来源ID(查验记录ID等)
    verify_log_id INT NULL,  -- 关联发票查验记录ID
    verify_status TINYINT NOT NULL DEFAULT 0,  -- 查验状态: 0未查/1通过/2异常/3拒绝
    match_status TINYINT NOT NULL DEFAULT 0,  -- 匹配状态: 0未匹配/1自动匹配/2人工确认/3差异待审/4豁免匹配
    match_result_id INT NULL,  -- 关联匹配结果ID
    accounting_status TINYINT NOT NULL DEFAULT 0,  -- 入账状态: 0待入账/1已入账/2已撤回/3已红冲
    accounting_date DATE NULL,  -- 入账日期
    voucher_id INT NULL,  -- 关联凭证ID
    payment_status TINYINT NOT NULL DEFAULT 0,  -- 付款核销状态: 0未付款/1部分付款/2已付清
    total_paid_amount DECIMAL(14,2) NOT NULL DEFAULT 0.00,  -- 累计已付金额(由实付付款核销回调累计)
    total_writeoff_amt DECIMAL(14,2) NOT NULL DEFAULT 0.00,  -- 累计已核销金额(由实付付款核销回调累计)
    cert_status TINYINT NOT NULL DEFAULT 0,  -- 认证状态: 0未认证/1已勾选/2已抵扣/3进项转出/4不可抵扣
    cert_period VARCHAR(20) NULL,  -- 认证所属期间(如2026-04)
    is_red_letter TINYINT NOT NULL DEFAULT 0,  -- 是否红字发票: 0否 1是
    original_invoice_id INT NULL,  -- 原蓝字发票ID(红字时关联)
    red_letter_id INT NULL,  -- 关联红字信息表ID
    invoice_category VARCHAR(20) NOT NULL DEFAULT 'purchase',  -- 发票类别: purchase采购/expense费用/asset资产/import进口
    has_po TINYINT NOT NULL DEFAULT 1,  -- 是否有关联PO: 0无 1有
    attachment_count TINYINT DEFAULT 0,  -- 附件数量
    remark VARCHAR(500) NULL,  -- 备注
    created_by INT NOT NULL,  -- 创建人
    created_at DATETIME DEFAULT GETDATE(),
    updated_by INT NULL,
    updated_at DATETIME DEFAULT GETDATE(),
    companyid VARCHAR(10) NOT NULL,          -- 公司代号，对齐 company.companyid
    creator VARCHAR(30) NULL,
    createTime DATETIME NULL,
    modifier VARCHAR(30) NULL,
    modifyTime DATETIME NULL,
    erpSourceId VARCHAR(50) NULL,          -- 现有 ERP 源单据/主数据主键，同步幂等键
    erpSyncTime DATETIME NULL,            -- 最近一次 ERP 同步时间
    CONSTRAINT UQ_t_fi_apInvoice_1 UNIQUE (invoice_code, invoice_no)
    CONSTRAINT PK_t_fi_apInvoice PRIMARY KEY CLUSTERED (keyno)
);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoice_1 ON dbo.t_fi_apInvoice (supplier_id);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoice_2 ON dbo.t_fi_apInvoice (verify_status);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoice_3 ON dbo.t_fi_apInvoice (match_status);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoice_4 ON dbo.t_fi_apInvoice (accounting_status);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoice_5 ON dbo.t_fi_apInvoice (payment_status);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoice_6 ON dbo.t_fi_apInvoice (cert_status);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoice_7 ON dbo.t_fi_apInvoice (invoice_date);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoice_8 ON dbo.t_fi_apInvoice (invoice_kind);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoice_9 ON dbo.t_fi_apInvoice (created_at);
END
GO
```

#### 表2: t_fi_apInvoiceItem（发票明细行）

```sql
IF OBJECT_ID('dbo.t_fi_apInvoiceItem', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_fi_apInvoiceItem
(
    keyno INT IDENTITY(1,1) NOT NULL,
    invoice_id INT NOT NULL,  -- 关联进项发票ID
    line_no TINYINT NOT NULL,  -- 行号(从1开始)
    item_name VARCHAR(200) NOT NULL,  -- 商品/服务名称
    item_spec VARCHAR(100) NULL,  -- 规格型号
    unit VARCHAR(20) NULL,  -- 计量单位
    quantity DECIMAL(14,4) NOT NULL DEFAULT 1,  -- 数量
    unit_price DECIMAL(14,4) NOT NULL,  -- 单价(不含税)
    amount_no_tax DECIMAL(14,2) NOT NULL,  -- 不含税金额
    tax_rate DECIMAL(5,2) NOT NULL,  -- 税率(%)
    tax_amount DECIMAL(14,2) NOT NULL,  -- 税额
    amount_with_tax DECIMAL(14,2) NOT NULL,  -- 价税合计
    po_line_id INT NULL,  -- 关联采购订单行ID
    gr_line_id INT NULL,  -- 关联入库单行ID
    account_code VARCHAR(20) NULL,  -- 费用/采购科目代码
    cost_center VARCHAR(50) NULL,  -- 成本中心
    department_id INT NULL,  -- 部门ID
    project_id INT NULL,  -- 项目ID
    sort_order INT DEFAULT 0,  -- 排序号
    created_at DATETIME DEFAULT GETDATE(),
    updated_at DATETIME DEFAULT GETDATE(),
    companyid VARCHAR(10) NOT NULL,          -- 公司代号，对齐 company.companyid
    creator VARCHAR(30) NULL,
    createTime DATETIME NULL,
    modifier VARCHAR(30) NULL,
    modifyTime DATETIME NULL,
    erpSourceId VARCHAR(50) NULL,          -- 现有 ERP 源单据/主数据主键，同步幂等键
    erpSyncTime DATETIME NULL,            -- 最近一次 ERP 同步时间
    CONSTRAINT PK_t_fi_apInvoiceItem PRIMARY KEY CLUSTERED (keyno)
);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoiceItem_1 ON dbo.t_fi_apInvoiceItem (invoice_id);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoiceItem_2 ON dbo.t_fi_apInvoiceItem (po_line_id);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoiceItem_3 ON dbo.t_fi_apInvoiceItem (gr_line_id);
END
GO
```

#### 表3: t_fi_apMatchResult（三单匹配结果表）

```sql
IF OBJECT_ID('dbo.t_fi_apMatchResult', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_fi_apMatchResult
(
    keyno INT IDENTITY(1,1) NOT NULL,
    invoice_id INT NOT NULL,  -- 关联进项发票ID
    match_type VARCHAR(20) NOT NULL,  -- 匹配方式: auto自动/manual人工/exempt豁免/no_po无PO
    po_id INT NULL,  -- 关联采购订单ID
    po_no VARCHAR(30) NULL,  -- 采购订单号(冗余)
    gr_id INT NULL,  -- 关联入库单ID
    gr_no VARCHAR(30) NULL,  -- 入库单号(冗余)
    match_status TINYINT NOT NULL DEFAULT 0,  -- 匹配结果: 0待匹配/1完全匹配/2价格差异/3数量差异/4税码差异/5多差异
    price_diff DECIMAL(14,2) NULL,  -- 价格差异额
    price_diff_pct DECIMAL(5,2) NULL,  -- 价格差异率(%)
    qty_diff DECIMAL(14,4) NULL,  -- 数量差异
    tax_diff DECIMAL(14,2) NULL,  -- 税额差异
    tolerance_check VARCHAR(10) NOT NULL DEFAULT 'PASS',  -- 容差检查: PASS通过/WARN警告/FAIL超限
    approval_status TINYINT NOT NULL DEFAULT 0,  -- 审批状态: 0无需审批/1待审批/2已批准/3已拒绝
    approved_by INT NULL,  -- 审批人
    approved_at DATETIME NULL,  -- 审批时间
    approval_note VARCHAR(500) NULL,  -- 审批备注
    match_detail NVARCHAR(MAX) NULL,  -- 匹配行明细(逐行对比结果)
    remark VARCHAR(500) NULL,
    created_by INT NOT NULL,
    created_at DATETIME DEFAULT GETDATE(),
    updated_at DATETIME DEFAULT GETDATE(),
    companyid VARCHAR(10) NOT NULL,          -- 公司代号，对齐 company.companyid
    creator VARCHAR(30) NULL,
    createTime DATETIME NULL,
    modifier VARCHAR(30) NULL,
    modifyTime DATETIME NULL,
    erpSourceId VARCHAR(50) NULL,          -- 现有 ERP 源单据/主数据主键，同步幂等键
    erpSyncTime DATETIME NULL,            -- 最近一次 ERP 同步时间
    CONSTRAINT PK_t_fi_apMatchResult PRIMARY KEY CLUSTERED (keyno)
);
CREATE NONCLUSTERED INDEX IX_t_fi_apMatchResult_1 ON dbo.t_fi_apMatchResult (invoice_id);
CREATE NONCLUSTERED INDEX IX_t_fi_apMatchResult_2 ON dbo.t_fi_apMatchResult (po_id);
CREATE NONCLUSTERED INDEX IX_t_fi_apMatchResult_3 ON dbo.t_fi_apMatchResult (match_status);
CREATE NONCLUSTERED INDEX IX_t_fi_apMatchResult_4 ON dbo.t_fi_apMatchResult (approval_status);
END
GO
```

#### 表4: t_fi_apCertRecord（认证抵扣记录表）

```sql
IF OBJECT_ID('dbo.t_fi_apCertRecord', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_fi_apCertRecord
(
    keyno INT IDENTITY(1,1) NOT NULL,
    invoice_id INT NOT NULL,  -- 关联进项发票ID
    cert_type VARCHAR(20) NOT NULL DEFAULT 'deduct',  -- 类型: deduct可抵扣/transfer_out进项转出/no_deduct不可抵扣/surcharge加计抵减
    cert_period VARCHAR(20) NOT NULL,  -- 认证所属期间(如2026-04)
    tax_amount DECIMAL(14,2) NOT NULL,  -- 认证/转出/加计税额
    surcharge_rate DECIMAL(5,2) NULL,  -- 加计抵减率(%)
    surcharge_amount DECIMAL(14,2) NULL,  -- 加计抵减额
    transfer_reason VARCHAR(30) NULL,  -- 转出原因: non_taxable非应税/collective集体福利/personal个人消费/abnormal_loss非正常损失/export免税出口/other其他
    voucher_id INT NULL,  -- 关联凭证ID(进项转出时生成)
    status TINYINT NOT NULL DEFAULT 1,  -- 状态: 0已撤销/1有效
    revoked_at DATETIME NULL,  -- 撤销时间
    remark VARCHAR(500) NULL,
    created_by INT NOT NULL,
    created_at DATETIME DEFAULT GETDATE(),
    companyid VARCHAR(10) NOT NULL,          -- 公司代号，对齐 company.companyid
    creator VARCHAR(30) NULL,
    createTime DATETIME NULL,
    modifier VARCHAR(30) NULL,
    modifyTime DATETIME NULL,
    erpSourceId VARCHAR(50) NULL,          -- 现有 ERP 源单据/主数据主键，同步幂等键
    erpSyncTime DATETIME NULL,            -- 最近一次 ERP 同步时间
    CONSTRAINT PK_t_fi_apCertRecord PRIMARY KEY CLUSTERED (keyno)
);
CREATE NONCLUSTERED INDEX IX_t_fi_apCertRecord_1 ON dbo.t_fi_apCertRecord (invoice_id);
CREATE NONCLUSTERED INDEX IX_t_fi_apCertRecord_2 ON dbo.t_fi_apCertRecord (cert_period);
CREATE NONCLUSTERED INDEX IX_t_fi_apCertRecord_3 ON dbo.t_fi_apCertRecord (cert_type);
CREATE NONCLUSTERED INDEX IX_t_fi_apCertRecord_4 ON dbo.t_fi_apCertRecord (status);
END
GO
```

#### 表5: t_fi_apRedLetter（红字信息表）

```sql
IF OBJECT_ID('dbo.t_fi_apRedLetter', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_fi_apRedLetter
(
    keyno INT IDENTITY(1,1) NOT NULL,
    red_letter_no VARCHAR(30) NOT NULL,  -- 红字信息表编号
    original_invoice_id INT NOT NULL,  -- 原蓝字发票ID
    original_invoice_no VARCHAR(20) NOT NULL,  -- 原发票号码(冗余)
    original_invoice_code VARCHAR(20) NULL,  -- 原发票代码
    red_reason VARCHAR(30) NOT NULL,  -- 红字原因: return退货/discount折让/quality质量问题/wrong_info开票有误/other其他
    red_amount_no_tax DECIMAL(14,2) NOT NULL,  -- 红冲不含税金额
    red_tax_amount DECIMAL(14,2) NOT NULL,  -- 红冲税额
    red_amount_total DECIMAL(14,2) NOT NULL,  -- 红冲价税合计
    is_partial TINYINT NOT NULL DEFAULT 0,  -- 是否部分红冲: 0全部 1部分
    status TINYINT NOT NULL DEFAULT 0,  -- 状态: 0草稿/1待供应商确认/2已确认/3已开红票/4已作废
    supplier_confirmed TINYINT NOT NULL DEFAULT 0,  -- 供应商确认: 0否 1是
    confirmed_at DATETIME NULL,  -- 确认时间
    red_invoice_id INT NULL,  -- 收到的红字发票ID(回填)
    red_invoice_no VARCHAR(20) NULL,  -- 红字发票号码(回填)
    voucher_id INT NULL,  -- 冲回凭证ID
    remark VARCHAR(500) NULL,
    created_by INT NOT NULL,
    created_at DATETIME DEFAULT GETDATE(),
    updated_at DATETIME DEFAULT GETDATE(),
    companyid VARCHAR(10) NOT NULL,          -- 公司代号，对齐 company.companyid
    creator VARCHAR(30) NULL,
    createTime DATETIME NULL,
    modifier VARCHAR(30) NULL,
    modifyTime DATETIME NULL,
    erpSourceId VARCHAR(50) NULL,          -- 现有 ERP 源单据/主数据主键，同步幂等键
    erpSyncTime DATETIME NULL,            -- 最近一次 ERP 同步时间
    CONSTRAINT UQ_t_fi_apRedLetter_red_letter_no UNIQUE (red_letter_no)
    CONSTRAINT PK_t_fi_apRedLetter PRIMARY KEY CLUSTERED (keyno)
);
CREATE NONCLUSTERED INDEX IX_t_fi_apRedLetter_1 ON dbo.t_fi_apRedLetter (original_invoice_id);
CREATE NONCLUSTERED INDEX IX_t_fi_apRedLetter_2 ON dbo.t_fi_apRedLetter (status);
END
GO
```

#### 表6: t_fi_apInvoiceAttachment（发票附件表）

```sql
IF OBJECT_ID('dbo.t_fi_apInvoiceAttachment', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_fi_apInvoiceAttachment
(
    keyno INT IDENTITY(1,1) NOT NULL,
    invoice_id INT NOT NULL,  -- 关联发票ID
    file_name VARCHAR(200) NOT NULL,  -- 文件名
    file_path VARCHAR(500) NOT NULL,  -- 存储路径
    file_size INT NOT NULL,  -- 文件大小(bytes)
    file_type VARCHAR(20) NOT NULL,  -- 文件类型: image图片/pdf/ocr_xml/excel/other
    uploaded_by INT NOT NULL,  -- 上传人
    uploaded_at DATETIME DEFAULT GETDATE(),
    companyid VARCHAR(10) NOT NULL,          -- 公司代号，对齐 company.companyid
    creator VARCHAR(30) NULL,
    createTime DATETIME NULL,
    modifier VARCHAR(30) NULL,
    modifyTime DATETIME NULL,
    erpSourceId VARCHAR(50) NULL,          -- 现有 ERP 源单据/主数据主键，同步幂等键
    erpSyncTime DATETIME NULL,            -- 最近一次 ERP 同步时间
    CONSTRAINT PK_t_fi_apInvoiceAttachment PRIMARY KEY CLUSTERED (keyno)
);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoiceAttachment_1 ON dbo.t_fi_apInvoiceAttachment (invoice_id);
END
GO
```

#### 表7: t_fi_apInvoiceWriteoff（进项发票核销明细表）

```sql
IF OBJECT_ID('dbo.t_fi_apInvoiceWriteoff', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_fi_apInvoiceWriteoff
(
    keyno INT IDENTITY(1,1) NOT NULL,
    writeoff_no VARCHAR(20) NOT NULL,  -- 核销编号 WO+年月+序号(与实付付款模块同源)
    invoice_id INT NOT NULL,  -- 关联进项发票ID
    invoice_no VARCHAR(20) NOT NULL,  -- 发票号码(冗余)
    payment_id INT NOT NULL,  -- 关联实付付款单ID
    payment_no VARCHAR(20) NOT NULL,  -- 付款单号(冗余)
    writeoff_amount DECIMAL(14,2) NOT NULL,  -- 本次核销金额(不含税)
    writeoff_tax DECIMAL(14,2) DEFAULT 0.00,  -- 本次核销税额
    writeoff_total DECIMAL(14,2) NOT NULL,  -- 本次核销价税合计
    invoice_before_paid DECIMAL(14,2) DEFAULT 0.00,  -- 核销前发票已付金额(冗余)
    invoice_after_paid DECIMAL(14,2) DEFAULT 0.00,  -- 核销后发票已付金额(冗余)
    writeoff_type VARCHAR(16) NOT NULL DEFAULT 'AUTO',  -- 核销方式: AUTO自动/MANUAL手工/PREPAY预付抵扣
    status TINYINT NOT NULL DEFAULT 1,  -- 状态: 0已冲销/1有效
    created_by INT NOT NULL,  -- 核销操作人
    created_at DATETIME DEFAULT GETDATE(),  -- 核销时间
    companyid VARCHAR(10) NOT NULL,          -- 公司代号，对齐 company.companyid
    creator VARCHAR(30) NULL,
    createTime DATETIME NULL,
    modifier VARCHAR(30) NULL,
    modifyTime DATETIME NULL,
    erpSourceId VARCHAR(50) NULL,          -- 现有 ERP 源单据/主数据主键，同步幂等键
    erpSyncTime DATETIME NULL,            -- 最近一次 ERP 同步时间
    CONSTRAINT UQ_t_fi_apInvoiceWriteoff_writeoff_no UNIQUE (writeoff_no)
    CONSTRAINT PK_t_fi_apInvoiceWriteoff PRIMARY KEY CLUSTERED (keyno)
);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoiceWriteoff_1 ON dbo.t_fi_apInvoiceWriteoff (invoice_id);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoiceWriteoff_2 ON dbo.t_fi_apInvoiceWriteoff (payment_id);
CREATE NONCLUSTERED INDEX IX_t_fi_apInvoiceWriteoff_3 ON dbo.t_fi_apInvoiceWriteoff (status);
END
GO
```

---

## 4. 业务规则与凭证模板

### 4.1 进项发票全生命周期状态机

```
                              ┌──────────────────────────────────────┐
                              │                                      │
  [草稿] ──提交──▶ [待查验] ──查验通过──▶ [查验通过] ──匹配──▶ [已匹配] ──入账──▶ [已入账]
    │                 │                                          │            │
    │              查验异常                                       │         入账撤回
    │                 │                                          │            │
    ▼                 ▼                                          ▼            ▼
  [删除]           [查验异常]                                [差异待审]   [已撤回]
                     │                                          │
                  人工审核                                   审批通过
                     │                                          │
                     ▼                                          ▼
               [退回修改]                                  [已匹配]
               [强制入账]
```

```
                                        ┌──勾选认证──▶ [已认证] ──申报抵扣──▶ [已抵扣]
                                        │
  [已入账] ─────────────────────────────┤
                                        ├──进项转出──▶ [已转出] ──生成凭证
                                        │
                                        └──不可抵扣──▶ [不可抵扣]
```

```
  [已入账] 付款核销状态（独立于认证状态，并行管理）:

  ┌──────────┐  首次核销   ┌──────────┐  付清   ┌──────────┐
  │  未付款   │ ─────────▶ │ 部分付款  │ ──────▶ │  已付清   │
  │ status=0 │            │ status=1 │         │ status=2 │
  └──────────┘            └────┬─────┘         └──────────┘
                               │                     │
                               │ 继续核销             │ 核销冲销
                               │                     │
                               ▼                     ▼
                          [部分付款]              [部分付款/未付款]
                          
  核销冲销: 按冲销金额逆向扣减 total_paid_amount，重算 payment_status
  触发方: 实付付款模块 writeoff_reverse 回调
```

### 4.2 三单匹配规则

#### 匹配优先级

```
优先级1: PO号 + 行号精确匹配 → 自动关联
优先级2: 供应商 + 物料编码 + 数量+金额模糊匹配 → 推荐候选
优先级3: 纯手工选择PO/GR行
```

#### 容差规则

| 匹配维度 | 容差范围 | 超限处理 |
|:---|:---|:---|
| **数量差异** | ≤ 3% 或 ≤ 最小包装量 | 自动通过 |
| **单价差异** | ≤ 2% | 自动通过 |
| **税额差异** | ≤ ¥1.00（四舍五入误差） | 自动通过 |
| **合计金额差异** | ≤ 0% | 必须完全一致 |
| 数量差异 > 3% | — | ⚠️ 需人工确认 |
| 单价差异 > 2% | — | ⚠️ 需主管审批 |
| 合计金额不符 | — | ❌ 拒绝入账 |

#### 特殊场景匹配规则

| 场景 | 匹配方式 | 说明 |
|:---|:---|:---|
| 分批到货，一张发票 | 一票对多GR | 发票金额 = ΣGR金额 |
| 一次到货，多张发票 | 多票对一GR | Σ发票金额 = GR金额 |
| 费用类发票（无PO/GR） | 豁免匹配 | 走费用审批流 |
| 零星采购（<¥500） | 简化匹配 | 仅校验供应商+金额 |
| 进口发票（海关缴款书） | 特殊匹配 | 需关联报关单 |

### 4.3 认证抵扣规则

| 场景 | 可否抵扣 | 系统处理 |
|:---|:---:|:---|
| 专票 - 应税项目 | ✅ | 自动标记可抵扣 |
| 专票 - 非应税项目 | ❌ | 标记进项转出 |
| 专票 - 集体福利 | ❌ | 标记进项转出 |
| 专票 - 个人消费 | ❌ | 标记进项转出 |
| 专票 - 非正常损失 | ❌ | 标记进项转出 |
| 普票 - 通行费(电子) | ✅ | 按规定计算抵扣 |
| 普票 - 其他 | ❌ | 自动标记不可抵扣 |
| 农产品收购票 | ✅ | 计算9%或10%抵扣 |
| 海关缴款书 | ✅ | 需单独采集录入 |
| 货运专票 | ✅ | 自动标记可抵扣 |

### 4.4 凭证模板矩阵

本模块新增 **7套凭证模板**，编码前缀 `AP`：

| 编码 | 场景 | 借方 | 贷方 | 凭证字 |
|:---|:---|:---|:---|:---:|
| **AP01** | 采购进项发票入账（可抵扣） | 原材料/库存商品 + 应交税费-进项税额 | 应付账款-XX供应商 | 转 |
| **AP02** | 采购进项发票入账（不可抵扣/普票） | 原材料/库存商品（含税） | 应付账款-XX供应商 | 转 |
| **AP03** | 费用类发票入账 | 管理费用/销售费用+应交税费-进项税额 | 应付账款-XX供应商 | 转 |
| **AP04** | 进项转出 | 原材料/管理费用等 | 应交税费-进项税额转出 | 转 |
| **AP05** | 红字冲回（全部红冲） | 应付账款-XX供应商 | 原材料/库存商品+应交税费-进项税额 | 转 |
| **AP06** | 加计抵减 | 应交税费-未交增值税 | 其他收益/营业外收入 | 转 |
| **AP07** | 进口关税/海关缴款书 | 原材料/库存商品+应交税费-进项税额 | 应付账款-XX供应商+应交税费-关税 | 转 |

#### AP01 详细分录

```
触发事件: AP.INVOICE.ACCOUNTING (采购进项-可抵扣)
触发时机: 进项发票入账确认时自动生成

借: 原材料-XX物料          amount_no_tax    (按明细行分摊)
    应交税费-应交增值税-进项税额  tax_amount
贷: 应付账款-XX供应商       amount_with_tax  (价税合计)

辅助核算:
- 原材料:    科目=物料, 供应商=XX
- 进项税额:  科目=税码(13%/9%/6%)
- 应付账款:  科目=供应商, 部门=采购部

示例:
借: 原材料-电子元器件      10,000.00
    应交税费-进项税(13%)    1,300.00
贷: 应付账款-深圳XX有限公司  11,300.00
```

#### AP03 详细分录（费用类）

```
触发事件: AP.INVOICE.EXPENSE (费用发票入账)
触发时机: 费用类进项发票入账确认时自动生成

借: 管理费用-办公费        amount_no_tax
    应交税费-进项税额       tax_amount
贷: 应付账款-XX供应商      amount_with_tax

辅助核算:
- 管理费用:  科目=部门+项目
- 应付账款:  科目=供应商
```

#### AP04 详细分录（进项转出）

```
触发事件: AP.INVOICE.TRANSFER_OUT (进项转出)
触发时机: 认证抵扣记录标记为进项转出时自动生成

借: 管理费用-福利费等       tax_amount  (转出税额计入费用)
贷: 应交税费-进项税额转出   tax_amount

辅助核算:
- 管理费用:  科目=部门+转出原因
- 进项税额转出: 科目=税码
```

#### AP05 详细分录（红字冲回）

```
触发事件: AP.INVOICE.RED_REVERSAL (红字冲回)
触发时机: 红字发票确认后自动冲回原蓝字凭证

借: 应付账款-XX供应商      amount_with_tax  (红字/负数)
贷: 原材料-XX物料          amount_no_tax    (红字/负数)
    应交税费-进项税额       tax_amount       (红字/负数)

辅助核算: 同原蓝字凭证方向
```

### 4.5 凭证模板JSON定义

```json  // ASP.NET Core Web API [FromBody] 请求 DTO / 响应体示例
{
  "AP.INVOICE.ACCOUNTING": "AP01",
  "AP.INVOICE.NO_DEDUCT": "AP02",
  "AP.INVOICE.EXPENSE": "AP03",
  "AP.INVOICE.TRANSFER_OUT": "AP04",
  "AP.INVOICE.RED_REVERSAL": "AP05",
  "AP.INVOICE.SURCHARGE": "AP06",
  "AP.INVOICE.IMPORT": "AP07"
}
```

> ⚠️ 以上7个事件需同步注册到总账凭证引擎的 `VOUCHER_TEMPLATE_MAP` 中，引擎总模板数从31套增至 **38套**。

---

## 5. 核心业务流程

### 5.1 进项发票主流程

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       AP进项发票管理 — 主流程                             │
└─────────────────────────────────────────────────────────────────────────┘

 ①发票到达          ②录入/采集           ③查验联动          ④三单匹配
 ┌────────┐       ┌──────────┐       ┌──────────┐       ┌──────────┐
 │供应商   │──────▶│ 手工录入  │──────▶│ 自动触发  │──────▶│ PO+GR   │
 │开具发票 │       │ OCR识别  │       │ 发票查验  │       │ +Invoice │
 │纸质/电子│       │ 批量导入  │       │ (已有模块)│       │ 自动匹配 │
 │全电/XML │       │ 自动采集  │       │          │       │          │
 └────────┘       └──────────┘       └──────────┘       └──────────┘
                                                              │
                                            ┌─────────────────┼────────────────┐
                                            │ 完全匹配        │ 差异            │ 无PO
                                            ▼                 ▼                 ▼
                                       ⑤入账确认        ⑤'差异审批        ⑤''费用审批
                                       ┌──────────┐    ┌──────────┐     ┌──────────┐
                                       │ 应付挂账  │    │ 主管审批  │     │ 费用审批  │
                                       │ 税额分离  │    │ 差异说明  │     │ 部门确认  │
                                       │ 凭证生成  │    │ 审批通过  │     │ 凭证生成  │
                                       │ AP01/AP02│    │ →入账    │     │ AP03     │
                                       └────┬─────┘    └──────────┘     └──────────┘
                                            │
                                            ▼
                                       ⑥认证抵扣
                                       ┌──────────┐
                                       │ 勾选认证  │ ← 批量勾选/单张勾选
                                       │ 关联期间  │ ← 绑定增值税申报期
                                       │ 进项转出  │ ← 非应税/福利/损失
                                       │ 加计抵减  │ ← 特定行业
                                       └────┬─────┘
                                            │
                                    ┌───────┼───────┐
                                    ▼               ▼
                               ⑦实付付款        ⑧红字处理
                               ┌──────────┐    ┌──────────┐
                               │ 下游模块  │    │ 红字申请  │
                               │ 付款申请  │    │ 供应商确认│
                               │ P01~P08  │    │ 冲回凭证  │
                               └──────────┘    │ AP05     │
                                               └──────────┘
```

### 5.2 三单匹配详细流程

```
                    输入: 进项发票(已查验通过)
                              │
                              ▼
                    ┌──────────────────┐
                    │ ① 发票类别判断    │
                    │ 采购类/费用类/资产 │
                    └───────┬──────────┘
                            │
              ┌─────────────┼──────────────┐
              ▼             ▼              ▼
          采购类发票     费用类发票      资产类发票
              │             │              │
              ▼             ▼              ▼
     ┌──────────────┐  ┌──────────┐  ┌──────────────┐
     │ ② PO匹配     │  │ 豁免三单  │  │ 关联资产卡片  │
     │ 按发票号/供应商│  │ 匹配     │  │ 走资产入账   │
     │ /物料智能匹配 │  │          │  │              │
     └───────┬──────┘  └────┬─────┘  └──────┬───────┘
             │              │               │
             ▼              ▼               ▼
     ┌──────────────┐  费用审批流       资产审批流
     │ ③ GR匹配     │
     │ 匹配到PO后   │
     │ 查找对应GR   │
     └───────┬──────┘
             │
             ▼
     ┌──────────────┐     ┌──────────────────┐
     │ ④ 差异检查    │────▶│ 数量差异 ≤3%?    │
     │ 逐行对比      │     │ 单价差异 ≤2%?    │
     │ 发票 vs PO+GR │     │ 税额差异 ≤¥1?   │
     └───────┬──────┘     │ 合计金额一致?     │
             │            └──────────────────┘
             │                    │
      ┌──────┼────────────────────┼──────────────┐
      │      │ 全部通过            │ 部分超限       │ 合计不符
      ▼      ▼                    ▼               ▼
  完全匹配  自动通过           差异待审          拒绝入账
  match_    tolerance=         需主管审批        返回修改
  status=1  PASS              approval=1        
```

### 5.3 认证抵扣流程

```
┌───────────────────────────────────────────────────────────────────┐
│                    进项发票认证抵扣流程                              │
└───────────────────────────────────────────────────────────────────┘

  入账确认后                    认证期间内                     申报抵扣
  ┌───────────┐              ┌───────────────┐            ┌───────────┐
  │ 已入账     │──批量勾选──▶│ 勾选认证       │──申报期──▶│ 增值税申报 │
  │ 发票列表   │              │ 认证期间绑定   │            │ 进项抵扣   │
  └───────────┘              └───────┬───────┘            └───────────┘
                                     │
                          ┌──────────┼──────────┐
                          ▼          ▼          ▼
                      可抵扣     不可抵扣    进项转出
                      cert_type  cert_type  cert_type
                      =deduct   =no_deduct =transfer_out
                          │          │          │
                          ▼          ▼          ▼
                     直接抵扣    计入成本    生成AP04
                     更新余额    不生成凭证   凭证转出
```

---

## 6. 接口设计（ASP.NET Core Web API）

### 6.1 进项发票CRUD

```
    // [HttpPost("/api/v1/ap-invoice")] -> ActionResult<T>  // 创建进项发票
    // [HttpGet("/api/v1/ap-invoice/{id}")] -> ActionResult<T>  // 查询发票详情（含明细行）
    // [HttpPut("/api/v1/ap-invoice/{id}")] -> ActionResult<T>  // 更新发票（仅草稿态）
    // [HttpDelete("/api/v1/ap-invoice/{id}")] -> ActionResult<T>  // 删除发票（仅草稿态）
    // [HttpGet("/api/v1/ap-invoice")] -> ActionResult<T>  // 分页查询发票列表
}```

### 6.2 查验联动

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
    // [HttpPost("/api/v1/ap-invoice/{id}/verify")] -> ActionResult<T>  // 触发发票查验
    // [HttpGet("/api/v1/ap-invoice/{id}/verify-result")] -> ActionResult<T>  // 获取查验结果
}```

### 6.3 三单匹配

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
    // [HttpPost("/api/v1/ap-invoice/{id}/match")] -> ActionResult<T>  // 执行三单匹配
    // [HttpGet("/api/v1/ap-invoice/{id}/match-result")] -> ActionResult<T>  // 获取匹配结果
    // [HttpPut("/api/v1/ap-invoice/{id}/match-approve")] -> ActionResult<T>  // 差异审批
    // [HttpPost("/api/v1/ap-invoice/{id}/match-exempt")] -> ActionResult<T>  // 豁免匹配(费用类)
}```

### 6.4 入账确认

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
    // [HttpPost("/api/v1/ap-invoice/{id}/accounting")] -> ActionResult<T>  // 入账确认(触发凭证)
    // [HttpPost("/api/v1/ap-invoice/{id}/accounting-revoke")] -> ActionResult<T>  // 撤回入账
}```

### 6.5 认证抵扣

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
    // [HttpPost("/api/v1/ap-invoice/batch-certify")] -> ActionResult<T>  // 批量勾选认证
    // [HttpPost("/api/v1/ap-invoice/{id}/certify")] -> ActionResult<T>  // 单张认证
    // [HttpPost("/api/v1/ap-invoice/{id}/transfer-out")] -> ActionResult<T>  // 进项转出
    // [HttpPost("/api/v1/ap-invoice/{id}/no-deduct")] -> ActionResult<T>  // 标记不可抵扣
    // [HttpPost("/api/v1/ap-invoice/{id}/certify-revoke")] -> ActionResult<T>  // 撤销认证
}```

### 6.6 红字处理

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
    // [HttpPost("/api/v1/ap-red-letter")] -> ActionResult<T>  // 申请红字信息表
    // [HttpGet("/api/v1/ap-red-letter/{id}")] -> ActionResult<T>  // 查询红字信息表
    // [HttpPut("/api/v1/ap-red-letter/{id}/confirm")] -> ActionResult<T>  // 供应商确认
    // [HttpPut("/api/v1/ap-red-letter/{id}/red-invoice")] -> ActionResult<T>  // 回填红字发票号
}```

### 6.6b 付款核销（实付付款模块回调）

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
# 实付付款模块核销成功后回调本模块，自动更新发票核销状态
    // [HttpPut("/api/v1/ap-invoice/{id}/payment-writeoff")] -> ActionResult<T>  // 核销回调：更新已付/核销金额和状态
    // [HttpPost("/api/v1/ap-invoice/batch-payment-writeoff")] -> ActionResult<T>  // 批量核销回调

# 查询发票核销明细
    // [HttpGet("/api/v1/ap-invoice/{id}/writeoff-detail")] -> ActionResult<T>  // 单张发票核销明细列表
    // [HttpGet("/api/v1/ap-invoice/{id}/payment-status")] -> ActionResult<T>  // 发票付款核销状态汇总

# 反核销（冲销回调）
    // [HttpPut("/api/v1/ap-invoice/{id}/writeoff-reverse")] -> ActionResult<T>  // 核销冲销回调：恢复已付金额
}```

#### 核销回调接口详细说明

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
    // [HttpPut("/api/v1/ap-invoice/{id}/payment-writeoff")] -> ActionResult<T>  // 
  由实付付款模块在 payment_writeoff 核销成功后自动调用
  
Request:
{
  "payment_id": 20001,
  "payment_no": "FK2026040001",
  "writeoff_no": "WO2026040001",
  "writeoff_amount": 10000.00,
  "writeoff_tax": 1300.00,
  "writeoff_total": 11300.00,
  "writeoff_type": "AUTO"
}

处理逻辑:
  1. 写入 t_fi_apInvoiceWriteoff 核销明细记录
  2. 更新 t_fi_apInvoice 主表:
     - total_paid_amount += writeoff_total
     - total_writeoff_amt += writeoff_amount
     - IF total_paid_amount >= amount_with_tax: payment_status = 2(已付清)
     - ELIF total_paid_amount > 0: payment_status = 1(部分付款)
  3. 返回更新后的发票核销状态

Response:
{
  "code": 0,
  "data": {
    "invoice_id": 10086,
    "payment_status": 1,
    "total_paid_amount": 11300.00,
    "total_writeoff_amt": 10000.00,
    "unpaid_amount": 0.00,
    "writeoff_count": 1
  }
}
}```

### 6.7 台账与报表

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
    // [HttpGet("/api/v1/ap-invoice/ledger")] -> ActionResult<T>  // 进项发票台账
    // [HttpGet("/api/v1/ap-invoice/cert-stats")] -> ActionResult<T>  // 认证抵扣统计
    // [HttpGet("/api/v1/ap-invoice/match-diff-report")] -> ActionResult<T>  // 三单匹配差异报告
    // [HttpGet("/api/v1/ap-invoice/tax-detail")] -> ActionResult<T>  // 进项税额明细
    // [HttpGet("/api/v1/ap-invoice/aging")] -> ActionResult<T>  // 应付账龄分析
    // [HttpGet("/api/v1/ap-invoice/monitor")] -> ActionResult<T>  // 异常发票监控看板
}```

### 6.8 批量操作

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
    // [HttpPost("/api/v1/ap-invoice/batch-import")] -> ActionResult<T>  // 批量导入
    // [HttpPost("/api/v1/ap-invoice/batch-verify")] -> ActionResult<T>  // 批量查验
    // [HttpPost("/api/v1/ap-invoice/batch-match")] -> ActionResult<T>  // 批量匹配
    // [HttpPost("/api/v1/ap-invoice/batch-accounting")] -> ActionResult<T>  // 批量入账
}```

---

## 7. 与现有模块的集成规范

### 7.1 与发票查验模块集成

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
本模块调用查验模块的接口:
    // [HttpPost("/api/v1/invoice/verify")] -> ActionResult<T>  // 

触发时机: 
- F1.1 手工录入后自动触发
- F1.2 OCR识别后自动触发
- F1.3 批量导入后批量触发

数据流转:
t_fi_apInvoice.verify_log_id → invoice_verification_log.id
查验结果自动回写:
  verify_status ← 查验模块的verify_status
  verify_log_id ← 查验记录ID

查验不通过的发票:
  verify_status=2或3 → 禁止进入三单匹配环节
  → 走异常池处理流程(复用查验模块的异常池)
}```

### 7.2 与实付付款模块集成（核销联动）

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
═══════════════════════════════════════════════════════════
  AP进项发票 ←→ 实付付款 核销联动规范（双向集成）
═══════════════════════════════════════════════════════════

【本模块 → 实付付款】提供应付数据:

入账确认后(t_fi_apInvoice.accounting_status=1):
  产生应付记录 → 实付付款模块可创建付款申请

数据接口:
    // [HttpGet("/api/v1/ap-invoice/{id}/payable-detail")] -> ActionResult<T>  // 
  返回: {
    "invoice_id": 10086,
    "invoice_no": "API202604000001",
    "supplier_id": 100,
    "supplier_name": "XX公司",
    "amount_with_tax": 11300.00,
    "amount_no_tax": 10000.00,
    "tax_amount": 1300.00,
    "total_paid_amount": 0.00,
    "unpaid_amount": 11300.00,
    "payment_status": 0,
    "accounting_date": "2026-04-15"
  }

查询某供应商全部待付款发票:
    // [HttpGet("/api/v1/ap-invoice/unpaid-list?supplier_id=100")] -> ActionResult<T>  // 
  返回: 该供应商所有 payment_status != 2 的已入账发票列表

───────────────────────────────────────────────────────────

【实付付款 → 本模块】核销回调（新增完整联动）:

实付付款模块 payment_writeoff 核销成功后，自动回调本模块:

    // [HttpPut("/api/v1/ap-invoice/{id}/payment-writeoff")] -> ActionResult<T>  // 
  触发时机: 实付付款核销引擎匹配到本发票并核销成功时
  调用方: 实付付款模块(服务端内部调用)
  
  处理流程:
  ┌────────────────────────────────────────────────────┐
  │  实付付款核销成功                                     │
  │    ↓                                               │
  │  1. 写入 t_fi_apInvoiceWriteoff 核销明细               │
  │  2. 累加 t_fi_apInvoice.total_paid_amount              │
  │  3. 累加 t_fi_apInvoice.total_writeoff_amt             │
  │  4. 判断并更新 payment_status:                      │
  │     - 已付 >= 价税合计 → 2(已付清)                  │
  │     - 已付 > 0 → 1(部分付款)                       │
  │     - 已付 = 0 → 0(未付款)                         │
  └────────────────────────────────────────────────────┘

反核销回调:
    // [HttpPut("/api/v1/ap-invoice/{id}/writeoff-reverse")] -> ActionResult<T>  // 
  触发时机: 实付付款核销冲销时
  处理流程: 逆向扣减 total_paid_amount 和 total_writeoff_amt
            重算 payment_status

───────────────────────────────────────────────────────────

【关联字段映射】

实付付款模块 payment_writeoff 表:
  ap_bill_id     → t_fi_apInvoice.id         (发票主键)
  ap_bill_no     → t_fi_apInvoice.invoice_no  (发票号码)
  ap_bill_type   → 'PURCHASE_INVOICE'    (应付类型=采购进项发票)

注意: ap_bill_type 需扩展一个值 'PURCHASE_INVOICE' 来标识
      核销对象是AP进项发票（区别于无发票的应付单据）
}```

### 7.3 与总账凭证引擎集成

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
本模块触发凭证事件:

| 触发时机 | 事件编码 | 凭证模板 | 说明 |
|:---|:---|:---|:---|
| 入账确认(可抵扣) | AP.INVOICE.ACCOUNTING | AP01 | 采购+进项税 |
| 入账确认(不可抵扣) | AP.INVOICE.NO_DEDUCT | AP02 | 含税入成本 |
| 费用发票入账 | AP.INVOICE.EXPENSE | AP03 | 费用+进项税 |
| 进项转出 | AP.INVOICE.TRANSFER_OUT | AP04 | 税额转出 |
| 红字冲回 | AP.INVOICE.RED_REVERSAL | AP05 | 冲回原凭证 |
| 加计抵减 | AP.INVOICE.SURCHARGE | AP06 | 加计抵减额 |
| 进口发票入账 | AP.INVOICE.IMPORT | AP07 | 含关税 |

调用方式:
    // [HttpPost("/api/v1/gl/voucher/auto-generate")] -> ActionResult<T>  // 
  body: {
    "event_key": "AP.INVOICE.ACCOUNTING",
    "source_module": "AP",
    "source_bill_id": 10086,
    "source_bill_no": "API202604000001",
    "params": {
      "supplier_id": 100,
      "amount_no_tax": 10000.00,
      "tax_amount": 1300.00,
      "amount_with_tax": 11300.00,
      "account_code": "1403-01",
      "tax_code": "2221-01-01"
    }
  }
}```

### 7.4 与税务管理模块集成

```csharp
// ASP.NET Core 8 Web API：Fi.Api/Controllers/ApInvoiceController.cs
[ApiController]
[Route("api/v1")]
public class ApInvoiceController : ControllerBase
{
本模块产出 → 税务管理模块消费:

认证抵扣记录(t_fi_apCertRecord) → 增值税计算
  - cert_type=deduct → 可抵扣进项税额汇总
  - cert_type=transfer_out → 进项转出额汇总
  - cert_type=surcharge → 加计抵减额汇总

数据接口:
    // [HttpGet("/api/v1/ap-invoice/cert-summary?period=2026-04")] -> ActionResult<T>  // 
  返回: {
    "period": "2026-04",
    "total_deduct": 125000.00,
    "total_transfer_out": 5000.00,
    "total_surcharge": 12000.00,
    "invoice_count": 156,
    "cert_count": 148
  }
}```

### 7.5 与海外发票管理模块集成

```
当 t_fi_apInvoice.invoice_region ≠ 'CN' 或为空时:
  → 走海外发票管理模块流程
  → 不走本模块的三单匹配和认证抵扣流程
  → 海外模块处理完后回写本模块状态

判断逻辑(在发票录入时):
  IF supplier.country_code IN ('VN','TH','PH','SA'):
      invoice_region = supplier.country_code
      → 路由到海外发票模块
  ELSE:
      invoice_region = 'CN'
      → 走本模块标准流程
```

---

## 8. 重复发票检测机制

### 8.1 检测规则

```
检测时机: 发票录入/导入时实时检测
检测维度: 发票代码 + 发票号码 + 发票金额(可选)

精确匹配:
  同一 invoice_code + invoice_no 已存在于系统中 → 拦截

模糊匹配(预警):
  同一供应商 + 相近金额(±5%) + 7天内 → 预警提示

跨模块去重:
  同时检查 invoice_verification_log 表
  避免查验环节和入账环节重复录入
```

### 8.2 检测结果处理

| 检测结果 | 系统行为 | 用户操作 |
|:---|:---|:---|
| 精确重复 | ❌ 拦截，禁止录入 | 查看已有发票详情 |
| 同供应商近金额 | ⚠️ 预警，可继续 | 确认非重复后继续 |
| 无重复 | ✅ 通过 | 正常流程 |

---

## 9. 前端交互原型

### 9.1 进项发票列表页

```
╔═══════════════════════════════════════════════════════════════════════╗
║  📥 AP进项发票管理                                                    ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  ┌─ 筛选条件 ───────────────────────────────────────────────────┐   ║
║  │ 发票号码[________] 供应商[▼全部▼] 票种[▼全部▼]               │   ║
║  │ 查验状态[▼全部▼]   匹配状态[▼全部▼] 入账状态[▼全部▼]          │   ║
║  │ 认证状态[▼全部▼]   期间[2026-04]~[2026-04]                   │   ║
║  │                                              [🔍查询] [↻重置] │   ║
║  └──────────────────────────────────────────────────────────────┘   ║
║                                                                       ║
║  [+新建发票] [📷OCR录入] [📥批量导入] [✅批量勾选] [📤导出Excel]     ║
║                                                                       ║
║  ┌─ 发票列表 ───────────────────────────────────────────────────┐   ║
║  │ ☐ │发票号码    │供应商      │票种│价税合计│查验│匹配│入账│认证│   ║
║  │───┼───────────┼──────────┼───┼──────┼───┼───┼───┼───│   ║
║  │ ☐ │04138864   │深圳XX有限公司│专票│11300 │✅ │✅ │✅ │🔒 │   ║
║  │ ☐ │23456789   │广州YY科技   │普票│5,680 │✅ │⚠️ │⏳ │—  │   ║
║  │ ☐ │98765432   │北京ZZ贸易   │电专│45,000│⏳ │—  │—  │—  │   ║
║  │ ☐ │...         │...         │... │...   │...│...│...│...│   ║
║  └──────────────────────────────────────────────────────────────┘   ║
║                                                                       ║
║  📊 汇总: 总发票 256张 | 待查验 12 | 待匹配 8 | 待入账 15 | 可抵扣 ¥1.2M  ║
║                                                                       ║
╚═══════════════════════════════════════════════════════════════════════╝
```

### 9.2 三单匹配对比页

```
╔═══════════════════════════════════════════════════════════════════════╗
║  🔗 三单匹配 — 发票 04138864                                         ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  ┌─ 匹配结果: ✅ 完全匹配 ─────────────────────────────────────┐    ║
║  │                                                              │    ║
║  │  维度        │ 采购订单(PO)    │ 入库单(GR)    │ 发票(Invoice) │    ║
║  │ ────────────┼───────────────┼──────────────┼────────────── │    ║
║  │ 单号         │ PO2026040089   │ GR2026040156  │ 04138864      │    ║
║  │ 供应商       │ 深圳XX有限公司  │ 深圳XX有限公司 │ 深圳XX有限公司 │    ║
║  │ ────────────┼───────────────┼──────────────┼────────────── │    ║
║  │ 物料A 数量   │ 100            │ 100           │ 100           │    ║
║  │ 物料A 单价   │ 100.00         │ —             │ 100.00        │    ║
║  │ 物料A 金额   │ 10,000.00      │ —             │ 10,000.00     │    ║
║  │ ────────────┼───────────────┼──────────────┼────────────── │    ║
║  │ 税率         │ 13%            │ —             │ 13%           │    ║
║  │ 税额         │ 1,300.00       │ —             │ 1,300.00      │    ║
║  │ 价税合计     │ 11,300.00      │ —             │ 11,300.00     │    ║
║  │                                                              │    ║
║  │  差异: 数量 0% ✅  单价 0% ✅  税额 ¥0 ✅  合计一致 ✅        │    ║
║  └──────────────────────────────────────────────────────────────┘    ║
║                                                                       ║
║                      [✔ 确认入账]  [📋 查看明细]  [↩ 返回列表]        ║
╚═══════════════════════════════════════════════════════════════════════╝
```

### 9.3 批量勾选认证页

```
╔═══════════════════════════════════════════════════════════════════════╗
║  ✅ 进项发票勾选认证 — 2026年04月                                     ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  认证期间: [2026-04]  申报截止: 2026-05-15                            ║
║                                                                       ║
║  ┌─ 可勾选发票 ────────────────────────────────────────────────┐    ║
║  │ ☐ │发票号码    │供应商        │票种│可抵扣税额 │入账日期      │    ║
║  │───┼───────────┼────────────┼───┼──────────┼────────────│    ║
║  │ ☑ │04138864   │深圳XX有限公司 │专票│ ¥1,300.00│ 2026-04-12  │    ║
║  │ ☑ │23456789   │广州YY科技    │专票│ ¥680.00 │ 2026-04-15  │    ║
║  │ ☐ │34567890   │上海WW实业    │电专│ ¥5,200.00│ 2026-04-18  │    ║
║  │ ☐ │...         │...          │... │...       │...          │    ║
║  └──────────────────────────────────────────────────────────────┘    ║
║                                                                       ║
║  ┌─ 汇总 ──────────────────────────────────────────────────────┐    ║
║  │ 已勾选: 2张  │ 可抵扣税额合计: ¥1,980.00                     │    ║
║  │ 期间累计已抵扣: ¥125,000.00  │ 本批抵扣后合计: ¥126,980.00   │    ║
║  └──────────────────────────────────────────────────────────────┘    ║
║                                                                       ║
║              [✅ 确认勾选]  [📤 导出认证清单]  [↩ 返回]                ║
╚═══════════════════════════════════════════════════════════════════════╝
```

---

## 10. 安全与风控

### 10.1 数据安全

| 措施 | 说明 |
|:---|:---|
| 发票影像加密存储 | 上传的发票图片/PDF加密存储，访问需鉴权 |
| 供应商税号脱敏 | 列表展示时中间4位脱敏 |
| 操作日志 | 所有关键操作(录入/入账/认证/红冲)留审计日志 |
| 金额防篡改 | 入账后金额字段只读，修改需走冲回流程 |

### 10.2 风控规则

| 规则 | 触发条件 | 处理 |
|:---|:---|:---|
| 重复发票拦截 | 同发票代码+号码 | 禁止录入 |
| 超期发票预警 | 开票日期超过90天未认证 | 预警提醒 |
| 大额发票审批 | 单张发票金额 > ¥100,000 | 需主管审批 |
| 税码异常 | 发票税率与PO约定税率不一致 | 拦截入账 |
| 供应商黑名单 | 供应商被标记为异常 | 拦截入账+通知 |

---

## 11. 实施路线图

| 阶段 | 内容 | 工期 | 交付物 | 依赖 |
|:---|:---|:---:|:---|:---|
| **Phase 1** | 发票录入+查验联动 | 2天 | 手工录入、OCR录入、查验自动触发、重复检测 |
| **Phase 2** | 三单匹配引擎 | 3天 | 自动匹配、容差规则、差异审批、费用豁免 |
| **Phase 3** | 入账确认+凭证 | 2天 | 应付挂账、税额分离、AP01~AP03凭证、入账撤回 |
| **Phase 4** | 认证抵扣 | 2天 | 勾选认证、期间绑定、进项转出AP04、加计抵减AP06 |
| **Phase 5** | 红字处理 | 1天 | 红字信息表、供应商确认、冲回凭证AP05 |
| **Phase 6** | 台账报表+集成 | 2天 | 进项台账、抵扣统计、与付款/税务模块联调 |

**总计**: 约 **12个工作日** 可完成MVP版本（Phase 1-4为核心）

---

## 附录A: 与金蝶云星空功能对标

| 金蝶云星空功能 | 本系统实现 | 说明 |
|:---|:---|:---|
| 采购发票录入 | ✅ F1 全渠道录入 | 手工/OCR/批量/自动采集 |
| 采购发票-发票查验 | ✅ F1.5 查验联动 | 复用已有查验模块 |
| 采购发票-三单匹配 | ✅ F2 自动匹配 | PO+GR+Invoice自动校验 |
| 采购发票-入账 | ✅ F3 入账确认 | 应付挂账+税额分离+凭证 |
| 进项发票-勾选认证 | ✅ F4.1 勾选认证 | 批量勾选+期间绑定 |
| 进项发票-进项转出 | ✅ F4.3 进项转出 | 多种转出原因+凭证 |
| 进项发票-加计抵减 | ✅ F4.5 加计抵减 | 10%/5%加计抵减 |
| 红字发票管理 | ✅ F5 红字处理 | 红字信息表+冲回 |
| 采购发票台账 | ✅ F6.1 发票台账 | 全量台账+多维筛选 |
| 进项税额统计 | ✅ F6.2 抵扣统计 | 按期间/税码/供应商 |

## 附录B: 术语表

| 术语 | 英文 | 说明 |
|:---|:---|:---|
| 进项发票 | Purchase Invoice / Input VAT Invoice | 供应商开给本公司的增值税发票 |
| 三单匹配 | Three-way Match | 采购订单(PO)+入库单(GR)+发票(Invoice)交叉校验 |
| 勾选认证 | Certification Selection | 在增值税发票综合服务平台勾选确认抵扣 |
| 进项转出 | Input VAT Transfer Out | 不可抵扣的进项税额从抵扣中转出 |
| 红字信息表 | Red-letter Invoice Notice | 申请开具红字发票前需填写的信息表 |
| 加计抵减 | Additional Deduction | 特定行业可额外抵减进项税额的10%或5% |
| 全电发票 | Fully Electronic Invoice | 全面数字化的电子发票，无纸质发票代码 |
| 容差 | Tolerance | 三单匹配允许的合理差异范围 |
| P2P | Procure-to-Pay | 采购到付款全流程 |
| 留抵税额 | Uncredited Input VAT | 当期未抵扣完可结转下期的进项税额 |

---

> **文档维护**: 业账一体化项目组 团队  
> **最后更新**: 2026-04-20  
> **下次评审**: AP进项发票+AR销项发票联调后更新集成细节